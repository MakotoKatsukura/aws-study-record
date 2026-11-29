# Ansibleによる環境構築・アプリケーションデプロイ

![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square)

## 目次

- [1. 概要](#1-概要)
- [2. 学習目標](#2-学習目標)
- [3. 使用技術](#3-使用技術)
- [4. AWS構成図](#4-aws構成図)
- [5. 設計意図・実装した工夫](#5-設計意図実装した工夫)
- [6. デプロイ手順](#6-デプロイ手順)
- [7. 動作確認](#7-動作確認)
- [8. トラブルシューティング](#8-トラブルシューティング)
- [9. 今後の改善点](#9-今後の改善点)
- [10. 参考資料](#10-参考資料)

## 1. 概要

GitHub ActionsからTerraformで課題用EC2・ALBなどを作成し、AnsibleでJavaの導入、Spring Bootアプリの配置、systemdサービスの起動まで自動化したハンズオンです。

GitHubへのpushをきっかけに一連の処理を実行し、ALB経由でアプリの表示を確認しました。アプリ変更後の再デプロイと、handlerによるサービス再起動も確認しています。データベースは使用しません。

| ディレクトリ | 内容 |
|---|---|
| [terraform/](./terraform/) | 課題用AWSリソース |
| [ansible/](./ansible/) | EC2設定とアプリ配置のPlaybook |
| [application/](./application/) | Spring Bootアプリ、Gradle設定とWrapper |
| [docs/](./docs/) | [構成図](./docs/architecture.md) |

## 2. 学習目標

- TerraformとAnsibleの役割分担
- Playbookによるパッケージ導入・ファイル配置・サービス管理
- handlerによる変更時のサービス再起動
- GitHub Actionsからの構築・構成管理・再デプロイ
- 一時的なSSH接続許可と認証情報の管理
- ALB経由の表示確認と学習用リソースの削除

## 3. 使用技術

| 分類 | 技術・サービス | 用途 |
|---|---|---|
| IaC | Terraform、AWS Provider | EC2・ALBなどの作成 |
| 構成管理 | Ansible、YAML | Java導入、JAR配置、サービス設定 |
| CI/CD | GitHub Actions | ビルド、構文確認、Terraform・Ansible実行 |
| アプリ | Java 21、Spring Boot、Gradle Wrapper | HTTP応答を返すアプリのビルド |
| 実行環境 | Amazon Linux 2023、Amazon Corretto 21、systemd | EC2上でアプリをサービスとして実行 |
| ネットワーク | 既定VPC、Public Subnet、ALB、Security Group | 公開入口と接続範囲の制御 |
| state管理 | Amazon S3 | Terraform stateの保存とロック |

## 4. AWS構成図

~~~mermaid
flowchart LR
    Git[GitHub] --> Actions[GitHub Actions]
    Actions --> Build[GradleでJARをビルド]
    Build --> TF[TerraformでAWS環境を作成]
    TF --> Ansible[AnsibleでEC2を設定]
    Ansible -->|一時的なSSH :22| EC2[EC2 / Spring Boot<br/>Public Subnet]
    User[利用者] -->|HTTP :80| ALB[ALB<br/>Public Subnets]
    ALB -->|HTTP :8080| EC2
~~~

既定VPCと既定サブネットを再利用します。EC2にはパブリックIPv4を付与し、ActionsからSSHで設定します。アプリ用8080番の受信元はALBのSecurity Groupに限定しています。CloudFormation・Terraform単体ハンズオンのPrivate Subnet構成とは異なります。

## 5. 設計意図・実装した工夫

| 工夫 | 実装 | 目的・効果 |
|---|---|---|
| 役割分担 | TerraformでAWSリソースを作り、AnsibleでOS・アプリを設定 | インフラとサーバー設定をコードで管理 |
| 接続先の引き渡し | Terraform outputからEC2 IPとSecurity Group IDを取得し、一時inventoryを生成 | 作成したEC2を自動的に設定対象にする |
| SSHの一時許可 | Actions runnerのIPv4 /32だけ22番を許可し、終了時にルールを削除・削除確認 | SSHの公開範囲と期間を限定 |
| 接続準備 | EC2のホスト鍵をknown_hostsへ登録し、接続確認を再試行 | EC2起動直後の接続待ちに対応 |
| 宣言的な設定 | dnf、file、copy、systemdの組み込みモジュールを利用 | パッケージ・ディレクトリ・サービスの状態を定義 |
| 変更時の再起動 | JARとサービス定義のcopyからhandlerを通知 | 更新したアプリをサービスに反映 |
| サービス管理 | ec2-userで実行し、自動起動とRestart=on-failureを設定 | 継続稼働に必要な起動方法を定義 |
| 秘密情報の管理 | GitHub Secretsから認証情報・SSH秘密鍵を取得。一時鍵ファイルは権限を制限し終了時に削除 | 秘密情報をコードへ直接記載しない |
| 実行目的の分離 | PRではビルド・Playbook構文確認、手動実行ではデプロイ・応答確認・削除 | レビューと実環境での検証を分ける |

ホスト鍵はssh-keyscanで取得しており、別経路での指紋照合は実装していません。Ansibleのバージョンもワークフローでは固定されていません。

## 6. デプロイ手順

### 6.1 前提条件

- 対象アカウントに既定VPCとALB用の複数AZの既定サブネットがあること
- Terraform backendのS3設定を自分の環境に合わせること
- Terraformの公開鍵と、GitHub Secretsの秘密鍵が対応していること
- 必要なAWS操作権限と以下のRepository Secretsを用意すること

| Secret | 用途 |
|---|---|
| AWS_ACCESS_KEY_ID | AWS認証 |
| AWS_SECRET_ACCESS_KEY | AWS認証 |
| ANSIBLE_SSH_PRIVATE_KEY | EC2へのSSH接続 |

### 6.2 ローカルでのビルド・構文確認

リポジトリのルートで実行します。

~~~bash
cd 04_ansible_final/application
./gradlew build --no-daemon
cd ../..
ansible-playbook -i 04_ansible_final/ansible/inventory.ini 04_ansible_final/ansible/playbook.yml --syntax-check
~~~

### 6.3 GitHub Actionsからの実行

[ansible-final.yml](../.github/workflows/ansible-final.yml)を使用します。

| イベント | 処理 |
|---|---|
| main向けPR（対象パスの変更） | アプリのビルド・Playbook構文確認 |
| feature/43-ansible-final-projectへのpush（対象パスの変更） | Terraform適用・Ansible適用・一時SSH許可の削除 |
| workflow_dispatch | Terraform適用・Ansible適用・ALB応答確認・課題用リソース削除・state確認 |

mainへのpushではこのワークフローは起動しません。手動実行は、以前の検証用リソースが削除済みであることを前提にstateを照合する処理を含みます。稼働中の管理対象が残っている場合は停止するため、既存環境の継続デプロイ用としてそのまま使わないでください。

### 6.4 削除

手動実行では終了時にTerraform管理リソースを削除します。push実行にはAWSリソースの自動削除がないため、学習後に同じbackend・stateを指定して削除内容を確認します。

~~~bash
cd 04_ansible_final/terraform
terraform init
terraform plan -destroy
terraform destroy
terraform state list
~~~

既定VPC・既定サブネットとstate用S3は削除対象に含まれません。ALB・EC2などには利用料金が発生します。

## 7. 動作確認

以下は指定のハンズオン記録に基づく過去の結果です。現在のワークフローの全処理を今回再実行した結果ではありません。

| 確認項目 | 検証結果 |
|---|---|
| Terraform・Ansible連携 | Actions #2で両方の実行成功 |
| 初回アプリ表示 | EC2内とALB経由で Hello, AWS! を確認 |
| 変更後の再デプロイ | Actions #4でJAR更新とhandlerによるサービス再起動に成功 |
| 更新後の表示 | ALB経由で Hello, AWS! (Ansible) を確認 |
| 一時SSHルール | 削除を確認 |
| 課題用リソース削除 | STEP 8で8リソースを削除し、stateとAWS側を確認 |
| Actions更新後 | Actions #5成功とALB経由の表示を確認 |
| 再デプロイ後の片付け | CloudShellから削除し、対象名で残存がないことを確認 |

Serverspecは未実施です。また、アプリ変更時の再起動確認と、変更なし再実行で全タスクが変更なしになることの確認は別です。

## 8. トラブルシューティング

アプリのJARを更新しても、起動中のプロセスには自動反映されません。JARをコピーするタスクからhandlerを通知し、更新時にsystemdサービスを再起動する構成としました。ハンズオンでは再デプロイ後の表示変更まで確認しました。

接続できない場合は、一時SSHルール、鍵の対応、接続先IP、EC2の起動状態を確認します。構築とAnsible適用が成功しても、ALBの応答確認は別に行います。

## 9. 今後の改善点

- [ ] AWS認証をOIDCによる短期認証へ変更
- [ ] AnsibleとPythonのバージョン固定
- [ ] Terraform planのレビューと適用手順の整備
- [ ] 変更なし再実行時の冪等性の検証
- [ ] SSHホスト鍵の指紋照合方法の改善
- [ ] HTTPS化とPrivate Subnetでの運用方式の検討
- [ ] Serverspecなどによるサーバー状態のテスト

## 10. 参考資料

- [Ansible documentation](https://docs.ansible.com/)
- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [GitHub Actions documentation](https://docs.github.com/actions)
- [Amazon Corretto 21](https://docs.aws.amazon.com/corretto/latest/corretto-21-ug/what-is-corretto-21.html)
- [Spring Boot documentation](https://docs.spring.io/spring-boot/index.html)
- [実装ワークフロー](../.github/workflows/ansible-final.yml)

---

[リポジトリのトップページに戻る](../README.md)

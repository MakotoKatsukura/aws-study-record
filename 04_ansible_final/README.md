# Terraform・Ansible・GitHub ActionsによるAWS環境構築とアプリ自動デプロイ

![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square)

## 目次

- [1. 概要](#1-概要)
- [2. 学習目標](#2-学習目標)
- [3. 使用技術](#3-使用技術)
- [4. AWS構成図](#4-aws構成図)
- [5. 設計意図・実装した工夫](#5-設計意図実装した工夫)
- [6. CI/CD処理フロー](#6-cicd処理フロー)
- [7. Ansibleによる構成管理](#7-ansibleによる構成管理)
- [8. 実行手順](#8-実行手順)
- [9. 動作確認](#9-動作確認)
- [10. トラブルシューティング](#10-トラブルシューティング)
- [11. 設計上の制約と本番環境への改善案](#11-設計上の制約と本番環境への改善案)
- [12. 参考資料](#12-参考資料)

## 1. 概要

[CloudFormation](../02_cloudformation/)による構築と[Terraform](../03_terraform/)による再構築から発展した最終課題です。GitHub ActionsでSpring BootのJARをビルドし、TerraformでEC2・ALBなどを構築、AnsibleでJavaとアプリを設定します。手動実行ではALB経由の応答確認、Terraform管理リソースの削除、stateが空になったことの確認まで自動化しました。対象ブランチへのpushでは環境を残します。

| ディレクトリ | 内容 |
|---|---|
| [terraform/](./terraform/) | AWSリソースとS3 backend |
| [ansible/](./ansible/) | EC2の構成とアプリ配置 |
| [application/](./application/) | Spring BootアプリとGradle Wrapper |

## 2. 学習目標

- Terraformによるインフラ構築とAnsibleによるサーバー構成管理の役割分担
- GitHub Actionsでのビルド、構文確認、デプロイ、動作確認、片付け
- 一時的なSSH許可と後処理による接続範囲の管理
- JAR更新時のhandlerによるサービス再起動

## 3. 使用技術

| 分類 | 技術・サービス | 用途 |
|---|---|---|
| IaC・state | Terraform、AWS Provider、S3 backend | EC2・ALBなどの作成、state保存とロック |
| 構成管理 | Ansible | Java、JAR、systemdサービスの設定 |
| CI/CD | GitHub Actions | PR検証、構築、デプロイ、手動実行時の検証と削除 |
| アプリ | Java 21、Spring Boot、Gradle Wrapper | HTTP応答を返すJARのビルド |
| 実行環境 | Amazon Linux 2023、Amazon Corretto 21、systemd | EC2上でアプリをサービスとして実行 |
| ネットワーク | 既定VPC、既定Public Subnet、ALB、Security Group | Web通信と一時SSHの制御 |

## 4. 構成図

<img width="877" height="520" alt="スクリーンショット 2026-12-09 23 54 08" src="https://github.com/user-attachments/assets/a9be23cf-e29f-4352-ad24-088f4c5942a4" />

既定VPC内の異なる2つのAZの既定Public SubnetにALBを配置し、そのうち1つのSubnetにパブリックIPv4付きEC2を配置します。
ALBからEC2の8080番だけをアプリ用Security Groupで許可します。
RunnerからのSSH 22番はワークフローが一時的に許可します。
S3 backendはVPCの外でTerraform stateを管理します。

## 5. 設計意図・実装した工夫

| 工夫 | 実装 | 目的・効果 |
|---|---|---|
| 役割分担 | TerraformでAWSリソース、AnsibleでOSとアプリを設定 | インフラとサーバー設定をコードで管理 |
| 接続先の受け渡し | Terraform outputからEC2のIP、Security Group ID、ALB DNS名を取得 | 作成した環境を後続処理に渡す |
| SSHの一時許可 | RunnerのIPv4アドレス/32のみ許可し、後処理で解除・照合 | SSH公開範囲と時間を限定 |
| 接続準備 | 一時鍵・inventoryの作成、known_hosts登録、Ansible ping再試行 | EC2起動直後の接続に対応 |
| 変更時の再起動 | JAR・サービス定義のcopyからhandlerを通知 | 更新時にsystemdサービスを再起動 |
| 秘密情報 | AWSアクセスキー・SSH秘密鍵をGitHub Secretsから取得 | コードへの秘密情報の直書きを避ける |

ホスト鍵は`ssh-keyscan`で取得しますが、別経路での指紋照合は実装していません。Ansible・Pythonのバージョンも固定していません。

## 6. CI/CD処理フロー

現行ワークフローは[ansible-final.yml](../.github/workflows/ansible-final.yml)です。

~~~mermaid
flowchart TD
    PR[main向けPR・対象パス変更] --> V[Gradle build・Ansible導入<br/>Playbook構文確認]
    PUSH[対象ブランチへのpush・対象パス変更] --> D
    MANUAL[workflow_dispatch] --> D
    D[Gradle build・構文確認・AWS認証] --> P{手動実行か}
    P -->|はい| S[既存stateと実リソースを照合]
    P -->|いいえ| T
    S --> T[Terraform init・apply・output取得]
    T --> I[Runner IP取得・SSH /32一時許可]
    I --> K[秘密鍵・inventory作成・known_hosts登録]
    K --> A[Ansible ping・Playbook適用]
    A --> M{手動実行か}
    M -->|はい| H[ALB経由の応答確認]
    M -->|いいえ| C
    H --> C[後処理: SSH解除・解除確認・一時ファイル削除]
    C --> X{手動実行か}
    X -->|はい| Z[Terraform destroy・state空の確認]
    X -->|いいえ| END[環境を残す]
~~~

PRは`verify` jobのみでAWSリソースを作成しません。pushは`feature/43-ansible-final-project`への対象パス変更時、手動実行は`workflow_dispatch`で`deploy` jobを起動します。手動実行時の事前照合は、以前の検証でAWSから削除済みの対象がstateだけに残っていれば、実態を確認してからstateを更新します。

SSH解除、解除確認、一時ファイル削除には`always()`を使います。手動実行時のdestroyも、事前照合成功を条件に`always()`で実行します。ただし強制停止、認証失効、前段階の失敗など、あらゆる異常終了で削除される保証はありません。

## 7. Ansibleによる構成管理

[Playbook](./ansible/playbook.yml)はEC2に必要な状態を宣言します。

| モジュール・機能 | 設定内容 | 採用理由 |
|---|---|---|
| `dnf` | Amazon Corretto 21 headlessを導入 | Java実行環境をパッケージとして管理 |
| `file` | `/opt/hello-aws`を作成し所有者・権限を設定 | JARの配置先を再現可能にする |
| `copy` | ビルド済みJARとsystemdサービス定義を配置 | アプリと起動設定をコードから反映 |
| `systemd` | `hello-aws`を起動し自動起動を有効化 | 再起動後もサービスを起動できるようにする |
| `notify`・`handlers` | JARまたはサービス定義の変更時に再起動 | 更新後のアプリを反映する |

モジュールで望ましい状態を指定する構成です。変更なしの再実行で全タスクが`changed=0`になるかという冪等性の検証は、まだ行っていません。

## 8. 実行手順

### 8.1 前提条件

- ローカル実行時はJava 21、Ansible、Terraform 1.10以上2.0未満を用意すること
- 対象AWSリソースの作成・変更・削除に必要なIAM権限を用意すること
- 対象AWSアカウントに既定VPCと、異なる2つのAZの既定Subnetがあること
- `terraform/versions.tf`のS3 backendを自分の環境に合わせ、対象アカウント・stateを確認すること
- Terraformの公開鍵とGitHub Secretsの秘密鍵が対応していること
- `AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY`、`ANSIBLE_SSH_PRIVATE_KEY`をRepository Secretsへ設定すること

### 8.2 ローカルでのビルド・構文確認

リポジトリのルートで実行します。

~~~bash
cd 04_ansible_final/application
./gradlew build --no-daemon
cd ../..
ansible-playbook -i 04_ansible_final/ansible/inventory.ini 04_ansible_final/ansible/playbook.yml --syntax-check
~~~

### 8.3 GitHub Actionsと削除

| イベント | 処理 |
|---|---|
| main向けPR（対象パスの変更） | ビルド・Playbook構文確認のみ |
| `feature/43-ansible-final-project`へのpush（対象パスの変更） | 構築・Ansible適用。SSHの一時許可を解除するが、Terraformリソースは残す |
| 手動実行 | 事前state照合、構築、ALB応答確認、SSH解除、destroy、state確認 |

mainへのpushではこのワークフローは起動しません。手動実行は、以前の検証用リソースが削除済みであることを前提にstateを照合します。管理対象が稼働中の場合は停止するため、既存環境の継続デプロイにはそのまま使用できません。

push実行後の環境を手動で削除する場合は、同じbackend・stateで削除計画を確認します。

~~~bash
cd 04_ansible_final/terraform
terraform init
terraform plan -destroy
terraform destroy
terraform state list
~~~

既定VPC・既定Subnetとstate用S3は削除対象に含まれません。EC2・ALBなどには利用料金が発生します。削除前に対象アカウント、state、planを確認してください。

## 9. 動作確認

以下は最終課題の過去の実行記録です。自動化検証の実行イベントは`push`であり、現行ワークフローの実行条件・処理内容とは区別します。現在のAWSリソースが稼働中であることは示しません。

| 確認項目 | 検証結果 | 根拠 |
|---|---|---|
| Gradle build・Playbook構文確認 | PR用`verify` jobで成功 | [PR #8](https://github.com/MakotoKatsukura/aws-study-record/pull/8)、[PR実行](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/46233883318) |
| Terraform apply | 検証用ワークフローで8リソース作成 | [自動化検証](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/46231389961) |
| Ansible接続・Playbook適用 | pingとPlaybookが成功 | [自動化検証](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/46231389961) |
| JAR更新・handler再起動 | 再デプロイでPlaybookが成功し、ログに`RUNNING HANDLER [Restart Hello AWS application]`を確認 | [再デプロイ実行](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/45189268085)、[PR #7](https://github.com/MakotoKatsukura/aws-study-record/pull/7) |
| ALB経由のアプリ応答 | `Hello, AWS! (Ansible)`を確認 | [自動化検証](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/46231389961) |
| 一時SSH許可の削除・解除確認 | 両ステップ成功 | [自動化検証](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/46231389961) |
| 一時ファイル削除 | 鍵・inventoryの削除ステップ成功 | [自動化検証](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/46231389961) |
| Terraform destroy | 8リソース削除 | [自動化検証](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/46231389961) |
| stateの管理対象なし | destroy後の確認ステップ成功 | [自動化検証](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/46231389961) |

## 10. トラブルシューティング

| 発生事象 | 原因 | 対処方法 | 結果 |
|---|---|---|---|
| 初回ワークフローでビルド失敗 | Gradle Wrapper JARがリポジトリに含まれていなかった | Wrapper JARを追加 | [次の実行](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/45176686785)でビルド・デプロイ成功。初回は[失敗](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/45174619408) |
| JAR更新後も旧プロセスのまま | JAR配置だけでは起動中プロセスが更新されない | `copy`からhandlerを通知してsystemdを再起動 | [再デプロイ実行](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/45189268085)で適用成功 |
| 手動検証でstate空の確認が失敗 | AWS側で削除済みの8リソースがstateに残っていた | 管理対象と実リソースの欠落を照合し、refresh-onlyでstateを更新 | [失敗実行](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/46231257508)後、[再検証](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/46231389961)に成功 |

## 11. 設計上の制約と本番環境への改善案

以下は現行コードとの差分に基づく案です。実装・検証済みの構成ではありません。

| 項目 | 学習環境の実装 | 本番環境での改善案 | 主な観点 |
|---|---|---|---|
| AWS認証 | GitHub Secretsの長期アクセスキー | OIDCでIAMロールを引き受ける | セキュリティ |
| ネットワーク | 既定VPC・Public SubnetにEC2 | 専用VPCとPrivate Subnetへ移す | セキュリティ |
| 管理接続 | パブリックIPへの一時SSH | Systems Manager等を検討 | セキュリティ・運用 |
| SSHホスト鍵 | `ssh-keyscan`でknown_hosts登録 | 別経路で指紋を照合 | セキュリティ |
| EC2 | 単一インスタンス | 複数AZ・Auto Scalingを検討 | 可用性 |
| Web通信 | HTTP 80番 | ACMとHTTPSリスナーを導入 | セキュリティ |
| 実行環境 | Ansible・Pythonのバージョン未固定 | バージョンを固定し更新を管理 | 再現性 |
| Terraform適用 | 自動apply、事前planの承認なし | planをレビューし承認後にapply | 変更管理 |
| 同時実行 | `concurrency`未設定 | 同一stateへの実行を制御 | state保護 |
| 異常終了 | 条件付き`always()`で後処理 | 残存検知と手動復旧手順を整備 | コスト・運用 |
| Ansibleの冪等性 | 変更なし再実行を未検証 | 再実行時の`changed=0`を確認 | 品質 |
| サーバー状態テスト | ALB応答を確認 | Serverspec等でパッケージ・サービス・ポートを検証 | 品質 |

## 12. 参考資料

- [CloudFormationハンズオン](../02_cloudformation/)
- [Terraformハンズオン](../03_terraform/)
- [Ansible documentation](https://docs.ansible.com/)
- [Terraform S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [実装ワークフロー](../.github/workflows/ansible-final.yml)
- [PR #7](https://github.com/MakotoKatsukura/aws-study-record/pull/7)、[PR #8](https://github.com/MakotoKatsukura/aws-study-record/pull/8)、[PR #9](https://github.com/MakotoKatsukura/aws-study-record/pull/9)

---

[リポジトリのトップページに戻る](../README.md)

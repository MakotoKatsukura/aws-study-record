# TerraformによるAWSインフラの再構築

![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square)

## 目次

- [1. 概要](#1-概要)
- [2. 学習目標](#2-学習目標)
- [3. 使用技術](#3-使用技術)
- [4. AWS構成図](#4-aws構成図)
- [5. 設計意図・実装した工夫](#5-設計意図実装した工夫)
- [6. GitHub ActionsによるCI/CDとデプロイ](#6-github-actionsによるcicdとデプロイ)
- [7. 動作確認](#7-動作確認)
- [8. CloudFormationとの比較](#8-cloudformationとの比較)
- [9. 設計上の制約と本番環境への改善案](#9-設計上の制約と本番環境への改善案)
- [10. 参考資料](#10-参考資料)

## 1. 概要

[CloudFormationハンズオン](../02_cloudformation/)で学んだVPC、EC2、RDS、ALB、監視・セキュリティの構成を、TerraformのHCLで再構築しました。

CloudFormationスタックをTerraformへ取り込んだのではなく、Terraform用のAWSリソースを新たに作成し、Terraform専用のstateで管理しています。再構築を通じて、同じAWS構成を異なるIaCツールで表現し、変更内容を確認・適用する流れを学びました。

## 2. 学習目標

- Terraformのresource、data source、variable、outputの活用
- S3 backendを使ったstateの管理
- `plan`による変更内容の確認と`apply`・`destroy`
- VPC、Security Group、ALB、EC2、RDSの構成
- CloudWatch Alarm、SNS、AWS WAFによる監視・セキュリティ設定
- GitHub ActionsでのTerraform testと自動デプロイ

## 3. 使用技術

| 分類 | 技術・サービス | 用途 |
|---|---|---|
| IaC | Terraform、HCL、AWS Provider | AWSリソースの定義と管理 |
| state管理 | Amazon S3 backend | stateの保存、暗号化、ロック |
| ネットワーク | VPC、Subnet、Internet Gateway、NAT Gateway | Public／Privateネットワークの構成 |
| Web | ALB、EC2、Apache HTTP Server | ALB経由でサンプルページを公開 |
| データベース | RDS for MySQL、Secrets Manager | 非公開DBとマスター認証情報の管理 |
| セキュリティ・監視 | Security Group、AWS WAF、CloudWatch、SNS、Systems Manager | 通信制御、ログ、監視、EC2管理 |
| CI/CD | GitHub Actions | PRでのテスト、main反映後のplan・apply |
| バージョン管理 | Git、GitHub | コードと変更履歴の管理 |

## 4. AWS構成図

![Terraformで再構築したAWS構成図](./terraform-architecture.svg)

[draw.io編集用ファイル](./terraform-architecture.drawio)

構成図は現行Terraformコードをもとに作成しています。点線のEC2–RDS経路はSecurity GroupでTCP 3306を許可していることを示し、サンプルアプリにDB接続処理が実装されている意味ではありません。ALBは2つのPublic Subnetに配置し、EC2とRDSはPrivate Subnetに配置します。

## 5. 設計意図・実装した工夫

| 工夫 | 実装 | 目的・効果 |
|---|---|---|
| 設定値の分離 | `variables.tf` と `terraform.tfvars.example` | リージョンやリソース名などを変更しやすくする |
| state管理 | S3 backendで暗号化とstate lockingを設定 | stateを保存し、同時更新による競合を抑える |
| AZとAMIの参照 | data sourceで利用可能AZとAmazon Linux 2023のAMIを取得 | AZ名やAMI IDを直接埋め込まない |
| 通信範囲の制限 | ALBからEC2の80番、EC2からRDSの3306番をSecurity Groupで許可 | EC2とRDSへの直接のインターネット受信を防ぐ |
| EC2の管理 | Private Subnet上のEC2にSystems Manager用IAMロールを付与 | SSH受信ルールを設けずに管理できる構成にする |
| RDSの保護 | 非公開・ストレージ暗号化を設定し、マスターパスワードをRDS管理にする | 認証情報をTerraformコードへ直接記載しない |
| WAF | Managed Rule GroupをCountで評価し、テスト用パスをBlock。ログ保持期間は30日 | 検知とテスト用リクエストの遮断を構成する |
| 監視 | CPU使用率を5分間隔で評価し、3回中2回が70%以上ならSNSへ通知 | 監視条件と通知先をコードで管理する |
| 構成テスト | `infrastructure_test.tftest.hcl` にCIDR、AZ、インスタンスタイプ、ポートのassertを定義 | 主要な構成値をplan段階で検証する |

構成ファイルはネットワーク、Security Group、EC2、RDS、ALB、監視、WAFなどの役割ごとに分割しています。RDSは学習コストを抑える設定で、自動バックアップと削除保護を無効にし、最終スナップショットを作成しません。

## 6. GitHub ActionsによるCI/CDとデプロイ

GitHub ActionsでTerraform testとデプロイ処理を実装しました。現行ワークフローは[`.github/workflows/demo.yml`](../.github/workflows/demo.yml)で確認できます。

~~~mermaid
flowchart TD
    PR[Pull Request 作成・更新] --> T1[terraform-test<br/>terraform init -backend=false]
    T1 --> T2[terraform test]
    T2 --> PRDONE[PR上でテスト結果を確認]
    PRDONE -. デプロイjobは実行しない .-> SKIP[terraform-deploy: skipped]

    PUSH[mainへのpush・PR merge] --> T3[terraform-test]
    T3 -->|成功| INIT[terraform init<br/>S3 backend]
    INIT --> PLAN[terraform plan -out=tfplan]
    PLAN --> APPLY[terraform apply tfplan]
    T3 -->|失敗| STOP[デプロイ処理を停止]
~~~

PRではbackendを初期化せずTerraform testを実行し、デプロイjobはmainへのpushイベントに限定しています。mainへの反映後はテストjobの成功を条件として、S3 backendの初期化、plan、applyを行います。これはPR #6で実装した学習時のワークフローと、そのGitHub Actions実行履歴に基づく記録です。

実装経緯：[PR #5](https://github.com/MakotoKatsukura/aws-study-record/pull/5)でTerraformによる環境再構築、[PR #6](https://github.com/MakotoKatsukura/aws-study-record/pull/6)でCI/CDを設定しました。

### 手動での構築・削除

Terraform 1.16以上2.0未満、AWS認証情報、S3 backend用のバケットを用意します。作業前に対象AWSアカウント、`backend.tf`の保存先、既存state、変数を確認してください。既存のbackend設定は作成者の環境用です。SNS通知先のメールアドレスは変数として指定し、購読確認メールを承認します。

~~~bash
git clone https://github.com/MakotoKatsukura/aws-study-record.git
cd aws-study-record/03_terraform
terraform init
terraform fmt -check
terraform validate
terraform plan
terraform apply
terraform output
~~~

planの追加・変更・削除を確認してからapplyします。削除時も対象stateと削除内容を確認します。

~~~bash
terraform plan -destroy
terraform destroy
~~~

RDSのデータは削除されます。NAT Gateway、ALB、RDSなどは利用中に料金が発生します。S3 backendはTerraformの管理対象外で、destroy後も残ります。`sensitive`指定は値の表示を抑えるだけで、stateから値を除外しません。state、tfvars、planファイルは公開しないでください。

## 7. 動作確認

以下はPRとGitHub Actionsに記録されたTerraformの検証・デプロイ実績です。AWSリソースの現在の稼働状態を示すものではありません。

| 確認項目 | 結果 | 根拠 |
|---|---|---|
| Terraform test | 成功 | [Terraform test実行](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/41312817146)、[PR #5](https://github.com/MakotoKatsukura/aws-study-record/pull/5) |
| PR作成時のTerraform test | 成功 | [PR時の実行](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/41583415377) |
| PR作成時のデプロイ抑止 | `terraform-deploy` jobがskip | [PR時の実行](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/41583415377) |
| main反映後のTerraform test | 成功 | [自動デプロイ実行](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/41583733962) |
| S3 backendの初期化 | 成功 | [自動デプロイ実行](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/41583733962) |
| GitHub Actionsのplan・apply | 成功 | [自動デプロイ実行](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/41583733962) |
| AWSリソース作成と削除 | 42リソースの作成・削除をPR #5に記録 | [PR #5](https://github.com/MakotoKatsukura/aws-study-record/pull/5) |
| WAFのテスト用パス遮断 | `/waf-block-test` で403を確認した旨をPR #5に記録 | [PR #5](https://github.com/MakotoKatsukura/aws-study-record/pull/5) |
| WAFログの到着 | 未確認 | [PR #5](https://github.com/MakotoKatsukura/aws-study-record/pull/5)の記録では未確認 |
| SNS通知メールの受信 | 未確認 | [PR #5](https://github.com/MakotoKatsukura/aws-study-record/pull/5)の記録では未実施 |

Terraform testはテストファイルに定義した構成値を検証するもので、AWS上でのアプリケーション動作や通知メールの受信を証明するものではありません。CloudFormationやAnsibleでの検証結果は、上表のTerraform実績には含めていません。

## 8. CloudFormationとの比較

CloudFormationで構築した環境をTerraformで再構築し、リソース定義、state管理、変更の確認方法を比較しました。今回の再構築ではCloudFormationのスタックをTerraformへimportせず、別環境として作成しています。

| 比較項目 | CloudFormation | Terraform |
|---|---|---|
| 記述形式 | YAML・JSON | HCL |
| 状態管理 | CloudFormationがスタックの状態を管理 | Terraform stateで管理。今回の構成ではS3 backendを利用 |
| 変更内容の確認 | Change Set | `terraform plan` |
| リソース間の参照 | `Ref`、`Fn::GetAtt`など | リソース属性参照。必要に応じて`depends_on` |
| 依存関係 | 参照関係などから依存を判定 | 式の参照から依存グラフを作成し、明示依存も指定できる |
| 対応範囲 | AWSリソースを中心に管理 | Providerを通じて複数のサービス・プラットフォームを管理 |

再構築を通じて、同じAWSリソースでもツールごとに記述や状態管理の仕組みが異なることを学びました。Terraformではstateが構成ファイルとは別に管理されるため、backendとstateの保護が必要です。また、apply前にplanで差分を確認することが変更管理の基本になります。

## 9. 設計上の制約と本番環境への改善案

本構成は学習コストとAWS利用料金を抑えながら、IaCによる設計・構築・変更管理を学ぶためのものです。
本番相当の構成として実装・検証した実績ではありません。
以下は現行コードとの差分に基づく改善案であり、メンターからのフィードバックを参考にまとめたものです。

| 項目 | 学習環境の実装 | 本番環境での改善案 | 主な観点 |
|---|---|---|---|
| EC2 | Private Subnetに単一インスタンス | Auto Scaling Groupなどで複数AZへ分散 | 可用性 |
| NAT Gateway | 1台をAZ2に配置し、両Private Subnetから共有 | 可用性要件に応じてAZごとに配置。費用との比較も行う | 可用性・コスト |
| RDS | Single-AZ、自動バックアップなし、削除保護なし、最終スナップショットなし | Multi-AZ、バックアップ保持、削除保護、復旧手順を設定 | 可用性・データ保護 |
| Web通信 | ALBのHTTP 80番 | ACM証明書を使ったHTTPS化、HTTPからHTTPSへ転送 | セキュリティ |
| WAF | AWS Managed RulesをCountで評価 | 誤検知を検証した後、必要なルールをBlockへ変更 | セキュリティ |
| AMI | SSM公開パラメータの最新AMIを参照 | 動作確認済みAMIを固定し、更新手順を運用 | 再現性・セキュリティ |
| Security Groupの送信 | IPv4宛ての全送信を許可 | 必要な宛先・ポートへ制限できるか検討 | セキュリティ |
| state | S3 backendを利用 | 専用権限、監査、復旧・保護設定を確認し、stateへのアクセスを制限 | セキュリティ・運用 |
| GitHub ActionsのAWS認証 | GitHub SecretsにAWSアクセスキーを登録 | OIDCでAWSのIAMロールを引き受け、一時的な認証情報を利用する | セキュリティ・運用 |

学習環境では、構成要素を一通り試せることと料金を抑えることを優先しています。本番利用では、冗長化やバックアップに伴う費用と、障害時の可用性・復旧要件を比較して設計する必要があります。

## 10. 参考資料

- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [AWS Provider documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Terraform S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [AWS WAF デベロッパーガイド](https://docs.aws.amazon.com/ja_jp/waf/latest/developerguide/what-is-aws-waf.html)
- [Terraform再構築PR #5](https://github.com/MakotoKatsukura/aws-study-record/pull/5)
- [CI/CD設定PR #6](https://github.com/MakotoKatsukura/aws-study-record/pull/6)
- [Terraform test](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/41312817146)
- [PR時のテスト・デプロイ抑止](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/41583415377)
- [main反映後の自動デプロイ](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/41583733962)

---

[リポジトリのトップページに戻る](../README.md)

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
- [6. デプロイ手順](#6-デプロイ手順)
- [7. 動作確認](#7-動作確認)
- [8. トラブルシューティング](#8-トラブルシューティング)
- [9. 今後の改善点](#9-今後の改善点)
- [10. 参考資料](#10-参考資料)

## 1. 概要

[CloudFormationハンズオン](../02_cloudformation/)で学んだVPC、EC2、RDS、ALB、監視・セキュリティの構成を、TerraformのHCLで再構築したハンズオンです。

既存のCloudFormationスタックを取り込むのではなく、Terraform用に別のAWSリソースを作成し、専用のstateで管理します。Terraformの基本操作とAWSリソース間の関係を段階的に学びました。

## 2. 学習目標

- Terraformのresource、data source、variable、outputの活用
- S3 backendを使ったstateの管理
- planによる変更内容の確認とapply・destroy
- VPC、Security Group、ALB、EC2、RDSの構成
- CloudWatch Alarm、SNS、AWS WAFによる監視・セキュリティ設定

## 3. 使用技術

| 分類 | 技術・サービス | 用途 |
|---|---|---|
| IaC | Terraform、HCL、AWS Provider | AWSリソースの定義と管理 |
| state管理 | Amazon S3 | stateの保存とロック |
| ネットワーク | VPC、Subnet、Internet Gateway、NAT Gateway | Public／Privateネットワークの構成 |
| Web | ALB、EC2、Apache HTTP Server | ALB経由でサンプルページを公開 |
| データベース | RDS for MySQL、Secrets Manager | 非公開DBとマスター認証情報の管理 |
| セキュリティ・監視 | Security Group、AWS WAF、CloudWatch、SNS、Systems Manager | 通信制御、ログ、監視、EC2管理 |
| バージョン管理 | Git、GitHub | コードと変更履歴の管理 |

## 4. AWS構成図

~~~mermaid
flowchart LR
    User[利用者] -->|HTTP 80| ALB[ALB<br/>Public Subnets]
    WAF[AWS WAF] -. 検査 .-> ALB
    ALB -->|HTTP 80| EC2[EC2 / Apache<br/>Private Subnet]
    EC2 -. MySQL 3306を許可 .-> RDS[(RDS MySQL<br/>Private Subnet)]
    EC2 -->|外向き通信| NAT[NAT Gateway]
    NAT --> IGW[Internet Gateway]
    EC2 -->|CPU使用率| Alarm[CloudWatch Alarm]
    Alarm --> SNS[SNS]
    WAF --> Logs[CloudWatch Logs]
~~~

EC2にはApacheを設定し、`It works from EC2` を返します。RDSは構築対象ですが、このサンプルページにDB接続処理は含まれていません。EC2、RDS、NAT Gatewayは単一構成です。

## 5. 設計意図・実装した工夫

| 工夫 | 実装 | 目的・効果 |
|---|---|---|
| 設定値の分離 | `variables.tf` と `terraform.tfvars.example` を用意 | リージョンやリソース名などを変更しやすくする |
| state管理 | S3 backendで暗号化とロックを設定 | stateを共有可能な場所で管理し、同時更新の競合を防ぐ |
| 利用可能なAZとAMIの参照 | data sourceでAZとAmazon Linux 2023のAMIを取得 | AZ名やAMI IDの固定を避ける |
| 通信範囲の制限 | ALBからEC2の80番、EC2からRDSの3306番をSecurity Groupで許可 | EC2とRDSへの直接のインターネット受信を制限する |
| EC2の管理 | Private Subnet上のEC2にSystems Manager用IAMロールを付与 | SSH受信ルールを設けずに管理できる構成にする |
| RDSの保護 | 非公開・ストレージ暗号化を設定し、マスターパスワードをRDS管理にする | 認証情報をコードに直接記載しない |
| WAF | 管理ルールをCountで評価し、テスト用パスをBlock。ログ保持期間は30日 | 検知と遮断を確認できる構成にする |
| 監視 | CPU使用率を5分間隔で評価し、3回中2回が70%以上ならSNSへ通知 | 監視条件と通知先をコードで管理する |
| 設定の検証 | `infrastructure_test.tftest.hcl` にCIDRやポートなどのassertを定義 | 主要な構成値を検証する |

構成ファイルはネットワーク、Security Group、EC2、RDS、ALB、監視、WAFなどの役割ごとに分割しています。学習用のRDSは自動バックアップと削除保護を無効にし、最終スナップショットを作成しない設定です。

## 6. デプロイ手順

### 6.1 前提条件

- Terraform 1.16以上2.0未満とAWS認証情報を用意する
- 対象AWSアカウントで必要な権限を用意する
- `backend.tf` のS3 backendを自分の環境に合わせて準備・設定する
- SNS通知先を変数として入力し、購読確認メールを承認する

既存のbackend設定は作成者の環境用です。既存stateの上書きや別環境の変更を避けるため、対象アカウント、backend、stateと変数を確認してください。`sensitive` は表示を抑制しますが、stateから値を除外するものではありません。stateやtfvars、planファイルは公開しないでください。

### 6.2 初期化と検証

~~~bash
git clone https://github.com/MakotoKatsukura/aws-study-record.git
cd aws-study-record/03_terraform
terraform init
terraform fmt -check
terraform validate
~~~

### 6.3 変更内容の確認と適用

~~~bash
terraform plan
terraform apply
~~~

追加・変更・削除の対象を確認してから適用します。`notification_email` は入力を求められた際に指定できます。適用後は `terraform output` でALBのDNS名を確認できます。

### 6.4 削除

~~~bash
terraform plan -destroy
terraform destroy
~~~

対象stateと削除内容を確認してから実行します。RDSのデータは削除されます。NAT Gateway、ALB、RDSなどは利用中に料金が発生します。S3 backendはこの構成の管理対象ではなく、destroyでは削除されません。

## 7. 動作確認

以下はハンズオン実施時の記録です。現在のAWSリソースの状態を示すものではありません。

| 確認項目 | 検証結果 |
|---|---|
| 初期化・静的検証 | `terraform init -upgrade`、`fmt -check`、`validate` が成功 |
| AWSリソース作成 | `terraform apply` で42件追加 |
| WAFの遮断 | `/waf-block-test` で `403 Forbidden` を確認 |
| WAFログ | CloudWatch Logsへの到着は未確認 |
| SNS通知 | メールの受信確認は未実施 |
| リソース削除 | `terraform destroy` で42件削除。S3 backendは保持 |

上記の確認は段階的なハンズオンの記録です。Terraform testのassertはコード上に定義されていますが、ここでは実行結果を確認していません。

## 8. トラブルシューティング

Providerのスキーマ読み込みエラーが発生した際は、`terraform init -upgrade` でProviderを更新した後、`terraform validate` の成功を確認しました。Providerの更新は依存バージョンを変更し得るため、lockファイルの差分を確認します。

## 9. 今後の改善点

- [ ] ACMを利用したHTTPS化
- [ ] EC2の冗長化とRDS Multi-AZの検討
- [ ] RDSのバックアップと削除保護の検討
- [ ] WAFログとSNS通知の実環境での確認
- [ ] 監視項目の拡充と利用料金の見積もり

## 10. 参考資料

- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [AWS Provider documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Terraform S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [AWS WAF デベロッパーガイド](https://docs.aws.amazon.com/ja_jp/waf/latest/developerguide/what-is-aws-waf.html)

---

[リポジトリのトップページに戻る](../README.md)

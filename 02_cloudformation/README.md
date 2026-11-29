# AWS CloudFormationによるインフラ構築・セキュリティ設定

AWS CloudFormationでネットワーク、Webサーバー、データベース、監視・セキュリティ関連のAWSリソースを定義するハンズオンです。テンプレートを通じて、Infrastructure as Code（IaC）、リソース間の依存関係、スタックのライフサイクル管理を学びます。

このREADMEはテンプレートの内容と操作手順を説明します。AWS環境へのデプロイ結果やサービスの動作確認結果は、実施した記録に基づいて別途追記してください。

## 学習内容

- CloudFormationテンプレートの構造と主要な組み込み関数
- Parameters、Outputsを使った設定値の入力と作成結果の参照
- VPC、サブネット、ルート、Security Groupによるネットワーク構成
- ALB、EC2、RDSを組み合わせたWebシステムの構成
- AWS WAF、CloudWatch Logs、CloudWatch Alarm、SNSによるセキュリティ・監視設定
- スタックの作成、更新、確認、削除

## 使用技術・主なリソース

| 分類 | 技術・サービス | 用途 |
|---|---|---|
| IaC | AWS CloudFormation、YAML | AWSリソースの定義とスタック管理 |
| ネットワーク | VPC、Public/Private Subnet、Internet Gateway、NAT Gateway | 2つのAvailability Zoneにネットワークを構成 |
| Web | Application Load Balancer、Amazon EC2、Apache HTTP Server | ALB経由でEC2上のサンプルページを公開 |
| データベース | Amazon RDS for MySQL | Private Subnetにデータベースを配置 |
| セキュリティ | Security Group、AWS WAF | 通信元の制限とALBへのWeb ACL適用 |
| 運用・監視 | AWS Systems Manager、Amazon CloudWatch、Amazon SNS | EC2の管理、WAFログ保存、CPUアラーム通知 |
| バージョン管理 | Git、GitHub | テンプレートと変更履歴の管理 |

## 構成

テンプレート: [cloudformation-handson-202608.yml](./cloudformation-handson-202608.yml)

~~~mermaid
flowchart LR
    User[利用者] -->|HTTP :80| WAF[AWS WAF]
    WAF --> ALB[Application Load Balancer<br/>Public Subnets x 2 AZ]
    ALB -->|HTTP :80| EC2[EC2 / Apache<br/>Private Subnet]
    EC2 -->|MySQL :3306| RDS[(RDS for MySQL<br/>Private Subnets)]
    EC2 -->|外向き通信| NAT[NAT Gateway]
    NAT --> IGW[Internet Gateway]
    WAF -->|WAFログ| Logs[CloudWatch Logs]
    EC2 -->|CPU使用率| Alarm[CloudWatch Alarm]
    Alarm --> SNS[SNSメール通知]
    SSM[AWS Systems Manager] -. EC2管理 .-> EC2
~~~

ALBからEC2へHTTPリクエストを転送し、EC2にはApache HTTP Serverをインストールして `It works from EC2` を返す設定です。RDSも作成しますが、サンプルページからデータベースへ接続するアプリケーション処理は含まれていません。

## テンプレートで実装した工夫

| 工夫 | 実装 | 目的・効果 |
|---|---|---|
| 設定値のパラメータ化 | EC2・RDSのインスタンスタイプを選択式にし、DB名・ユーザー名には入力条件を設定 | スタック作成時に値を選択でき、入力条件を検証できる |
| AMIの動的参照 | Systems ManagerのAmazon Linux 2023公開パラメータをAMI IDとして参照 | AMI IDをテンプレートに固定で記述しない |
| AZの選択 | `!GetAZs` と `!Select` でリージョン内の2つのAZを選択 | AZ名を直接固定せずにサブネットを配置 |
| 通信範囲の制限 | EC2のHTTP受信元をALBのSecurity Groupに、RDSのMySQL受信元をEC2のSecurity Groupに限定 | EC2やRDSへの直接のインターネット受信を許可しない |
| EC2の管理経路 | EC2をPrivate Subnetに配置し、Systems Manager用のIAMロールを付与。EC2の受信ルールにSSHを設定しない | Web通信と管理アクセスの経路を分ける |
| リソース名の識別 | `!Sub` でスタック名をNameタグや関連リソース名に含める | スタックごとのリソースを見分けやすくする |
| 作成順序の制御 | `DependsOn` でInternet Gatewayの接続後にルート・NAT Gatewayを作成し、Private Route作成後にEC2を作成 | 依存するネットワークリソースの作成順を明示する |
| RDS認証情報の管理 | ストレージ暗号化を有効にし、マスターパスワードはRDSの管理機能でSecrets Managerに保存。RDSは非公開 | パスワードをテンプレートに直接記載せず、データベースを外部公開しない |
| WAFルールの検証 | AWS Managed Rules Common Rule SetはCountで評価し、`/waf-block-test` は個別ルールでBlock。WAFログの保持期間を30日に設定 | 管理ルールの検知状況を記録しながら、テスト用パスのブロック動作を確認できる構成 |
| 監視と通知 | EC2のCPU平均使用率が70%以上となる状態を、5分間隔の3評価期間中2回検知した場合にSNSへ通知 | 監視対象、しきい値、評価条件、通知先をコードで管理 |
| 作成結果の参照 | `Outputs` にALB DNS名、RDSエンドポイント、Security Group ID、Secrets Manager ARNを定義し、`!Ref` と `!GetAtt` で値を参照 | 作成後に必要な情報をスタック出力から確認できる |

このテンプレートは単一のスタックで構成しているため、複数スタック間の連携に使う `Export` / `ImportValue` は使用していません。

RDSには `DeletionPolicy: Delete` と `UpdateReplacePolicy: Delete` が設定され、削除保護とバックアップ保持期間も無効です。ハンズオン後の削除を想定した設定ですが、スタック削除や置換によりデータベースが削除されるため、継続利用するデータを保存しないでください。

## パラメータ

| パラメータ | 必須 | 内容 |
|---|---:|---|
| `NotificationEmail` | はい | CloudWatch Alarm通知先のメールアドレス |
| `Ec2InstanceType` | いいえ | EC2のインスタンスタイプ。既定値は `t2.micro` |
| `LatestAmiId` | いいえ | Amazon Linux 2023のAMIを参照するSystems Managerパラメータ |
| `DbInstanceClass` | いいえ | RDSインスタンスクラス。既定値は `db.t3.micro` |
| `DbName` | いいえ | 初期データベース名。既定値は `sampledb` |
| `DbMasterUsername` | いいえ | RDSマスターユーザー名。既定値は `admin` |

## デプロイ手順

### 前提条件

- AWSアカウントを利用できること
- AWS CLIがインストールされ、対象アカウントとリージョンへの認証が設定されていること
- テンプレートが作成するCloudFormation、VPC、EC2、RDS、ELB、IAM、WAF、CloudWatch Logs、SNSなどのリソースを作成できる権限があること

リポジトリを取得して、対象ディレクトリへ移動します。

~~~bash
git clone https://github.com/MakotoKatsukura/aws-study-record.git
cd aws-study-record/02_cloudformation
~~~

以下は東京リージョンでのAWS CLI実行例です。AWSアカウント、リージョン、通知先メールアドレスを確認してから実行してください。

テンプレートの構文を検証します。

~~~bash
aws cloudformation validate-template \
  --template-body file://cloudformation-handson-202608.yml \
  --region ap-northeast-1
~~~

検証に成功しても、スタック作成やAWSリソースの動作が保証されるわけではありません。

スタックを作成します。

~~~bash
aws cloudformation create-stack \
  --stack-name aws-study-cloudformation \
  --template-body file://cloudformation-handson-202608.yml \
  --parameters ParameterKey=NotificationEmail,ParameterValue=your-email@example.com \
  --capabilities CAPABILITY_IAM \
  --region ap-northeast-1
~~~

スタック作成の完了を待ちます。

~~~bash
aws cloudformation wait stack-create-complete \
  --stack-name aws-study-cloudformation \
  --region ap-northeast-1
~~~

SNSから届くサブスクリプション確認メールを承認すると、通知を受信できます。スタックの状態と出力を確認します。

~~~bash
aws cloudformation describe-stacks \
  --stack-name aws-study-cloudformation \
  --query 'Stacks[0].[StackStatus,Outputs]' \
  --output json \
  --region ap-northeast-1
~~~

ALB DNS名をブラウザで開いてWebページを確認できます。WAFのテストルールは `/waf-block-test` へのリクエストをブロックする設定です。CloudWatch LogsでWAFログも確認できます。これらは確認手順であり、AWS環境での実行結果は実施後に記録してください。

## 更新

テンプレートを変更する場合は、CloudFormationの変更セットなどでリソースの追加・変更・削除・置換を確認してから更新します。更新後はスタックの状態と対象リソースへの反映を確認してください。

## トラブルシューティング

スタックの作成・更新に失敗した場合は、CloudFormationのスタックイベントで失敗したリソースとステータス理由を確認します。テンプレートのプロパティ、リソース間の依存関係、入力パラメータ、IAM権限を順に調査し、実際に発生した事象・原因・対応を記録します。

## 今後の改善候補

- [ ] GitHub Actionsでのテンプレート静的解析（例: cfn-lint）
- [ ] AWS Managed RulesのCount結果を確認し、必要に応じてBlockへの変更を検討
- [ ] 継続利用する環境に向けたRDSのバックアップ保持・削除保護の設定
- [ ] スタック更新時の変更セット確認を含む手順の整備

## 削除

学習後に不要なスタックを削除します。NAT Gateway、RDS、ロードバランサーなどは利用中に料金が発生する場合があります。削除前に対象アカウント、リージョン、スタック名を確認してください。

~~~bash
aws cloudformation delete-stack \
  --stack-name aws-study-cloudformation \
  --region ap-northeast-1

aws cloudformation wait stack-delete-complete \
  --stack-name aws-study-cloudformation \
  --region ap-northeast-1
~~~

## 参考資料

- [AWS CloudFormation ユーザーガイド](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [AWS CloudFormation テンプレートリファレンス](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/TemplateReference/aws-template-resource-type-ref.html)
- [AWS WAF デベロッパーガイド](https://docs.aws.amazon.com/ja_jp/waf/latest/developerguide/what-is-aws-waf.html)
- [Amazon CloudWatch Logs ユーザーガイド](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [AWS CLI CloudFormation コマンドリファレンス](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/)
- [cfn-lint](https://github.com/aws-cloudformation/cfn-lint)

---

[リポジトリのトップページに戻る](../README.md)

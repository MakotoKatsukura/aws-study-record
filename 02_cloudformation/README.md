# CloudFormation ハンズオン

AWS CloudFormation テンプレートを使って、Webアプリケーション用のネットワーク、EC2、RDS、Application Load Balancer などを構築するハンズオンです。

## 構成

テンプレート [cloudformation-handson-202608.yml](./cloudformation-handson-202608.yml) では、主に次のリソースを定義しています。

| 分類 | 主なリソース | 役割 |
|---|---|---|
| ネットワーク | VPC、Public Subnet、Private Subnet、Internet Gateway、NAT Gateway | 複数のAvailability Zoneにネットワークを構成 |
| Web | Application Load Balancer、EC2、Security Group | インターネットからのHTTPリクエストを、Private Subnet内のEC2へ転送 |
| データベース | RDS for MySQL、DB Subnet Group | Private Subnetにデータベースを配置 |
| 運用・管理 | IAM Role、AWS Systems Manager、CloudWatch Alarm、SNS | EC2のSystems Manager接続、CPU使用率の監視とメール通知 |
| セキュリティ | AWS WAF、CloudWatch Logs | ALBに対するWeb ACLの適用とWAFログの保存 |

通信経路の概要は次のとおりです。

~~~mermaid
flowchart LR
    User[利用者] -->|HTTP :80| ALB[Application Load Balancer]
    ALB -->|HTTP :80| EC2[EC2<br/>Private Subnet]
    EC2 -->|MySQL :3306| RDS[(RDS for MySQL<br/>Private Subnet)]
    EC2 -->|外向き通信| NAT[NAT Gateway]
    NAT --> IGW[Internet Gateway]
    WAF[AWS WAF] -. ALBに関連付け .-> ALB
    Alarm[CloudWatch Alarm] --> SNS[SNSメール通知]
    WAF --> Logs[CloudWatch Logs]
~~~

このテンプレートのEC2にはApache HTTP Serverをインストールし、It works from EC2 を返す設定があります。RDSも作成しますが、このサンプルWebページからRDSへ接続するアプリケーション処理は含まれていません。

## テンプレートで実装した工夫

CloudFormationの機能を使うだけでなく、設定の再利用、通信範囲の制限、作成順序の制御、運用時の確認を意識して定義しています。

| 工夫 | テンプレートでの実装 | 意図 |
|---|---|---|
| 環境に合わせた値の指定 | EC2・RDSのインスタンスタイプをParameters化し、既定値と選択可能な値を指定。DB名やユーザー名には入力条件を設定 | スタック作成時に設定を選べるようにし、入力可能な値を制限 |
| リージョン内のAvailability Zoneを参照 | `!GetAZs` と `!Select` で利用可能なAZから2つを選択 | AZ名を固定せず、リージョンに応じてサブネットを配置 |
| 通信元をSecurity Groupで限定 | EC2のHTTP受信はALBのSecurity Groupから、RDSのMySQL受信はEC2のSecurity Groupからのみ許可 | インターネットからEC2やRDSへ直接接続できるルールを作らない |
| EC2の管理経路を分離 | EC2をPrivate Subnetに置き、`AmazonSSMManagedInstanceCore` を付与。EC2の受信ルールにSSHを定義しない | Systems Managerを使う管理経路と、ALB経由のWeb通信を分ける |
| リソース名をスタック名から生成 | `!Sub` を使い、リソースのNameタグや監視・ログ関連の名前にスタック名を含める | スタックごとのリソースを識別しやすくする |
| リソースの作成順序を明示 | NAT GatewayとPublic RouteはInternet Gatewayの接続後、EC2はPrivate Routeの作成後に作成するよう `DependsOn` を設定 | 依存するネットワークリソースが整ってから次のリソースを作成 |
| 認証情報とRDSを保護 | RDSを非公開にし、ストレージ暗号化を有効化。マスターパスワードはRDSの管理機能でSecrets Managerに保存 | パスワードをテンプレートに直接記載せず、データベースへの外部公開を避ける |
| WAFの動作を段階的に確認 | AWS管理のCommon Rule SetはCountで評価し、`/waf-block-test` は個別ルールでBlock。WAFログの保持期間を30日に設定 | 管理ルールの検知状況を記録しつつ、テスト用パスでブロック動作を確認できる構成 |
| 監視対象と通知条件を明示 | EC2のCPU平均使用率が70%以上となる状態を、5分間隔の3評価期間中2回検知したときSNSへ通知 | 監視対象、しきい値、評価条件、通知先をテンプレートで管理 |
| 作成後の確認にOutputsを利用 | ALBのDNS名、RDSエンドポイント、Security Group ID、Secrets Manager ARNを出力。リソース参照には `!Ref` と `!GetAtt` を使用 | 作成結果を確認するための値をスタックの出力から取得 |

このテンプレートでは複数スタック間の連携は行っていないため、`Export` / `ImportValue` は使用していません。

RDSには `DeletionPolicy: Delete` と `UpdateReplacePolicy: Delete` を設定し、削除保護とバックアップ保持期間も無効にしています。ハンズオン後の削除を想定した構成ですが、スタック削除や置換時にデータベースが削除されるため、継続利用するデータを保存しないでください。

## パラメータ

| パラメータ | 必須 | 内容 |
|---|---:|---|
| `NotificationEmail` | はい | CloudWatch Alarmの通知先メールアドレス |
| `Ec2InstanceType` | いいえ | EC2インスタンスタイプ。既定値は `t2.micro` |
| `LatestAmiId` | いいえ | Amazon Linux 2023のAMIを参照するSystems Managerパラメータ |
| `DbInstanceClass` | いいえ | RDSインスタンスクラス。既定値は `db.t3.micro` |
| `DbName` | いいえ | 初期データベース名。既定値は `sampledb` |
| `DbMasterUsername` | いいえ | RDSマスターユーザー名。既定値は `admin` |

RDSのマスターパスワードはテンプレートに直接記述せず、RDSのパスワード管理機能を使ってAWS Secrets Managerで管理する設定です。

## デプロイ

### 前提条件

- AWS CLIをインストールしていること
- 対象AWSアカウントとリージョンに対する認証が設定済みであること
- CloudFormation、VPC、EC2、RDS、ELB、IAM、WAF、CloudWatch Logs、SNSなどを作成できる権限があること

以下は東京リージョンでの実行例です。必要に応じてリージョンと通知先メールアドレスを変更してください。

テンプレートの構文を検証します。

~~~bash
aws cloudformation validate-template \
  --template-body file://cloudformation-handson-202608.yml \
  --region ap-northeast-1
~~~

スタックを作成します。

~~~bash
aws cloudformation create-stack \
  --stack-name aws-study-cloudformation \
  --template-body file://cloudformation-handson-202608.yml \
  --parameters ParameterKey=NotificationEmail,ParameterValue=your-email@example.com \
  --capabilities CAPABILITY_IAM \
  --region ap-northeast-1
~~~

SNSから届くサブスクリプション確認メールを開き、通知を受け取る場合は承認してください。

スタックの作成状態を確認します。

~~~bash
aws cloudformation describe-stacks \
  --stack-name aws-study-cloudformation \
  --query 'Stacks[0].StackStatus' \
  --output text \
  --region ap-northeast-1
~~~

`CREATE_COMPLETE` になった後、ALBのDNS名などの出力値を確認できます。

~~~bash
aws cloudformation describe-stacks \
  --stack-name aws-study-cloudformation \
  --query 'Stacks[0].Outputs' \
  --output table \
  --region ap-northeast-1
~~~

ALBのDNS名をブラウザで開くと、テンプレートで設定したWebページを確認できます。これは確認手順の説明であり、現時点のAWS環境でのデプロイ結果を示すものではありません。

## 削除

学習後に不要になったスタックを削除します。

~~~bash
aws cloudformation delete-stack \
  --stack-name aws-study-cloudformation \
  --region ap-northeast-1
~~~

削除状態を確認します。

~~~bash
aws cloudformation describe-stacks \
  --stack-name aws-study-cloudformation \
  --query 'Stacks[0].StackStatus' \
  --output text \
  --region ap-northeast-1
~~~

スタックの作成中はAWSリソースの料金が発生する場合があります。特にNAT Gateway、RDS、ロードバランサーなどの利用料金に注意し、不要になったら削除してください。

## 確認状況

このREADMEはテンプレートの定義をもとに作成しています。AWSアカウントへのデプロイ、ブラウザでの表示、CloudWatch AlarmやWAFログの動作は、この文書の作成時点では確認していません。

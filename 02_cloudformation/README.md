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

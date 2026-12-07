# AWS CloudFormationによるインフラ構築・セキュリティ設定

![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square)
![CloudFormation](https://img.shields.io/badge/CloudFormation-FF4F8B?style=flat-square)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square)

## 目次

- [1. 概要](#1-概要)
- [2. 学習目標](#2-学習目標)
- [3. 使用技術](#3-使用技術)
- [4. AWS構成図](#4-aws構成図)
- [5. 設計意図・実装した工夫](#5-設計意図実装した工夫)
- [6. 構築手順](#6-構築手順)
- [7. 動作確認](#7-動作確認)
- [8. トラブルシューティング](#8-トラブルシューティング)
- [9. 今後の改善点](#9-今後の改善点)
- [10. 参考資料](#10-参考資料)

## 1. 概要

AWS CloudFormationを利用し、ネットワーク、Webサーバー、データベース、セキュリティ、監視に関するAWSリソースをコードとして定義するハンズオンです。

IaCによる環境構築を通じて、再現性・保守性・セキュリティ・運用を意識したインフラ設計について学習しました。

**対象テンプレート**

[cloudformation-handson-202608.yml](./cloudformation-handson-202608.yml)

## 2. 学習目標

- CloudFormationによるインフラ構成管理
- Parameters・Outputs・組み込み関数の活用
- VPC、サブネット、ルート、Security Groupによるネットワーク構成
- ALB、EC2、RDSを組み合わせたWebシステムの構成
- AWS WAF、CloudWatch Logs、CloudWatch Alarm、SNSによるセキュリティ・監視設定
- スタックの作成、更新、確認、削除

## 3. 使用技術

| 分類      | 技術・サービス                                                 | 用途                             |
| ------- | ------------------------------------------------------- | ------------------------------ |
| IaC     | AWS CloudFormation、YAML                                 | AWSリソースの定義とスタック管理              |
| ネットワーク  | VPC、Public/Private Subnet、Internet Gateway、NAT Gateway  | 2つのAvailability Zoneにネットワークを構成 |
| Web     | Application Load Balancer、Amazon EC2、Apache HTTP Server | ALB経由でEC2上のサンプルページを公開          |
| データベース  | Amazon RDS for MySQL                                    | Private Subnetにデータベースを配置       |
| セキュリティ  | Security Group、AWS WAF                                  | 通信元の制限とALBへのWeb ACL適用          |
| 運用・監視   | AWS Systems Manager、Amazon CloudWatch、Amazon SNS        | EC2の管理、WAFログ保存、CPUアラーム通知       |
| バージョン管理 | Git、GitHub                                              | テンプレートと変更履歴の管理                 |

## 4. AWS構成図

<img width="1177" height="585" alt="スクリーンショット 2026-12-07 22 31 57" src="https://github.com/user-attachments/assets/690f399d-ae7d-4d5a-b67e-ba1fecab1b5c" />

2つのAvailability ZoneにPublic SubnetとPrivate Subnetを配置し、ALB経由でPrivate Subnet内のEC2へHTTPリクエストを転送する構成です。

EC2上のApache HTTP Serverから `It works from EC2` を返します。

RDSも構築対象に含まれますが、アプリケーションからのデータベース接続処理は実装していません。

## 5. 設計意図・実装した工夫


| 工夫         | 実装                                                                                                | 目的・効果                                   |
| ---------- | ------------------------------------------------------------------------------------------------- | --------------------------------------- |
| 設定値のパラメータ化 | EC2・RDSのインスタンスタイプを選択式にし、DB名・ユーザー名には入力条件を設定                                                        | スタック作成時に値を選択でき、入力条件を検証できる               |
| AMIの動的参照   | Systems ManagerのAmazon Linux 2023公開パラメータをAMI IDとして参照                                              | AMI IDをテンプレートに固定で記述しない                  |
| AZの選択      | `!GetAZs` と `!Select` でリージョン内の2つのAZを選択                                                            | AZ名を直接固定せずにサブネットを配置                     |
| 通信範囲の制限    | EC2のHTTP受信元をALBのSecurity Groupに、RDSのMySQL受信元をEC2のSecurity Groupに限定                                | EC2やRDSへの直接のインターネット受信を許可しない             |
| EC2の管理経路   | EC2をPrivate Subnetに配置し、Systems Manager用のIAMロールを付与。EC2の受信ルールにSSHを設定しない                             | Web通信と管理アクセスの経路を分ける                     |
| リソース名の識別   | `!Sub` でスタック名をNameタグや関連リソース名に含める                                                                  | スタックごとのリソースを見分けやすくする                    |
| 作成順序の制御    | `DependsOn` でInternet Gatewayの接続後にルート・NAT Gatewayを作成し、Private Route作成後にEC2を作成                     | 依存するネットワークリソースの作成順を明示する                 |
| RDS認証情報の管理 | ストレージ暗号化を有効にし、マスターパスワードはRDSの管理機能でSecrets Managerに保存。RDSは非公開                                       | パスワードをテンプレートに直接記載せず、データベースを外部公開しない      |
| WAFルールの検証  | AWS Managed Rules Common Rule SetはCountで評価し、`/waf-block-test` は個別ルールでBlock。WAFログの保持期間を30日に設定      | 管理ルールの検知状況を記録しながら、テスト用パスのブロック動作を確認できる構成 |
| 監視と通知      | EC2のCPU平均使用率が70%以上となる状態を、5分間隔の3評価期間中2回検知した場合にSNSへ通知                                               | 監視対象、しきい値、評価条件、通知先をコードで管理               |
| 作成結果の参照    | `Outputs` にALB DNS名、RDSエンドポイント、Security Group ID、Secrets Manager ARNを定義し、`!Ref` と `!GetAtt` で値を参照 | 作成後に必要な情報をスタック出力から確認できる                 |

本構成は単一スタックで管理しているため、`Export` / `ImportValue` は使用していません。

また、学習環境として削除の容易さを重視し、RDSの削除保護・自動バックアップを無効化しています。

## 6. デプロイ手順

### 6.1 前提条件

- AWSアカウントを利用できること
- AWS CLIがインストールされ、対象アカウントとリージョンへの認証が設定されていること
- 対象リソースを操作するためのIAM権限は付与されていること
- SNS通知先のメールアドレスを設定すること

### 6.2 パラメータ

| パラメータ | 既定値 |
|---|---|
| NotificationEmail | 入力必須 |
| Ec2InstanceType | t2.micro |
| LatestAmiId | Amazon Linux 2023のSSM公開パラメータ |
| DbInstanceClass | db.t3.micro |
| DbName | sampledb |
| DbMasterUsername | admin |

### 6.3 リポジトリの取得

```bash
git clone https://github.com/MakotoKatsukura/aws-study-record.git
cd aws-study-record/02_cloudformation
```

### 6.4 テンプレートの検証

```bash
aws cloudformation validate-template \
  --template-body file://cloudformation-handson-202608.yml \
  --region ap-northeast-1
```

### 6.5 スタックの作成

通知先メールアドレスを変更して実行します。

```bash
aws cloudformation create-stack \
  --stack-name aws-study-cloudformation \
  --template-body file://cloudformation-handson-202608.yml \
  --parameters ParameterKey=NotificationEmail,ParameterValue=your-email@example.com \
  --capabilities CAPABILITY_IAM \
  --region ap-northeast-1
```

```bash
aws cloudformation wait stack-create-complete \
  --stack-name aws-study-cloudformation \
  --region ap-northeast-1
```

作成完了後、スタックのOutputsを確認し、SNSのサブスクリプション確認メールを承認します。

### 6.6 スタックの更新

テンプレート変更時は、Change Setを利用してリソースの追加・変更・削除・置換を確認してから更新します。

### 6.7 スタックの削除

ハンズオン終了後は、不要な課金を防止するためスタックを削除します。

```bash
aws cloudformation delete-stack \
  --stack-name aws-study-cloudformation \
  --region ap-northeast-1

aws cloudformation wait stack-delete-complete \
  --stack-name aws-study-cloudformation \
  --region ap-northeast-1
```

削除後は不要なリソースが残っていないことを確認します。

**注意事項**

- NAT Gateway・ALB・RDSなどには利用料金が発生します。
- 実行前にAWSアカウント・リージョン・スタック名を確認してください。
- RDSは `DeletionPolicy: Delete` および `UpdateReplacePolicy: Delete` を設定しているため、削除・置換時にデータが失われます。

## 7. 動作確認

AWS環境にデプロイし、インフラ構成、通信経路、セキュリティ、監視・通知について動作確認を実施しました。

以下は、ハンズオン実施時の検証記録に基づく結果です。

| 確認項目 | 期待する結果 | 検証結果 |
|---|---|---|
| スタック作成 | CREATE_COMPLETE | ✅ CREATE_COMPLETEを確認（2026-08-30） |
| ALBターゲット | Healthy | ✅ Healthyを確認（2026-08-30） |
| Webページ | サンプルページの表示 | ✅ `It works from EC2` の表示を確認 |
| EC2管理アクセス | Session Managerで接続可能 | ✅ EC2への接続を確認 |
| RDS | 非公開・ストレージ暗号化有効 | ✅ パブリックアクセス無効・暗号化有効を確認 |
| WAF | `/waf-block-test` でHTTP 403 | ✅ 403 Forbiddenを確認 |
| WAFログ | CloudWatch Logsへの出力 | ✅ `BlockWafTestPath`・`BLOCK` のイベントを確認 |
| 監視・通知 | アラームの状態遷移・SNS通知 | ✅ ALARM・OKへの状態遷移および通知メールの受信を確認 |
| スタック削除 | DELETE_COMPLETE | ✅ DELETE_COMPLETEを確認 |

### 7.1 監視・通知の検証

CloudWatch Alarmの動作を検証するため、一時的にCPU使用率のしきい値を変更しました。

- しきい値を70%から0.5%に変更し、`ALARM` への状態遷移を確認
- SNSサブスクリプションを承認し、通知メールの受信を確認
- 検証後、しきい値を70%に戻し、`OK` への状態遷移を確認

監視設定の反映だけでなく、アラームの状態遷移からメール通知までの動作を確認しました。

### 7.2 検証結果の補足

- Webページはブラウザでの表示を確認しており、HTTPステータスコードの記録はありません。
- 検証終了後はスタックを削除し、`DELETE_COMPLETE` を確認しました。
- 本検証結果はハンズオン実施時の記録に基づくものです。

## 8. トラブルシューティング

スタックの作成・更新に失敗した場合は、CloudFormationのスタックイベントから原因を調査します。

```bash
aws cloudformation describe-stack-events \
  --stack-name aws-study-cloudformation \
  --region ap-northeast-1
```

実際に発生した問題については、事象・原因・調査方法・解決方法・再発防止策を記録します。

## 9. 今後の改善点

本構成は学習環境を想定しています。本番環境への適用には、以下の改善を検討する必要があります。
(メンターからのフィードバックを参考にしました。)

- [ ] cfn-lint・GitHub Actionsによる静的解析の自動化
- [ ] ACMを利用したHTTPS化
- [ ] EC2の冗長化・RDS Multi-AZの検討
- [ ] WAFのCount結果の分析とBlockへの変更検討
- [ ] RDSのバックアップ保持・削除保護の設定
- [ ] 監視項目の拡充
- [ ] AWS利用料金の事前見積もり

## 10. 参考資料

- [AWS CloudFormation ユーザーガイド](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [CloudFormation テンプレートリファレンス](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/TemplateReference/aws-template-resource-type-ref.html)
- [AWS WAF デベロッパーガイド](https://docs.aws.amazon.com/ja_jp/waf/latest/developerguide/what-is-aws-waf.html)
- [Amazon CloudWatch ユーザーガイド](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [AWS CLI CloudFormation コマンドリファレンス](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/)
- [cfn-lint](https://github.com/aws-cloudformation/cfn-lint)

---

[リポジトリのトップページに戻る](../README.md)

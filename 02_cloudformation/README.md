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
- AWSリソース間の依存関係の理解
- ネットワーク分離とセキュリティ設計
- ログ管理・監視・通知の設定
- スタックの作成・更新・削除

## 3. 使用技術

| 分類 | 技術・サービス |
|---|---|
| IaC | CloudFormation / YAML |
| ネットワーク | VPC / Subnet / Internet Gateway / NAT Gateway |
| Web | ALB / EC2 / Apache HTTP Server |
| データベース | RDS for MySQL |
| セキュリティ | Security Group / IAM / AWS WAF / Secrets Manager |
| 運用・監視 | Systems Manager / CloudWatch / SNS |
| 操作・変更管理 | AWS CLI / Git / GitHub |

## 4. AWS構成図

<!-- AWS構成図をここに掲載 -->

2つのAvailability ZoneにPublic SubnetとPrivate Subnetを配置し、ALB経由でPrivate Subnet内のEC2へHTTPリクエストを転送する構成です。

EC2上のApache HTTP Serverから `It works from EC2` を返します。

RDSも構築対象に含まれますが、アプリケーションからのデータベース接続処理は実装していません。

## 5. 設計意図・実装した工夫

| 工夫 | 実装内容・目的 |
|---|---|
| パラメータ化 | EC2・RDSのインスタンスタイプやDB設定値を外部化し、再利用性を向上 |
| AMIの動的参照 | SSM公開パラメータを利用し、AMI IDのハードコーディングを回避 |
| AZの動的選択 | `!GetAZs`・`!Select` によるAZ名の固定化回避 |
| 通信制御 | EC2へのHTTP通信をALBから、RDSへのMySQL通信をEC2からのみに制限 |
| 管理アクセス | EC2をPrivate Subnetに配置し、SSHではなくSystems Managerによる管理を想定 |
| 命名規則 | `!Sub` でスタック名をリソース名やタグに反映 |
| 依存関係 | `DependsOn` によるリソース作成順序の制御 |
| 認証情報管理 | RDSのパスワードをSecrets Managerで管理し、ストレージ暗号化を有効化 |
| WAF | マネージドルールをCountで評価し、`/waf-block-test` をBlockする個別ルールを設定 |
| ログ管理 | WAFログをCloudWatch Logsに保存し、保持期間を30日に設定 |
| 監視・通知 | EC2のCPU平均使用率が70%以上となる状態を5分間隔の3評価期間中2回検知した場合にSNSへ通知 |
| Outputs | ALB DNS名・RDSエンドポイント・Security Group ID・Secrets Manager ARNを出力 |

本構成は単一スタックで管理しているため、`Export` / `ImportValue` は使用していません。

また、学習環境として削除の容易さを重視し、RDSの削除保護・自動バックアップを無効化しています。

## 6. 構築手順

### 6.1 前提条件

- AWSアカウント
- AWS CLIのインストール・認証設定
- 対象リソースを操作するためのIAM権限
- SNS通知先のメールアドレス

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

| 確認項目 | 期待する結果 | 検証結果 |
|---|---|---|
| スタック作成 | CREATE_COMPLETE | 未記録 |
| ALBターゲット | Healthy | 未記録 |
| Webページ | HTTP 200・It works from EC2 | 未記録 |
| EC2管理アクセス | Session Managerで接続可能 | 未記録 |
| RDS | 非公開・暗号化有効 | 未記録 |
| WAF | /waf-block-test でHTTP 403 | 未記録 |
| WAFログ | CloudWatch Logsへの出力 | 未記録 |
| 監視・通知 | アラーム設定の反映・SNS通知 | 未記録 |
| スタック削除 | 削除完了 | 未記録 |

※検証結果は実際のAWS環境での確認内容に基づいて記録します。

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

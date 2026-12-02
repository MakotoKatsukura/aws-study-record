# AWS Infrastructure & DevOps ポートフォリオ

![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)
![CloudFormation](https://img.shields.io/badge/CloudFormation-FF4F8B?style=flat-square)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

AWS・クラウドエンジニアへの転職に向けた学習成果物をまとめたポートフォリオです。実務経験ではなく、各課題で実装・検証した内容を記録しています。

Git・GitHubの変更管理からCloudFormation、Terraform、Ansibleへと学習を進め、インフラのコード化、アプリケーションのデプロイ、GitHub Actionsによる検証に取り組みました。

## 目次

- [目的](#目的)
- [主な成果物](#主な成果物)
- [使用技術](#使用技術)
- [学習・実践内容](#学習実践内容)
- [各技術の役割](#各技術の役割)
- [取り組みで重視していること](#取り組みで重視していること)
- [今後の改善・学習予定](#今後の改善学習予定)

## 目的

AWSインフラエンジニアとして必要な知識と技術を習得することを目的としています。

AWSリソースの構築だけでなく、以下の観点を重視して学習・実践に取り組んでいます。

- Infrastructure as Code（IaC）によるインフラ構成管理
- インフラ構築およびサーバー設定の自動化
- 再現性・保守性を意識した環境構築
- CIによるインフラコードの品質管理
- セキュリティおよびログ管理
- Git・GitHubを活用した変更管理

## 主な成果物

| 成果物 | 使用技術 | 実践内容 | 検証結果 |
|---|---|---|---|
| [Ansible最終課題](./04_ansible_final/README.md) | Terraform / Ansible / GitHub Actions / Spring Boot | EC2・ALBの構築、アプリ配置・更新、検証と片付けを連携 | [PR #7](https://github.com/MakotoKatsukura/aws-study-record/pull/7)・[PR #8](https://github.com/MakotoKatsukura/aws-study-record/pull/8)・[PR #9](https://github.com/MakotoKatsukura/aws-study-record/pull/9)、[検証用ワークフローの成功](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/46231389961) |
| [Terraformによる再構築](./03_terraform/README.md) | Terraform / S3 backend / GitHub Actions | CloudFormationで学んだ構成を別環境で再構築し、test・plan・applyを自動化 | [PR #5](https://github.com/MakotoKatsukura/aws-study-record/pull/5)・[PR #6](https://github.com/MakotoKatsukura/aws-study-record/pull/6)、[test・plan・apply成功](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/41583733962) |
| [CloudFormationによる構築](./02_cloudformation/README.md) | CloudFormation / VPC / EC2 / RDS / WAF | AWS構成、監視、ログ設定をテンプレート化 | [PR #3](https://github.com/MakotoKatsukura/aws-study-record/pull/3)・[PR #4](https://github.com/MakotoKatsukura/aws-study-record/pull/4)。検証項目は[個別README](./02_cloudformation/README.md#7-動作確認)に記載 |

上記は学習時の実行記録です。現在のAWSリソースの稼働状態は示していません。

## 使用技術

| 分類 | 技術 |
|---|---|
| クラウド | AWS（VPC、ALB、EC2、RDS、S3） |
| Infrastructure as Code | AWS CloudFormation / Terraform |
| 構成管理 | Ansible |
| CI | GitHub Actions |
| コンピューティング | Amazon EC2 |
| セキュリティ・管理 | IAM、AWS WAF、Systems Manager、Secrets Manager |
| 監視・通知 | Amazon CloudWatch、Amazon SNS |
| プログラミング言語 | Java |
| フレームワーク | Spring Boot |
| ビルドツール | Gradle |
| バージョン管理 | Git / GitHub |
| 設定・定義ファイル | YAML / HCL |

## 学習・実践内容

### 01. Git / GitHub

Gitによるバージョン管理とGitHubを活用した開発フローについて学習しました。

**主な取り組み**

- Gitの基本操作
- ブランチを利用した変更管理
- コミットによる変更履歴の管理
- Pull Requestを利用したマージ

[学習記録・関連ファイル](./01_git-github/)

### 02. AWS CloudFormation

AWS CloudFormationを利用し、AWSリソースの構成をコードとして管理する方法を学習しました。

**主な取り組み**

- CloudFormationテンプレートの作成
- IaCによるAWSインフラ構築
- AWS WAFの設定
- CloudWatch Logsの設定

インフラのコード化による構成管理に加え、セキュリティやログ管理についても学習しました。

[CloudFormationの構成・動作確認](./02_cloudformation/README.md) · [PR #3](https://github.com/MakotoKatsukura/aws-study-record/pull/3) · [PR #4](https://github.com/MakotoKatsukura/aws-study-record/pull/4)

### 03. Terraform

Terraformを利用したAWSインフラの構築および構成管理について学習しました。

**主な取り組み**

- TerraformによるAWSリソースの定義
- IaCによるインフラ構築
- インフラコードのテスト
- GitHub Actionsを利用したテストの自動化

インフラを構築するだけでなく、テストを通じた品質管理にも取り組みました。

[Terraformの構成・動作確認](./03_terraform/README.md) · [PR #5](https://github.com/MakotoKatsukura/aws-study-record/pull/5) · [PR #6](https://github.com/MakotoKatsukura/aws-study-record/pull/6)

### 04. Ansibleによる構成管理・アプリケーションデプロイ

TerraformとAnsibleを組み合わせ、Amazon EC2へのSpring Bootアプリケーションのデプロイに取り組みました。

**主な取り組み**

- Terraformによるインフラ構築
- Ansibleによるサーバーの構成管理
- Gradleによるアプリケーションのビルド
- Spring BootアプリケーションのEC2へのデプロイ
- アプリケーションの再デプロイ
- JARファイル更新時のサービス再起動

TerraformとAnsibleの役割を分け、インフラ構築からアプリケーションの配置・更新までを学習しました。検証用ワークフローでは、ALB経由の応答、一時SSH許可の解除、Terraformリソースの削除とstate確認まで成功しています。push・手動実行では現行ワークフローの処理条件が異なります。

[最終課題の構成・動作確認](./04_ansible_final/README.md) · [AWS構成図](./04_ansible_final/architecture.svg) · [検証実行](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/46231389961)

### 05. GitHub ActionsによるCI

GitHub Actionsを利用し、インフラコードに対するテストの自動化に取り組みました。

**主な取り組み**

- CIワークフローの定義
- Terraformのインフラテストの自動化
- GitHub Actionsのバージョン更新

インフラコードの変更に対してテストを実施する仕組みを導入し、継続的な品質管理について学習しました。

[Terraform CI/CDワークフロー](./.github/workflows/demo.yml) · [最終課題ワークフロー](./.github/workflows/ansible-final.yml)

## 各技術の役割

CloudFormationとTerraformでAWSインフラをコード化し、AnsibleでEC2のOS・アプリを設定しました。GradleはSpring Bootアプリのビルド、GitHub Actionsは変更時の検証とデプロイ処理に使用しています。役割ごとの設定と検証範囲は各成果物のREADMEに記載しています。

## 取り組みで重視していること

- **再現性・保守性**：構成と設定をコードで管理し、Gitの変更履歴から追えるようにする。
- **品質管理**：Terraform testやPlaybook構文確認をActionsで実行し、結果を実行履歴へ結び付ける。
- **セキュリティ・運用**：通信範囲、ログ、リソース削除まで扱い、未検証の項目は各READMEで区別する。

## 今後の改善・学習予定

- [ ] GitHub ActionsのAWS認証をOIDCによる一時認証へ変更
- [ ] Ansibleを変更なしで再実行し、冪等性を検証
- [ ] Private SubnetでのEC2運用と接続方法を検討
- [ ] 監視・障害対応の手順と復旧確認を整備

## 参考資料

- [AWS公式ドキュメント](https://docs.aws.amazon.com/ja_jp/)
- [AWS CloudFormation](https://docs.aws.amazon.com/ja_jp/cloudformation/)
- [Terraform公式ドキュメント](https://developer.hashicorp.com/terraform/docs)
- [Ansible公式ドキュメント](https://docs.ansible.com/)
- [GitHub Actions公式ドキュメント](https://docs.github.com/ja/actions)
- [Spring Boot公式ドキュメント](https://docs.spring.io/spring-boot/)

## 本リポジトリについて

学習用の構成と実行記録を公開しています。各成果物の前提条件、設計上の制約、未実施の検証はリンク先のREADMEに記載しています。

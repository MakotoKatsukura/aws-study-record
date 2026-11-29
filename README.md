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

AWSのインフラ構築・構成管理・自動化に関する学習および実践内容をまとめたポートフォリオです。

CloudFormation、Terraform、Ansible、GitHub Actionsを活用し、インフラのコード化からアプリケーションのデプロイ、テストによる品質管理まで、実務を意識した技術習得に取り組んでいます。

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

| 成果物 | 使用技術 | 実践内容 |
|---|---|---|
| Spring Bootアプリケーションのデプロイ | Terraform / Ansible / EC2 / Spring Boot | インフラ構築・構成管理・アプリケーションの配置と更新 |
| インフラテストの自動化 | Terraform / GitHub Actions | CIによるインフラコードの品質管理 |
| AWSインフラ構築 | CloudFormation | AWSリソースのコード化・WAF・ログ管理 |

## 使用技術

| 分類 | 技術 |
|---|---|
| クラウド | AWS |
| Infrastructure as Code | AWS CloudFormation / Terraform |
| 構成管理 | Ansible |
| CI | GitHub Actions |
| コンピューティング | Amazon EC2 |
| セキュリティ | AWS WAF |
| ログ管理 | Amazon CloudWatch Logs |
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

[CloudFormationテンプレート・関連ファイル](./02_cloudformation/)

### 03. Terraform

Terraformを利用したAWSインフラの構築および構成管理について学習しました。

**主な取り組み**

- TerraformによるAWSリソースの定義
- IaCによるインフラ構築
- インフラコードのテスト
- GitHub Actionsを利用したテストの自動化

インフラを構築するだけでなく、テストを通じた品質管理にも取り組みました。

[Terraformコード・関連ファイル](./03_terraform/)

### 04. Ansibleによる構成管理・アプリケーションデプロイ

TerraformとAnsibleを組み合わせ、Amazon EC2へのSpring Bootアプリケーションのデプロイに取り組みました。

**主な取り組み**

- Terraformによるインフラ構築
- Ansibleによるサーバーの構成管理
- Gradleによるアプリケーションのビルド
- Spring BootアプリケーションのEC2へのデプロイ
- アプリケーションの再デプロイ
- JARファイル更新時のサービス再起動

TerraformとAnsibleの役割を分けることで、インフラ構築からアプリケーションの配置・更新までの一連の工程について学習しました。

### 05. GitHub ActionsによるCI

GitHub Actionsを利用し、インフラコードに対するテストの自動化に取り組みました。

**主な取り組み**

- CIワークフローの定義
- Terraformのインフラテストの自動化
- GitHub Actionsのバージョン更新

インフラコードの変更に対してテストを実施する仕組みを導入し、継続的な品質管理について学習しました。

[CIワークフロー](./.github/workflows/)

## 各技術の役割

本リポジトリでは、インフラ構築・構成管理・品質管理に関する技術を段階的に学習しています。

| 技術 | 役割 |
|---|---|
| Git / GitHub | ソースコードおよび変更履歴の管理 |
| CloudFormation | AWSリソースのコード化 |
| Terraform | インフラの構築・構成管理 |
| Ansible | サーバー設定・アプリケーションデプロイ |
| Gradle | アプリケーションのビルド |
| Spring Boot | デプロイ対象のアプリケーション |
| GitHub Actions | インフラコードのテスト自動化 |
| AWS WAF | Webアプリケーションの保護 |
| CloudWatch Logs | ログの収集・管理 |

## 取り組みで重視していること

### 再現性

インフラ構成やサーバー設定をコードとして管理し、手作業に依存しない環境構築を目指しています。

### 自動化

Terraform・Ansible・GitHub Actionsを活用し、インフラ構築・構成管理・テストの自動化について理解を深めています。

### 保守性

インフラやアプリケーションの変更をGitで管理し、変更内容を追跡できるようにしています。

### 品質管理

インフラコードに対するテストをCIに組み込み、変更時の品質管理について学習しています。

### セキュリティ・運用

AWS WAFやCloudWatch Logsの設定、アプリケーション更新時のサービス再起動など、構築後の運用も意識した学習に取り組んでいます。

## 今後の改善・学習予定

- [ ] AWSアーキテクチャ構成図の整備
- [ ] 各成果物の設計意図・構築手順のドキュメント化
- [ ] 動作確認・テスト結果の整理
- [ ] トラブルシューティングの記録
- [ ] Ansibleの冪等性の検証
- [ ] Terraformコードの保守性向上
- [ ] CI/CDパイプラインに関する理解の深化
- [ ] AWSのセキュリティ・監視・コスト最適化に関する学習

## 参考資料

- [AWS公式ドキュメント](https://docs.aws.amazon.com/ja_jp/)
- [AWS CloudFormation](https://docs.aws.amazon.com/ja_jp/cloudformation/)
- [Terraform公式ドキュメント](https://developer.hashicorp.com/terraform/docs)
- [Ansible公式ドキュメント](https://docs.ansible.com/)
- [GitHub Actions公式ドキュメント](https://docs.github.com/ja/actions)
- [Spring Boot公式ドキュメント](https://docs.spring.io/spring-boot/)

## 本リポジトリについて

本リポジトリは、AWSインフラエンジニアとして必要な技術の習得を目的とした学習・実践用ポートフォリオです。

学習した技術を実際に使用し、インフラ構築・自動化・品質管理・運用に関する理解を深めながら、継続的に改善を行っています。

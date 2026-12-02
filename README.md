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

AWS・クラウドエンジニアへの転職を目指して取り組んだ学習成果物です。Git・GitHubの変更管理からCloudFormation、Terraform、Ansibleへと段階的に学び、最終課題ではSpring Bootアプリのビルド、AWS環境の構築、EC2の構成管理、デプロイ、動作確認、リソース削除をGitHub Actionsでつなぎました。実務経験を示すものではありません。

**資格：AWS Certified Solutions Architect – Associate 取得済み**

## 目次

- [主力成果物](#主力成果物)
- [主な成果物と検証実績](#主な成果物と検証実績)
- [使用技術](#使用技術)
- [学習の流れ](#学習の流れ)
- [今後の改善予定](#今後の改善予定)

## 主力成果物

### [Terraform・Ansible・GitHub ActionsによるAWS環境構築とアプリ自動デプロイ](./04_ansible_final/README.md)

TerraformでEC2・ALBなどを構築し、AnsibleでJava 21、JAR、systemdサービスを設定。GitHub Actionsからアプリをデプロイしました。検証用ワークフローでは、ALB経由の応答確認、一時SSH許可の解除と確認、一時ファイルの削除、Terraform管理リソースのdestroyとstate確認まで成功しています。これらは[過去の実行履歴](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/46231389961)に基づく実績です。現行ワークフローのPR・push・手動実行では処理内容が異なります。

![Ansible最終課題のAWS構成図](./04_ansible_final/architecture.svg)

[構成図のdraw.io編集用ファイル](./04_ansible_final/architecture.drawio) · [実装と検証の詳細](./04_ansible_final/README.md)

## 主な成果物と検証実績

| 成果物 | 使用技術 | 実装内容 | 検証結果 |
|---|---|---|---|
| [最終課題](./04_ansible_final/README.md) | Terraform、Ansible、GitHub Actions、EC2、ALB、Spring Boot | AWS環境構築、Java・アプリ設定、デプロイ、応答確認、後片付けを連携 | [PR #7](https://github.com/MakotoKatsukura/aws-study-record/pull/7)・[PR #8](https://github.com/MakotoKatsukura/aws-study-record/pull/8)・[PR #9](https://github.com/MakotoKatsukura/aws-study-record/pull/9)、[Actionsで8リソース作成・削除とstate確認](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/46231389961) |
| [Terraformによる再構築](./03_terraform/README.md) | Terraform、S3 backend、GitHub Actions | CloudFormation構成を別環境として再構築。PRでtest、main反映後にplan・applyするCI/CDを実装 | [PR #5](https://github.com/MakotoKatsukura/aws-study-record/pull/5)・[PR #6](https://github.com/MakotoKatsukura/aws-study-record/pull/6)、[test・plan・apply成功](https://github.com/MakotoKatsukura/aws-study-record/actions/runs/41583733962) |
| [CloudFormationによる構築](./02_cloudformation/README.md) | CloudFormation、VPC、EC2、RDS、ALB、WAF、CloudWatch | ネットワーク、Web、DB、監視・セキュリティ設定をテンプレート化 | [構築PR #3](https://github.com/MakotoKatsukura/aws-study-record/pull/3)・[監視とログのPR #4](https://github.com/MakotoKatsukura/aws-study-record/pull/4)。個別の動作確認は[詳細README](./02_cloudformation/README.md#7-動作確認)を参照 |

上表は学習時の実行結果です。現在のAWSリソースの稼働状態を表すものではありません。

## 使用技術

| 分類 | 技術・サービス |
|---|---|
| IaC・構成管理 | AWS CloudFormation、Terraform、Ansible、YAML、HCL |
| AWSネットワーク・実行環境 | VPC、Public/Private Subnet、ALB、EC2、RDS、S3 |
| AWSセキュリティ・運用 | IAM、Systems Manager、Secrets Manager、AWS WAF、CloudWatch、SNS |
| アプリ・自動化 | Java 21、Spring Boot、Gradle、GitHub Actions |
| 変更管理 | Git、GitHub、Pull Request |

各サービスの利用範囲は成果物ごとに異なります。たとえば最終課題は既定VPCのPublic Subnetを使い、RDS・WAFは構築していません。

## 学習の流れ

[Git・GitHubの練習](./01_git-github/)、[CloudFormationによるAWS構築](./02_cloudformation/)、[Terraformによる再構築とCI/CD](./03_terraform/)、[TerraformとAnsibleを組み合わせた最終課題](./04_ansible_final/)の順に進めました。各READMEに構成、設計意図、実行手順、確認結果、残る課題を記録しています。

## 今後の改善予定

- [ ] GitHub ActionsのAWS認証をOIDCによる一時認証へ変更する
- [ ] Ansibleを変更なしで再実行し、冪等性を検証する
- [ ] 最終課題のEC2をPrivate Subnetで運用し、Systems Managerなどの接続方法を検討する
- [ ] 監視・障害対応の手順と復旧確認を整備する


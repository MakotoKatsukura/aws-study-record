# Ansible最終課題

GitHub ActionsからTerraformでEC2・ALBを作成し、AnsibleでSpring BootアプリをEC2へ配置する学習課題です。ALB経由で`Hello, AWS! (Ansible)`の表示を確認しました。

| ディレクトリ | 内容 |
| --- | --- |
| `terraform/` | 課題用AWSリソース |
| `ansible/` | EC2の設定とアプリ配置 |
| `application/` | Spring Bootアプリ、Gradle設定とWrapper |
| `docs/` | [構成図](docs/architecture.md) |

## 実行の流れ

1. GitHub Actionsが`application/`でJARをビルドする。
2. TerraformがEC2とALBなどの課題用リソースを作成する。
3. AnsibleがJARをEC2へコピーし、アプリのサービスを起動する。JARの変更時はサービスを再起動する。
4. ALB経由の画面表示を確認する。

ワークフローは[`.github/workflows/ansible-final.yml`](../.github/workflows/ansible-final.yml)です。PRではビルドとPlaybook構文を確認します。手動実行ではAWS環境の作成・ALB応答確認・削除まで行います。

ローカルでアプリをビルドする場合は`application/`内で`./gradlew build --no-daemon`を実行します。

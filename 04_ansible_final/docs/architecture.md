# 構成

```mermaid
flowchart LR
  Push[GitHubへpush] --> Actions[GitHub Actions]
  Actions --> Terraform[Terraform]
  Terraform --> AWS[EC2とALB]
  Actions --> Ansible[Ansible]
  Ansible --> EC2[EC2上のSpring Boot]
  User[ブラウザ] --> ALB[ALB]
  ALB --> EC2
```

課題用のTerraform設定は`../terraform/`、EC2の設定は`../ansible/`、アプリのソースは`../application/`に置いています。

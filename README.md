# terraform-github

Управление GitHub-репозиторием `devops-terraform-lab` средствами Terraform.

## Использование

1. Скопируйте `terraform.tfvars.example` в `terraform.tfvars`:
   ```bash
   cp terraform.tfvars.example terraform.tfvars
   ```
2. Замените заглушки на свои значения.
3. Установите токен (см. инструкцию в методичке).
4. Выполните:
   ```bash
   terraform init
   terraform plan -out=lab.tfplan
   terraform apply lab.tfplan
   ```

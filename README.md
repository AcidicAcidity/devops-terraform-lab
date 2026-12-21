# devops-terraform-lab
Managed by Terraform

# terraform-github

Учебный проект по управлению ресурсами GitHub средствами Terraform.

## Назначение

Создание репозитория, правила защиты ветки, коллаборатора и webhook
через HCL.

## Подготовка

1. Установите Terraform >= 1.6.
2. Задайте токен GitHub (classic, public_repo):

   read -r -s -p 'GitHub token: ' GITHUB_TOKEN
   printf '\n'
   export GITHUB_TOKEN

3. Скопируйте пример переменных и замените заглушки:

   cp terraform.tfvars.example terraform.tfvars

## Запуск

   terraform init
   terraform plan -out=lab.tfplan
   terraform apply lab.tfplan

## Важно

- Для новой инфраструктуры имя репозитория должно быть свободно.
- Для существующей инфраструктуры нужен исходный state или импорт.
- Клонирование Git-репозитория не восстанавливает состояние Terraform.

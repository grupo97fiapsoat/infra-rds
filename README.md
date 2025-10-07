# 📦 Infraestrutura RDS – TechChallenge

Este repositório contém o código Terraform responsável por provisionar a infraestrutura de banco de dados gerenciado (RDS) na AWS para o projeto TechChallenge.

---

## 🧱 Estrutura

- `main.tf`: recursos principais do RDS (instância, subnet group, security group)
- `variables.tf`: variáveis reutilizáveis (nome, engine, credenciais, etc.)
- `outputs.tf`: exporta o endpoint e dados úteis do banco
- `.github/workflows/deploy.yml`: pipeline CI/CD para aplicar o Terraform automaticamente

---

## 🚀 Provisionamento

O banco é criado automaticamente via GitHub Actions sempre que há um merge na branch protegida (`main` ou `techchallenge_fase3`).

### Recursos criados:

- Instância RDS (PostgreSQL/MySQL)
- Subnet Group
- Security Group com acesso controlado
- Outputs com endpoint e porta

---

## 🔐 Segurança

Este repositório utiliza **GitHub Secrets** para armazenar credenciais sensíveis:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION`

As credenciais são usadas apenas pelo workflow para autenticar na AWS e aplicar o Terraform.

---

## 🔄 CI/CD

O deploy automatizado é feito via GitHub Actions:

- Proteção de branch ativa  
- Merge via Pull Request obrigatório  
- Workflow executa `terraform apply` automaticamente  

---

## ✅ Requisitos atendidos

- [x] Infra separada em repositório dedicado  
- [x] Provisionamento via Terraform  
- [x] Deploy automatizado com GitHub Actions  
- [x] Uso de Secrets para segurança  
- [x] Branch protegida com PR obrigatório

---
## 📄 Como aplicar manualmente (opcional)

```bash
terraform init
terraform apply

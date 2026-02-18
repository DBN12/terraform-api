# Terraform API

Une API REST gérée avec Terraform.

## Description
Ce repository contient la configuration pour déployer une API REST.

## Endpoints
- `GET /health` - Health check
- `GET /api/v1/data` - Récupérer les données
- `POST /api/v1/data` - Créer une nouvelle entrée

## Déploiement
```bash
terraform init
terraform plan
terraform apply
```

# 2. Getting Started

## Prerequisites

- Azure subscription
- Azure CLI or PowerShell
- GitHub account with repo access
- Familiarity with ARM or Bicep

## Steps

1. Fork or clone the repository
2. Review and modify the sample blueprints
3. Authenticate to Azure
4. Deploy your first blueprint via CLI

```bash
az login
az account set --subscription "<subscription-id>"
az blueprint create --name "starter-kit" --location "eastus"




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



---

#### 3. 🧩 **Blueprint Components**

```markdown
# Blueprint Components

Each Azure Blueprint includes:

- **Artifacts**:
  - Role Assignments
  - Policy Assignments
  - ARM/Bicep Templates
  - Resource Groups

- **Definitions**: JSON or Bicep templates
- **Assignments**: Application of the blueprint to a target scope
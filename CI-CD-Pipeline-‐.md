---

### 🔁 **CI/CD Pipeline**
```markdown
# CI/CD Pipeline (GitHub Actions)

Use GitHub Actions to automate validation, deployment, and versioning of your infrastructure templates.

## 📂 Folder: `.github/workflows/`
- `ci-template-spec.yml`: Validates Bicep → Deploys to Template Specs
- `ci-deployment-stack.yml`: Validates stacks → Creates/upgrades stacks

## 🔄 Sample GitHub Workflow
```yaml
name: Deploy Template Spec

on:
  push:
    paths:
      - 'template-specs/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      - name: Azure Login
        uses: azure/login@v1
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}
      - name: Deploy Bicep to Template Spec
        run: |
          az ts create \
            --name vmStandard \
            --version 1.0 \
            --resource-group ts-rg \
            --location eastus \
            --template-file ./template-specs/vm-standard.bicep
# CI/CD with GitHub Actions

Automate your blueprint deployments using GitHub Actions.

## Included Workflow

- Lint Bicep/ARM
- Validate template syntax
- Deploy to test subscription
- Promote to production

### Example: `.github/workflows/blueprint-deploy.yml`

```yaml
name: Deploy Blueprint

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Azure Login
        uses: azure/login@v1
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}

      - name: Deploy Blueprint
        run: |
          az blueprint assignment create \
            --name "starter-blueprint" \
            --blueprint-version "1.0" \
            --location "eastus" \
            --subscription "<your-subscription-id>" \
            --parameters "@params.json"

---

#### 5. 🛡️ **Governance and RBAC**

```markdown
# Governance and RBAC

Blueprints enforce RBAC using role assignments at deployment time.

- Use `Contributor`, `Reader`, `Owner`, or custom roles
- Scope assignments to resource groups or management groups
- Ensure separation of duties and security compliance
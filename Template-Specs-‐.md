# Template Specs

**Template Specs** allow you to store and version ARM/Bicep templates in Azure Resource Manager, making them reusable across subscriptions and environments.

## 🔍 Use Cases
- Share compliant infrastructure templates with developers
- Enforce baseline configurations (e.g., VM standards, diagnostics, tags)
- Simplify inner-source practices within the enterprise

## 📂 Folder: `template-specs/`
- `vm-standard.bicep` – Standard VM configuration
- `logging-config.bicep` – Diagnostic settings + Log Analytics workspace
- `network-baseline.bicep` – NSG, subnet, and public IP config

## 🛠️ How to Deploy
```bash
az ts create \
  --name vmStandard \
  --version 1.0 \
  --resource-group ts-rg \
  --location eastus \
  --template-file ./template-specs/vm-standard.bicep
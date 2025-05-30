---

### 📦 **Deployment Stacks**
```markdown
# Deployment Stacks

**Deployment Stacks** allow you to group resources for lifecycle management. Think of them as the new way to manage infrastructure as code at scale.

## 🔍 Benefits
- Track and manage ownership over resource collections
- Reconcile drifts and enforce lifecycle consistency
- Simplify teardown and updates of grouped resources

## 📂 Folder: `deployment-stacks/`
- `platform-foundation.bicep` – Core network, logging, identity
- `project-workspace.bicep` – Dev/test/prod environment scaffolding

## 🛠️ How to Deploy
```bash
az deploymentstack create \
  --name basePlatform \
  --resource-group platform-rg \
  --location eastus \
  --template-file ./deployment-stacks/platform-foundation.bicep
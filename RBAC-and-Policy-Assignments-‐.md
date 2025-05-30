---

### 🛡️ **RBAC and Policy**
```markdown
# RBAC and Policy Assignments

Security and governance are foundational. This section shows how to use **roleAssignment.json** and **policyAssignment.json** to automate guardrails across environments.

## ✅ Included Assignments
- **RBAC**: Contributor, Reader, or custom roles
- **Policy**: Tag enforcement, allowed SKUs, secure networking

## 📂 Folder: `assignments/`
- `roleAssignment.json` – Role binding via Bicep/ARM
- `policyAssignment.json` – JSON policy definition and assignment

## 🔧 Deploy Using Azure CLI
```bash
az deployment group create \
  --resource-group governance-rg \
  --template-file ./assignments/roleAssignment.json


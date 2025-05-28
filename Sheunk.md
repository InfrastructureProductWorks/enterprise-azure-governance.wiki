azure-blueprints-ccoe/
├── blueprints/
│   ├── sharedBlueprint/
│   │   ├── blueprint.json
│   │   ├── artifacts/
│   │   │   ├── roleAssignment.json
│   │   │   ├── policyAssignment.json
│   │   │   └── resourceGroup.json
│   ├── selfServiceSubscriptionSetup/
│   │   └── blueprint.json
│   └── README.md
├── scripts/
│   ├── create-blueprint.ps1
│   ├── publish-blueprint.ps1
│   ├── assign-blueprint.ps1
│   ├── delete-blueprint.ps1
│   └── helper-functions.ps1
├── bicep/
│   └── baseline-infra.bicep
├── pipelines/
│   └── blueprint-deploy.yml
├── docs/
│   └── blueprint-design-notes.md
├── .github/
│   └── workflows/
│       └── blueprint-ci.yml
├── LICENSE
├── README.md



# Azure Blueprints CCoE Automation

This repository provides a hands-on, programmatic approach for mastering **Azure Blueprints** within the context of a **Cloud Center of Excellence (CCoE)** in large enterprises or government.

It includes:
- Sample blueprints for governance, networking, and resource control
- PowerShell automation scripts to deploy and manage blueprints
- CI/CD pipelines using GitHub Actions
- Integration examples with Bicep infrastructure-as-code

## 🔧 Quick Start

1. Clone the repo
2. Update parameters in `scripts/create-blueprint.ps1`
3. Run scripts to deploy and assign blueprints
4. Use the GitHub Actions pipeline to automate deployments

## 💼 Use Cases

- Self-service environments for business units
- Governance-as-Code in CCoE programs
- Rapid onboarding of secure Azure subscriptions

## 📚 Wiki Highlights

- [Programmatic Deployment](../../wiki/Programmatic-Deployment)
- [CI/CD Pipeline](../../wiki/CI-CD-Pipeline)
- [Visual Studio Code Setup](../../wiki/Visual-Studio-Code-Setup)
- [Next Steps](../../wiki/Next-Steps)

---

## 📝 License

MIT License. See `LICENSE` for details.
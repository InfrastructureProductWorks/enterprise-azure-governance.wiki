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
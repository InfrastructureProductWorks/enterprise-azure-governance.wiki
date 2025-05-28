# 11. Programmatic Deployment of Azure Blueprints

Azure Blueprints can be deployed and managed programmatically using:

Azure CLI

Azure PowerShell

REST API

ARM/Bicep Templates

GitHub Actions


This enables automated, repeatable, and scalable governance practices for enterprise and government cloud environments.


---

##  Azure CLI Example

Step 1: Create Blueprint Definition

az blueprint create \
  --name "secure-landing-zone" \
  --description "Governed Landing Zone for CCoE" \
  --location "eastus"

Step 2: Add Artifacts (e.g., Role Assignment)

az blueprint artifact role create \
  --blueprint-name "secure-landing-zone" \
  --name "ReaderRole" \
  --role-definition-id $(az role definition list --name Reader --query "[0].id" -o tsv) \
  --principal-id <objectId> \
  --subscription <subscriptionId>

Step 3: Publish the Blueprint

az blueprint publish \
  --name "secure-landing-zone" \
  --version "1.0.0"

Step 4: Assign the Blueprint

az blueprint assignment create \
  --name "secure-landing-zone-assignment" \
  --location "eastus" \
  --blueprint-version "1.0.0" \
  --subscription <subscriptionId> \
  --parameters @params.json


---

##  PowerShell Equivalent

Connect-AzAccount
New-AzBlueprint -Name "secure-landing-zone" -Location "eastus" -Description "CCoE Blueprint"
New-AzBlueprintArtifactRoleAssignment -BlueprintName "secure-landing-zone" -Name "Reader" -RoleDefinitionId $readerRoleId -PrincipalId $objectId
Publish-AzBlueprint -Name "secure-landing-zone" -Version "1.0.0"
New-AzBlueprintAssignment -Name "secure-assignment" -BlueprintName "secure-landing-zone" -SubscriptionId $subscriptionId -Location "eastus"


---

##  REST API

For advanced automation or integration with external platforms, the Azure Blueprints REST API can be used:

Azure Blueprints REST API Reference



---

##  GitHub Actions

Refer to the [[CI/CD with GitHub Actions]] page for an end-to-end GitHub Actions pipeline that:

Validates

Publishes

Assigns Blueprints on push



---

##  Best Practices

Use service principals with limited scope

Validate blueprints in test environments

Use version control for all blueprint artifacts

Integrate with GitHub Projects or Boards for traceability



---

##  Resources

Azure Blueprints Docs

Blueprint CLI Reference

Blueprint PowerShell Docs



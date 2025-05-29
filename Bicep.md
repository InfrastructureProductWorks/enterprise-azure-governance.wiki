param location string = resourceGroup().location
param logAnalyticsWorkspaceName string = 'law-landingzone'
param virtualNetworkName string = 'vnet-landingzone'
param addressPrefix string = '10.10.0.0/16'
param subnetPrefixes array = [
  '10.10.1.0/24'
  '10.10.2.0/24'
]
param subnetNames array = [
  'subnet-core'
  'subnet-app'
]
param tags object = {
  environment: 'landing-zone'
  owner: 'ccoe-team'
  costCenter: 'IT-001'
}

resource logAnalytics 'Microsoft.OperationalInsights/workspaces@2021-06-01' = {
  name: logAnalyticsWorkspaceName
  location: location
  properties: {
    retentionInDays: 30
    sku: {
      name: 'PerGB2018'
    }
  }
  tags: tags
}

resource vnet 'Microsoft.Network/virtualNetworks@2021-05-01' = {
  name: virtualNetworkName
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        addressPrefix
      ]
    }
    subnets: [for (name, i) in subnetNames: {
      name: name
      properties: {
        addressPrefix: subnetPrefixes[i]
      }
    }]
  }
  tags: tags
}

// Example of policy assignment using template spec
@description('ID of the Template Spec containing policy definitions')
param templateSpecId string

resource policyAssignment 'Microsoft.Authorization/policyAssignments@2022-06-01' = {
  name: 'enforce-tagging'
  properties: {
    displayName: 'Enforce required tags'
    policyDefinitionId: '${templateSpecId}/versions/1.0'
    enforcementMode: 'Default'
    parameters: {
      tagName: {
        value: 'costCenter'
      }
    }
    scope: resourceGroup().id
  }
}

output logAnalyticsWorkspaceId string = logAnalytics.id
output virtualNetworkId string = vnet.id
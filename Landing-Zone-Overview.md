<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 3 []"><span>Landing Zone Overview</span></h1><h2><span>Architecture</span></h2><p></p><ol data-spread="false" start="1"><li><p><span><strong>Management Groups &amp; Subscription Design</strong></span></p><ul data-spread="false"><li><p><span>Root → Production / Sandbox / Dev</span></p></li></ul></li><li><p><span><strong>Identity &amp; Security</strong></span></p><ul data-spread="false"><li><p><span>Azure AD, RBAC, Key Vault</span></p></li></ul></li><li><p><span><strong>Networking</strong></span></p><ul data-spread="false"><li><p><span>Hub-Spoke topology, NSGs, Firewall</span></p></li></ul></li><li><p><span><strong>Platform Services</strong></span></p><ul data-spread="false"><li><p><span>Monitoring, Log Analytics, Azure Policy</span></p></li></ul></li></ol><h2><span>Deployment Patterns</span></h2><ul data-spread="false"><li><p><span><strong>Single-Subscription Mode</strong></span><span> for small teams</span></p></li><li><p><span><strong>Multi-Subscription Mode</strong></span><span> for segmentation (e.g., Prod vs. Dev)</span></p></li></ul><h2><span>Bicep Modules</span></h2>
Module | Description
-- | --
identity.bicep | AAD tenants, service principals
network.bicep | VNet, subnets, NSGs, peering
security.bicep | Azure Policy assignments
management.bicep | Log Analytics, Monitoring

<!--EndFragment-->
</body>
</html>
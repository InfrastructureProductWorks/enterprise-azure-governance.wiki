# 9. NSG and Network Security

Each subnet and NIC should be reviewed for security:

- Only expose required ports (e.g., SSH: 22, RDP: 3389)
- Allow traffic only from trusted IP ranges
- Use NSG flow logs for monitoring

## CLI Example

```bash
az network nsg rule create \
  --resource-group my-rg \
  --nsg-name myNSG \
  --name AllowSSHFromOffice \
  --priority 100 \
  --source-address-prefixes <YOUR_OFFICE_IP>/32 \
  --destination-port-ranges 22 \
  --protocol Tcp \
  --access Allow \
  --direction Inbound
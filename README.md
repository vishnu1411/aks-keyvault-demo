
# Azure AKS Key Vault CSI Driver Integration

[![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)](https://azure.microsoft.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)](https://docs.microsoft.com/en-us/powershell/)

A complete end-to-end implementation guide for integrating Azure Key Vault with Azure Kubernetes Service (AKS) using the CSI (Container Storage Interface) driver, including automatic secret rotation capabilities.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Secret Rotation](#secret-rotation)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)
- [Examples](#examples)
- [Contributing](#contributing)
- [License](#license)

## Project Files Overview

This repository contains several YAML configuration files, each serving a specific purpose in the AKS Key Vault integration:

### File Descriptions

| File | Purpose | Key Features |
|------|---------|-------------|
| `pod-fixed.yaml` | Test pod for secret mounting | Simple busybox container to verify secret access |
| `secretproviderclass-v2.yaml` | Basic secret provider configuration | Mount secrets as files only |
| `secretproviderclass-rotation-fixed.yaml` | Enhanced secret provider with rotation | Mount secrets as both files AND Kubernetes secrets |

### SecretProviderClass Files Explained

**Why are there two SecretProviderClass files?**

1. **`secretproviderclass-v2.yaml`** - Basic Configuration
   - Mounts Key Vault secrets as **files only** in the pod
   - Secrets are available at `/mnt/secrets-store/ExampleSecret`
   - **No Kubernetes secret creation**
   - Use when you only need file-based secret access

2. **`secretproviderclass-rotation-fixed.yaml`** - Enhanced with Rotation
   - Mounts Key Vault secrets as **both files AND Kubernetes secrets**
   - Includes `secretObjects` section for automatic Kubernetes secret creation
   - Creates a Kubernetes secret named `foosecret`
   - **Enables automatic secret rotation** (secrets are updated when changed in Key Vault)
   - Use when you need:
     - Environment variable injection
     - Secret rotation capabilities
     - Integration with existing Kubernetes secret workflows

### Key Differences

```yaml
# secretproviderclass-v2.yaml (Basic)
spec:
  provider: azure
  parameters:
    # ... authentication settings
  # NO secretObjects section

# secretproviderclass-rotation-fixed.yaml (Enhanced)
spec:
  provider: azure
  parameters:
    # ... same authentication settings
  secretObjects:  # ← This enables Kubernetes secret creation
  - secretName: foosecret
    type: Opaque
    data:
    - objectName: ExampleSecret
      key: ExampleSecret
```

### When to Use Which File

- **Use `secretproviderclass-v2.yaml`** when:
  - You only need to read secrets from mounted files
  - You don't require automatic rotation
  - You want a simpler setup

- **Use `secretproviderclass-rotation-fixed.yaml`** when:
  - You need secrets as environment variables
  - You want automatic secret rotation (2-minute intervals)
  - You're integrating with existing Kubernetes secret workflows
  - You need both file and Kubernetes secret access patterns

## Overview

This project demonstrates how to securely integrate Azure Key Vault secrets into your AKS workloads using the Azure Key Vault Provider for Secrets Store CSI Driver. The implementation includes:

- 🔐 Secure secret mounting from Azure Key Vault
- 🔄 Automatic secret rotation (2-minute intervals)
- 🛡️ RBAC-based authentication
- 📋 Production-ready configuration examples
- 🔧 Comprehensive troubleshooting guide

## Prerequisites

Before you begin, ensure you have the following tools installed and configured:

- **Azure CLI** (version 2.30.0 or later)
- **kubectl** (version 1.19 or later)
- **PowerShell** (version 5.1 or later)
- **Azure subscription** with the following permissions:
  - Resource Group Contributor
  - AKS Cluster Admin
  - Key Vault Administrator

### Verification Commands

```powershell
# Verify Azure CLI
az --version

# Verify kubectl
kubectl version --client

# Verify Azure login
az account show
```

## Quick Start

Get up and running in 5 minutes:

```powershell
# Clone and setup
git clone <repository-url>
cd aks-keyvault-integration

# Set your variables
$RESOURCE_GROUP = "aksrg"
$CLUSTER_NAME = "myAKSCluster"
$KEYVAULT_NAME = "akssckv"
$LOCATION = "swedencentral"

# Run setup script
.\setup.ps1 -ResourceGroup $RESOURCE_GROUP -ClusterName $CLUSTER_NAME -KeyVaultName $KEYVAULT_NAME -Location $LOCATION
```

## Installation

### Step 1: Infrastructure Setup

### 1.1 Create Resource Group
```powershell
az group create --location swedencentral --name aksrg
```

### 1.2 Create AKS Cluster with Key Vault CSI Add-on
```powershell
az aks create \
  --name myAKSCluster \
  --resource-group aksrg \
  --enable-addons azure-keyvault-secrets-provider \
  --generate-ssh-keys \
  --location swedencentral \
  --node-count 1
```

### 1.3 Configure kubectl
```powershell
az aks get-credentials --resource-group aksrg --name myAKSCluster
```

### 1.4 Create Azure Key Vault
```powershell
az keyvault create \
  --name akssckv \
  --resource-group aksrg \
  --enable-purge-protection true \
  --location swedencentral \
  --enable-rbac-authorization true
```

### 1.5 Create Test Secret
```powershell
# First add yourself as Key Vault Contributor
az keyvault secret set --vault-name akssckv --name ExampleSecret --value "value01"
```

### 1.6 Configure Key Vault Permissions
```powershell
# Get AKS managed identity
az aks show --resource-group aksrg --name myAKSCluster \
    --query "addonProfiles.azureKeyvaultSecretsProvider.identity" -o json

# Assign Key Vault Secrets User role to the managed identity
# (Use the clientId from the previous command)
az role assignment create \
  --role "Key Vault Secrets User" \
  --assignee <CLIENT_ID_FROM_PREVIOUS_COMMAND> \
  --scope /subscriptions/<SUBSCRIPTION_ID>/resourceGroups/aksrg/providers/Microsoft.KeyVault/vaults/akssckv
```

### Step 2: CSI Driver Configuration

### 2.1 Verify CSI Driver Installation
```powershell
kubectl get pods -n kube-system -l app=secrets-store-csi-driver
kubectl get pods -n kube-system -l app=secrets-store-provider-azure
```

### 2.2 Get Required Identity Information
From the AKS show command output, note:
- `clientId`: <client ID>
- `objectId`: (used for role assignments)
- Tenant ID: <Tenant ID>

## Configuration

### SecretProviderClass Setup

### 3.1 Critical YAML Format Discovery
**Important**: The CSI driver expects the `objects` parameter to be formatted as a string with embedded YAML, not as actual YAML structure.

### 3.2 Create SecretProviderClass (Working Format)
```powershell
@"
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: azure-kvname-user-msi
  namespace: default
spec:
  provider: azure
  parameters:
    usePodIdentity: "false"
    useVMManagedIdentity: "true"
    userAssignedIdentityID: <<clientID>>
    keyvaultName: akssckv
    cloudName: ""
    objects: |
      array:
        - |
          objectName: ExampleSecret
          objectType: secret
          objectVersion: ""
    tenantId: <<TenantID>>
"@ | Out-File -FilePath "secretproviderclass.yaml" -Encoding UTF8
```

### 3.3 Deploy SecretProviderClass
```powershell
kubectl apply -f secretproviderclass.yaml
```

### 3.4 Verify Deployment
```powershell
kubectl get secretproviderclass
kubectl describe secretproviderclass azure-kvname-user-msi
``#

## Phase 4: Pod Configuration and Deployment

### 4.1 Create Test Pod
```powershell
@"
kind: Pod
apiVersion: v1
metadata:
  name: csi-keyvault-test
  namespace: default
spec:
  containers:
    - name: busybox
      image: registry.k8s.io/e2e-test-images/busybox:1.29-4
      command:
        - "/bin/sleep"
        - "10000"
      volumeMounts:
      - name: secrets-store01-inline
        mountPath: "/mnt/secrets-store"
        readOnly: true
  volumes:
    - name: secrets-store01-inline
      csi:
        driver: secrets-store.csi.k8s.io
        readOnly: true
        volumeAttributes:
          secretProviderClass: "azure-kvname-user-msi"
"@ | Out-File -FilePath "pod.yaml" -Encoding UTF8
```

### 4.2 Deploy and Test Pod
```powershell
kubectl apply -f pod.yaml
kubectl get pods
kubectl describe pod csi-keyvault-test
```

### 4.3 Verify Secret Access
```powershell
kubectl exec csi-keyvault-test -- ls -la /mnt/secrets-store
kubectl exec csi-keyvault-test -- cat /mnt/secrets-store/ExampleSecret
```

## Usage

After successful installation, you can:

### Mount Secrets in Your Applications

```yaml
# Example deployment with Key Vault secrets
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: nginx:latest
        volumeMounts:
        - name: secrets-store
          mountPath: "/mnt/secrets-store"
          readOnly: true
        env:
        - name: SECRET_VALUE
          valueFrom:
            secretKeyRef:
              name: foosecret
              key: ExampleSecret
      volumes:
      - name: secrets-store
        csi:
          driver: secrets-store.csi.k8s.io
          readOnly: true
          volumeAttributes:
            secretProviderClass: "azure-kvname-user-msi"
```

### Access Secrets in Your Code

```bash
# Read secret from mounted volume
cat /mnt/secrets/ExampleSecret

# Or use Kubernetes secret
echo $SECRET_VALUE
```

## Troubleshooting

### 5.1 YAML Parsing Errors
**Problem**: `yaml: unmarshal errors: line 2: cannot unmarshal !!map into string`

**Solution**: The CSI driver expects `objects` parameter as a string, not YAML structure. Use the format shown in Phase 3.2.

### 5.2 Network Access Issues
**Problem**: Key Vault access denied from AKS

**Solutions**:
- Ensure Key Vault allows public network access
- Verify RBAC permissions are correctly assigned
- Check managed identity has proper role assignments

### 5.3 Diagnostic Commands
```powershell
# Check CSI driver logs
kubectl logs -n kube-system -l app=secrets-store-csi-driver --tail=50

# Check Azure provider logs
kubectl logs -n kube-system -l app=secrets-store-provider-azure --tail=50
#
# Check pod events
kubectl describe pod <POD_NAME>
```

## Phase 6: Secret Rotation Configuration

### 6.1 Check Current Rotation Status
```powershell
kubectl get csidriver secrets-store.csi.k8s.io -o yaml | findstr requiresRepublish
```

### 6.2 Enable Rotation at AKS Level
```powershell
az aks update --resource-group aksrg --name myAKSCluster --enable-secret-rotation
```

### 6.3 Create Rotation-Enabled SecretProviderClass
```powershell
@"
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: azure-kvname-user-msi
  namespace: default
spec:
  provider: azure
  pBest Practice
    usePodIdentity: "false"
    useVMManagedIdentity: "true"
    userAssignedIdentityID: <<clientID>>
    keyvaultName: akssckv
    cloudName: ""
    objects: |
      array:
        - |
          objectName: ExampleSecret
          objectType: secret
          objectVersion: ""
    tenantId: <<TenantID>>
  secretObjects:
  - secretName: foosecret
    type: Opaque
    data:
    - objectName: ExampleSecret
      key: ExampleSecret
"@ | Out-File -FilePath "secretproviderclass-rotation.yaml" -Encoding UTF8
```

### 6.4 Deploy Rotation Configuration
```powershell
kubectl apply -f secretproviderclass-rotation.yaml
kubectl delete pod csi-keyvault-test
kubectl apply -f pod.yaml
```

## Phase 7: Testing Secret Rotation

### 7.1 Verify Initial Secret Value
```powershell
kubectl exec csi-keyvault-test -- cat /mnt/secrets-store/ExampleSecret
```

### 7.2 Update Secret in Azure Key Vault
```powershell
az keyvault secret set --vault-name akssckv --name ExampleSecret --value "valuenew"
```

### 7.3 Monitor Rotation (Default: 2 minutes)
```powershell
# Wait 2-3 minutes, then check for updated value
kubectl exec csi-keyvault-test -- cat /mnt/secrets-store/ExampleSecret

# Monitor rotation activity
kubectl logs -n kube-system -l app=secrets-store-csi-driver --tail=20 -f
```

### 7.4 Verify Kubernetes Secret (if secretObjects configured)
```powershell
kubectl get secrets
kubectl get secret foosecret -o yaml
```

## Phase 8: Best Practices and Recommendations

### 8.1 Security Best Practices
- Use RBAC authorization for Key Vault (not access policies)
- Limit network access to Key Vault when possible
- Use specific secret versions instead of latest when rotation isn't needed
- Monitor Key Vault access logs

### 8.2 Operational Best Practices
- Use resource quotas and limits for pods
- Implement proper logging and monitoring
- Use namespaces for workload isolation
- Regular backup of Key Vault secrets

### 8.3 Performance Considerations
- Minimize secret rotation frequency if not required
- Use secret caching appropriately
- MExamples

### Example 1: Database Connection String

```powershell
# Store database connection string in Key Vault
az keyvault secret set --vault-name akssckv --name "db-connection-string" --value "Server=myserver;Database=mydb;..."

# Update SecretProviderClass to include database secret
# Update your pod to mount the secret
```

### Example 2: API Keys and Certificates

```powershell
# Store API key
az keyvault secret set --vault-name akssckv --name "api-key" --value "your-api-key"

# Store certificate
az keyvault certificate import --vault-name akssckv --name "ssl-cert" --file cert.pfx
```

### Example 3: Multi-Environment Setup

Create separate Key Vaults for different environments:

```powershell
# Development environment
az keyvault create --name "akssckv-dev" --resource-group aksrg-dev

# Production environment
az keyvault create --name "akssckv-prod" --resource-group aksrg-prod
```

## Cleanup

Remove all resources when no longer needed:e usage

## Phase 9: Cleanup Commands

```powershell
# Delete Kubernetes resources
kubectl delete pod csi-keyvault-test
## Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### Development Setup

```powershell
# Fork and clone the repository
git clone https://github.com/your-username/aks-keyvault-integration.git
cd aks-keyvault-integration

# Create a feature branch
git checkout -b feature/your-feature-name

# Make your changes and test
# Submit a pull request
```

### Reporting Issues

If you encounter any issues, please create an issue with:
- Clear description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Environment details (AKS version, CSI driver version, etc.)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Azure Key Vault Provider for Secrets Store CSI Driver team
- Kubernetes SIG-Auth community
- Azure AKS team

## Support

For support and questions:
- Create an issue in this repository
- Check the [troubleshooting section](#troubleshooting)
- Review [Azure documentation](https://docs.microsoft.com/en-us/azure/aks/csi-secrets-store-driver)

---

**Document Created**: January 29, 2026  
**Last Updated**: January 30, 2026  
**Version**: 2lete --name akssckv --resource-group aksrg
az group delete --name aksrg --yes --no-wait
```

## Key Learning Points

1. **YAML Format Critical**: The `objects` parameter must be a string containing YAML, not actual YAML structure
2. **Managed Identity**: AKS addon creates its own managed identity that needs Key Vault permissions
3. **Rotation Requirement**: Secret rotation must be enabled at the AKS cluster level
4. **Pod Restart**: Pods need to be restarted after rotation configuration changes
5. **Network Access**: Key Vault network settings can block AKS access if misconfigured

## Reference Information

- **AKS Cluster**: myAKSCluster (swedencentral)
- **Resource Group**: aksrg
- **Key Vault**: akssckv
- **Managed Identity ID**: a374987e-92f0-4bc8-97b2-cb917f84071b
- **Tenant ID**: 7d3cfa2b-f3f5-4363-9cfd-a780186a7209
- **CSI Driver Version**: v1.5.4
- **Secret Rotation Interval**: 2 minutes (default)

## Troubleshooting Quick Reference

| Issue | Solution |
|-------|----------|
| YAML parsing errors | Use string format for `objects` parameter |
| Network access denied | Check Key Vault network settings and RBAC |
| Rotation not working | Enable at AKS level and restart pods |
| Pod stuck in pending | Check CSI driver pods and describe pod events |
| Permission denied | Verify managed identity role assignments |

---

**Document Created**: January 29, 2026  
**Last Updated**: January 29, 2026  
**Version**: 1.0
# Enterprise Secrets & Identity Management

[![HashiCorp Vault](https://img.shields.io/badge/HashiCorp_Vault-Secrets-000000?style=for-the-badge&logo=vault&logoColor=white)](https://www.vaultproject.io/)
[![Azure Key Vault](https://img.shields.io/badge/Azure_Key_Vault-HSM-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/en-us/products/key-vault)

**HashiCorp Vault** and **Azure Key Vault** integration with **Kubernetes External Secrets Operator**, **Workload Identity Federation**, dynamic secrets, and automated certificate rotation.

## Secrets Lifecycle

```mermaid
flowchart LR
    VAULT["HashiCorp Vault / Azure Key Vault"] -->|Workload Identity| ESO["External Secrets Operator"]
    ESO -->|Sync| K8S["Kubernetes Secret"]
    K8S --> POD["Application Pod"]
```

## Quick Start

```bash
kubectl apply -f manifests/external-secret.yaml
```

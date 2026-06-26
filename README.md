# 🚀 Azure AKS Migration Plan — 3-Tier DevSecOps Mega Project

> **Status:** Work-in-progress. This document is being filled incrementally, section by section.
> **Source platform:** AWS EKS (`devopsshack-cluster`, region `ap-south-1`)
> **Target platform:** Azure AKS
> **Container Registry:** Azure Container Registry (ACR)
> **CI/CD:** Azure Pipelines (replacing Jenkins)
> **IaC:** Terraform (with `az` CLI quick-path fallback)

---

## 📑 Table of Contents

1. [Overview & Architecture](#1-overview--architecture)
2. [Prerequisites & Tooling](#2-prerequisites--tooling)
3. [Terraform Foundation](#3-terraform-foundation)
4. [Quick-Path: Pure `az` CLI Commands](#4-quick-path-pure-az-cli-commands)
5. [Post-Cluster Bootstrap](#5-post-cluster-bootstrap)
6. [Container Registry (ACR) Workflow](#6-container-registry-acr-workflow)
7. [Migrated Kubernetes Manifests (`k8s-azure/`)](#7-migrated-kubernetes-manifests-k8s-azure)
8. [DNS & TLS](#8-dns--tls)
9. [Azure Pipelines CI/CD](#9-azure-pipelines-cicd)
10. [Monitoring Stack](#10-monitoring-stack)
11. [DevSecOps Hardening (Azure-Native)](#11-devsecops-hardening-azure-native)
12. [Cost Estimate](#12-cost-estimate)
13. [Verification & Rollback Checklist](#13-verification--rollback-checklist)
14. [Appendix & Troubleshooting](#14-appendix--troubleshooting)

---

## 1. Overview & Architecture

### 1.1 Current AWS Setup (as found in this repo)

| Layer | Component | Detail |
|---|---|---|
| **Frontend** | React + NGINX | `client/Dockerfile` (multi-stage), served on port 80; proxies `/api/` → `backend-svc:5000` |
| **Backend**  | Node.js 22 API | `api/Dockerfile`, port 5000, MySQL client, JWT auth |
| **Database** | MySQL 8 | StatefulSet, PVC 5 Gi on `ebs-sc` StorageClass |
| **Cluster**  | AWS EKS | `devopsshack-cluster` in `ap-south-1` |
| **Storage**  | EBS CSI Driver | `ebs.csi.aws.com` provisioner |
| **Ingress**  | NGINX Ingress Controller | cloud-provider Load Balancer |
| **TLS**      | cert-manager + Let's Encrypt | ClusterIssuer `letsencrypt-prod` |
| **Registry** | Docker Hub | `adijaiswal/backend`, `adijaiswal/frontend` |
| **CI/CD**    | Jenkins | GitLeaks → SonarQube + QG → Trivy FS → build/push → Trivy image → manual approval → kubectl deploy |
| **Monitoring** | kube-prometheus-stack | Prometheus, Grafana, node-exporter, kube-state-metrics |
| **DNS**      | External | `adityajaiswal.com`, `www.adityajaiswal.com` |

### 1.2 Target Azure Architecture

```
                        ┌───────────────────────────────────────────────┐
                        │              Azure Subscription                │
                        │                                                │
  Developer ──► GitHub ─┼──► Azure Pipelines ──► ACR (private images) ──┼─┐
                        │     │                                          │ │
                        │     │ (Service Connection: AKS)                │ │
                        │     ▼                                          │ │
                        │  ┌──────────────── AKS Cluster ─────────────┐  │ │
                        │  │  ns: prod                                │  │ │
  Users ──► Azure DNS ──┼──┤   Ingress (NGINX) ──┐                    │  │ │
                        │  │   cert-manager ──── │                    │  │ │
                        │  │   ┌─────────┐  ┌────▼─────┐  ┌─────────┐ │  │ │
                        │  │   │frontend │──│ backend  │──│ mysql   │ │◄─┘ │
                        │  │   │ (React) │  │ (Node)   │  │(StSet)  │ │    │
                        │  │   └─────────┘  └──────────┘  └────┬────┘ │    │
                        │  │                                   │      │    │
                        │  │   ns: monitoring (Prom/Grafana)   │      │    │
                        │  └───────────────────────────────────┼──────┘    │
                        │                                      ▼           │
                        │                          Azure Disk (managed-csi)│
                        │                                                  │
                        │  Defender for Containers │ Key Vault │ Log Anlx  │
                        └──────────────────────────────────────────────────┘
```

### 1.3 AWS ↔ Azure Component Mapping

| AWS | Azure | Notes |
|---|---|---|
| EKS                            | **AKS**                                   | Managed Kubernetes |
| EBS + EBS CSI (`ebs.csi.aws.com`) | **Azure Disk + Disk CSI** (`disk.csi.azure.com`) | StorageClass becomes `managed-csi` |
| ECR / Docker Hub               | **Azure Container Registry (ACR)**        | Attached to AKS via `AcrPull` role |
| Elastic Load Balancer          | **Azure Load Balancer** (Standard)        | Auto-created by NGINX Ingress Service |
| Route 53                       | **Azure DNS**                             | Public zone + A record to Ingress IP |
| ACM                            | **cert-manager + Let's Encrypt**          | Kept identical (cluster-level) |
| IAM + IRSA (OIDC)              | **Microsoft Entra ID + Workload Identity**| Federated tokens, no static creds |
| AWS Secrets Manager            | **Azure Key Vault** (CSI driver)          | Replace plain K8s Secret for DB pwd/JWT |
| CloudWatch Container Insights  | **Azure Monitor for Containers**          | Optional alongside Prom/Grafana |
| AWS Inspector / GuardDuty      | **Microsoft Defender for Containers**     | Image + runtime threat detection |
| eksctl + AWS CLI               | **Terraform `azurerm` + `az` CLI**        | IaC standard |
| Jenkins on EC2                 | **Azure Pipelines**                       | YAML pipelines, managed agents |
| AWS WAF                        | **Azure WAF** (on App Gateway / Front Door) | Optional |
| KMS                            | **Azure Key Vault Keys**                  | Encryption at rest, CMK |

### 1.4 Migration Principles

1. **Lift-and-shift the application** — Dockerfiles and source code are unchanged.
2. **Re-platform infrastructure** — Use Azure-native managed services (AKS, ACR, Disk CSI, Azure DNS).
3. **Re-build CI/CD** — Replace Jenkinsfile with `azure-pipelines.yml` (same DevSecOps stages preserved).
4. **Strengthen security** — Move from Docker Hub (public) to ACR (private) + Workload Identity + Key Vault + Defender.
5. **Keep the original AWS files intact** — All new Azure artifacts live under `terraform/`, `k8s-azure/`, and root-level `azure-pipelines.yml`.


## 2. Prerequisites & Tooling

### 2.1 Azure Account Requirements

| Item | Requirement |
|---|---|
| **Subscription** | Active Azure subscription (Pay-as-you-go, Visual Studio, or Enterprise) |
| **Role** | `Owner` **or** `Contributor` + `User Access Administrator` on the subscription/RG (needed to assign `AcrPull` role to AKS identity) |
| **Tenant** | Microsoft Entra ID tenant (default with subscription) |
| **Region** | Recommended: `centralindia` or `southindia` (closest to original `ap-south-1`). Examples in this doc use `eastus` for portability. |
| **Quotas** | At least 4 vCPU for `Standard_DS2_v2` family in chosen region (`az vm list-usage --location <region>`) |
| **Resource providers** | Register: `Microsoft.ContainerService`, `Microsoft.ContainerRegistry`, `Microsoft.Network`, `Microsoft.OperationalInsights`, `Microsoft.KeyVault` |

```bash
# One-time provider registration (idempotent)
for p in Microsoft.ContainerService Microsoft.ContainerRegistry Microsoft.Network \
         Microsoft.OperationalInsights Microsoft.KeyVault Microsoft.Compute; do
  az provider register --namespace $p
done
```

### 2.2 Local Tooling Checklist

Install these on your workstation (Windows / WSL / Linux / macOS):

| Tool | Min Version | Purpose | Install |
|---|---|---|---|
| **Azure CLI** (`az`)   | `2.60+` | Auth, AKS/ACR management | https://learn.microsoft.com/cli/azure/install-azure-cli |
| **kubectl**            | `1.29+` | Kubernetes client | `az aks install-cli` (handy shortcut) |
| **Helm**               | `3.14+` | Install NGINX Ingress, cert-manager, kube-prometheus-stack | https://helm.sh/docs/intro/install/ |
| **Terraform**          | `1.7+`  | IaC for RG/VNet/AKS/ACR | https://developer.hashicorp.com/terraform/downloads |
| **Docker Desktop / Engine** | `24+` | Local image builds (optional — Pipelines does it remotely) | https://docs.docker.com/get-docker/ |
| **Git**                | any     | Repo operations | already present |
| **jq**                 | any     | Helpful for shell scripting in pipelines | `winget install jqlang.jq` / `apt install jq` |
| **VS Code + extensions** | — | Bicep / Terraform / Kubernetes / Azure Pipelines | optional |

### 2.3 Login & Subscription Selection

```bash
az login                                  # opens browser
az account list -o table
az account set --subscription "<SUBSCRIPTION_ID_OR_NAME>"
az account show -o table                  # confirm
```

### 2.4 Naming Conventions Used Throughout This Plan

| Resource | Example name | Pattern |
|---|---|---|
| Resource Group        | `rg-devsecops-prod`        | `rg-<workload>-<env>` |
| AKS cluster           | `aks-devsecops-prod`       | `aks-<workload>-<env>` |
| ACR                   | `acrdevsecopsprod<rand>`   | lowercase, alphanumeric, **globally unique**, ≤50 chars |
| VNet                  | `vnet-devsecops-prod`      | `vnet-<workload>-<env>` |
| Subnet (AKS)          | `snet-aks`                 | |
| Public IP (Ingress)   | `pip-aks-ingress`          | |
| DNS Zone              | `yourdomain.com`           | your actual domain |
| Key Vault             | `kv-devsecops-<rand>`      | globally unique, ≤24 chars |
| Log Analytics WS      | `log-devsecops-prod`       | |
| Terraform state SA    | `sttfstate<rand>`          | globally unique, 3–24 lowercase alphanumeric |

> Replace `<rand>` with a short random suffix (e.g. 4–6 chars) to avoid global-name conflicts.

### 2.5 GitHub / Azure DevOps Prerequisites for CI/CD

- **Azure DevOps organization** (free tier OK): https://dev.azure.com
- An **Azure DevOps project** containing this repo (or connect to GitHub via a Service Connection).
- **Parallelism grant**: free Microsoft-hosted parallelism requires a one-time request → https://aka.ms/azpipelines-parallelism-request (only needed for private projects on free tier).
- **SonarCloud** account (optional, replaces self-hosted SonarQube) — or keep your existing SonarQube and reach it via a private agent.
- **Slack webhook** (you already have one; will be reused for notifications).

### 2.6 Repository Layout After Migration

```
3-Tier-DevSecOps-Mega-Project/
├── api/                         # unchanged (Node.js backend)
├── client/                      # unchanged (React frontend)
├── k8s-prod/                    # UNCHANGED — original AWS manifests
├── eks-steps.md                 # UNCHANGED — original AWS guide
├── Jenkinsfile_CICD             # UNCHANGED — original Jenkins pipeline
├── Monitoring/                  # original AWS values.yaml kept
│
├── Plan_Azure.md                # THIS document
├── azure-pipelines.yml          # NEW — Azure Pipelines CI/CD
├── terraform/                   # NEW — Azure IaC
│   ├── providers.tf
│   ├── backend.tf
│   ├── variables.tf
│   ├── rg.tf
│   ├── network.tf
│   ├── acr.tf
│   ├── aks.tf
│   ├── dns.tf
│   ├── outputs.tf
│   └── terraform.tfvars.example
├── k8s-azure/                   # NEW — Azure-patched manifests
│   ├── namespace.yaml
│   ├── sc.yaml
│   ├── mysql.yaml
│   ├── backend.yaml
│   ├── frontend.yaml
│   ├── ingress.yaml
│   ├── ci.yaml
│   ├── serviceaccount.yaml      # NEW — Workload-Identity-annotated SAs (§11)
│   ├── secretproviderclass.yaml # NEW — Azure Key Vault → K8s Secret sync (§11)
│   ├── networkpolicy.yaml       # NEW — Calico default-deny + per-tier allow (§11)
│   ├── pdb.yaml                 # NEW — PodDisruptionBudgets (§11)
│   └── hpa.yaml                 # NEW — HorizontalPodAutoscalers (§11)
└── Monitoring/
    ├── values-azure.yaml        # NEW — managed-csi storage class
    └── grafana-ingress.yaml     # NEW — Grafana behind cert-manager TLS (§10)
```


## 3. Terraform Foundation

All Terraform files live under [`terraform/`](./terraform). This section explains each file and the deployment workflow. Full source is committed to the repo — this section shows the key snippets.

### 3.1 Bootstrap: Remote State Storage (one-time, via `az` CLI)

Terraform itself needs somewhere to store state. Create a Storage Account once, then Terraform takes over:

```bash
LOCATION=eastus
RG_TF=rg-tfstate
SA_TF=sttfstate$RANDOM$RANDOM        # must be globally unique
CONTAINER=tfstate

az group create -n $RG_TF -l $LOCATION
az storage account create -n $SA_TF -g $RG_TF -l $LOCATION \
  --sku Standard_LRS --encryption-services blob --min-tls-version TLS1_2 \
  --allow-blob-public-access false
az storage container create -n $CONTAINER --account-name $SA_TF --auth-mode login

echo "Storage account: $SA_TF"        # save this; used in backend.tf
```

### 3.2 `terraform/providers.tf`

```hcl
terraform {
  required_version = ">= 1.7.0"
  required_providers {
    azurerm = { source = "hashicorp/azurerm", version = "~> 4.0" }
    random  = { source = "hashicorp/random",  version = "~> 3.6" }
  }
}

provider "azurerm" {
  features {}
}
```

### 3.3 `terraform/backend.tf`

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "sttfstateXXXXXX"   # replace with output from step 3.1
    container_name       = "tfstate"
    key                  = "devsecops-aks.tfstate"
  }
}
```

### 3.4 `terraform/variables.tf`

```hcl
variable "location"          { type = string  default = "eastus" }
variable "workload"          { type = string  default = "devsecops" }
variable "environment"       { type = string  default = "prod" }
variable "kubernetes_version"{ type = string  default = "1.30.0" }
variable "node_count"        { type = number  default = 2 }
variable "node_vm_size"      { type = string  default = "Standard_DS2_v2" }
variable "acr_sku"           { type = string  default = "Standard" }
variable "dns_zone_name"     { type = string  default = "" }   # empty → skip DNS module
variable "tags" {
  type    = map(string)
  default = {
    project   = "3-tier-devsecops"
    managedBy = "terraform"
  }
}

locals {
  name_prefix = "${var.workload}-${var.environment}"
}
```

### 3.5 `terraform/rg.tf`

```hcl
resource "azurerm_resource_group" "rg" {
  name     = "rg-${local.name_prefix}"
  location = var.location
  tags     = var.tags
}
```

### 3.6 `terraform/network.tf`

```hcl
resource "azurerm_virtual_network" "vnet" {
  name                = "vnet-${local.name_prefix}"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = ["10.20.0.0/16"]
  tags                = var.tags
}

resource "azurerm_subnet" "aks" {
  name                 = "snet-aks"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.20.1.0/24"]
}
```

### 3.7 `terraform/acr.tf`

```hcl
resource "random_string" "acr_suffix" {
  length  = 5
  upper   = false
  special = false
  numeric = true
}

resource "azurerm_container_registry" "acr" {
  name                = "acr${var.workload}${var.environment}${random_string.acr_suffix.result}"
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location
  sku                 = var.acr_sku            # Standard recommended (geo-replication needs Premium)
  admin_enabled       = false                  # ⚠ keep false — use AAD/role assignments
  tags                = var.tags
}
```

### 3.8 `terraform/aks.tf`

```hcl
resource "azurerm_log_analytics_workspace" "law" {
  name                = "log-${local.name_prefix}"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  sku                 = "PerGB2018"
  retention_in_days   = 30
  tags                = var.tags
}

resource "azurerm_kubernetes_cluster" "aks" {
  name                = "aks-${local.name_prefix}"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  dns_prefix          = "aks-${local.name_prefix}"
  kubernetes_version  = var.kubernetes_version
  sku_tier            = "Free"                  # use "Standard" for prod SLA
  tags                = var.tags

  # ✅ Workload Identity (replaces AWS IRSA)
  oidc_issuer_enabled       = true
  workload_identity_enabled = true

  default_node_pool {
    name           = "system"
    vm_size        = var.node_vm_size
    node_count     = var.node_count
    vnet_subnet_id = azurerm_subnet.aks.id
    type           = "VirtualMachineScaleSets"

    upgrade_settings { max_surge = "33%" }
  }

  identity { type = "SystemAssigned" }

  network_profile {
    network_plugin    = "azure"        # Azure CNI
    network_policy    = "calico"       # ✅ Network Policies on
    load_balancer_sku = "standard"
    service_cidr      = "10.30.0.0/16"
    dns_service_ip    = "10.30.0.10"
  }

  oms_agent {
    log_analytics_workspace_id = azurerm_log_analytics_workspace.law.id
  }

  azure_policy_enabled = true          # ✅ Azure Policy add-on
}

# 🔑 Grant AKS kubelet identity AcrPull on the ACR  →  no imagePullSecret needed
resource "azurerm_role_assignment" "aks_acr_pull" {
  scope                = azurerm_container_registry.acr.id
  role_definition_name = "AcrPull"
  principal_id         = azurerm_kubernetes_cluster.aks.kubelet_identity[0].object_id
}
```

### 3.9 `terraform/dns.tf` *(optional — only created when `dns_zone_name` is set)*

```hcl
resource "azurerm_dns_zone" "main" {
  count               = var.dns_zone_name == "" ? 0 : 1
  name                = var.dns_zone_name
  resource_group_name = azurerm_resource_group.rg.name
  tags                = var.tags
}

resource "azurerm_public_ip" "ingress" {
  name                = "pip-aks-ingress"
  resource_group_name = azurerm_kubernetes_cluster.aks.node_resource_group   # MC_* RG owns ingress IP
  location            = azurerm_resource_group.rg.location
  allocation_method   = "Static"
  sku                 = "Standard"
  tags                = var.tags
}
```

### 3.10 `terraform/outputs.tf`

```hcl
output "resource_group_name" { value = azurerm_resource_group.rg.name }
output "aks_name"            { value = azurerm_kubernetes_cluster.aks.name }
output "aks_kubeconfig_cmd"  {
  value = "az aks get-credentials -g ${azurerm_resource_group.rg.name} -n ${azurerm_kubernetes_cluster.aks.name} --overwrite-existing"
}
output "acr_login_server"    { value = azurerm_container_registry.acr.login_server }
output "acr_name"            { value = azurerm_container_registry.acr.name }
output "ingress_public_ip"   { value = try(azurerm_public_ip.ingress.ip_address, null) }
output "oidc_issuer_url"     { value = azurerm_kubernetes_cluster.aks.oidc_issuer_url }
```

### 3.11 `terraform/terraform.tfvars.example`

```hcl
location           = "eastus"
workload           = "devsecops"
environment        = "prod"
kubernetes_version = "1.30.0"
node_count         = 2
node_vm_size       = "Standard_DS2_v2"
acr_sku            = "Standard"
dns_zone_name      = ""             # e.g. "myapp.example.com" — leave empty to skip
```

### 3.12 Deployment Workflow

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars   # edit values as needed

terraform init
terraform fmt -recursive
terraform validate
terraform plan -out tf.plan
terraform apply tf.plan
```

After apply, fetch kubeconfig:

```bash
$(terraform output -raw aks_kubeconfig_cmd)
kubectl get nodes -o wide
```

### 3.13 What This Terraform Stack Creates

| # | Resource | Notes |
|---|---|---|
| 1 | Resource Group `rg-devsecops-prod` | container for everything |
| 2 | VNet `vnet-devsecops-prod` + subnet `snet-aks` | Azure CNI |
| 3 | Log Analytics Workspace | Container Insights destination |
| 4 | ACR `acrdevsecopsprodXXXXX` | Standard SKU, admin disabled |
| 5 | AKS cluster `aks-devsecops-prod` | OIDC + Workload Identity + Azure Policy + Calico |
| 6 | Role Assignment | `AcrPull` to AKS kubelet identity |
| 7 | (optional) DNS Zone | only when `dns_zone_name` provided |
| 8 | Static Public IP `pip-aks-ingress` | pre-created so DNS can be set up before NGINX install |

> ⚠️ **AKS itself creates a secondary RG** named like `MC_rg-devsecops-prod_aks-devsecops-prod_eastus`. The Public IP and Load Balancer for the ingress live there. Do not delete it manually.


## 4. Quick-Path: Pure `az` CLI Commands

> Use this section if you want to skip Terraform and spin up everything from a shell in ~15 min. Terraform (§3) is still preferred for repeatable prod environments.

```bash
# ---- Variables --------------------------------------------------------------
LOCATION=eastus
WORKLOAD=devsecops
ENV=prod
RG=rg-${WORKLOAD}-${ENV}
AKS=aks-${WORKLOAD}-${ENV}
ACR=acr${WORKLOAD}${ENV}$RANDOM        # must be globally unique, lowercase
VNET=vnet-${WORKLOAD}-${ENV}
SUBNET=snet-aks
LAW=log-${WORKLOAD}-${ENV}

# ---- Resource Group ---------------------------------------------------------
az group create -n $RG -l $LOCATION

# ---- VNet + Subnet (Azure CNI) ---------------------------------------------
az network vnet create -g $RG -n $VNET --address-prefix 10.20.0.0/16 \
  --subnet-name $SUBNET --subnet-prefix 10.20.1.0/24
SUBNET_ID=$(az network vnet subnet show -g $RG --vnet-name $VNET -n $SUBNET --query id -o tsv)

# ---- Log Analytics ----------------------------------------------------------
az monitor log-analytics workspace create -g $RG -n $LAW -l $LOCATION
LAW_ID=$(az monitor log-analytics workspace show -g $RG -n $LAW --query id -o tsv)

# ---- ACR (Standard, admin disabled) ----------------------------------------
az acr create -g $RG -n $ACR --sku Standard --admin-enabled false
ACR_ID=$(az acr show -g $RG -n $ACR --query id -o tsv)
ACR_LOGIN=$(az acr show -g $RG -n $ACR --query loginServer -o tsv)
echo "ACR_LOGIN=$ACR_LOGIN"

# ---- AKS with Workload Identity, OIDC, Azure CNI, Calico, Monitoring -------
az aks create -g $RG -n $AKS -l $LOCATION \
  --kubernetes-version 1.30.0 \
  --node-count 2 --node-vm-size Standard_DS2_v2 \
  --network-plugin azure --network-policy calico \
  --vnet-subnet-id $SUBNET_ID \
  --enable-oidc-issuer --enable-workload-identity \
  --enable-azure-monitor-metrics --enable-addons monitoring \
  --workspace-resource-id $LAW_ID \
  --enable-addons azure-policy \
  --generate-ssh-keys \
  --attach-acr $ACR                          # ✅ attaches ACR (AcrPull role)

# ---- Kubeconfig -------------------------------------------------------------
az aks get-credentials -g $RG -n $AKS --overwrite-existing
kubectl get nodes -o wide

# ---- Static Public IP for Ingress (in MC_ RG) -------------------------------
NODE_RG=$(az aks show -g $RG -n $AKS --query nodeResourceGroup -o tsv)
az network public-ip create -g $NODE_RG -n pip-aks-ingress \
  --sku Standard --allocation-method Static
INGRESS_IP=$(az network public-ip show -g $NODE_RG -n pip-aks-ingress --query ipAddress -o tsv)
echo "INGRESS_IP=$INGRESS_IP"
```

### 4.1 Tear-Down (Quick-Path)

```bash
az group delete -n $RG --yes --no-wait      # removes everything in rg-devsecops-prod
# AKS's MC_* RG and its public IP are deleted automatically with the cluster.
```

### 4.2 When to Use Which

| Scenario | Recommended |
|---|---|
| One-off demo, sandbox, learning | `az` CLI (this section) |
| Real environment, code review, drift detection | Terraform (§3) |
| Hybrid: Terraform for cluster, `az` for ad-hoc add-ons | ✅ common pattern |


## 5. Post-Cluster Bootstrap

After the AKS cluster is up (via Terraform or `az` CLI), perform these one-time installs *before* deploying the app.

### 5.1 Namespaces

```bash
kubectl create namespace prod         --dry-run=client -o yaml | kubectl apply -f -
kubectl create namespace ingress-nginx --dry-run=client -o yaml | kubectl apply -f -
kubectl create namespace cert-manager  --dry-run=client -o yaml | kubectl apply -f -
kubectl create namespace monitoring    --dry-run=client -o yaml | kubectl apply -f -
```

### 5.2 StorageClass (`managed-csi`)

AKS already ships a built-in `managed-csi` StorageClass using `disk.csi.azure.com`, but we'll declare our own copy (with `WaitForFirstConsumer` + `Retain`) to mirror the old `ebs-sc` behavior. Full YAML lives in `k8s-azure/sc.yaml` (§7).

```bash
kubectl get sc                          # check built-ins
kubectl apply -f k8s-azure/sc.yaml      # creates "managed-csi-retain"
```

### 5.3 NGINX Ingress Controller (via Helm)

> ⚙️ We attach a **static public IP** (created by Terraform / az CLI in §3.9 / §4) to the ingress LoadBalancer so DNS records remain stable.

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# Get the static IP and its resource group
RG=rg-devsecops-prod
AKS=aks-devsecops-prod
NODE_RG=$(az aks show -g $RG -n $AKS --query nodeResourceGroup -o tsv)
INGRESS_IP=$(az network public-ip show -g $NODE_RG -n pip-aks-ingress --query ipAddress -o tsv)

helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --set controller.replicaCount=2 \
  --set controller.service.loadBalancerIP=$INGRESS_IP \
  --set controller.service.annotations."service\.beta\.kubernetes\.io/azure-load-balancer-resource-group"=$NODE_RG \
  --set controller.service.externalTrafficPolicy=Local
```

Verify:

```bash
kubectl get svc -n ingress-nginx
# EXTERNAL-IP should equal $INGRESS_IP
```

### 5.4 cert-manager + Let's Encrypt

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.15.0/cert-manager.yaml
kubectl -n cert-manager rollout status deploy/cert-manager-webhook --timeout=120s
```

Then apply the ClusterIssuer (kept almost identical to the AWS version — see `k8s-azure/ci.yaml` in §7):

```bash
kubectl apply -f k8s-azure/ci.yaml
```

### 5.5 Quick Smoke Test

```bash
kubectl get pods -A
kubectl get clusterissuer
kubectl get sc
```

You should see:
- `ingress-nginx-controller` running with an external IP
- `cert-manager`, `cert-manager-cainjector`, `cert-manager-webhook` running
- ClusterIssuer `letsencrypt-prod` with `READY=True` *(may take a minute on first sync)*


## 6. Container Registry (ACR) Workflow

### 6.1 Why ACR (vs Docker Hub)

| Concern | Docker Hub (public) | **ACR (chosen)** |
|---|---|---|
| Visibility            | Public by default | Private |
| Auth to AKS           | Needs `imagePullSecret` for private | Native via `AcrPull` role |
| Vulnerability scanning| Limited free tier | Microsoft Defender for Containers |
| Geo-replication       | ❌ | ✅ (Premium SKU) |
| Image signing         | Docker Content Trust | **Notary v2 + Notation** |
| Rate limits           | 100/200 anon pulls per 6 h | None within Azure |
| Audit logs            | Limited | Full integration with Log Analytics |

### 6.2 ACR Already Provisioned

If you used Terraform (§3) or the `az` quick-path (§4) you already have:
- ACR: `acrdevsecopsprodXXXXX` (login server: `acrdevsecopsprodXXXXX.azurecr.io`)
- AKS kubelet identity holds `AcrPull` on the registry → **no `imagePullSecret` needed in any manifest**.

Confirm the attachment:

```bash
az aks check-acr -g rg-devsecops-prod -n aks-devsecops-prod \
  --acr acrdevsecopsprodXXXXX.azurecr.io
```

Expected: `Your cluster can pull images from <acr>.azurecr.io!`

### 6.3 Image Naming Convention

| Component | Image | Example tag |
|---|---|---|
| Backend  | `${ACR_LOGIN}/backend`  | `acrdevsecopsprod12345.azurecr.io/backend:1.0.42` |
| Frontend | `${ACR_LOGIN}/frontend` | `acrdevsecopsprod12345.azurecr.io/frontend:1.0.42` |

We will use immutable tags (`$(Build.BuildId)` from Azure Pipelines) **plus** a moving `latest` tag for convenience.

### 6.4 Local Build & Push (for testing only)

```bash
ACR=acrdevsecopsprod12345              # your ACR name (no FQDN)
az acr login -n $ACR                    # uses your `az login` session

# Build & push backend
docker build -t $ACR.azurecr.io/backend:dev ./api
docker push  $ACR.azurecr.io/backend:dev

# Build & push frontend
docker build -t $ACR.azurecr.io/frontend:dev ./client
docker push  $ACR.azurecr.io/frontend:dev

# List images
az acr repository list -n $ACR -o table
az acr repository show-tags -n $ACR --repository backend -o table
```

### 6.5 Server-Side Build (no local Docker needed)

ACR Tasks can build in the cloud — useful from Azure Pipelines hosted agents:

```bash
az acr build -r $ACR -t backend:1.0.42  -f api/Dockerfile    ./api
az acr build -r $ACR -t frontend:1.0.42 -f client/Dockerfile ./client
```

### 6.6 Image Lifecycle & Retention

```bash
# Optional: ACR retention policy (Premium only) — delete untagged manifests after 7 days
az acr config retention update -r $ACR --status Enabled --days 7 --type UntaggedManifests
```

### 6.7 Vulnerability Scanning

When **Microsoft Defender for Containers** is on at the subscription level, ACR images are automatically scanned on push. Findings appear in:
- *Defender for Cloud → Recommendations → Container registries should have vulnerabilities resolved*
- `az security assessment list` (Defender API)

We integrate Trivy in the pipeline (§9) as a second layer for shift-left scanning before the image even reaches ACR.

### 6.8 Docker Hub Fallback (if ACR ever unavailable)

If you ever need to fall back to Docker Hub, the only changes are:
1. Replace `${ACR_LOGIN}/<image>` references in `k8s-azure/backend.yaml` and `frontend.yaml` with `<dockerhubuser>/<image>`.
2. Create a `regcred` secret in the `prod` namespace and reference it via `imagePullSecrets`:
   ```bash
   kubectl create secret docker-registry regcred -n prod \
     --docker-username=<user> --docker-password=<pat> \
     --docker-server=https://index.docker.io/v1/
   ```
3. Change the Pipelines Docker task to use a Docker Hub service connection.

> 🎯 Default path going forward: **ACR**.


## 7. Migrated Kubernetes Manifests (`k8s-azure/`)

All migrated manifests are committed under [`k8s-azure/`](./k8s-azure). Compared with the original `k8s-prod/`:

| File | Key changes vs `k8s-prod/` |
|---|---|
| `namespace.yaml` | **NEW** – explicit `prod` namespace creation. |
| `sc.yaml` | provisioner `ebs.csi.aws.com` → **`disk.csi.azure.com`**; SC name `ebs-sc` → **`managed-csi-retain`**; adds `allowVolumeExpansion`, `skuName=Premium_LRS`. |
| `mysql.yaml` | `storageClassName: ebs-sc` → **`managed-csi-retain`**; password placeholder strengthened; resource requests/limits added. |
| `backend.yaml` | Image `adijaiswal/backend:latest` → **`__ACR_LOGIN_SERVER__/backend:__IMAGE_TAG__`** (substituted in pipeline); adds `Secret` for `JWT_SECRET`, readiness/liveness probes, rolling update strategy, resource requests/limits. |
| `frontend.yaml` | Image `adijaiswal/frontend:latest` → **`__ACR_LOGIN_SERVER__/frontend:__IMAGE_TAG__`**; HTTP probes; resources. |
| `ingress.yaml` | Hostnames `adityajaiswal.com` → **`__APP_HOST__` / `__APP_HOST_WWW__`** placeholders; TLS secret renamed to `app-tls`. |
| `ci.yaml` | ClusterIssuer kept identical apart from `email` placeholder. |

### 7.1 Token Substitution Tokens

The pipeline (`azure-pipelines.yml`) replaces these tokens with real values from variable groups:

| Token | Source | Example |
|---|---|---|
| `__ACR_LOGIN_SERVER__` | Variable group / Terraform output | `acrdevsecopsprod12345.azurecr.io` |
| `__IMAGE_TAG__`        | `$(Build.BuildId)` or semver         | `20241015.4`, `1.0.42` |
| `__APP_HOST__`         | Variable group                        | `app.example.com` |
| `__APP_HOST_WWW__`     | Variable group (set equal to host if not used) | `www.app.example.com` |

### 7.2 Manual Apply Order (without pipeline)

```bash
# Substitute tokens locally (example using sed)
ACR_LOGIN=acrdevsecopsprod12345.azurecr.io
IMAGE_TAG=dev
APP_HOST=app.example.com
APP_HOST_WWW=www.app.example.com

for f in k8s-azure/backend.yaml k8s-azure/frontend.yaml k8s-azure/ingress.yaml; do
  sed -i.bak \
    -e "s|__ACR_LOGIN_SERVER__|$ACR_LOGIN|g" \
    -e "s|__IMAGE_TAG__|$IMAGE_TAG|g" \
    -e "s|__APP_HOST__|$APP_HOST|g" \
    -e "s|__APP_HOST_WWW__|$APP_HOST_WWW|g" "$f"
done

kubectl apply -f k8s-azure/namespace.yaml
kubectl apply -f k8s-azure/sc.yaml
kubectl apply -f k8s-azure/ci.yaml
kubectl apply -f k8s-azure/mysql.yaml
kubectl apply -f k8s-azure/backend.yaml
kubectl apply -f k8s-azure/frontend.yaml
kubectl apply -f k8s-azure/ingress.yaml

kubectl get pods,svc,ingress -n prod
```

> 💡 In §11 we replace plain K8s Secrets (`mysql-secret`, `backend-secret`) with **Azure Key Vault** values mounted via the **Secrets Store CSI Driver** — the application contract (env-var names) stays the same.


## 8. DNS & TLS

### 8.1 Two Patterns Supported

| Pattern | When | Pros | Cons |
|---|---|---|---|
| **A. Azure DNS** (managed in your subscription) | You want everything under one Azure tenant | Single pane of glass, IaC-friendly, fast updates | Domain registrar still external; need to delegate NS records |
| **B. External DNS** (e.g. Cloudflare, GoDaddy) | Your domain is already managed elsewhere | Zero new Azure costs | Manual record updates, two consoles |

Both end the same way: an **A record** pointing your hostname to the **Ingress static public IP**.

### 8.2 Pattern A — Azure DNS Setup

```bash
RG=rg-devsecops-prod
ZONE=yourdomain.com
APP_HOST=app.yourdomain.com
APP_HOST_WWW=www.app.yourdomain.com
NODE_RG=$(az aks show -g $RG -n aks-devsecops-prod --query nodeResourceGroup -o tsv)
INGRESS_IP=$(az network public-ip show -g $NODE_RG -n pip-aks-ingress --query ipAddress -o tsv)

# Create zone (or skip if Terraform already created it via dns_zone_name)
az network dns zone create -g $RG -n $ZONE

# A records to the ingress IP
az network dns record-set a add-record -g $RG -z $ZONE -n app     -a $INGRESS_IP
az network dns record-set a add-record -g $RG -z $ZONE -n www.app -a $INGRESS_IP

# Show the NS records to delegate at your registrar (GoDaddy, Namecheap, ...)
az network dns zone show -g $RG -n $ZONE --query nameServers -o tsv
```

Then, at your **domain registrar**, change the NS records for `yourdomain.com` to the four `ns1-XX.azure-dns.com` values shown above. Delegation typically propagates in 15 min – 2 h.

### 8.3 Pattern B — External DNS

Just create a plain A record at your provider:

```
Type   Name      Value             TTL
A      app       <INGRESS_IP>      300
A      www.app   <INGRESS_IP>      300
```

### 8.4 TLS via cert-manager + Let's Encrypt

cert-manager + the ClusterIssuer `letsencrypt-prod` (installed in §5.4 and §7) does the rest **automatically** once:
1. The Ingress exists with the correct host.
2. DNS resolves the host to the ingress IP (Let's Encrypt validates via HTTP-01).
3. Ports 80/443 are reachable from the internet.

Verification:

```bash
kubectl describe certificate -n prod
kubectl get certificate -n prod
# NAME      READY   SECRET   AGE
# app-tls   True    app-tls  2m
```

If `READY=False`, check:

```bash
kubectl describe certificaterequest -n prod
kubectl describe order             -n prod
kubectl describe challenge         -n prod
kubectl logs -n cert-manager deploy/cert-manager
```

Common causes:
- DNS hasn't propagated yet → wait and retry (`kubectl delete certificate app-tls -n prod` to force re-issue).
- Port 80 blocked → check Ingress controller service / NSG.
- Wrong host in `ingress.yaml` (must match `__APP_HOST__` after substitution).

### 8.5 Optional: Pre-flight HTTPS Test

```bash
curl -vk https://app.yourdomain.com/ | head
curl -v  https://app.yourdomain.com/api/health
```

You should see a valid Let's Encrypt certificate chain and the React app or `/api/health` response.

### 8.6 Renewal

cert-manager renews automatically ~30 days before expiry. No human action required as long as the cluster, Ingress, and DNS remain functional.


## 9. Azure Pipelines CI/CD

Full pipeline file: [`azure-pipelines.yml`](./azure-pipelines.yml). It replaces `Jenkinsfile_CICD` while keeping every DevSecOps gate.

### 9.1 Stage Map (Jenkins → Azure Pipelines)

| Jenkins Stage | Azure Pipelines Equivalent |
|---|---|
| `Git Checkout`              | implicit `checkout: self` |
| `Frontend Compilation` / `Backend Compilation` | `Validate` job → `node --check` syntax pass |
| `GitLeaks Scan`             | `Validate` job → `gitleaks detect` |
| `SonarQube + Quality Gate`  | `Validate` job → `SonarCloudPrepare` / `Analyze` / `Publish` (commented; uncomment when SonarCloud connection added) |
| `Trivy File System Scan`    | `Validate` job → `trivy fs` |
| `Docker build` + `tag` + `push` (backend/frontend) | `Build` stage → `Docker@2` task `buildAndPush` to **ACR** |
| `Trivy Image Scan`          | `Build` stage → `trivy image` (per image) |
| `Manual Approval`           | **Pipelines Environment** `prod-aks` with required Approvers/Checks |
| `K8s Deploy` (kubectl apply via Jenkins agent) | `DeployProd` stage → `KubernetesManifest@1` against the AKS service connection |
| `post.success` / `failure` Slack | inline `curl` to `$(SLACK_WEBHOOK_URL)` |

### 9.2 One-Time Setup in Azure DevOps

1. **Create Service Connections** (Project Settings → Service connections → *New*):
   - **ACR-Connection** → Type *Docker Registry* → Registry type *Azure Container Registry* → pick your subscription + ACR.
   - **AKS-Connection** → Type *Kubernetes* → Authentication *Azure Subscription* → pick subscription/cluster/namespace `prod`.
   - *(optional)* **SonarCloud-Connection** → install [SonarCloud extension](https://marketplace.visualstudio.com/items?itemName=SonarSource.sonarcloud) and authorize.

2. **Create Variable Group `aks-prod`** (Pipelines → Library → *+ Variable group*):

   | Name | Value | Secret? |
   |---|---|---|
   | `ACR_NAME`           | `acrdevsecopsprod12345`                         | no |
   | `ACR_LOGIN_SERVER`   | `acrdevsecopsprod12345.azurecr.io`              | no |
   | `AKS_RG`             | `rg-devsecops-prod`                              | no |
   | `AKS_NAME`           | `aks-devsecops-prod`                             | no |
   | `APP_HOST`           | `app.yourdomain.com`                             | no |
   | `APP_HOST_WWW`       | `www.app.yourdomain.com`                         | no |
   | `SLACK_WEBHOOK_URL`  | (your Slack incoming webhook URL)                | **yes** |
   | `MYSQL_ROOT_PASSWORD`| strong password (or link to Key Vault, §11)      | **yes** |
   | `JWT_SECRET`         | high-entropy string (or link to Key Vault, §11)  | **yes** |

   *Tip:* check the box **"Link secrets from an Azure key vault as variables"** to source `MYSQL_ROOT_PASSWORD` / `JWT_SECRET` from your Key Vault automatically.

3. **Create Environment `prod-aks`** (Pipelines → Environments → *New*):
   - Add an **Approvals and checks** → *Approvals* → set the required approver(s) — this is the equivalent of the Jenkins `input` step.
   - Optionally add *Branch control* (only `refs/heads/main`) and *Business hours* checks.

4. **Create the pipeline** (Pipelines → *New pipeline* → GitHub/Azure Repos → existing YAML → select `/azure-pipelines.yml`).

### 9.3 First Run Checklist

- [ ] Variable group `aks-prod` linked to pipeline
- [ ] Approvers configured on `prod-aks` environment
- [ ] AKS service connection has *Use cluster admin credentials* OFF (least privilege)
- [ ] First run triggers `Validate` → `Build` → wait for approval → `DeployProd`
- [ ] On success: `kubectl get pods -n prod` shows all Running

### 9.4 Pull-Request Builds

`pr:` trigger ensures the `Validate` + `Build` stages also run on PRs to `main`, gating merges on scan results. `DeployProd` is skipped on PRs by the `condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))`.

### 9.5 Differences vs Jenkins You'll Notice

| Aspect | Jenkins | Azure Pipelines |
|---|---|---|
| Agent management   | self-managed EC2 + tools install | Microsoft-hosted (`ubuntu-latest`) — zero maintenance |
| Credentials        | Jenkins credentials store        | Service connections + variable groups + Key Vault link |
| Approvals          | `input` step in pipeline         | **Environment approvals** (decoupled from YAML) |
| Notifications      | post-section + Slack plugin      | Inline curl or *Slack Notifications* marketplace extension |
| Pipeline as code   | Groovy `Jenkinsfile`             | YAML `azure-pipelines.yml` |
| RBAC               | folder/job ACLs                  | Project/Environment roles in Azure DevOps |


## 10. Monitoring Stack

We reuse the same Helm chart that powered the AWS environment — **`kube-prometheus-stack`** (Prometheus + Alertmanager + Grafana + node-exporter + kube-state-metrics) — but with an Azure-specific values file ([`Monitoring/values-azure.yaml`](./Monitoring/values-azure.yaml)) that swaps the storage class from `ebs-sc` to `managed-csi-retain`.

### 10.1 What the Stack Provides

| Component | Purpose | Exposure |
|---|---|---|
| **Prometheus**       | Time-series metrics scraping | ClusterIP (internal) |
| **Alertmanager**     | Routing alerts to Slack / email / Teams | ClusterIP (internal) |
| **Grafana**          | Dashboards & visualization | Ingress + TLS (or LB for quick demo) |
| **node-exporter**    | Per-node Linux metrics | DaemonSet |
| **kube-state-metrics** | K8s object metrics | Deployment |

### 10.2 Install via Helm

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f -

helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  -f Monitoring/values-azure.yaml \
  --version 62.6.0 \
  --wait --timeout 10m
```

Verify:

```bash
kubectl get pods -n monitoring
kubectl get pvc  -n monitoring     # Prometheus + Grafana + Alertmanager PVCs on managed-csi-retain
kubectl get svc  -n monitoring
```

You should see `monitoring-grafana`, `monitoring-kube-prometheus-prometheus`, and `monitoring-kube-prometheus-alertmanager` services.

### 10.3 Expose Grafana

**Quick / demo path** — keep `service.type: LoadBalancer` (default in `values-azure.yaml`):

```bash
kubectl get svc monitoring-grafana -n monitoring -o wide
# EXTERNAL-IP is auto-allocated from Azure Standard LB
```

Open `http://<EXTERNAL-IP>` → login with `admin / ChangeMe-Strong-P@ssw0rd!` (rotate immediately).

**Production path** — set Grafana to `ClusterIP` and put it behind the cluster Ingress with TLS:

1. In `Monitoring/values-azure.yaml`, change `grafana.service.type` from `LoadBalancer` to `ClusterIP`, then `helm upgrade`.
2. Create a DNS record (Pattern A or B from §8) for `grafana.yourdomain.com` pointing at the ingress IP.
3. Substitute the host and apply:
   ```bash
   MONITORING_HOST=grafana.yourdomain.com
   sed -e "s|__MONITORING_HOST__|$MONITORING_HOST|g" Monitoring/grafana-ingress.yaml \
     | kubectl apply -f -
   kubectl get certificate -n monitoring   # wait for grafana-tls READY=True
   ```
4. Browse `https://grafana.yourdomain.com`.

### 10.4 Useful Default Dashboards

The chart preloads dashboards under `Dashboards → Kubernetes`. Recommended bookmarks:

| Dashboard ID (grafana.com) | Title | Why |
|---|---|---|
| **315**   | Kubernetes cluster monitoring (via Prometheus) | Cluster-wide health |
| **1860**  | Node Exporter Full | Node CPU/mem/disk/network |
| **6417**  | Kubernetes Cluster (Prometheus) | Per-namespace usage |
| **13770** | Kubernetes ingress-nginx | Request latency & error rates |
| **11378** | Argo / cert-manager (optional) | Certificate expiry tracking |

Import via *+ → Import dashboard → enter ID*.

### 10.5 Slack Alerting from Alertmanager

Add (or `helm upgrade` with) this snippet appended to `Monitoring/values-azure.yaml`:

```yaml
alertmanager:
  config:
    global:
      resolve_timeout: 5m
    route:
      receiver: 'slack-prod'
      group_by: ['alertname', 'namespace']
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 3h
      routes:
        - matchers: [severity="critical"]
          receiver: 'slack-prod'
    receivers:
      - name: 'slack-prod'
        slack_configs:
          - api_url: 'https://hooks.slack.com/services/REPLACE/WITH/REAL-WEBHOOK'
            channel: '#prod-alerts'
            send_resolved: true
            title: '{{ .CommonLabels.alertname }} — {{ .CommonLabels.severity }}'
            text: |
              *Cluster:* aks-devsecops-prod
              *Namespace:* {{ .CommonLabels.namespace }}
              *Description:* {{ .CommonAnnotations.description }}
```

> 🔐 In production, source the webhook URL from Azure Key Vault rather than committing it.

### 10.6 (Optional) Azure Monitor Managed Prometheus + Container Insights

AKS already streams logs/metrics to Log Analytics (we enabled `oms_agent`/`monitoring` addon in §3.8 / §4). Two extra Azure-native options exist:

| Option | Command | When to use |
|---|---|---|
| **Container Insights** dashboards in Azure Portal | already enabled — open *AKS → Insights* | Out-of-the-box log/perf views with no extra cost beyond Log Analytics ingestion |
| **Azure Monitor managed Prometheus** | `az aks update -g $RG -n $AKS --enable-azure-monitor-metrics` | If you'd rather not self-manage Prometheus storage and want a fully managed scrape target consumable by Grafana |

You can run *both* the in-cluster Prometheus stack and the managed service — Grafana can be configured with two data sources.

### 10.7 Verification Smoke Test

```bash
# Prometheus targets up?
kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 &
curl -s localhost:9090/api/v1/targets | jq '.data.activeTargets[].health' | sort -u
# expect: "up"

# Grafana reachable?
curl -kI https://grafana.yourdomain.com/login    # 200 OK + Let's Encrypt cert
```

### 10.8 Tear-Down

```bash
helm uninstall monitoring -n monitoring
kubectl delete pvc -n monitoring --all      # only if you also want to drop persisted data
kubectl delete namespace monitoring
```


## 11. DevSecOps Hardening (Azure-Native)

This section turns the base AKS cluster from §3–§9 into a production-grade, defense-in-depth deployment using Azure-native primitives — without changing the application code.

### 11.1 Defense-in-Depth Layers

| Layer | Control | Implemented by |
|---|---|---|
| **Identity**         | No static creds in cluster; SA → MI federation     | `k8s-azure/serviceaccount.yaml` + AKS OIDC + `az identity federated-credential` |
| **Secrets**          | App secrets pulled from Azure Key Vault            | `k8s-azure/secretproviderclass.yaml` + Secrets Store CSI Driver |
| **Network**          | Default-deny + per-tier east-west allows           | `k8s-azure/networkpolicy.yaml` (Calico enforcement) |
| **Availability**     | Voluntary-disruption protection                    | `k8s-azure/pdb.yaml` |
| **Elasticity**       | Auto-scale on load                                 | `k8s-azure/hpa.yaml` (CPU-based v2 HPAs) |
| **Image supply chain** | Private registry, scanned + signed images        | ACR + Defender + Notary v2 (§11.8) |
| **Runtime threat detection** | Behavior-based detection                     | Microsoft Defender for Containers (§11.6) |
| **Admission**        | Policy-as-code on what can run                     | Azure Policy add-on for AKS (§11.7) |
| **Audit**            | Cluster + Azure control-plane logs                 | Diagnostic Settings → Log Analytics (§11.9) |
| **Cluster benchmark**| CIS / NSA compliance scoring                       | `trivy k8s` (§11.10) |

### 11.2 Workload Identity (replaces AWS IRSA)

**One-time identity + federation setup** — run *once* per workload identity you need (we use a single `id-aks-backend` shared by the backend SA and CSI driver):

```bash
RG=rg-devsecops-prod
AKS=aks-devsecops-prod
IDENTITY=id-aks-backend
NAMESPACE=prod
SA=backend-sa

# 1. Create the user-assigned managed identity
az identity create -g $RG -n $IDENTITY -l eastus
CLIENT_ID=$(az identity show -g $RG -n $IDENTITY --query clientId  -o tsv)
PRINC_ID=$( az identity show -g $RG -n $IDENTITY --query principalId -o tsv)
TENANT_ID=$(az account show --query tenantId -o tsv)

# 2. Federate the K8s ServiceAccount with the managed identity
OIDC_ISSUER=$(az aks show -g $RG -n $AKS --query oidcIssuerProfile.issuerUrl -o tsv)
az identity federated-credential create \
  --name fic-backend \
  --identity-name $IDENTITY \
  --resource-group  $RG \
  --issuer          "$OIDC_ISSUER" \
  --subject         "system:serviceaccount:${NAMESPACE}:${SA}" \
  --audience        api://AzureADTokenExchange

# Repeat for mysql-sa if you also want MySQL pods to mount KV secrets directly:
az identity federated-credential create \
  --name fic-mysql \
  --identity-name $IDENTITY \
  --resource-group  $RG \
  --issuer          "$OIDC_ISSUER" \
  --subject         "system:serviceaccount:${NAMESPACE}:mysql-sa" \
  --audience        api://AzureADTokenExchange

echo "CLIENT_ID=$CLIENT_ID"
echo "TENANT_ID=$TENANT_ID"
```

**Apply the ServiceAccounts** — `k8s-azure/serviceaccount.yaml` carries the `azure.workload.identity/client-id` annotation and the `azure.workload.identity/use: "true"` label. Substitute `__WORKLOAD_IDENTITY_CLIENT_ID__`:

```bash
sed "s|__WORKLOAD_IDENTITY_CLIENT_ID__|$CLIENT_ID|g" k8s-azure/serviceaccount.yaml \
  | kubectl apply -f -

kubectl get sa -n prod backend-sa -o yaml | grep -A1 azure.workload.identity
```

**Wire the Pod to the SA** — in `k8s-azure/backend.yaml` make sure the Deployment spec has:

```yaml
spec:
  template:
    metadata:
      labels:
        azure.workload.identity/use: "true"   # required for the mutating webhook
    spec:
      serviceAccountName: backend-sa
```

**Verify** the projected token mount inside the pod:

```bash
kubectl -n prod exec deploy/backend -- ls -la /var/run/secrets/azure/tokens
# you should see "azure-identity-token" (JWT issued by AKS, used to exchange for an AAD token)
```

### 11.3 Azure Key Vault + Secrets Store CSI Driver

**Goal:** the application keeps reading `MYSQL_ROOT_PASSWORD` / `JWT_SECRET` from env vars exactly as before, but the source of truth becomes **Azure Key Vault** instead of a plain K8s `Secret` checked into Git.

**Step 1 — Enable the CSI add-on on AKS:**

```bash
az aks enable-addons --addons azure-keyvault-secrets-provider \
  -g rg-devsecops-prod -n aks-devsecops-prod
kubectl get pods -n kube-system -l app=secrets-store-csi-driver
```

**Step 2 — Create the Key Vault and populate secrets:**

```bash
KV=kv-devsecops-$RANDOM        # globally unique, ≤24 chars
RG=rg-devsecops-prod

az keyvault create -g $RG -n $KV -l eastus \
  --enable-rbac-authorization true

az keyvault secret set --vault-name $KV --name mysql-root-password \
  --value "$(openssl rand -base64 24)"
az keyvault secret set --vault-name $KV --name jwt-secret \
  --value "$(openssl rand -base64 48)"
```

**Step 3 — Grant the managed identity read-only access** (RBAC mode):

```bash
KV_SCOPE=$(az keyvault show -n $KV --query id -o tsv)
az role assignment create \
  --assignee-object-id $PRINC_ID --assignee-principal-type ServicePrincipal \
  --role "Key Vault Secrets User" \
  --scope $KV_SCOPE
```

**Step 4 — Apply the SecretProviderClass:**

```bash
sed -e "s|__WORKLOAD_IDENTITY_CLIENT_ID__|$CLIENT_ID|g" \
    -e "s|__KEYVAULT_NAME__|$KV|g" \
    -e "s|__TENANT_ID__|$TENANT_ID|g" \
    k8s-azure/secretproviderclass.yaml | kubectl apply -f -
```

This object (a) exposes the KV secrets at `/mnt/secrets-store/` and (b) via `secretObjects` syncs them into K8s Secrets `mysql-secret` / `backend-secret` so existing `secretKeyRef` env vars keep working unchanged.

**Step 5 — Mount the volume in the Pod spec** (`backend.yaml`, `mysql.yaml`):

```yaml
volumes:
  - name: secrets-store-inline
    csi:
      driver: secrets-store.csi.k8s.io
      readOnly: true
      volumeAttributes:
        secretProviderClass: kv-app-secrets
containers:
  - name: backend
    volumeMounts:
      - name: secrets-store-inline
        mountPath: "/mnt/secrets-store"
        readOnly: true
```

> ⚠️ The synced K8s Secret only exists *while* a pod mounts the SPC. Removing all pods garbage-collects the Secret.

**Step 6 — Verify + rotate:**

```bash
kubectl get secret -n prod mysql-secret backend-secret
kubectl exec -n prod deploy/backend -- printenv | grep -E 'JWT_SECRET|MYSQL_ROOT_PASSWORD'

# Rotation
az keyvault secret set --vault-name $KV --name jwt-secret --value "$(openssl rand -base64 48)"
kubectl rollout restart deploy/backend -n prod
```

### 11.4 Network Policies (Calico)

The Terraform `aks.tf` sets `network_profile.network_policy = "calico"` — required because **you cannot change the network policy plugin after cluster creation**.

`k8s-azure/networkpolicy.yaml` enforces:

```
internet → ingress-nginx ──► frontend(:80) ──► backend(:5000) ──► mysql(:3306)
                                       └─────────► DNS (kube-system:53)
```

| Policy name | What it does |
|---|---|
| `default-deny-all`   | All pods in `prod` reject any ingress/egress not explicitly allowed below |
| `allow-dns-egress`   | All pods may reach `kube-system` UDP/TCP 53 (CoreDNS) |
| `frontend-policy`    | Ingress only from `ingress-nginx` ns on TCP 80; egress only to `app=backend` on TCP 5000 |
| `backend-policy`     | Ingress from `frontend` pods + `ingress-nginx` ns on TCP 5000; egress to `app=mysql` on TCP 3306 and to anywhere on TCP 443 (Key Vault, AAD) |
| `mysql-policy`       | Ingress only from `app=backend` on TCP 3306; **no egress** (except DNS) |

```bash
kubectl apply -f k8s-azure/networkpolicy.yaml
kubectl get networkpolicy -n prod

# Test enforcement
kubectl exec -n prod deploy/frontend -- sh -c "timeout 5 nc -zv mysql-svc 3306; echo exit=$?"   # MUST fail
kubectl exec -n prod deploy/backend  -- sh -c "timeout 5 nc -zv mysql-svc 3306; echo exit=$?"   # MUST succeed
```

### 11.5 PodDisruptionBudgets & HorizontalPodAutoscalers

`k8s-azure/pdb.yaml`:

| Workload | `minAvailable` |
|---|---|
| `frontend` Deployment | 2 |
| `backend`  Deployment | 2 |
| `mysql`    StatefulSet | 1 |

`k8s-azure/hpa.yaml` (autoscaling/v2):

| HPA | min → max | CPU target |
|---|---|---|
| `frontend-hpa` | 3 → 6 | 70 % |
| `backend-hpa`  | 3 → 8 | 65 % |

```bash
kubectl apply -f k8s-azure/pdb.yaml k8s-azure/hpa.yaml
kubectl get pdb,hpa -n prod
kubectl top pods    -n prod      # needs resources.requests.cpu set on containers
```

### 11.6 Microsoft Defender for Containers

```bash
az security pricing create -n Containers         --tier Standard
az security pricing create -n ContainerRegistry  --tier Standard

az aks update -g rg-devsecops-prod -n aks-devsecops-prod --enable-defender \
  --defender-config workspace-resource-id=$(az monitor log-analytics workspace show -g rg-devsecops-prod -n log-devsecops-prod --query id -o tsv)

# View findings
az security assessment list \
  --query "[?contains(resourceDetails.id,'aks-devsecops-prod')].[displayName,status.code]" -o table
```

Brings agentless ACR image scanning, runtime threat detection on AKS, and CIS-aligned recommendations into the Defender for Cloud blade.

### 11.7 Azure Policy for AKS

Already enabled in `aks.tf` (`azure_policy_enabled = true`). Assign the built-in initiative **"Kubernetes cluster pod security restricted standards for Linux-based workloads"**:

```bash
SCOPE=$(az aks show -g rg-devsecops-prod -n aks-devsecops-prod --query id -o tsv)
az policy assignment create \
  --name k8s-restricted-prod \
  --policy-set-definition "/providers/Microsoft.Authorization/policySetDefinitions/42b8ef37-b724-4e24-bbc8-7a7708edfe00" \
  --scope $SCOPE \
  --enforcement-mode DoNotEnforce      # audit first; flip to Default after 1 week of clean reports
```

Enforces (when in `Default`): no privileged containers, no host networking/PID/IPC, non-root + read-only FS where possible, AppArmor/seccomp, allow-listed registries.

```bash
kubectl get constraints
kubectl get constrainttemplates
```

### 11.8 Image Signing with Notary v2 / Notation

**Why:** prove that any image deployed to AKS was built by *your* pipeline and hasn't been tampered with after push.

```bash
# 1. Install Notation CLI on the pipeline agent
curl -Lo notation.tar.gz https://github.com/notaryproject/notation/releases/download/v1.1.1/notation_1.1.1_linux_amd64.tar.gz
tar -xzf notation.tar.gz notation && sudo mv notation /usr/local/bin/
notation plugin install --file <path>/notation-azure-kv_*.tar.gz

# 2. Create a signing cert in Key Vault (once)
az keyvault certificate create --vault-name $KV --name acr-signing-key \
  --policy "$(az keyvault certificate get-default-policy)"
CERT_ID=$(az keyvault certificate show -n acr-signing-key --vault-name $KV --query id -o tsv)

# 3. Sign in the pipeline (after image push)
IMAGE=$ACR_LOGIN/backend:$(Build.BuildId)
notation key add --plugin azure-kv --id $CERT_ID --default azure-kv-signer
notation sign --signature-format cose $IMAGE
notation ls $IMAGE
```

**Enforce on AKS** with Ratify + Gatekeeper:

```bash
helm repo add ratify https://deislabs.github.io/ratify
helm install ratify ratify/ratify -n gatekeeper-system \
  --set-file notationCerts[0]=./acr-signing-key.crt
```

A shipped Gatekeeper `ConstraintTemplate` + `Constraint` then rejects any pod whose image lacks a valid signature from `acr-signing-key`. Roll out gradually: `enforcementAction: warn` → `deny`.

### 11.9 Audit & Logging (Diagnostic Settings)

```bash
RG=rg-devsecops-prod
AKS_ID=$(az aks show -g $RG -n aks-devsecops-prod --query id -o tsv)
ACR_ID=$(az acr show -g $RG -n acrdevsecopsprod12345 --query id -o tsv)
KV_ID=$( az keyvault show -n kv-devsecops-12345 --query id -o tsv)
LAW_ID=$(az monitor log-analytics workspace show -g $RG -n log-devsecops-prod --query id -o tsv)

az monitor diagnostic-settings create --name aks-diag --resource $AKS_ID --workspace $LAW_ID \
  --logs '[{"category":"kube-audit","enabled":true},{"category":"kube-audit-admin","enabled":true},
           {"category":"kube-apiserver","enabled":true},{"category":"kube-controller-manager","enabled":true},
           {"category":"kube-scheduler","enabled":true},{"category":"cluster-autoscaler","enabled":true},
           {"category":"guard","enabled":true}]' \
  --metrics '[{"category":"AllMetrics","enabled":true}]'

az monitor diagnostic-settings create --name acr-diag --resource $ACR_ID --workspace $LAW_ID \
  --logs '[{"category":"ContainerRegistryRepositoryEvents","enabled":true},
           {"category":"ContainerRegistryLoginEvents","enabled":true}]'

az monitor diagnostic-settings create --name kv-diag  --resource $KV_ID  --workspace $LAW_ID \
  --logs '[{"category":"AuditEvent","enabled":true},{"category":"AzurePolicyEvaluationDetails","enabled":true}]'
```

**Sample KQL** (Log Analytics):

```kql
// Who exec'd into a prod pod in the last 24 h?
AzureDiagnostics
| where Category == "kube-audit"
| where parse_json(log_s).verb == "create"
| where parse_json(log_s).objectRef.resource == "pods/exec"
| where parse_json(log_s).objectRef.namespace == "prod"
| project TimeGenerated, user=parse_json(log_s).user.username

// Key Vault access by anything other than our managed identity
AzureDiagnostics
| where ResourceType == "VAULTS" and OperationName == "SecretGet"
| where identity_claim_oid_g != "<your-managed-identity-principalId>"
```

Pin as Saved Queries + create Alert Rules that fire into Slack via an Action Group.

### 11.10 CIS / Trivy K8s Benchmark

```bash
trivy k8s --report summary cluster
trivy k8s --report all --severity HIGH,CRITICAL --namespace prod cluster
trivy k8s --compliance k8s-cis cluster
trivy k8s --compliance k8s-nsa cluster
```

Add a non-blocking step to `azure-pipelines.yml`:

```yaml
- bash: |
    curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sudo sh -s -- -b /usr/local/bin
    trivy k8s --compliance k8s-cis --severity HIGH,CRITICAL --report summary cluster \
      --format table --output trivy-k8s-cis.txt || true
  displayName: 'Trivy K8s CIS benchmark'
- publish: trivy-k8s-cis.txt
  artifact: trivy-k8s-report
```

Combined with `trivy fs` (shift-left) and `trivy image` (build-time) from §9, you have coverage at all three stages.

### 11.11 Hardening Checklist (use as a PR / release gate)

- [ ] **Cluster:** `network_policy=calico`, `oidc_issuer_enabled=true`, `workload_identity_enabled=true`, `azure_policy_enabled=true`.
- [ ] **ACR:** `admin_enabled=false`; AKS kubelet identity holds **AcrPull** only.
- [ ] **Workload Identity:** `id-aks-backend` exists with federated credential for `system:serviceaccount:prod:backend-sa`.
- [ ] **Key Vault:** RBAC mode on; managed identity has only **Key Vault Secrets User**; `mysql-root-password` & `jwt-secret` populated.
- [ ] **Secrets Store CSI driver** add-on enabled with `--enable-secret-rotation`.
- [ ] **NetworkPolicies** applied: default-deny + DNS + per-tier. East-west test passes (§11.4).
- [ ] **PDBs** in place for frontend/backend/mysql.
- [ ] **HPAs** show actual CPU `TARGETS` (not `<unknown>`).
- [ ] **Defender for Containers** plan = Standard; 0 unresolved *Critical* findings.
- [ ] **Azure Policy** initiative `k8s-restricted-prod` assigned, in `Default` enforcement mode after audit week.
- [ ] **Image signing:** every image in ACR has a Notation signature; Ratify in at least `warn` mode (target: `deny`).
- [ ] **Diagnostic Settings:** AKS, ACR, Key Vault all stream to Log Analytics; retention ≥ 30 days.
- [ ] **Trivy** FS / image / k8s scans all green.
- [ ] **Pipeline approvals:** `prod-aks` environment requires at least one human approver.
- [ ] **Backups:** automated `mysqldump` cron / Azure Backup vault configured.
- [ ] **Runbook (§13.4)** rehearsed at least once in the last 90 days.


## 12. Cost Estimate

> All prices are **rough USD/month list prices** for region `eastus` (Pay-as-you-go) at the time of writing. Always re-verify with the [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/) before committing to a budget.

### 12.1 Default Production Footprint (≈ $220 / month)

Baseline = what Part 1 §3 / §4 provisions out-of-the-box: 2-node AKS, Standard ACR, Standard LB, Premium_LRS disks, Log Analytics, 1 static public IP.

| # | Resource | SKU / Size | Qty | Unit price | **Monthly** |
|---|---|---|---:|---:|---:|
| 1 | AKS control plane                  | Free tier                                | 1   | $0.00          | **$0**   |
| 2 | AKS worker nodes                   | `Standard_DS2_v2` (2 vCPU, 7 GiB)        | 2   | ~$70 / node    | **$140** |
| 3 | Managed OS disks (nodes)           | `Premium_SSD` 128 GiB                    | 2   | ~$19 / disk    | **$38**  |
| 4 | App + monitoring data disks        | `Premium_LRS` (5 + 20 + 10 + 5 = 40 GiB) | 1   | ~$0.17 / GiB   | **$7**   |
| 5 | Standard Load Balancer             | 1 rule + data processed                  | 1   | base + usage   | **$22**  |
| 6 | Static Public IP                   | Standard, static                         | 1   | ~$3.65         | **$4**   |
| 7 | Azure Container Registry           | **Standard** SKU                         | 1   | $20 flat       | **$20**  |
| 8 | Log Analytics Workspace            | Pay-as-you-go, ~3 GiB / day ingest       | 1   | ~$2.76 / GiB   | **$25**  |
| 9 | Azure DNS public zone              | 1 zone + ~1M queries                     | 1   | $0.50 + usage  | **$1**   |
| 10| Azure Key Vault                    | Standard, low op count                   | 1   | ~$0.03 / 10k op| **<$1**  |
| 11| Outbound data transfer             | ~50 GiB egress                           | —   | $0.087 / GiB   | **$5**   |
| 12| Backups / snapshots (optional)     | manual `mysqldump` to Blob               | —   | $0.02 / GiB    | **~$1**  |
|   |                                    |                                          |     | **TOTAL**      | **≈ $263** |

> Adding **Microsoft Defender for Containers** at $7 / vCPU / month would add ~$28 (4 vCPU). Including everything: **≈ $290 / mo**.

### 12.2 Sandbox / Free-tier Path (≈ $50 / month)

Drop everything optional, shrink the cluster:

| Change | Saving |
|---|---|
| 1× `Standard_B2s` (2 vCPU burstable) instead of 2× DS2_v2 | −$110 |
| `Standard_LRS` disks instead of `Premium_LRS`             | −$15  |
| Disable Defender for Containers                           | −$28  |
| Disable Log Analytics ingest (rely only on `kubectl logs`)| −$25  |
| Use ACR **Basic** SKU                                     | −$15  |
| Use NodePort or `kubectl port-forward` instead of static LB IP | −$22 |
| **Total saving**                                          | **≈ −$215** |
| **Net cost**                                              | **≈ $50 / mo** |

Good enough for personal demos and CI smoke tests. **Not** production-suitable (no HA, no audit logs, no scanning).

### 12.3 Optimization Levers for Production

| Lever | Effort | Typical saving |
|---|---|---|
| **Spot node pool** for stateless workloads (`frontend`, `backend`) | low — add a second pool with `--priority Spot --eviction-policy Delete` | 60–90 % off node cost |
| **B-series burstable VMs** for dev/test                            | trivial | 30–60 % |
| **Log Analytics daily cap** (e.g. 1 GiB/day)                       | trivial — `az monitor log-analytics workspace update --daily-quota-gb 1` | $20–60 |
| **ACR retention policy** (delete untagged after 7 d)               | trivial — see §6.6 of Plan_Azure.md | a few $ |
| **AKS cluster stop/start** outside business hours                  | scheduled Azure Automation | ~70 % off nodes when off |
| **Reserved Instances / Savings Plan** (1- or 3-year)               | finance approval | 30–65 % off VM rate |
| **Cluster Autoscaler** (`min=1 max=4`)                             | medium — add `--enable-cluster-autoscaler --min-count 1 --max-count 4` | scales to actual load |
| **Right-size disks**: shrink Prometheus retention from 15 d → 7 d  | low | a few $ |

### 12.4 Verification & Tracking

```bash
# Cost so far this month, grouped by resource group
az consumption usage list --top 200 \
  --query "[?contains(instanceId,'rg-devsecops-prod')].[date,pretaxCost,meterName]" \
  -o table

# Pin a Cost Management view scoped to the RG
az portal dashboard create ...           # or use the Portal: Cost Management → Cost analysis → Scope: rg-devsecops-prod
```

Set a **Budget + Alert** so you don't get surprised:

```bash
az consumption budget create \
  --budget-name bgt-devsecops-prod \
  --amount 300 --time-grain Monthly \
  --start-date $(date +%Y-%m-01) --end-date 2099-12-31 \
  --resource-group rg-devsecops-prod \
  --notifications enabled=true threshold=80 contactEmails="you@example.com" operator=GreaterThan
```

> 💡 **Rule of thumb**: this 3-tier stack costs roughly the same as a single `t3.medium`-class EKS cluster on AWS once you add ALB + ECR + CloudWatch. The biggest single line item on either cloud is the worker nodes — pick VM size deliberately.

## 13. Verification & Rollback Checklist

A repeatable checklist to run **after every deploy** (manual or pipeline-driven) and a clear rollback playbook for when something does go wrong.

### 13.1 Smoke-Test Commands (run in this order)

```bash
# --- Cluster level ----------------------------------------------------------
kubectl get nodes -o wide                          # all nodes Ready, correct K8s version
kubectl get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded
# ^ should print nothing — i.e. zero pods stuck in CrashLoopBackOff / Pending / Error

# --- Namespace: prod --------------------------------------------------------
kubectl get pods,svc,ingress -n prod
kubectl get pvc -n prod                            # mysql-pvc Bound on managed-csi-retain
kubectl rollout status deploy/frontend -n prod --timeout=120s
kubectl rollout status deploy/backend  -n prod --timeout=120s
kubectl rollout status statefulset/mysql -n prod --timeout=180s

# --- TLS / Ingress ----------------------------------------------------------
kubectl get certificate -n prod                    # app-tls READY=True
curl -sI https://app.yourdomain.com/        | head -1   # HTTP/2 200
curl -s  https://app.yourdomain.com/api/health           # {"status":"ok"} or similar

# --- Monitoring -------------------------------------------------------------
kubectl get pods -n monitoring
curl -kI https://grafana.yourdomain.com/login            # HTTP/2 200

# --- Ingress controller ----------------------------------------------------
kubectl get svc -n ingress-nginx ingress-nginx-controller \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
# Must equal $INGRESS_IP (static public IP)
```

### 13.2 End-to-End Functional Test

This proves the **Key Vault → CSI driver → backend env-var → JWT** path actually works:

1. Browse `https://app.yourdomain.com` → React UI loads, TLS valid.
2. **Register** a new user → 201 Created.
3. **Login** with the same user → receive a `token` (JWT).
4. Call a protected endpoint, e.g.
   ```bash
   curl -sH "Authorization: Bearer $TOKEN" https://app.yourdomain.com/api/me
   ```
   → 200 with the user's profile (confirms `JWT_SECRET` is correctly mounted).
5. Trigger a DB write (create a record) → 201, then read it back → 200 (confirms `MYSQL_ROOT_PASSWORD` mounted and MySQL reachable across NetworkPolicies).
6. Tail logs while testing:
   ```bash
   kubectl logs -l app=backend  -n prod --tail=200 -f
   kubectl logs -l app=frontend -n prod --tail=200 -f
   ```
   No `ECONNREFUSED`, no `Access denied for user`, no panic.

### 13.3 Failure-Injection Drills

Run these in a controlled window — they prove HPAs, PDBs, probes, and the rollout strategy actually work.

| Drill | Command | Expected behavior |
|---|---|---|
| Kill a backend pod         | `kubectl delete pod -n prod -l app=backend --field-selector=status.phase=Running -o name \| head -1 \| xargs kubectl delete -n prod` | New pod scheduled within seconds; zero requests fail (probes + service abstraction) |
| Drain a node               | `kubectl cordon <node>` then `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data` | PDBs prevent both frontend/backend replicas from going below 2; MySQL is restarted on another node |
| Burn CPU                   | `kubectl run -n prod stress --image=polinux/stress -- stress --cpu 2 --timeout 300s` and pin it via `nodeSelector` | HPA scales `backend` / `frontend` toward maxReplicas within ~1 min |
| Block egress to MySQL      | temporarily `kubectl delete networkpolicy backend-policy -n prod` after replacing with deny-all | Backend should fail to connect → app surfaces 500 → restore the policy |
| Delete the cert            | `kubectl delete certificate app-tls -n prod`                                                          | cert-manager re-issues automatically within ~2 min, `READY=True` again |

### 13.4 Rollback Playbook

| Scope | When to use | Command |
|---|---|---|
| **Image rollback** (most common) | Bad app build deployed | `kubectl rollout undo deploy/backend -n prod` <br> `kubectl rollout undo deploy/frontend -n prod` |
| **Targeted revision rollback**   | Roll back N versions   | `kubectl rollout history deploy/backend -n prod` <br> `kubectl rollout undo deploy/backend -n prod --to-revision=<N>` |
| **Manifest rollback**            | Bad YAML / config map  | Re-run the Azure Pipeline against the previous Git tag (Pipelines → *Run pipeline* → pick commit) |
| **Infra rollback**               | Bad Terraform change   | `git revert <commit>` then `cd terraform && terraform plan && terraform apply` |
| **Nuclear: rebuild RG**          | Cluster corrupted      | `az group delete -n rg-devsecops-prod --yes` then re-apply Terraform; DNS A-record can stay if static PIP name is reused |
| **Data rollback**                | Bad migration / drop   | Restore latest `mysqldump`: <br> `kubectl exec -n prod mysql-0 -- sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" appdb < /backup/dump-YYYYMMDD.sql'` |
| **DNS fast-cut-back to AWS**     | AKS unusable, EKS still alive | At the registrar / Azure DNS, change A-record to the old AWS NLB IP (TTL 300 → propagates fast) |

> 🧪 **Best practice:** practice each scenario at least once in a *non-prod* namespace before you actually need it.

### 13.5 Cutover Plan: AWS EKS → AKS

For zero (or near-zero) downtime when migrating live traffic:

1. **T-7 days** — Drop DNS TTL to 60 s on `app.yourdomain.com` (so propagation later is minutes, not hours).
2. **T-3 days** — Stand up AKS in parallel with full pipeline (this plan). Run smoke + E2E tests (§13.1, §13.2).
3. **T-1 day** — Take a final `mysqldump` from EKS MySQL, restore into AKS MySQL. Re-test §13.2.
4. **T-0 (cutover window)** —
   - Put EKS into **read-only mode** (scale frontend to 0 or enable maintenance banner).
   - Take a final delta `mysqldump`, import into AKS.
   - Flip DNS A-record from `<AWS-NLB-IP>` → `<AKS-INGRESS-IP>`.
   - Watch Grafana + Alertmanager for 30 min.
5. **T+24 h** — If healthy, raise DNS TTL back to 300 s; leave EKS running but cordoned.
6. **T+7 d** — Tear down EKS (`eksctl delete cluster`, drop ECR repos, remove Route 53 records).

### 13.6 Sign-Off Checklist

Before declaring the migration complete, all of these must be checked off:

- [ ] All pods in `prod`, `monitoring`, `ingress-nginx`, `cert-manager` are `Running`.
- [ ] `kubectl get certificate -A` shows every cert `READY=True`.
- [ ] `https://app.yourdomain.com` and `https://www.app.yourdomain.com` both return 200 with a valid Let's Encrypt cert.
- [ ] Login / register / protected-route flow works end-to-end (§13.2).
- [ ] Grafana shows scraped metrics from all nodes & app pods.
- [ ] Alertmanager test alert fires into Slack `#prod-alerts`.
- [ ] Azure Pipelines `Validate` → `Build` → `DeployProd` green on `main` and on a PR.
- [ ] Defender for Containers shows 0 *Critical* findings (or all triaged).
- [ ] Budget alert (§12.4) is configured.
- [ ] Runbook (§13.4) reviewed by at least one other engineer.
- [ ] DNS TTL returned to its normal value.
- [ ] AWS EKS scheduled for decommission with a clear date.

## 14. Appendix & Troubleshooting

### 14.1 Common Errors & Fixes

| Symptom | Likely cause | Fix |
|---|---|---|
| `ImagePullBackOff` on backend/frontend pods, error `unauthorized: authentication required` | AKS kubelet identity doesn't have `AcrPull` on the ACR | `az aks update -g $RG -n $AKS --attach-acr $ACR` |
| `ImagePullBackOff`, error `manifest unknown` | Pipeline pushed a different tag than the manifest expects | Check `__IMAGE_TAG__` substitution in `backend.yaml` / `frontend.yaml`; re-run the pipeline |
| Pod `Pending` forever, event `failed to provision volume` | StorageClass typo or `managed-csi-retain` not applied | `kubectl get sc` and re-apply `k8s-azure/sc.yaml`; check the PVC's `storageClassName` |
| Pod `Pending`, event `0/2 nodes are available: 2 Insufficient cpu` | Cluster is too small for `requests` | Scale node pool: `az aks scale -g $RG -n $AKS --node-count 3 --nodepool-name system` or add an HPA-friendly pool |
| `certificate app-tls READY=False` for > 5 min | DNS not yet propagated, or port 80 blocked | `dig app.yourdomain.com +short` must return `$INGRESS_IP`; `kubectl describe challenge -n prod` shows HTTP-01 reason |
| cert-manager `acme: failed to perform http-01 challenge ... 404` | Ingress doesn't have a rule for the host, or ingressClassName mismatch | Ensure `spec.ingressClassName: nginx` and the host matches the challenge |
| Frontend loads but `/api/*` returns 502 | Backend Service / pod down, or NetworkPolicy blocking | `kubectl get endpoints backend-svc -n prod` (must have IPs); inspect `k8s-azure/networkpolicy.yaml` |
| `MountVolume.SetUp failed for volume "secrets-store01-inline"` | SecretProviderClass workload-identity audience wrong, or RBAC on Key Vault missing | Verify federated credential subject = `system:serviceaccount:prod:backend-sa`; grant identity `get,list` on the Key Vault |
| `kubectl` from pipeline → `Error from server (Forbidden)` | AKS service connection scoped to wrong namespace / lacks RBAC | Recreate Service Connection scoped to `prod` namespace; or add a `RoleBinding` for the SC's SA |
| AKS node `NotReady`, kubelet log shows IMDS errors | VNet NSG blocking outbound to `169.254.169.254` | Remove deny rules in the AKS subnet NSG; managed identity needs IMDS |
| `Helm install` fails with `cannot patch ... field is immutable` | Re-installing into an existing release with changed labels | `helm uninstall <release>` first, then re-install |
| Grafana login fails — *Invalid username or password* | adminPassword in `values-azure.yaml` rotated; chart cached old secret | `kubectl delete secret monitoring-grafana -n monitoring` then `helm upgrade` |
| `Calico` policies not enforced | Cluster was created with `--network-policy=none` or `azure` instead of `calico` | Re-create cluster (network policy cannot be changed in-place) |

### 14.2 Handy One-Liners

```bash
# --- Azure / AKS ------------------------------------------------------------
az aks get-credentials -g rg-devsecops-prod -n aks-devsecops-prod --overwrite-existing
az aks show            -g rg-devsecops-prod -n aks-devsecops-prod -o table
az aks nodepool list   -g rg-devsecops-prod --cluster-name aks-devsecops-prod -o table
az aks check-acr       -g rg-devsecops-prod -n aks-devsecops-prod --acr <acr>.azurecr.io
az aks get-upgrades    -g rg-devsecops-prod -n aks-devsecops-prod -o table

# --- ACR --------------------------------------------------------------------
az acr login                -n <acr>
az acr repository list      -n <acr> -o table
az acr repository show-tags -n <acr> --repository backend -o table
az acr task logs            -n <acr> --run-id <id>

# --- Kubernetes events / logs ----------------------------------------------
kubectl get events -A --sort-by=.lastTimestamp | tail -40
kubectl logs -n prod -l app=backend  --tail=200 --since=10m
kubectl logs -n prod -l app=mysql    --tail=200 -c mysql
kubectl describe pod <pod> -n prod                 # for failed pod root cause
kubectl get pods -n prod -o wide --watch

# --- Port-forwards (no public exposure needed) -----------------------------
kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-prometheus  9090:9090
kubectl -n monitoring port-forward svc/monitoring-grafana                     3000:80
kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-alertmanager 9093:9093
kubectl -n prod        port-forward svc/backend-svc                            5000:5000

# --- Quick "everything ok?" snapshot ---------------------------------------
kubectl get nodes,ns,pvc,certificate,ingress -A
```

### 14.3 Glossary

| Term | Meaning |
|---|---|
| **AKS**                | Azure Kubernetes Service — managed K8s control plane |
| **ACR**                | Azure Container Registry — private OCI registry |
| **OIDC**               | OpenID Connect; AKS exposes an issuer URL for federated tokens |
| **Workload Identity**  | AKS feature that federates a K8s ServiceAccount to a Microsoft Entra ID managed identity — replaces AWS IRSA |
| **Managed Identity (MI)** | An Entra ID identity Azure manages for you (system- or user-assigned) |
| **CSI**                | Container Storage Interface — pluggable volume drivers (`disk.csi.azure.com`, Secrets Store CSI) |
| **PDB**                | PodDisruptionBudget — minimum available replicas during voluntary disruptions |
| **HPA**                | HorizontalPodAutoscaler — scales replicas based on metrics (CPU, custom) |
| **NetworkPolicy**      | K8s object enforced by Calico/Cilium that restricts pod-to-pod traffic |
| **ClusterIssuer**      | cert-manager object that defines how to obtain certificates cluster-wide |
| **MC_ Resource Group** | The hidden `MC_<rg>_<aks>_<region>` RG that AKS creates to hold node infra (VMSS, LB, PIPs) |
| **Standard LB SKU**    | Azure's modern Load Balancer SKU required for AKS + zone redundancy |
| **Defender for Containers** | Microsoft Defender for Cloud plan that scans ACR images and AKS runtime |
| **Key Vault**          | Azure managed secrets store (secrets, keys, certificates) |
| **Notary v2 / Notation** | OCI-native artifact signing standard used by ACR for image signing |
| **Ratify / Gatekeeper** | OPA-based admission controllers that enforce image-signature policy on AKS |

### 14.4 Reference Links

- AKS docs hub — https://learn.microsoft.com/azure/aks/
- AKS Workload Identity — https://learn.microsoft.com/azure/aks/workload-identity-overview
- Secrets Store CSI Driver for Azure Key Vault — https://learn.microsoft.com/azure/aks/csi-secrets-store-driver
- AKS Network Policies (Calico) — https://learn.microsoft.com/azure/aks/use-network-policies
- ACR + AKS integration (`--attach-acr`) — https://learn.microsoft.com/azure/aks/cluster-container-registry-integration
- Microsoft Defender for Containers — https://learn.microsoft.com/azure/defender-for-cloud/defender-for-containers-introduction
- Azure Policy for AKS (Gatekeeper) — https://learn.microsoft.com/azure/governance/policy/concepts/policy-for-kubernetes
- cert-manager — https://cert-manager.io/docs/
- ingress-nginx — https://kubernetes.github.io/ingress-nginx/
- kube-prometheus-stack chart — https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack
- Terraform `azurerm` provider — https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs
- Azure Pipelines YAML schema — https://learn.microsoft.com/azure/devops/pipelines/yaml-schema
- Azure Pricing Calculator — https://azure.microsoft.com/pricing/calculator/

### 14.5 Change Log

| Date | Change | Author |
|---|---|---|
| _yyyy-mm-dd_ | Initial Azure migration plan (sections 1–14) | _your name_ |
| _yyyy-mm-dd_ | _e.g. added Spot node pool to terraform/aks.tf_  | _your name_ |
| _yyyy-mm-dd_ | _e.g. rotated Grafana admin password_            | _your name_ |

> Keep this log close to source control — every meaningful drift between this document and reality should produce an entry here.

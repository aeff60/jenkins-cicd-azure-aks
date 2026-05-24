# ARM Template - Azure Deploy Files

Repository นี้มี 2 เวอร์ชั่น Azure Resource Manager (ARM) template สำหรับ deploy Jenkins CI/CD บน AKS

---

## 📋 ไฟล์ที่มีอยู่

### 1. **azuredeploy-v1-legacy.json** (Legacy)
- ใช้ **API versions เก่า** (2016-2019)
- CosmosDB: apiVersion `2016-03-31` (deprecated)
- Virtual Network: apiVersion `2019-06-01`
- AKS: apiVersion `2019-10-01`
- ⚠️ **ไม่แนะนำ** — อาจมีปัญหาการ compatibility กับ Azure API ใหม่

### 2. **azuredeploy-v2-latest.json** (Latest) ✅ **แนะนำ**
- ใช้ **API versions ล่าสุด** (2022-2023)
- CosmosDB: apiVersion `2023-04-15` + เพิ่ม MongoDB capabilities
- Virtual Network: apiVersion `2022-07-01`
- AKS: apiVersion `2023-02-01` + VirtualMachineScaleSets
- ✅ **แนะนำใช้** — ทดสอบแล้วกับ Azure resource ล่าสุด

---

## 🔄 ความแตกต่างหลัก

| ส่วน | v1-legacy | v2-latest |
|---|---|---|
| **CosmosDB API** | `2016-03-31` (deprecated) | `2023-04-15` ✅ |
| **MongoDB Support** | ❌ ไม่ชัดเจน | ✅ `EnableMongo` + consistency policy |
| **Virtual Network API** | `2019-06-01` | `2022-07-01` ✅ |
| **AKS API** | `2019-10-01` | `2023-02-01` ✅ |
| **AKS Agent Pool** | `ManagedDisks` | `VirtualMachineScaleSets` + `mode: System` |
| **ACR API** | `2019-05-01` | `2023-01-01-preview` ✅ |
| **Default Values** | ❌ ไม่มี | ✅ มี defaults สำหรับ params ส่วนใหญ่ |

---

## 📦 Azure Resources ที่สร้าง

### Core Infrastructure
1. **Azure Container Registry (ACR)** — เก็บ Docker images
2. **Azure CosmosDB** — Database สำหรับ Hello World App
3. **Virtual Network** — Network infrastructure
4. **Azure Kubernetes Service (AKS)** — Container orchestration

### Compute Resources
5. **Jenkins VM** — CI/CD server (Standard_DS2_v2)
6. **Grafana VM** — Monitoring dashboard (Standard_DS2_v2)

---

## 🚀 วิธีใช้ azuredeploy-v2-latest.json

### Parameters จำเป็น

```json
{
  "spClientId": "Azure Service Principal Client ID",
  "spClientSecret": "Azure Service Principal Secret",
  "linuxAdminPassword": "VM admin password",
  "linuxSSHPublicKey": "SSH public key string"
}
```

### Deploy ผ่าน Azure CLI

```bash
az deployment group create \
  --name jenkins-cicd-deployment \
  --resource-group <your-rg> \
  --template-file azuredeploy-v2-latest.json \
  --parameters \
    spClientId=<your-sp-id> \
    spClientSecret=<your-sp-secret> \
    linuxAdminPassword=<password> \
    linuxSSHPublicKey="ssh-rsa AAAA..."
```

### Deploy ผ่าน Azure Portal

1. ไปที่ [Deploy to Azure](https://portal.azure.com/#create/Microsoft.Template)
2. Copy URL ของ template:
   ```
   https://raw.githubusercontent.com/aeff60/azure-quickstart-templates/master/application-workloads/jenkins/jenkins-cicd-container/azuredeploy-v2-latest.json
   ```
3. กรอก parameters ที่จำเป็น
4. กด **Create**

---

## ⚙️ Default Parameters

```json
{
  "linuxAdminUsername": "azureuser",
  "cosmosDbName": "cosmos-jenkins-cicd-001",
  "acrName": "acrjenkinscicd001",
  "jenkinsDnsPrefix": "jenkinscicddns",
  "grafanaDnsPrefix": "grafanacicddns",
  "kubernetesDnsPrefix": "akscicddns",
  "kubernetesClusterName": "aks-jenkins-cicd",
  "kubernetesVersion": "1.29.0",
  "kubernetesAgentCount": 1
}
```

> **Note:** ต้องเปลี่ยน `cosmosDbName` และ `acrName` ให้ unique (ไม่ซ้ำกับ account อื่น)

---

## 📊 Outputs หลัง Deploy

```json
{
  "jenkinsURL": "SSH tunnel command for Jenkins",
  "jenkinsSSH": "SSH connection string",
  "azureContainerRegistryUrl": "ACR login server",
  "kubernetesControlPlaneFQDN": "AKS cluster FQDN",
  "grafanaUrl": "Grafana dashboard URL"
}
```

---

## ✅ Best Practices

- ✅ ใช้ **azuredeploy-v2-latest.json** เสมอ
- ✅ ตั้ง `cosmosDbName` ให้ unique (เช่น `cosmos-20260525`)
- ✅ ตั้ง `acrName` ให้ unique (letters + numbers only)
- ✅ ใช้ SSH tunnel แล้วค่อย login Jenkins
- ✅ เก็บ `spClientSecret` ให้ปลอดภัย (ใช้ Azure Key Vault)
- ⚠️ อย่าใช้ v1-legacy — deprecated API versions

---

## 🔗 ที่มา

Template นี้มาจาก [Azure/azure-quickstart-templates](https://github.com/Azure/azure-quickstart-templates)

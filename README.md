# Azure Key Vault with Azure DevOps Pipeline

## Objective

Read a secret securely from **Azure Key Vault** using an **Azure DevOps YAML pipeline** without storing or printing the password in GitHub.

## What is Azure Key Vault?

Azure Key Vault securely manages:

| Object | Purpose | Example |
| --- | --- | --- |
| **Secrets** | Store sensitive strings | Database passwords, API tokens, usernames |
| **Certificates** | Manage X.509/TLS certificates and their private keys | HTTPS/SSL certificate |
| **Keys** | Perform cryptographic operations with managed keys | RSA/EC encryption and signing keys |

**Remember:** Azure Key Vault **Keys** are not downloadable SSH `.pem` key pairs. To use SSH private keys, use an appropriate secret-management workflow; never commit private keys to GitHub.

## Architecture

```mermaid
flowchart LR
    A["Azure DevOps Pipeline"] --> B["Azure Resource Manager<br/>Service Connection"]
    B --> C["Microsoft Entra<br/>Service Principal"]
    C -->|"Key Vault Secrets User"| D["Azure Key Vault"]
    D --> E["Secret: dbpassword"]
    E -->|"Secret available to pipeline"| A
```

## Lab resource names

| Resource | Name |
| --- | --- |
| Resource group | `myrg` |
| Key Vault | `mykeyvault86969` |
| Secret | `dbpassword` |
| Azure DevOps service connection | `KeyVaultConnection` (or verified existing connection) |
| Pipeline YAML | `azure-pipelines.yml` |

> Key Vault names must be globally unique. If `mykeyvault86969` is already taken, choose a different name **and update the YAML**. Use a test-only password, never a real database password.

## Implementation steps

Run the commands in order using Azure Cloud Shell (Bash). Portal instructions are alternatives to the corresponding CLI commands, not additional required actions. Keep the same shell session so variables remain available. The Azure DevOps service connection must be created before retrieving its identity.

## Step 1 — Create resource group

Azure Portal → **Resource groups** → **Create** → Name: `myrg` → Choose a region → **Review + create**.

Or Azure CLI:

```bash
az login
az account show -o table
# If needed: az account set --subscription "<subscription-id>"

az group create --name myrg --location eastus
```

## Step 2 — Create Key Vault

Azure Portal → **Key vaults** → **Create**.

- Resource group: `myrg`
- Key Vault name: `mykeyvault86969`
- Permission model: **Azure role-based access control (RBAC)**
- Leave public network access enabled for this basic Microsoft-hosted-agent lab, subject to your organization's policies.

CLI alternative:

```bash
az keyvault create \
  --name mykeyvault86969 \
  --resource-group myrg \
  --location eastus \
  --enable-rbac-authorization true
```

## Step 3 — Grant your user permission and create secret

Key Vault → **Access control (IAM)** → **Add role assignment**.

1. Role: **Key Vault Secrets Officer** (manage secrets).
2. Members: **User, group, or service principal**.
3. Select your own signed-in user → **Review + assign**.
4. Wait a few minutes for RBAC permissions to propagate.

CLI alternative (run in the same Bash session):

```bash
VAULT_ID=$(az keyvault show --name mykeyvault86969 --resource-group myrg --query id -o tsv)
USER_ID=$(az ad signed-in-user show --query id -o tsv)

az role assignment create \
  --assignee-object-id "$USER_ID" \
  --assignee-principal-type User \
  --role "Key Vault Secrets Officer" \
  --scope "$VAULT_ID"
```

Wait for the role assignment to propagate.

Then Key Vault → **Objects → Secrets → Generate/Import**:

- Name: `dbpassword`
- Value: a **unique test-only** password, entered in the portal (do not put it in GitHub).

CLI alternative to create and verify the secret:

```bash
read -r -s -p 'Enter a test password: ' DB_PASSWORD
printf '\n'
az keyvault secret set --vault-name mykeyvault86969 --name dbpassword --value "$DB_PASSWORD" --output none
unset DB_PASSWORD

az keyvault secret list --vault-name mykeyvault86969 --query '[].name' -o table
```

**Optional role reference:**

| Role | Who needs it? | Access |
| --- | --- | --- |
| Key Vault Secrets Officer | Your lab user | Manage secrets |
| Key Vault Secrets User | Azure DevOps identity | Read secret values |
| Key Vault Reader | Metadata-only reader | Read metadata, not secret values |
| Key Vault Administrator | Vault administrator, only when necessary | Broad Key Vault data-plane access |

## Step 4 — Check or create Azure DevOps Service Connection

**Important — Pipeline validation error:** If Azure DevOps says `ConnectedServiceName references service connection KeyVaultConnection which could not be found`, the pipeline has not reached Key Vault. First inspect **Project settings → Service connections** in the same Azure DevOps project. If an existing working connection is named `keyvault-connection2`, use that exact name in the YAML instead of creating a duplicate. Do not guess the connection name. Confirm it is enabled and authorized for the pipeline. This issue is different from a Key Vault RBAC authorization failure.

[Open service connections](https://dev.azure.com/cloudnautic/project/_settings/adminservices)

If you need a new connection, follow these steps:

In your Azure DevOps project:

**Project settings → Service connections → New service connection → Azure Resource Manager**.

- Prefer **Workload identity federation** (no stored client secret).
- Select the appropriate subscription and resource group.
- Name: `KeyVaultConnection` (or reuse the verified existing `keyvault-connection2`).
- Save and authorize your pipeline to use this connection.

> You need the **service principal Object ID**, not the application/client ID, to assign access. The connection's identity may be a service principal or a managed identity depending on how it was created.

## Step 5 — Find the service principal Object ID

Use **Azure Cloud Shell (Bash)** or Azure CLI:

```bash
# Show service principals
az ad sp list --all \
  --query "[].{Name:displayName,ClientID:appId,ObjectID:id}" \
  -o table

# If you know the Client ID
az ad sp show --id "<client-id>" --query id -o tsv

# Search by display name (if the SP is named azure-connection)
az ad sp list --display-name "azure-connection" \
  --query "[].{Name:displayName,ObjectID:id}" \
  -o table
```

The most reliable method is to open the service connection and locate its **service principal/client ID**. Set it below and retrieve the Object ID for the next step:

```bash
read -r -p 'Enter service connection Client ID: ' CLIENT_ID
SP_OBJECT_ID=$(az ad sp show --id "$CLIENT_ID" --query id -o tsv)
echo "$SP_OBJECT_ID"
```

## Step 6 — Give the pipeline permission to read secrets

First, get the vault resource ID:

```bash
VAULT_ID=$(az keyvault show \
  --name mykeyvault86969 \
  --resource-group myrg \
  --query id -o tsv)
```

Then assign **Key Vault Secrets User** using the Object ID retrieved in Step 5:

```bash
az role assignment create \
  --assignee-object-id "$SP_OBJECT_ID" \
  --assignee-principal-type ServicePrincipal \
  --role "Key Vault Secrets User" \
  --scope "$VAULT_ID"
```

Check the assignment:

```bash
az role assignment list \
  --assignee-object-id "$SP_OBJECT_ID" \
  --scope "$VAULT_ID" \
  -o table
```

You must have permission to create role assignments (for example **Role Based Access Control Administrator** or **Owner** at the correct scope). Wait for propagation before running the pipeline.

## Step 7 — Configure Azure DevOps Pipeline

Optional: clone the repository to inspect or edit the YAML locally:

```bash
git clone https://github.com/atulkamble/key-vault-pipeline.git
cd key-vault-pipeline
cat azure-pipelines.yml
```

If you edit the YAML in your own writable repository, commit and push the changes before running the pipeline.

In **Azure DevOps → Pipelines → New pipeline**, select this GitHub repository and **Existing Azure Pipelines YAML file**: `azure-pipelines.yml`.

Confirm these YAML inputs, and **replace `KeyVaultConnection` with the exact existing connection name** if yours differs:

```yaml
azureSubscription: 'KeyVaultConnection'
KeyVaultName: 'mykeyvault86969'
SecretsFilter: 'dbpassword'
```

The `AzureKeyVault@2` task retrieves the secret and makes it available as a masked pipeline secret variable. The next step checks that it is populated **without printing it**.

Example related repository: [azure-pipeline-key-vault](https://github.com/atulkamble/azure-pipeline-key-vault).

## Step 8 — Run and verify

Azure DevOps → **Pipelines** → Select pipeline → **Run pipeline**.

Expected:

- **AzureKeyVault** task succeeds.
- Script prints **Secret was retrieved successfully**.
- Password is **not printed**.

## Troubleshooting

| Error | Likely reason / fix |
| --- | --- |
| `Caller is not authorized ... secrets/getSecret/action` | Assign **Key Vault Secrets User** to the **service connection identity's Object ID**, not only to your own user. |
| `Forbidden` after role assignment | Confirm vault uses **Azure RBAC**, identity, role scope, and allow time for propagation. |
| Service connection not found / not authorized | Check **Project settings → Service connections**. Use the exact existing name (possibly `keyvault-connection2`), ensure enabled, and authorize the pipeline. Creating the Key Vault or assigning RBAC roles does not fix a missing service connection. |
| `Secret not found` | Check `dbpassword` spelling, enabled status, and vault name. |
| Network / firewall error | Microsoft-hosted agent must be able to reach the Key Vault. Restricted/private vaults may need a suitably networked self-hosted agent. |
| Secret is empty | Confirm it exists and the Key Vault task succeeded. |

### Points to remember

1. **RBAC control plane** access alone does not grant permission to read secret contents.
2. **Key Vault Secrets Officer** is for managing the lab secret; **Key Vault Secrets User** is enough for a pipeline that only retrieves it.
3. **Client/Application ID ≠ Object ID**. Pass the **Object ID** to `--assignee-object-id`.
4. A service connection provides the identity used by the pipeline. Avoid hard-coded credentials in YAML.
5. Never print secrets with `echo "$(dbpassword)"`; masking is not a substitute for avoiding secret disclosure.
6. The role assignment can take time to propagate.
7. Delete lab resources when finished to avoid unnecessary costs.

## Cleanup (optional)

```bash
az group delete --name myrg --yes
```

**Caution:** Key Vault soft-delete and purge-protection settings may keep the vault name reserved after resource-group deletion. Do not delete a resource group containing resources you still need.

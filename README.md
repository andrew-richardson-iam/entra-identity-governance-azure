# Cloud-First Identity Governance with Microsoft Entra ID + Azure

## Part 1: Identity Governance

### Step 1: Establish a Cloud-First Identity Foundation in Microsoft Entra ID

The project begins by treating Microsoft Entra ID as the **authoritative identity provider**, following a cloud first model rather than relying on legacy on premises identity systems.

I created multiple user identities to represent real enterprise roles using **Microsoft Graph PowerShell**, including Sales users, managers, security approvers, and IAM administrators. Each user was provisioned with attributes such as department, job title, and manager relationships to support governance workflows later in the project.

![Creating users with Microsoft Graph PowerShell](images/01-create-users-powershell.png)

This step simulates how organizations programmatically onboard identities using APIs instead of manual portal creation, aligning with modern IAM practices.

### Step 2: Define Organizational Roles and Identity Ownership

After provisioning identities, I assigned **manager relationships** and job information within Entra ID so the system could understand **who manages whom** and **who owns access decisions**.

This enabled downstream governance features such as manager approvals, access reviews, and role-based access decisions. At this stage, users exist in Entra ID but **have no access** to protected resources.

This reinforces the principle that **identity creation does not equal access**.

### Step 3: Build Identity Governance Structure (Catalogs)

With identities in place, I moved into **Microsoft Entra Identity Governance** and created a dedicated **catalog** to logically group business access resources.

![Creating the Business Access Catalog](images/02-new-catalog.png)

The catalog acts as a boundary for what can be requested, reviewed, and audited. It mirrors how enterprises separate HR access, sales access, and privileged access into controlled catalogs rather than exposing everything globally.

At this point, no access is granted. Only structure is defined.

### Step 4: Create an Access Package with Approval Controls

Inside the catalog, I created a **Sales Business Access** access package that represents a real business entitlement.

![Sales Business Access package](images/03-access-package.png)

The access package was configured to:

- Allow **self-service requests**
- Require **manager approval**
- Require **security approval**
- Assign access only through **group membership**, not direct user permissions

This ensures that access is:

- Requested intentionally
- Approved by the correct stakeholders
- Traceable and auditable

No Azure permissions are assigned yet. This step governs **who may request access**, not **what access does**.

### Step 5: Execute the Full Request and Approval Flow

To validate governance, I executed the process end-to-end.

Maria (Sales Manager) requested the access package through **My Access**.

Alex (Manager) received and approved the request.

![Alex approving the request](images/04-manager-approval.png)

Jordan (Security) received the same request and approved it independently.

![Jordan approving the request](images/05-security-approval.png)

Once approvals completed, Entra ID automatically added Maria to the appropriate **Sales access group**.

![Maria in the Sales group](images/06-sales-group-membership.png)

This demonstrates true **policy-driven access**, not manual admin intervention.

## Part 2: Key Vault & Cryptographic Governance

### Step 1: Create the Azure Key Vault using Azure RBAC

I created an Azure Key Vault from the Azure Portal by navigating to Key Vaults and selecting Create. During setup, I chose my lab subscription, selected my security-focused resource group, named the vault `kv-iam-governance-AR`, and deployed it in the same region as my tenant. I used the Standard pricing tier.

![Key Vault access configuration](images/07-key-vault-rbac.png)

During creation, I explicitly set the permission model to Azure role-based access control (RBAC) instead of legacy vault access policies. This ensured that all access to cryptographic material would be governed through Azure RBAC and Microsoft Entra ID rather than static access policies.

I completed the remaining configuration pages and deployed the vault.

### Step 2: Open the Deployed Key Vault and Establish Administrative Control

After deployment completed, I opened the Key Vault resource itself. From the Key Vault blade, I verified the vault URI and confirmed the resource existed under the expected resource group.

I confirmed that my IAM administrator identity had the necessary permissions to manage the vault and assigned myself the Key Vault Administrator role at the Key Vault scope. This role was used strictly for setup and governance, not for testing least-privilege behavior.

### Step 3: Define Cryptographic Role Separation Using Entra ID Groups

Before creating any cryptographic material, I prepared identity based access controls. In Microsoft Entra ID, I created and confirmed security groups to represent cryptographic responsibilities.

I used one group for Crypto Users, intended only to perform cryptographic operations, and another group for Crypto Officers, intended to manage key lifecycle operations. I also maintained a separate administrator persona for vault administration.

This ensured cryptographic access would be group-based and aligned with enterprise separation of duties.

![Key Vault role assignments](images/08-key-vault-role-assignments.png)

### Step 4: Assign Azure RBAC Roles to Groups at the Key Vault Scope

Inside the Key Vault's Access Control (IAM) blade, I assigned Azure RBAC roles at the Key Vault resource scope.

The Crypto Officer group was assigned the Key Vault Crypto Officer role, allowing key creation and lifecycle management. The Crypto User group was assigned the Key Vault Crypto User role, allowing cryptographic usage without the ability to create or manage keys. All of these cryptographic role assignments were made to groups, not individual users.

At this point, access was fully governed through Entra ID group membership and Azure RBAC.

### Step 5: Create the Cryptographic Key in the Key Vault

With the vault deployed and RBAC configured, I created the cryptographic asset. From the Key Vault resource, I navigated to Objects, then Keys, and generated a new RSA cryptographic key.

This key represents protected cryptographic material that applications or users may need to consume, but not administer. Creating the key after RBAC was in place ensured that access could be tested realistically.

![Key created in the vault](images/09-key-created.png)

### Step 6: Validate Least Privilege and Separation of Duties

I validated least privilege by signing in as a non-admin user (Alex) who was only a member of the **Crypto User** group. While signed in as this user, Azure did not allow browsing resource groups or discovering Key Vaults in the portal. The user was unable to create Key Vaults, manage Azure resources, or create new cryptographic keys.

![Crypto Users group members](images/10-crypto-users-group.png)

This behavior was expected and confirmed that cryptographic permissions granted through the **Key Vault Crypto User** role do not provide infrastructure visibility or administrative control. Access was limited strictly to cryptographic usage, while key creation, deletion, and rotation remained exclusive to **Crypto Officer** and administrator roles.

![Alex sees no resource groups](images/11-non-admin-no-resource-groups.png)

![The administrator sees the resource group](images/12-admin-sees-resource-group.png)

This demonstrated a clear separation between Azure's **management plane** and Key Vault's **data plane**, enforcing least privilege and preventing over-privileged access while still allowing required cryptographic functionality.

### Step 7: Final Outcome of the Cryptographic Governance Implementation

By creating the Key Vault using Azure RBAC, assigning roles to Entra ID groups, and generating cryptographic keys after governance was in place, I demonstrated identity-driven control over cryptographic assets.

Administrators retained vault configuration control, Crypto Officers managed key lifecycle operations, and Crypto Users were limited to usage without infrastructure visibility. This design enforced least privilege, separation of duties, and Zero Trust principles across both identity and cryptographic layers.

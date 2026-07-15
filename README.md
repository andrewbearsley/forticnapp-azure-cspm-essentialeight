# FortiCNAPP Azure Essential Eight Compliance Frameworks

Two FortiCNAPP custom compliance frameworks that map the Australian Cyber Security Centre (ACSC) **Essential Eight Maturity Model — Nov 2023 revision** to Azure CSPM policies:

- **Azure Essential Eight Nov 2023 ML1** — Maturity Level 1 baseline
- **Azure Essential Eight Nov 2023 ML2** — Maturity Level 2 (superset: contains all of ML1 plus ML2 additions)

Each framework binds `lacework-global-*` Azure policies to the eight Essential Eight strategies. ML2 is the mandatory target for Australian noncorporate Commonwealth entities under the PGPA Act (PSPF Section 14.2), so it is the primary framework for most AU government engagements.

Peer to the NZISM v3.7 mapping: <a href="https://github.com/andrewbearsley/forticnapp-azure-cspm-nzism" target="_blank">forticnapp-azure-cspm-nzism</a>.

## Version

Based on the ACSC Essential Eight Maturity Model as published on <a href="https://www.cyber.gov.au/business-government/asds-cyber-security-frameworks/essential-eight/essential-eight-maturity-model" target="_blank">cyber.gov.au</a>:

- First published: 30 Jun 2017
- Last updated: 27 Nov 2023

The ACSC does not use a semantic version number. The "Nov 2023" tag in the framework name and filenames tracks the last-updated date of the source. If the ACSC publishes a revised Maturity Model, the intended flow is: bump the date suffix, delete the existing frameworks in the target tenant, re-POST.

## Files

- `azure_essential_eight_nov2023_ml1.json` — ML1 framework definition
- `azure_essential_eight_nov2023_ml2.json` — ML2 framework definition (superset)

## Coverage caveat, up front

Essential Eight is heavily endpoint-focused. Two strategies have effectively no Azure CSPM surface:

- **Configure Microsoft Office Macro Settings** — an M365 / endpoint control
- **User Application Hardening** — endpoint control

Both are included as sections in each framework for auditor walk-through, but contain no policies. Auditors should evidence these strategies from Intune / M365 / endpoint tooling, not from cloud posture.

Two more strategies are partially addressable:

- **Application Control** — cloud analogues (AKS RBAC, App Service auth, Defender for Containers, Confidential Computing, Container Instances HTTPS) rather than the workstation allowlisting the ACSC has in mind
- **Multi-factor Authentication** — most controls are Entra ID conditional-access / identity settings, which sit outside resource-side CSPM. Included as `Manual` policies for auditor walk-through

The remaining four strategies (Patch Applications, Patch Operating Systems, Restrict Administrative Privileges, Regular Backups) have solid Azure-native coverage.

## Why we built this mapping ourselves

Unlike NZISM v3.7 — where Microsoft co-published a built-in Azure Policy regulatory compliance initiative jointly with the NZ NCSC — there is **no first-party Azure Policy initiative for the Essential Eight Maturity Model**. AWS has published an <a href="https://github.com/awslabs/aws-config-rules/blob/master/aws-config-conformance-packs/Operational-Best-Practices-for-ACSC-Essential8.yaml" target="_blank">AWS Config conformance pack for Essential 8</a>, but there is no Azure equivalent. Microsoft has published architectural guidance per strategy in the <a href="https://learn.microsoft.com/en-us/compliance/anz/e8-overview" target="_blank">Essential Eight documentation series on Microsoft Learn</a>, and a Compliance Manager premium template, but neither is a machine-readable policy-to-strategy bridge.

This framework is our own synthesis, informed by:
- <a href="https://www.cyber.gov.au/business-government/asds-cyber-security-frameworks/essential-eight/essential-eight-maturity-model" target="_blank">ACSC Essential Eight Maturity Model</a> (source of truth for ML1/ML2 requirements)
- <a href="https://learn.microsoft.com/en-us/compliance/anz/e8-overview" target="_blank">Microsoft Learn Essential Eight series</a> (per-strategy Azure guidance)
- <a href="https://github.com/awslabs/aws-config-rules/blob/master/aws-config-conformance-packs/Operational-Best-Practices-for-ACSC-Essential8.yaml" target="_blank">AWS Config Essential 8 conformance pack</a> (structural cues on which control families are cloud-relevant)
- FortiCNAPP Azure policy catalog (467 Compliance/Manual policies at time of authoring)

## Apply to a tenant

The Framework Catalog is backed by `/api/v2/Frameworks`. The Lacework CLI does not wrap this endpoint, so use the API directly.

```bash
API_KEY=<key id>
API_SECRET=<secret>
ACCOUNT=<account subdomain>       # e.g. partner-demo
SUBACCOUNT=<sub-account>          # e.g. fortinetapacdemo

TOKEN=$(curl -s -X POST "https://${ACCOUNT}.lacework.net/api/v2/access/tokens" \
  -H "Content-Type: application/json" \
  -H "X-LW-UAKS: $API_SECRET" \
  -d "{\"keyId\":\"$API_KEY\",\"expiryTime\":3600}" | jq -r '.token')

# Create ML1
curl -s -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "Account-Name: $SUBACCOUNT" \
  "https://${ACCOUNT}.lacework.net/api/v2/Frameworks" \
  -d @azure_essential_eight_nov2023_ml1.json | jq '.data | {guid, name, domains, sectionCount: (.sections | length)}'

# Create ML2 (superset)
curl -s -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "Account-Name: $SUBACCOUNT" \
  "https://${ACCOUNT}.lacework.net/api/v2/Frameworks" \
  -d @azure_essential_eight_nov2023_ml2.json | jq '.data | {guid, name, domains, sectionCount: (.sections | length)}'

# List (filtered)
curl -s -H "Authorization: Bearer $TOKEN" -H "Account-Name: $SUBACCOUNT" \
  "https://${ACCOUNT}.lacework.net/api/v2/Frameworks" \
  | jq '.data[] | select(.name | test("Essential Eight"; "i"))'
```

In the FortiCNAPP console: **Compliance > Framework Catalog > Managed by you**. Filter Provider to Azure.

## Schema

```json
{
  "name": "...",
  "domains": ["AZURE"],
  "tags": [],
  "sections": [
    { "name": "...", "policies": [ { "policyId": "lacework-global-..." } ] }
  ]
}
```

- `domains` valid values include `AWS`, `AZURE`, `GCP`
- Each `policyId` must already exist in the target tenant
- POST creates a new framework (HTTP 201). The API does not support in-place updates for user-owned frameworks. To revise, click Delete in the Framework Catalog UI (or `DELETE /api/v2/Frameworks/<guid>`), then re-POST
- Empty `policies: []` arrays are accepted, which is how we handle the two endpoint-only strategies

## Enabling the underlying policies

A subset of Lacework's Azure policy library ships disabled by default. Once a framework is applied, find the disabled policies in this set:

```bash
FRAMEWORK=azure_essential_eight_nov2023_ml2.json

curl -s -H "Authorization: Bearer $TOKEN" -H "Account-Name: $SUBACCOUNT" \
  "https://${ACCOUNT}.lacework.net/api/v2/Policies" \
  | jq -r --slurpfile fw $FRAMEWORK '
      ([$fw[0].sections[].policies[].policyId] | unique) as $ids
      | .data[] | select((.policyId | IN($ids[])) and .enabled == false and .policyType == "Compliance")
      | "\(.policyId)\t\(.severity)\t\(.title)"'
```

Enable each one:

```bash
curl -s -X PATCH \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "Account-Name: $SUBACCOUNT" \
  "https://${ACCOUNT}.lacework.net/api/v2/Policies/<policyId>" \
  -d '{"enabled": true}'
```

Policies of `policyType: Manual` produce no automated findings and are intentionally retained in the framework for auditor walk-through. Do not enable them (they cannot be enabled).

## Choosing between ML1 and ML2

- **ML1**: 48 policies. Baseline. Reasonable target for organisations starting the E8 journey.
- **ML2**: 101 policies (superset). Mandatory for Australian noncorporate Commonwealth entities under PSPF Section 14.2. Widens scope (servers included in Application Control), tightens patching timeframes, requires phishing-resistant MFA, adds backup immutability + air-gap posture.

Apply both frameworks if you want the console to show the full progression. Apply just ML2 if the customer only needs to track their compliance target.

## Coverage by section

### Azure Essential Eight Nov 2023 ML1

#### Application Control
- `lacework-global-1061` — Ensure Azure Kubernetes Service (AKS) clusters have Role-Based Access Control (RBAC) enabled
- `lacework-global-1395` — Enable Confidential Computing on Virtual Machines (VMs)
- `lacework-global-1880` — Ensure Azure Arc-enabled Kubernetes clusters have Azure RBAC enabled for cluster access
- `lacework-global-605` — Ensure That Microsoft Defender for Containers Is Set To 'On'
- `lacework-global-637` — Ensure that Endpoint Protection for all Virtual Machines is installed *(Manual)*
- `lacework-global-642` — Set up App Service Authentication for apps in Azure App Service

#### Patch Applications
- `lacework-global-1103` — Ensure Storage Explorer is using the latest version *(Manual)*
- `lacework-global-1430` — Ensure That Microsoft Defender for ARC enabled SQL instance is on
- `lacework-global-1881` — Ensure Azure Arc-enabled Kubernetes clusters have automatic agent upgrades enabled
- `lacework-global-1899` — Ensure Azure Kubernetes Extensions Have Auto-Upgrade for Minor Versions Enabled
- `lacework-global-1959` — Ensure Azure Arc-enabled machines have automatic agent upgrades enabled
- `lacework-global-583` — Ensure that 'PHP version' is currently supported (if in use) *(Manual)*
- `lacework-global-584` — Ensure that 'Python version' is currently supported (if in use) *(Manual)*
- `lacework-global-585` — Ensure that 'Java version' is currently supported (if in use) *(Manual)*

#### Configure Microsoft Office Macro Settings
Not addressable in Azure CSPM. Evidence via Intune / M365 / endpoint tooling.

#### User Application Hardening
Not addressable in Azure CSPM. Evidence via Intune / endpoint tooling.

#### Restrict Administrative Privileges
- `lacework-global-1040` — Ensure a Managed Identity is used for interactions with other Azure services *(Manual)*
- `lacework-global-1041` — Ensure the principle of least privilege is used when assigning roles to a Managed Identity *(Manual)*
- `lacework-global-1047` — Implement and review access policies periodically *(Manual)*
- `lacework-global-1048` — Set 'System Assigned Managed Identity' to 'On' *(Manual)*
- `lacework-global-1050` — Use Entra ID client authentication and apply Azure RBAC whenever possible *(Manual)*
- `lacework-global-1061` — Ensure Azure Kubernetes Service (AKS) clusters have Role-Based Access Control (RBAC) enabled
- `lacework-global-1105` — Ensure 2 to 4 users have global administrator assignment *(Manual)*
- `lacework-global-1404` — Azure subscriptions should not have custom owner roles
- `lacework-global-1880` — Ensure Azure Arc-enabled Kubernetes clusters have Azure RBAC enabled for cluster access
- `lacework-global-505` — Set 'Notify all admins when other admins reset their password?' to 'Yes' *(Manual)*
- `lacework-global-512` — Ensure That No Custom Subscription Administrator Roles Exist
- `lacework-global-518` — Ensure that A Multi-factor Authentication Policy Exists for Administrative Groups *(Manual)*
- `lacework-global-525` — Ensure That 'All users with the following roles' is set to 'Owner'
- `lacework-global-526` — Ensure 'Additional email addresses' is Configured with a Security Contact Email
- `lacework-global-527` — Ensure that 'Notify about alerts with the following severity (or higher)' is enabled
- `lacework-global-639` — Ensure that Role Based Access Control for Azure Key Vault is enabled

#### Patch Operating Systems
- `lacework-global-1959` — Ensure Azure Arc-enabled machines have automatic agent upgrades enabled
- `lacework-global-1960` — Ensure Azure Arc-enabled Windows machines have periodic update assessment enabled
- `lacework-global-522` — Ensure that Microsoft Defender for Cloud is configured to check VM operating systems for updates *(Manual)*
- `lacework-global-523` — Ensure that Microsoft Cloud Security Benchmark policies are not set to 'Disabled' *(Manual)*
- `lacework-global-598` — Ensure that Defender for Servers is Set to 'On'

#### Multi-factor Authentication
- `lacework-global-1033` — Only MFA-enabled identities can access privileged Virtual Machines *(Manual)*
- `lacework-global-500` — Ensure that 'Allow users to remember multifactor authentication on devices they trust' is Disabled *(Manual)*
- `lacework-global-511` — Set 'Require Multi-Factor Authentication to register or join devices with Microsoft Entra ID' to 'Yes' *(Manual)*
- `lacework-global-514` — Ensure that 'multifactor authentication' is 'enabled' For All Users *(Manual)*
- `lacework-global-518` — Ensure that A Multi-factor Authentication Policy Exists for Administrative Groups *(Manual)*
- `lacework-global-519` — Ensure that A Multi-factor Authentication Policy Exists for All Users *(Manual)*
- `lacework-global-526` — Ensure 'Additional email addresses' is Configured with a Security Contact Email

#### Regular Backups
- `lacework-global-1062` — Enable soft delete on backup vaults
- `lacework-global-1068` — Enable soft delete on Recovery Services vaults
- `lacework-global-1075` — Enable soft delete on Azure File Shares
- `lacework-global-1082` — Enable soft delete on Storage Account Blobs
- `lacework-global-1096` — Set Redundancy to geo-redundant storage (GRS) on critical Azure Storage Accounts *(Manual)*
- `lacework-global-1112` — Ensure Azure Arc-enabled SQL Server instances have automated backup policies configured
- `lacework-global-1468` — Azure Container Registries must enable Soft Delete protection
- `lacework-global-1573` — Azure SQL virtual machines should have auto backup encryption enabled
- `lacework-global-2025` — Ensure Cosmos DB accounts have continuous backup enabled
- `lacework-global-535` — Ensure Soft Delete is Enabled for Azure Containers and Blob Storage *(Manual)*
- `lacework-global-579` — Ensure the Key Vault is Recoverable

### Azure Essential Eight Nov 2023 ML2

Superset of ML1. Additions per section listed below (full expansion in `azure_essential_eight_nov2023_ml2.json`).

#### Application Control (additions)
- `lacework-global-1567` — Azure Container Instances should use HTTPS only
- `lacework-global-1986` — Ensure Azure Red Hat OpenShift cluster API server is not publicly accessible
- `lacework-global-611` — Ensure that 'Vulnerability assessment for machines' component status is set to 'On' *(Manual)*
- `lacework-global-612` — Set 'Agentless container vulnerability assessment' component status to 'On' *(Manual)*
- `lacework-global-614` — Ensure that 'Endpoint protection' component status is set to 'On' *(Manual)*

#### Patch Applications (additions)
- `lacework-global-1573` — Azure SQL virtual machines should have auto backup encryption enabled
- `lacework-global-1638` — Ensure Azure App Service Certificate Orders have auto-renewal enabled
- `lacework-global-1642` — Ensure Azure App Service Certificate Orders are not expired
- `lacework-global-1797` — Ensure Azure Service Fabric clusters use automatic upgrade mode for security patches
- `lacework-global-1900` — Ensure Azure Flux Configurations Are Not Suspended
- `lacework-global-1980` — Ensure Azure Arc machine extensions have automatic upgrades enabled

#### Restrict Administrative Privileges (additions)
- `lacework-global-1011` — Ensure that Azure Admin Accounts Are Not Used for Daily Operations *(Manual)*
- `lacework-global-1014` — Ensure that All 'Privileged' Role Assignments are Periodically Reviewed *(Manual)*
- `lacework-global-1023` — Ensure that 'Notify about attack paths with the following severity (or higher)' is enabled
- `lacework-global-1032` — Enable 'Default to Microsoft Entra authorization in the Azure portal'
- `lacework-global-1099` — Storage Accounts should have shared key access disabled
- `lacework-global-1393` — Azure DNS zones are configured with privileged administrator role assignments
- `lacework-global-1461` — Azure user-assigned managed identities do not have excessive permissions
- `lacework-global-1563` — Ensure Azure Portal Dashboards do not grant Contributor or Owner roles to excessive users or groups
- `lacework-global-1676` — Ensure Azure Relay namespaces do not have overly permissive role assignments
- `lacework-global-504` — Set 'Notify users on password resets?' to 'Yes' *(Manual)*
- `lacework-global-593` — Set 'Owners can manage group membership requests in My Groups' to 'No' *(Manual)*
- `lacework-global-596` — Set 'Subscription entering Microsoft Entra ID directory' and 'Subscription leaving Microsoft Entra ID directory' To 'Permit No One' *(Manual)*
- `lacework-global-645` — Set Resource Locks for Mission-Critical Azure Resources *(Manual)*

#### Patch Operating Systems (additions)
- `lacework-global-1025` — Set the 'Agentless scanning for machines' component status to 'On' *(Manual)*
- `lacework-global-1403` — Enable Automatic OS Upgrades on Virtual Machines (VMs)
- `lacework-global-1580` — Ensure Azure Maintenance Configurations Have a Defined Maintenance Window
- `lacework-global-1581` — Ensure Azure Maintenance Configurations for Guest Patching Have Reboot Settings Configured
- `lacework-global-1582` — Ensure Azure Maintenance Configurations for InGuestPatch Include Security Update Classifications
- `lacework-global-1881` — Ensure Azure Arc-enabled Kubernetes clusters have automatic agent upgrades enabled
- `lacework-global-1899` — Ensure Azure Kubernetes Extensions Have Auto-Upgrade for Minor Versions Enabled
- `lacework-global-1980` — Ensure Azure Arc machine extensions have automatic upgrades enabled
- `lacework-global-524` — Set Auto provisioning of 'Log Analytics agent for Azure VMs' to 'On' *(Manual)*
- `lacework-global-602` — Ensure That Microsoft Defender for SQL Servers on Machines Is Set To 'On'
- `lacework-global-611` — Ensure that 'Vulnerability assessment for machines' component status is set to 'On' *(Manual)*
- `lacework-global-614` — Ensure that 'Endpoint protection' component status is set to 'On' *(Manual)*

#### Multi-factor Authentication (additions)
- `lacework-global-1010` — Require multifactor authentication to access Microsoft Admin Portals *(Manual)*
- `lacework-global-1017` — Ensure that a Microsoft Entra diagnostic setting exists to send Microsoft Graph activity logs to an appropriate destination *(Manual)*
- `lacework-global-1018` — Configure a Microsoft Entra diagnostic setting to send Microsoft Entra activity logs to an appropriate destination *(Manual)*
- `lacework-global-1023` — Ensure that 'Notify about attack paths with the following severity (or higher)' is enabled
- `lacework-global-515` — Enable 'Restore multi-factor authentication on all remembered devices' *(Manual)*
- `lacework-global-520` — Require Multi-factor Authentication for Risky Sign-ins *(Manual)*
- `lacework-global-521` — Require Multi-factor Authentication for Windows Azure Service Management API *(Manual)*
- `lacework-global-554` — Ensure that a 'Diagnostic Setting' exists for Subscription Activity Logs *(Manual)*
- `lacework-global-597` — Ensure that 'Multi-Factor Auth Status' is 'Enabled' for all Non-Privileged Users *(Manual)*

#### Regular Backups (additions)
- `lacework-global-1063` — Enable immutability on backup vaults
- `lacework-global-1064` — Use Customer Managed Key to encrypt Backup vaults data
- `lacework-global-1065` — Enable 'Use infrastructure encryption for this vault' on Backup vaults
- `lacework-global-1066` — Enable Cross Region Restore on backup vaults
- `lacework-global-1067` — Disable Cross Subscription Restore on backup vaults
- `lacework-global-1069` — Enable immutability for Recovery Services vaults
- `lacework-global-1070` — Encrypt backup data in Recovery Services vaults using CMK *(Manual)*
- `lacework-global-1071` — Enable 'Use infrastructure encryption for this vault' on Recovery Services vaults *(Manual)*
- `lacework-global-1072` — Disable Public Network Access on Recovery Services vaults
- `lacework-global-1073` — Enable Cross Region Restore on Recovery Services vaults
- `lacework-global-1074` — Disable Cross Subscription Restore on Recovery Services vaults
- `lacework-global-1085` — Use locked immutability policies for Storage Accounts Blobs with business critical data
- `lacework-global-1775` — Ensure Azure NetApp Files volumes have backup policies configured
- `lacework-global-604` — Ensure That Microsoft Defender for Storage Is Set To 'On'
- `lacework-global-618` — Encrypt Storage for Critical Data with Customer Managed Keys

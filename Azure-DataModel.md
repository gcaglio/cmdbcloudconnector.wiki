Here you will find all the Azure entities tables to create classes for.

## Subscriptions
### Class properties
| Field | Value |
|---|---|
| Name | AzureSubscriptions |
| Description | Azure Subscriptions |

### Class attributes
| Name | Description | Group | Mode | Show in grid | Show in reduced grid | Uniqe | Mandatory | Type | MaxLength | 
|---|---|---|----|---|---|---|---|---|---|
|Code|Code| |Read only| | |V|V|String|100|
|Description|Description| |Read only|V|V| | |String|255|
|SubscriptionId|Subscription Id| | Read only|V| |V|V|String|50|
|SubscriptionName|Subscription Name| | Read only| | | |V|String|255|
|State|State| | Read only| | | | |String|50|
|TenantId|Tenant Id| |Read only| | | |V|String|50|
|Account|Account| | Read only| | | | |String|100|

## Virtual Machines
### Class properties
| Field | Value |
|---|---|
| Name | AzureVM|
| Description | Azure Virtual Machines|
### Class attributes
| Name | Description | Group | Mode | Show in grid | Show in reduced grid | Uniqe | Mandatory | Type | MaxLength | 
|---|---|---|----|---|---|---|---|---|---|
|Code|Code| |Read only| | |V|V|String|100|
|Description|Description| |Read only|V|V| | |String|250|
|InstanceId|Instance Id| |Read only| | |V|V|String|6000|
|VmName|Virtual machine name| |Read only|V|V| |V|String|255|
|Location|Location| |Read only|V|V| | |String|50|
|StandardFamily|Standard family| |Read only|V|V| |V|String|50|
|AvailabilityZone|Availability zone| |Read only|V|V| | |String|255|
|DiagnosticProfile|Diagnostic profile (storage account)| |Read only| | | | |String|5000|
|ResourceGroup|Resource Group| |Read only|V|V| |V|String|1000|

## Disks
### Class properties
| Field | Value |
|---|---|
| Name | AzureDisks|
| Description | Azure Disks|
### Class attributes
| Name | Description | Group | Mode | Show in grid | Show in reduced grid | Uniqe | Mandatory | Type | MaxLength | 
|---|---|---|----|---|---|---|---|---|---|
|Code|Code| |Read only| | |V|V|String|100|
|Description|Description| |Read only|V|V| |V|String|250|
|InstanceId|Instance Id| |Read only| | |V|V|String|5000|
|DiskName|Disk name| |Read only|V|V| |V|String|255|
|Location|Location| |Read only|V|V| | |String|50|
|ManagedBy|Attached to (InstanceId parent VM)| |Read only|V|V| | |String|5000|
|EncryptionType|Encryption type| |Read only|V|V| | |String|255|
|DiskState|State| |Read only|V|V| |V|String|50|
|DiskSizeGB|Disk size (Gb)| |Read only|V|V| |V|Integer|50|
|ResourceGroup|Resource Group| |Read only|V|V| |V|String|1000|




## AppServicePlan
### Class properties
| Field | Value |
|---|---|
| Name | AzureAppServicePlan|
| Description | Azure AppServicePlans|
### Class attributes
| Name | Description | Group | Mode | Show in grid | Show in reduced grid | Uniqe | Mandatory | Type | MaxLength | 
|---|---|---|----|---|---|---|---|---|---|
|Code|Code| |Read only| | |V|V|String|100|
|Description|Description| |Read only|V|V| |V|String|250|
|InstanceId|Instance Id| |Read only| | |V|V|String|5000|
|Name|Name| |Read only|V|V| |V|String|255|
|Location|Location| |Read only|V|V| | |String|50|
|SKU|SKU| |Read only|V|V| | |String|50|
|Kind|Kind| |Read only|V|V| | |String|50|
|ResourceGroup|Resource Group| |Read only|V|V| |V|String|1000|


## WebApp
### Class properties
| Field | Value |
|---|---|
| Name | AzureWebapp|
| Description | Azure Webapp|
### Class attributes
| Name | Description | Group | Mode | Show in grid | Show in reduced grid | Uniqe | Mandatory | Type | MaxLength | 
|---|---|---|----|---|---|---|---|---|---|
|Code|Code| |Read only| | |V|V|String|100|
|Description|Description| |Read only|V|V| |V|String|250|
|InstanceId|Instance Id| |Read only| | |V|V|String|5000|
|Name|Name| |Read only|V|V| |V|String|255|
|Location|Location| |Read only|V|V| | |String|50|
|DefaultHostname|Default hostname| |Read only|V|V| |V|String|255|
|EnabledHostnames|Enabled hostname| |Read only| | | | |String|5000|
|HttpsOnly|Https only| |Read only|V|V| | |String|50|
|LastModifiedTimeUtc|Last modified time (Utc)| |Read only|V| | | |String|50|
|PossibleOutbIpAddr|Outbound Ip addresses)| |Read only| | | | |String|1000|
|ResourceGroup|Resource Group| |Read only|V|V| |V|String|1000|


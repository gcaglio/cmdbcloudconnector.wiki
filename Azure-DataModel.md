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
| Description | Azure Virtual MAchines|
### Class attributes
| Name | Description | Group | Mode | Show in grid | Show in reduced grid | Uniqe | Mandatory | Type | MaxLength | 
|---|---|---|----|---|---|---|---|---|---|
|Code|Code| |Read only| | |V|V|String|100|
|Description|Description| |Read only|V|V| | |String|255|








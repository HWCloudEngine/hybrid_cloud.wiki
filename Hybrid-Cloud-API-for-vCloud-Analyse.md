# Compute API
## Servers (servers)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|List servers|/v2.1/​{tenant_id}​/servers|GET|||Yes|
|Create server|/v2.1/​{tenant_id}​/servers|POST|||Yes|
|List details for servers|/v2.1/​{tenant_id}​/servers/detail|GET|||Yes|
|Show server details|/v2.1/​{tenant_id}​/servers/​{server_id}​|GET|||Yes|
|Update server|/v2.1/​{tenant_id}​/servers/​{server_id}​|PUT|||Yes|
|Delete server|/v2.1/​{tenant_id}​/servers/​{server_id}​|DELETE|||Yes|

## Servers multiple create (servers)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|Create multiple servers|/v2.1/​{tenant_id}​/servers|POST|
|Create multiple servers with reservation ID|/v2.1/​{tenant_id}​/servers|POST|

## Servers actions (servers, action)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|Add fixed IP|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Add floating IP|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Attach volume|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|||Yes|
|Confirm resized server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Create image|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|||Yes|
|Evacuate server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Force-delete server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Lock server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Pause server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Show console output|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Get RDP console|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Get serial console|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Get SPICE console|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Get VNC console|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|||Yes|
|Reboot server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|||Yes|
|Rebuild server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Remove fixed IP|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Remove floating IP|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Rescue server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Resize server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Restore soft-deleted instance|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Resume suspended server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Revert resized server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Shelve server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Shelf-offload server |/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Start server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|||Yes|
|Stop server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|||Yes|
|Unlock server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Unpause server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Unrescue server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Unshelve shelved server |/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|

## Servers admin actions (servers, action)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|Create server back up|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Inject network information|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Migrate server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Live-migrate server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Reset networking on a server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Reset server state|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|

## Servers diagnostics (servers, diagnostics)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|Servers diagnostics|Show server diagnostics|/v2.1/​{tenant_id}​/servers/​{server_id}​/diagnostics|GET|

## Servers IPs (servers, ips)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|Servers IPs|List IPs|/v2.1/​{tenant_id}​/servers/​{server_id}​/ips|GET|
|Servers IPs|Show IP details|/v2.1/​{tenant_id}​/servers/​{server_id}​/ips/​{network_label}​|GET|

## Server metadata (servers, metadata)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|List all metadata|/v2.1/​{tenant_id}​/servers/​{server_id}​/metadata|GET|
|Create or replace metadata items|/v2.1/​{tenant_id}​/servers/​{server_id}​/metadata|GET|||Yes|
|Update metadata items|/v2.1/​{tenant_id}​/servers/​{server_id}​/metadata|GET|
|Show metadata item details|/v2.1/​{tenant_id}​/servers/​{server_id}​/metadata/​{key}​|GET|
|Create or update metadata item|/v2.1/​{tenant_id}​/servers/​{server_id}​/metadata/​{key}​|GET|
|Delete metadata item|/v2.1/​{tenant_id}​/servers/​{server_id}​/metadata/​{key}​|GET|

## Servers action (servers, os-instance-actions)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|List actions for server|/v2.1/​{tenant_id}​/servers/​{server_id}​/os-instance-actions|GET|
|Show server action details|/v2.1/​{tenant_id}​/servers/​{server_id}​/os-instance-actions/​{request_id}​|GET|

## Port interfaces (servers, os-interface)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|Create interface|/v2.1/​{tenant_id}​/servers/​{server_id}​/os-interface|POST|
|List port interfaces|/v2.1/​{tenant_id}​/servers/​{server_id}​/os-interface|GET|
|Show port interface details|/v2.1/​{tenant_id}​/servers/​{server_id}​/os-interface/​{attachment_id}​|GET|
|Detach interface|/v2.1/​{tenant_id}​/servers/​{server_id}​/os-interface/​{attachment_id}​|DELETE|

## Servers password (servers, os-server-password)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|Show server password|/v2.1/​{tenant_id}​/servers/​{server_id}​/os-server-password|GET|||Yes|
|Clear admin password|/v2.1/​{tenant_id}​/servers/​{server_id}​/os-server-password|DELETE|

## Servers virtual interfaces (servers, os-virtual-interfaces)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|interfacesList virtual interfaces|/v2.1/​{tenant_id}​/servers/​{server_id}​/os-virtual-interfaces|GET|

## Flavors with extended attributes (flavors)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|List flavors|/v2.1/​{tenant_id}​/flavors|GET|||Yes|
|Show flavor details|/v2.1/​{tenant_id}​/flavors/​{flavor_id}​|GET|||Yes|
|List flavors with details|/v2.1/​{tenant_id}​/flavors/detail|GET|||Yes|

## Flavors access (flavors, os-flavor-access, action)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|List flavor access information for given flavor|/v2.1/​{tenant_id}​/flavors/os-flavor-access​|GET|
|Add flavor access to tenant|/v2.1/​{tenant_id}​/flavors/os-flavor-access/​{flavor_id}​/action|POST|
|Remove flavor access from tenant|/v2.1/​{tenant_id}​/flavors/os-flavor-access/​{flavor_id}​/action​|POST|

## Flavors extra-specs (flavors, os-flavor-extra-specs)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|Create extra specs for a flavor|/v2.1/​{tenant_id}​/flavors/​{flavor_id}​/os-extra_specs​|POST|||Yes|
|List extra specs for a flavor|/v2.1/​{tenant_id}​/flavors/​{flavor_id}​/os-extra_specs|GET|
|Show an extra spec for a flavor|/v2.1/​{tenant_id}​/flavors/​{flavor_id}​/os-extra_specs/​{flavor_extra_spec_key}​|GET|
|Update an extra spec for a flavor|/v2.1/​{tenant_id}​/flavors/​{flavor_id}​/os-extra_specs/​{flavor_extra_spec_key}​​|PUT|
|Delete an extra spec for a flavor|/v2.1/​{tenant_id}​/flavors/​{flavor_id}​/os-extra_specs/​{flavor_extra_spec_key}​|DELETE|

## Flavors manage (flavors, os-flavor-manage)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|Create flavor|/v2.1/​{tenant_id}​/flavors/os-flavor-manage​|POST|
|Delete flavor|/v2.1/​{tenant_id}​/flavors/os-flavor-manage/​{flavor_id}​​|DELETE|

## Keypairs (keypairs)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|List keypairs|/v2.1/​{tenant_id}​/os-keypairs​|GET|||Yes|
|Create or import keypair|/v2.1/​{tenant_id}​/os-keypairs|POST|||Yes|
|Delete keypair|/v2.1/​{tenant_id}​/os-keypairs/​{keypair_name}​|DELETE|||Yes|
|Show keypair details|/v2.1/​{tenant_id}​/os-keypairs/​{keypair_name}|GET|||Yes|

## Limits (limits)
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|Show rate and absolute limits|/v2.1/​{tenant_id}​/limits|GET|

## Extensions (extensions)

## Images

## Image metadata
## Guest agents
## Host aggregates
## Assisted volume snapshots
## Availability zones
## Bare metal nodes
## Servers with block device mapping format
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|List servers|/v2/​{tenant_id}​/servers|GET|||Yes|

## Cells
## Root certificates
## Cloudpipe
## Server consoles
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|Get console|/v2/​{tenant_id}​/servers/​{server_id}​/action|GET|||Yes|


## Fixed IPs
## Floating IP DNS records
## Floating IP pools
## Floating IPs
## Floating IPs bulk
## Ping instances
## Hosts
## Hypervisors
## Instance usage audit log
## Migrations
## Networks
## Quota class
## Quota sets
## Security groups
## Rules for default security group
## Rules for security group
## Create external events
## Server groups
## Usage reports
## Project networks
## Volume extension
Servers with volume attachments (servers, os-volume_attachments)   /v2/​{tenant_id}​/servers/​{server_id}​/os-volume_attachments Yes
Detach volume Yes

List servers with extended server attributes  





Huawei supported

Create Server
Reschedule Server
Create Image
List Flavors
List Servers
Get Server Details
Start Server
Stop Server
Soft Reboot Server
Hard Reboot Server
Update Server
Delete Server
Update Quota
Show Quota
Show Default Quota
Create Keypair
Import Keypair
Show Keypair Information
List Keypairs
Delete Keypair
Create Flavor
List Flavors with Details
Show Flavor Detail
Delete Flavor
Attach Volume
Detach Volume
Get VNC
Get Instance Password
Create flavor extra specs
Soft Stop Server
List servers with IP type




接口原型
POST /v2/{tenant_id}/servers
POST /v2/{tenant_id}/servers/{server_id}/action
POST  /v2/{tenant_id}/servers/{server_id}/action
GET /v2/{tenant_id}/flavors
GET /v2/{tenant_id}/servers/detail
GET /v2/{tenant_id}/servers/{server_id}
POST /v2/{tenant_id}/servers/{server_id}/action
POST /v2/{tenant_id}/servers/{server_id}/action
POST /v2/{tenant_id}/servers/{server_id}/action
POST /v2/{tenant_id}/servers/{server_id}/action
PUT /v2/{tenant_id}/servers/{server_id}
DELETE /v2/{tenant_id}/servers/{server_id}
PUT /v2/{tenant_id}/os-quota-sets/{tenant_id}
GET /v2/{tenant_id}/os-quota-sets/{tenant_id}
GET /v2/{tenant_id}/os-quota-sets/{tenant_id}/defaults
POST /v2/{tenant_id}/os-keypairs
POST /v2/{tenant_id}/os-keypairs
GET /v2/{tenant_id}/os-keypairs/{keypairs_name}
GET /v2/{tenant_id}/os-keypairs
DELETE /v2/{tenant_id}/os-keypairs/{keypairs_name}
POST /v2/{tenant_id}/flavors
GET /v2/{tenant_id}/flavors/details
GET /v2/{tenant_id}/flavors/{flavor_id}
DELETE /v2/{tenant_id}/flavors/{flavor_id
POST /v2/{tenant_id}/servers/{server_id}/os-volume_attachments
POST /v2/{tenant_id}/servers/{server_id}/os-volume_attachments/{volume_id}
POST /v2/{tenant_id}/servers/{server_id}/action
GET /v2/servers/{servers_id}/os-server-password(server_id)
/v2/{tenant_id}/flavors/{flavor_id}/os-extra_specs
POST /v2/{tenant_id}/servers/{server_id}/action



支持或者扩展
属性扩展，预计社区K版本合入
属性扩展，预计社区K版本合入
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
支持
属性扩展
属性扩展，预计社区K版本合入

# Compute API
## Servers
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|List servers|/v2.1/​{tenant_id}​/servers|GET|
|Create server|/v2.1/​{tenant_id}​/servers|POST|
|List details for servers|/v2.1/​{tenant_id}​/servers/detail|GET|
|Show server details|/v2.1/​{tenant_id}​/servers/​{server_id}​|GET|
|Update server|/v2.1/​{tenant_id}​/servers/​{server_id}​|PUT|
|Delete server|/v2.1/​{tenant_id}​/servers/​{server_id}​|DELETE|

## Servers multiple create
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|Create multiple servers|/v2.1/​{tenant_id}​/servers|POST|
|Create multiple servers with reservation ID|/v2.1/​{tenant_id}​/servers|POST|

## Servers actions
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|Add fixed IP|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Add floating IP|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Attach volume|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Confirm resized server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Create image|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Evacuate server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Force-delete server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Lock server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Pause server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Show console output|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Get RDP console|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Get serial console|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Get SPICE console|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Get VNC console|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Reboot server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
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
|Start server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Stop server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Unlock server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Unpause server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Unrescue server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Unshelve shelved server |/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|

## Servers admin actions
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|Create server back up|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Inject network information|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Migrate server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Live-migrate server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Reset networking on a server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Reset server state|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|

## Servers diagnostics
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|Servers diagnostics|Show server diagnostics|/v2.1/​{tenant_id}​/servers/​{server_id}​/diagnostics|GET|

## Servers IPs
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|Servers IPs|List IPs|/v2.1/​{tenant_id}​/servers/​{server_id}​/ips|GET|
|Servers IPs|Show IP details|/v2.1/​{tenant_id}​/servers/​{server_id}​/ips/​{network_label}​|GET|

## Server metadata
|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--
|List all metadata|/v2.1/​{tenant_id}​/servers/​{server_id}​/metadata|GET|
|Create or replace metadata items|/v2.1/​{tenant_id}​/servers/​{server_id}​/metadata|GET|
|Update metadata items|/v2.1/​{tenant_id}​/servers/​{server_id}​/metadata|GET|
|Show metadata item details|/v2.1/​{tenant_id}​/servers/​{server_id}​/metadata/​{key}​|GET|
|Create or update metadata item|/v2.1/​{tenant_id}​/servers/​{server_id}​/metadata/​{key}​|GET|
|Delete metadata item|/v2.1/​{tenant_id}​/servers/​{server_id}​/metadata/​{key}​|GET|
|Servers action|
|Port interfaces|
|Servers password|
|Servers virtual interfaces|
|Flavors with extended attributes|
|Flavors access|
|Flavors extra-specs|
|Flavors manage|
|Keypairs|
|Limits|
|Extensions|
|Images|
|Image metadata|
|Guest agents|
|Host aggregates|
|Assisted volume snapshots|
|Availability zones|
|Bare metal nodes|
|Servers with block device mapping format|
|Cells|
|Root certificates|
|Cloudpipe|
|Server consoles|
|Fixed IPs|
|Floating IP DNS records|
|Floating IP pools|
|Floating IPs|
|Floating IPs bulk|
|Ping instances|
|Hosts|
|Hypervisors|
|Instance usage audit log|
|Migrations|
|Networks|
|Quota class|
|Quota sets|
|Security groups|
|Rules for default security group|
|Rules for security group|
|Create external events|
|Server groups|
|Usage reports|
|Project networks|
|Volume extension|
# 
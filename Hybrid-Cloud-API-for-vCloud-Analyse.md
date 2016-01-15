# Compute API

|Group|OpenStack API|Path|Method|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
|Servers|List servers|/v2.1/​{tenant_id}​/servers|GET|
|Servers|Create server|/v2.1/​{tenant_id}​/servers|POST|
|Servers|List details for servers|/v2.1/​{tenant_id}​/servers/detail|GET|
|Servers|Show server details|/v2.1/​{tenant_id}​/servers/​{server_id}​|GET|
|Servers|Update server|/v2.1/​{tenant_id}​/servers/​{server_id}​|PUT|
|Servers|Delete server|/v2.1/​{tenant_id}​/servers/​{server_id}​|DELETE|
|Servers multiple create|Create multiple servers|/v2.1/​{tenant_id}​/servers|POST|
|Servers multiple create|Create multiple servers with reservation ID|/v2.1/​{tenant_id}​/servers|POST|
|Servers actions|Add fixed IP|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Add floating IP|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Attach volume|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Confirm resized server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Create image|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Evacuate server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Force-delete server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Lock server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Pause server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Show console output|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Get RDP console|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Get serial console|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Get SPICE console|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Get VNC console|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Reboot server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Rebuild server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Remove fixed IP|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Remove floating IP|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Rescue server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Resize server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Restore soft-deleted instance|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Resume suspended server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Revert resized server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Shelve server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Shelf-offload server |/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Start server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Stop server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Unlock server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Unpause server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Unrescue server|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers actions|Unshelve shelved server |/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers admin actions|Create server back up|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers admin actions|Create server back up|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers admin actions|Create server back up|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers admin actions|Create server back up|/v2.1/​{tenant_id}​/servers/​{server_id}​/action|POST|
|Servers diagnostics|
|Servers IPs|
|Server metadata|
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
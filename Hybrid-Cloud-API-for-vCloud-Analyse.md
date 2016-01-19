# Compute API
## Servers (servers)
|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--
|List servers|tenant_id|N|Y|Y|Original DB search|
||changes-since|Y|Y|Y|
||image|Y|Y|Y|
||flavor|Y|Y|Y|
||name|Y|Y|Y|
||status|Y|Y|Y|
||host|Y|Y|Y|
||limit|Y|Y|Y|
||marker|Y|Y|Y|
|Create server|tenant_id|N|Y|Y|Create VM + Create Container|
||security_groups|Y|Y|Y|Linux bridge + iptables|
||user_data|Y|Y|Y|Openstack userdata|
||availability_zone|Y|Y|Y|
||server|N|Y|Y|
||imageRef|N|Y|Y|
||flavorRef|N|Y|Y|
||networks|Y|Y|Y|
||uuid|Y|Y|Y|
||port|Y|Y|Y|
||fixed_ip|Y|Y|Y|
||metadata|Y|Y|Y|
||personality|Y|Y|Y|Directly inject file
||block_device_mapping_v2|Y|Y|?|
||device_name|N|Y|?|
||source_type|N|Y|?|
||destination_type|N|Y|?|
||delete_on_termination|N|Y|?|
||guest_format|N|Y|?|
||boot_index|N|Y|?|
||config_drive|N|Y|N|
||key_name|N|Y|Y|
||os:scheduler_hints|Y|Y|N|
||OS-DCF:diskConfig|Y|Y|N|
|List details for servers|tenant_id|N|Y|Y|
||changes-since|Y|Y|Y|
||image|Y|Y|Y|
||flavor|Y|Y|Y|
||name|Y|Y|Y|
||status|Y|Y|Y|
||host|Y|Y|Y|
||limit|Y|Y|Y|
||marker|Y|Y|Y|
|Show server details|tenant_id|N|Y|Y|
||server_id|N|Y|Y|
|Update server|tenant_id|N|Y|Y|
||server_id|N|Y|Y|
||accessIPv4|N|Y|Y|
||accessIPv6|N|Y|?|
||diskConfig|N|Y|?|
||name|N|Y|?|
|Delete server|tenant_id|N|Y|Y|Delete Container + Delete VM
||server_id|N|Y|Y|

## Servers actions (servers, action)
|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--
|Start server|tenant_id|N|Y|Y|
||server_id|N|Y|Y|
||os-start|N|Y|Y|
|Stop server|N||Y|Y|
||server_id|N|Y|Y|
||os-start|N|Y|Y|
|Create image|tenant_id|N|Y|?|
||server_id|N|Y|?|
||createImage|N|Y|?|
|Attach volume|tenant_id|N|Y|?|
||server_id|N|Y||
||attach|N|Y||
||volume_id|N|Y||
||device|Y|Y||
||disk_bus|Y|Y||
|Get VNC console|tenant_id|N|Y|N|
||server_id|N|Y|N|
||os-getVNCConsole|N|Y|N|
|Reboot server|tenant_id|N|Y|Y|
||server_id|N|Y|Y|
||reboot|N|Y|Y|

## Servers password (servers, os-server-password)
|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--
|Show server password|tenant_id|N|Y|Y|
||server_id|N|Y|Y|
|Clear admin password|

## Server metadata (servers, metadata)
|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--
|List all metadata|
|Create or replace metadata items|tenant_id|N|Y|Y|
||server_id|N|Y|Y|
|Update metadata items|
|Show metadata item details|
|Create or update metadata item|
|Delete metadata item|

## Flavors with extended attributes (flavors)
|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--
|List flavors|tenant_id|N|Y|Y|
|Show flavor details|tenant_id|N|Y|Y|
||flavor_id|N|Y|Y|
|List flavors with details|tenant_id|N|Y|Y|

## Keypairs (keypairs)
|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--
|List keypairs|tenant_id|N|Y|Y|
|Create or import keypair|tenant_id|N|Y|Y|
||name|N|Y|Y|
||type|Y|Y|Y|
||public_key|Y|Y|Y|
||user_id|Y|Y|Y|
|Delete keypair|tenant_id|N|Y|Y|
||keypair_name|N|Y|Y|
|Show keypair details|tenant_id|N|Y|Y|
||keypair_name|N|Y|Y|

## Quota class
|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--
|Show quota|tenant_id|N|Y|Y|
||class_id|N|Y|Y|
|Update quota|tenant_id|N|Y|Y|
||class_id|N|Y|Y|

## Quota sets
|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--|:--|:--|:--
|Show default quotas|tenant_id|N|Y|Y|


## Extensions (extensions)
## Images
## Image metadata
## Guest agents
## Host aggregates
## Assisted volume snapshots
## Availability zones
## Bare metal nodes
## Servers with block device mapping format
## Cells
## Root certificates
## Cloudpipe
## Server consoles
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
## Security groups
## Rules for default security group
## Rules for security group
## Create external events
## Server groups
## Usage reports
## Project networks
## Volume extension
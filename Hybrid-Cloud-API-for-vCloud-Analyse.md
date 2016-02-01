# Compute API
[All Compute V2 Analysis](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/compute-api_v2.tsv)
## Servers (servers)
|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--:|:--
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
||imageRef|N|Y|Y|
||flavorRef|N|Y|Y|
||networks:uuid|Y|Y|Y|
||networks:port|Y|Y|Y|
||networks:fixed_ip|Y|Y|Y|
||metadata|Y|Y|Y|
||personality|Y|Y|Y|directly inject file
||block_device_mapping_v2|Y|Y|Y|
||device_name|N|Y|Y|
||source_type|N|Y|Y|only support volume
||destination_type|N|Y|Y|only support volume
||delete_on_termination|N|Y|Y|
||guest_format|N|Y|N|Don't know how to use
||boot_index|N|Y|Y|
||config_drive|N|Y|N|
||key_name|N|Y|Y|
||os:scheduler_hints|Y|Y|N|Only one host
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
||accessIPv6|N|Y|Y|
||diskConfig|N|Y|Y|
||name|N|Y|Y|
|Delete server|tenant_id|N|Y|Y|Delete Container + Delete VM
||server_id|N|Y|Y|

## Servers actions (servers, action)
|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--:|:--
|Start server|tenant_id|N|Y|Y|
||server_id|N|Y|Y|
||os-start|N|Y|Y|
|Stop server|tenant_id|N|Y|Y|
||server_id|N|Y|Y|
||os-stop|N|Y|Y|
|Create image|tenant_id|N|Y|?|
||server_id|N|Y|?|
||createImage|N|Y|?|
|Attach volume|tenant_id|N|Y|Y|
||server_id|N|Y|Y|
||attach:volume_id|N|Y|Y|
||attach:device|Y|Y|Y|
||attach:disk_bus|Y|Y|N|
||attach:device_type|Y|Y|N|do not support cdrom,floppy
|Get VNC console|tenant_id|N|Y|Y|
||server_id|N|Y|Y|
||os-getVNCConsole|N|Y|Y|
|Reboot server|tenant_id|N|Y|Y|
||server_id|N|Y|Y|
||reboot|N|Y|Y|

## Servers password (servers, os-server-password)
|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--:|:--
|Show server password|tenant_id|N|Y|Y|
||server_id|N|Y|Y|
|Clear admin password|

## Server metadata (servers, metadata)
|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--:|:--
|List all metadata|
|Create or replace metadata items|tenant_id|N|Y|Y|
||server_id|N|Y|Y|
|Update metadata items|
|Show metadata item details|
|Create or update metadata item|
|Delete metadata item|

## Flavors with extended attributes (flavors)
|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--:|:--
|List flavors|tenant_id|N|Y|Y|
|Show flavor details|tenant_id|N|Y|Y|
||flavor_id|N|Y|Y|
|List flavors with details|tenant_id|N|Y|Y|

## Keypairs (keypairs)
|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--:|:--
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
|:--|:--|:--:|:--:|:--:|:--
|Show quota|tenant_id|N|Y|Y|
||class_id|N|Y|Y|
|Update quota|tenant_id|N|Y|Y|
||class_id|N|Y|Y|

## Quota sets
|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--:|:--
|Show default quotas|tenant_id|N|Y|Y|

# Main Process Analysis
## Basic Architecture
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/MP1.PNG)

## Create Server With Image
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/MP2.PNG)

## Create Server With Volume
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/MP3.PNG)

## Create Image From Server(Image Backend)
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/MP4.PNG)


# BLOCK STORAGE API
vCloud only supports create/delete empty disk, attach/detach/resize disk, so it doesn't support backups and snapshots.
## Volumes

|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--:|:--|
|Create volume|tenant_id|N|Y|Y||
||availability_zone|Y|Y|Y||
||source_volid|Y|Y|Y|Create/copy?|
||consistencygroup_id|Y|N|N||
||description|Y|Y|Y||
||multiattach|Y|N|N||
||snapshot_id|Y|Y|?|Check snapshots section|
||size|N|Y|Y||
||name|Y|Y|Y||
||imageRef|Y|Y|Y||
||volume_type|Y|N|Y||
||metadata|Y|N|Y||
|List|tenant_id|N|Y|Y||
||sort|Y|Y|Y||
||limit|Y|Y|Y||
||marker|Y|Y|Y||
|List with details|tenant_id|N|Y|Y||
||sort|Y|Y|Y||
||limit|Y|Y|Y||
||marker|Y|Y|Y||
|Show volume|tenant_id|N|Y|Y||
||volume_id|N|Y|Y||
|Delete volume|tenant_id|N|Y|Y||
||volume_id|N|Y|Y||
|Attach volume|tenant_id|N|Y|Y||
||volume_id|N|Y|Y||
||os-attach:instance_uuid|Y|Y|Y||
||os-attach:host_name|Y|Y|Y||
||os-attach:mountpoint|Y|Y|Y||
|Upload volume|tenant_id|N|Y|?||
||volume_id|N|Y|?||
||os-volume_upload:image_name|N|Y|?||
||os-volume_upload:container_format|Y|Y|?||
||os-volume_upload:disk_format|Y|Y|?||
||os-volume_upload:force|Y|Y|?||
|Update volume|||N|N||
|Show metadata|||N|Y||
|Update metadata|||N|Y||

## Quotas

|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--:|:--|
|Show quota|tenant_id|N|Y|Y|Openstack builtin|
||tenant_id|N|Y|Y||
||usage|Y|Y|Y||
|Update quota|tenant_id|N|Y|Y||
||tenant_id|N|Y|Y||
||quota_set|N|Y|Y||
||gigabytes|N|Y|Y||
||snapshots|N|Y|Y||
||volumes|N|Y|Y||
|Get default|tenant_id|N|Y|Y||
|Delete quota|tenant_id|N|Y|Y||
||tenant_id|N|Y|Y||
|Show for user|||N|N||
|Show details for user|||N|N||
|Update for user|||N|N||
|Delete for user|||N|N||

## Backups

|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--:|:--|
|Create backup|tenant_id|N|Y|?|By swift?|
||backup|N|Y|?||
||container|N|Y|?||
||name|N|Y|?||
||description|N|Y|?||
||volume_id|N|Y|?||
||incremental|Y|Y|?||
|List backups|tenant_id|N|Y|?||
||sort_key|Y|Y|?||
||sort_dir|Y|Y|?||
||limit|Y|Y|?||
||marker|Y|Y|?||
|List backups details|tenant_id|N|Y|?||
||sort_key|Y|Y|?||
||sort_dir|Y|Y|?||
||limit|Y|Y|?||
||marker|Y|Y|?||
|Show backup|tenant_id|N|Y|?||
||backup_id|N|Y|?||
|Delete backup|tenant_id|N|Y|?||
||backup_id|N|Y|?||
|Restore backup|tenant_id|N|Y|?||
||backup_id|N|Y|?||
||restore|N|Y|?||
||volume_id|Y|Y|?||
||name|Y|Y|?||
|Force-delete backup|tenant_id|N|Y|?||
||backup_id|N|Y|?||
||os-force_delete|N|Y|?||

## Snapshots

|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--:|:--|
|Create snapshot|tenant_id|N|Y|?|By deploying third storage driver on vCloud?|
||snapshot|N|Y|?||
||name|Y|Y|?||
||description|Y|Y|?||
||new_size|Y|Y|?||
||volume_id|Y|Y|?||
||force|Y|Y|?||
|List snapshots|tenant_id|N|Y|?||
||sort_key|Y|Y|?||
||sort_dir|Y|Y|?||
||limit|Y|Y|?||
||marker|Y|Y|?||
|List snapshots details|tenant_id|N|Y|?||
|Show snapshot|tenant_id|N|Y|?||
||snapshot_id|N|Y|?||
|Delete snapshot|tenant_id|N|Y|?||
||snapshot_id|N|Y|?||
|Update snapshot|||N|?||

## Volume types

|OpenStack API|Parameters|Optional?|FusionSphere Support?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--:|:--|
|Create |tenant_id|N|N|Y||
||name|Y|N|Y||
||description|Y|N|Y||
||is_public|Y|N|Y||
||extra_specs|Y|N|Y||
|List |tenant_id|N|Y|Y||
|Show |tenant_id|N|N|Y||
||volume_type_id|N|N|Y||
|Delete|tenant_id|N|N|Y||
||volume_type_id|N|N|Y||
|Update|tenant_id|N|N|Y||
||volume_type_id|N|N|Y||
||name|Y|N|Y||
||description|Y|N|Y||
||is_public|Y|N|Y||
||extra_specs|Y|N|Y||
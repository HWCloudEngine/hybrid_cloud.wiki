# Compute API
[All Compute V2 Analysis](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/compute-api_v2.tsv)

**FusionSphere published the following supported APIs:**
## Servers (servers)
|OpenStack API|Parameters|Optional?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--
|List servers|tenant_id|N|Y|Original DB search|
||changes-since|Y|Y|
||image|Y|Y|
||flavor|Y|Y|
||name|Y|Y|
||status|Y|Y|
||host|Y|Y|
||limit|Y|Y|
||marker|Y|Y|
|Create server|tenant_id|N|Y|Create VM + Create Container|
||security_groups|Y|Y|Linux bridge + iptables|
||user_data|Y|Y|Openstack userdata|
||availability_zone|Y|Y|
||imageRef|N|Y|
||flavorRef|N|Y|
||networks:uuid|Y|Y|
||networks:port|Y|Y|
||networks:fixed_ip|Y|Y|
||metadata|Y|Y|
||personality|Y|Y|directly inject file
||block_device_mapping_v2|Y|Y|
||device_name|N|Y|
||source_type|N|Y|support volume/image/snapshot
||destination_type|N|Y|support volume
||delete_on_termination|N|Y|
||guest_format|N|N|
||boot_index|N|Y|
||config_drive|N|N|
||key_name|N|Y|
||os:scheduler_hints|Y|N|Only one host
||OS-DCF:diskConfig|Y|N|
|List details for servers|tenant_id|N|Y|
||changes-since|Y|Y|
||image|Y|Y|
||flavor|Y|Y|
||name|Y|Y|
||status|Y|Y|
||host|Y|Y|
||limit|Y|Y|
||marker|Y|Y|
|Show server details|tenant_id|N|Y|
||server_id|N|Y|
|Update server|tenant_id|N|Y|
||server_id|N|Y|
||accessIPv4|N|Y|
||accessIPv6|N|Y|
||diskConfig|N|Y|
||name|N|Y|
|Delete server|tenant_id|N|Y|Delete Container + Delete VM
||server_id|N|Y|

## Servers actions (servers, action)
|OpenStack API|Parameters|Optional?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--
|Start server|tenant_id|N|Y|
||server_id|N|Y|
||os-start|N|Y|
|Stop server|tenant_id|N|Y|
||server_id|N|Y|
||os-stop|N|Y|
|Create image|tenant_id|N|Y|
||server_id|N|Y|
||createImage|N|Y|
|Attach volume|tenant_id|N|Y|
||server_id|N|Y|
||attach:volume_id|N|Y|
||attach:device|Y|Y|
||attach:disk_bus|Y|N|
||attach:device_type|Y|N|do not support cdrom,floppy
|Get VNC console|tenant_id|N|Y|
||server_id|N|Y|
||os-getVNCConsole|N|Y|
|Reboot server|tenant_id|N|Y|
||server_id|N|Y|
||reboot|N|Y|

## Servers password (servers, os-server-password)
|OpenStack API|Parameters|Optional?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--
|Show server password|tenant_id|N|Y|
||server_id|N|Y|

## Server metadata (servers, metadata)
|OpenStack API|Parameters|Optional?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--
|Create or replace metadata items|tenant_id|N|Y|
||server_id|N|Y|

## Flavors with extended attributes (flavors)
|OpenStack API|Parameters|Optional?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--
|List flavors|tenant_id|N|Y|
|Show flavor details|tenant_id|N|Y|
||flavor_id|N|Y|
|List flavors with details|tenant_id|N|Y|

## Keypairs (keypairs)
|OpenStack API|Parameters|Optional?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--
|List keypairs|tenant_id|N|Y|
|Create or import keypair|tenant_id|N|Y|
||name|N|Y|
||type|Y|Y|
||public_key|Y|Y|
||user_id|Y|Y|
|Delete keypair|tenant_id|N|Y|
||keypair_name|N|Y|
|Show keypair details|tenant_id|N|Y|
||keypair_name|N|Y|

## Quota class
|OpenStack API|Parameters|Optional?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--
|Show quota|tenant_id|N|Y|
||class_id|N|Y|
|Update quota|tenant_id|N|Y|
||class_id|N|Y|

## Quota sets
|OpenStack API|Parameters|Optional?|Hybrid Cloud Support?|Solution|
|:--|:--|:--:|:--:|:--
|Show default quotas|tenant_id|N|Y|

# Main Process Analysis
## Basic Architecture
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/MP1.PNG)

- **Nova-Jacket-driver:** A nova-compute driver, responsible for creating vm, interact with the container running in the vm.
- **Cinder-Jacket-driver:** A cinder-volume driver, responsible for creating volume, attach volume to the vm.
- **Agent:** A agent running in the vm, accept the request from jacket driver and then interact with docker.
- **Docker App Repository:** Store the docker application images for cascade openstack.


## Create Server With Image
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/MP2.PNG)

Main process:
- Find the base image in the vCloud Director.
- Use the base image to create base vm in vCloud Director.
- Start the base vm. When the base vm started, it will do initialization(Config the network, start the agent).
- Driver call the api to make the agent download the specified docker app image from the repository.
- Create a new disk with the specified flavor for the base vm in vCloud Director.
- Format the disk and mount the disk to the docker data path(/var/lib/docker/aufs).
- Load the docker app image.
- Run a docker app with the image.
- Do the network config in the base vm, connect the network between the container and the vSwitch.

## Create Server With Volume
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/MP4.PNG)

Main process:
- Find the base image in the vCloud Director.
- Use the base image to create base vm in vCloud Director.
- Start the base vm. When the base vm started, it will do initialization(Config the network, start the agent).
- Attach the disk to the base vm.
- Mount the disk to the docker data path(/var/lib/docker/aufs).
- Load the docker app image.
- Run a docker app with the image.
- Do the network config in the base vm, connect the network between the container and the vSwitch.

## Create Image From Server(Image Backend)
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/MP3.PNG)

Main process:
- Call the api to the base vm, create a docker app image and save it in the base vm.
- Create a new docker image with image file to the repository.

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
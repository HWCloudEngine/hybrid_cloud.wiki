# Compute API
[All Compute V2 Analysis](https://github.com/llhuii/hybrid_cloud_images/blob/master/nova_api.pdf)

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
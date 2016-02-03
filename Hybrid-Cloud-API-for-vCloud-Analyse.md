# Compute API
[All Compute V2 Analysis](https://github.com/llhuii/hybrid_cloud_images/blob/master/nova_api.pdf)
(Y:Release Support, Y1:Verified Support)

## Basic Architecture
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/MP1.PNG)

- **Nova-Jacket-driver:** A nova-compute driver, responsible for creating vm, interact with the container running in the vm.
- **Cinder-Jacket-driver:** A cinder-volume driver, responsible for creating volume, attach volume to the vm.
- **Agent:** A agent running in the vm, accept the request from jacket driver and then interact with docker.
- **Docker App Repository:** Store the docker application images for cascade openstack.

## Solution Introduction in Brief
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/MP5.PNG)

- Driver will create a base vm with agent running in it, later driver can control the docker through the agent.
- A data volume(independent disk) will be created and attached to the base vm, its size is the associated vm flavor disk size.
- Driver will config the root of the docker runtime to the data volume and download the docker app image to the base vm.
- Load or import the docker app image to the docker, and run a new docker app.

## Issues to be solve
There are still some issues to be solve for this solution.
- Image convert.
- How to attach a volume to the docker app without rebooting?

# Main Process Analysis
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

[Block Storage API V2 Analysis](https://github.com/llhuii/hybrid_cloud_images/blob/master/cinder_api.pdf)


A specific base VM which offers file download/upload features is created when installing vCloud environment in order to vCloud volume data operations.
##Create Volume
![](https://github.com/llhuii/hybrid_cloud_images/blob/master/vCloud_Volume_0.png)

#### From Snapshot
1. Create an empty volume by vCloud api
2. Attach the new volume into the specific VM by vCloud api
3. Download snapshot into local file
4. Upload snapshot into new volume path
5. Detach the volume

#### From Volume
1. Create an empty volume by vCloud api
2. Attach the new volume into the specific VM by vCloud api
3. Attach the source volume into the specific VM by vCloud api
4. In the specific VM, cp source volume into new volume
5. Detach the two volumes by vCloud api

#### From Image
1. Create an empty volume by vCloud api
2. Attach the new volume into the specific VM by vCloud api
3. Download Image by glance api
4. Convert qcow2 image into docker image format or docker image into raw format
5. Upload the image content into volume
6. Detach the volume by vCloud api

#### From none
Create an empty volume by vCloud api

## Volume Actions, Snapshot
![](https://github.com/llhuii/hybrid_cloud_images/blob/master/vCloud_Volume_1.png)
#### Attach Volume to Server
1. Attach Volume into base VM by vCloud api
1. Attach the device into the containter in base VM

#### Detach Volume to Server
1. Detach the device from the corresponding containter in base VM
1. Detach Volume by vCloud api

#### Upload into Image
1. Attach Volume into the specific VM by vCloud api
1. Convert into docker image format in the specific VM
1. Download the docker image locally in compute node
1. Upload into glance by glance api
1. Detach the volume by vCloud api

#### Create Volume Snapshot
Same to create volume from volume

## Backup
![](https://github.com/llhuii/hybrid_cloud_images/blob/master/vCloud_Volume_2.png)
#### Create Backup
1. Attach volume to the specific VM
1. Download volume into local file in computer node
1. Upload backup by backup driver, e.g. openstack swift
1. Detach the volume

#### Restore Backup
1. Create empty volume if not exists
1. Attach the volume to the specific VM
1. Download volume into local file in computer node
1. Upload into the volume
1. Detach the volume

# Appdendix
## Shared storage in vCloud Director
If we want to use the independent disks(volume) in vCloud Director, we should config the storage policy and use the shared storage. Otherwise, it can't be attached to other vm if they are not on the same host. 

Actually, VMware suggest we should use the shared storage and disable the local storage(http://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2045534).

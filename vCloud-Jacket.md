# Architecture Design

## Layer 0
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/vcloud-jacket.PNG)
### Modules Description
- vCloud-compute-driver:
 - Abstracts the AWS provider cloud APIs and services through pyvcloud, providing nova driver computing APIs.
 - Plug_vif and unplug_vif for instance running in the vCloud.
- vCloud-volume-driver:
 - Abstracts the vCloudprovider cloud APIs and services through pyvcloud, providing cinder volume APIs.

### Interfaces Description
**ITF-NCI :** Fully compatible with standard openstack nova compute driver south plugin APIs

**ITF-CBI :** Fully compatible with standard openstack cinder volume driver south plugin APIs

**ITF-HAI :** Plug vif, unplug vif and get vifs for instance

**ITF-VDI :** Use Pyvcloud unified interface call standard AWS provider APIs

## Layer 1
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/lay1-vcloud.PNG)
### Modules Description
- Nova-driver:
 - Nova compute driver implements for vCloud.
 - Plug_vif and unplug_vif for instance running in the vCloud.
- Cinder volume-driver:
 - Cinder volume driver implements for vCloud.
- vCloud client:
 - vCloud client util tools, used for login, session check, api call.
- Hyper API:
 - Provide vm interface info query for hyper agent.
 - Plug_vif and unplug_vif for instance.
 - Create/Start/Stop/Delete/Config container for instance.
- Pyvcloud:
 - Pyvlcoud is a Python library which can allows to manage vcloud resources use API.

### Interfaces Description

#### ITF-NDI : Compute APIs

|vCloud API|Describe|
|:--|:--
|get_vdc|Query vdc info
|get_vapp|Query vapp info
|get_vcloud_vapp_status|Query vapp running status
|power_off_vapp|Power off vapp
|power_on_vapp|Power on vapp
|delete_vapp|Delete vapp
|reboot_vapp|Soft reboot vapp
|insert_media|Attach iso to vm
|delete_metadata_iso|Delete iso
|create_vapp|Create vapp
|query_task|Query task execute info

#### ITF-BDI : Volume APIs

|vCloud API|Describe|
|:--|:--
|get_vdc|Query vdc info
|get_vapp|Query vapp info
|add_disk|Create an empty disk for vm
|delete_disk|Delete a disk

#### ITF-NHI : Nova Compute RPC APIs

|API Name|Describe|
|:--|:--
|get_vifs_for_instance|Query virtural interface for vm
|plug|Plug virtual interface to vm
|unplug|Unplug virtual interface from vm

# Key Feature Design

## Spawn VM from image

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/key-feature1.PNG)

Main process:
- Find the associated vapp template in vCloud Director/vCloud Air.
- Prepare server metadata data with iso file, upload to vCloud.
- Create vapp with proper network interface. After vapp is created, insert the iso file , config the vapp network mapping and start vapp.
- When the vapp started, with the metadata info, it will be configured to connect to hyper-api and neutron server.
- Hyper-agent will get the tenant vm info(image, port...),  then fetch the images from the image Repo, create and config the container.
- Start neutron openvswitch agent, security group and tunnel will be configured. 
- Start the container.

## Spawn VM from volume

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/key-feature4.PNG)

Main process:
- Find the associated vapp template in vCloud Director/vCloud Air.
- Prepare server metadata data with iso file, upload to vCloud.
- Create vapp with proper network interface. After vapp is created, insert the iso file , config the vapp network mapping.
- Create and attach disk to the vm in vapp and start the vapp.
- When the vapp started, with the metadata info, it will be configured to connect to hyper-api and neutron server.
- Hyper-agent will get the tenant vm info(image, port...),  then fetch the images from the image Repo, create and config the container.
- Config the container rootfs to the path of the disk.
- Start neutron openvswitch agent, security group and tunnel will be configured.
- Start the container.

# Feature Specifications

## Function
|OpenStack API|Sub API|Support|
|:--|:--|:--|:--
|Create Server|from Image|Y
||with multi-volume|Y
||with multi-port|Y
||with fixed IP|Y
||DHCP|Y
||Security Group|Y
|Delete Server|Terminate Volumes|Y
||Not Terminate Volumes|Y
|Start Server||Y
|Stop Server||Y
|Restart Server||Y
|Attach Volume||Y
|Detach Volume||Y
|Attach Port||Y
|Detach Port||Y
|MetaData||Y
|Keypair||Y

## Performance
In accordance with supporting at least 1000 vms, the installation and deployment of virtual machine specification as follows:

|Resource|Specification|
|:--|:--
|vCpu|4|
|Memory|8G|
|Disk|250G|
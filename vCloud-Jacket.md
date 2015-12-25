# Architecture Design

## Layer 0
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/vcloud-jacket.PNG)
### Modules Description
- vCloud-compute-driver:
 - Abstracts the AWS provider cloud APIs and services through pyvcloud, providing nova driver computing APIs.
 - Plug_vif and unplug_vif for instance running in the vCloud.
- vCloud-volume-driver:
 - Abstracts the vCloudprovider cloud APIs and services through pyvcloud, providing cinder volume APIs.
- Pyvcloud:
 - Pyvlcoud is a Python library which can allows to manage vcloud resources use API.

### Interfaces Description
**ITF-NCI :** Fully compatible with standard openstack nova compute driver south plugin APIs

**ITF-CBI :** Fully compatible with standard openstack cinder volume driver south plugin APIs

**ITF-AWI :** Use Pyvcloud unified interface call standard vCloud provider APIs

# Key Feature Design

# Feature Specifications

## Function
|OpenStack API|Sub API|Support|
|:--|:--|:--|:--
|Create Server|from Image|Y
||from volume|Y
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
|vCpu|20|
|Memory|256G|
|Disk|500G|
|IOPS of the Disk|150|
|Bandwidth of vNic|1G|
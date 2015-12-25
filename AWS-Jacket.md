# Architecture Design

## Layer 0
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/aws-jacket.PNG)
### Modules Description
- AWS-compute-driver:
 - Abstracts the AWS provider cloud APIs and services through Apache libcloud, providing nova driver computing APIs.
 - Plug_vif and unplug_vif for instance running in the AWS.
- AWS-volume-driver:
 - Abstracts the AWS provider cloud APIs and services through Apache libcloud, providing cinder volume APIs.
- Apache libcloud:
 - Apache Libcloud is a Python library which can allows to manage different cloud resources through a unified and easy to use API.

### Interfaces Description
**ITF-NCI :** Fully compatible with standard openstack nova compute driver south plugin APIs

**ITF-CBI :** Fully compatible with standard openstack cinder volume driver south plugin APIs

**ITF-AWI :** Use Apache Libcloud unified interface call standard AWS provider APIs

# Key Feature Design

# Feature Specifications

## Function
|OpenStack API|Sub API|Support|Solution|
|:--|:--|:--|:--|:--
|Create Server|from Image|Y|Create VM + lxc-create
||from volume|Y|Create + Attach Volume to Server + lxc-create
||with multi-volume|Y|Create + Attach Volume to Server + lxc-create
||with multi-port|Y|Create + Attach Port to Server + lxc-create
||with fixed IP|Y|depend on the overlay network
||DHCP|Y|depend on the overlay network
||Security Group|Y|depend on the overlay network
|Delete Server|Terminate Volumes|Y|Delete Server
||Not Terminate Volumes|Y|Delete Server
|Start Server||Y|Start Sever + lxc-start
|Stop Server||Y|lxc-stop + Stop Server
|Pause ||Y|lxc-freeze
|Restart Server||Y|lxc-stop + Retart Server + lxc-start
|Resize||Y|Create New Server + Data Copy + Delete Old Server
|Attach Volume||Y|Attach Volume
|Detach Volume||Y|Detach Volume
|Attach Port||Y|OVS/BR command + modify lxc configuation
|Detach Port||Y|OVS/BR command + modify lxc configuation
|Create Image|Create from Image|Y|lxc-stop + copy rootfs
||Create from Volume|Y|lxc-stop + Create Image
|MetaData||Y|depend on the overlay network
|Keypair||Y|depend on the overlay network

## Performance
In accordance with supporting at least 1000 vms, the installation and deployment of virtual machine specification as follows:

|Resource|Specification|
|:--|:--
|vCpu|20|
|Memory|256G|
|Disk|500G|
|IOPS of the Disk|150|
|Bandage of vNic|1G|

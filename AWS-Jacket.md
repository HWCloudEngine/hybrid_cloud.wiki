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
|Pause ||Y
|Restart Server||Y
|Resize||Y
|Attach Volume||Y
|Detach Volume||Y
|Attach Port||Y
|Detach Port||Y
|Create Image|Create from Image|Y
||Create from Volume|Y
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
|Bandage of vNic|1G|

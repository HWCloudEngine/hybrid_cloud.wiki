# Architecture Design

## Layer 0

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/Cloud-Management-Service/image/cms-level-0.PNG)

### Modules Description
Cloud Management Service (CMS) is the main project in the HybridCloud Orchestration program. It implements an orchestration engine to access multiple types of cloud, such as aws public cloud, Vmware private cloud, and Openstack cloud, to the HybridCloud system, and then, the HybridCloud system can mange the resource in the accessed cloud. Cloud Management Service provides standard Restful interface, but you can also use heat to call the private python interface to use it.
### Interfaces Description

## Layer 1

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/Cloud-Management-Service/image/cms-level-1.PNG)

### Modules Description
**CMS-API**

The CMS-API component provides a native ReST API that processes API requests by sending them to the CMS-ADDCLOUDENGINE, FS-GATEWAY and HWS-GATEWAY over RPC.

**CMS-OBJMAP**

CMS-OBJMAP map the object of the HybridCloud system to the object of another access cloud.

**CMS-ADDCLOUDENGINE**

The CMS-ADDCLOUDENGINE does the main work of installing the component, i.e., vpn, HybridCloud cascaded vm, over layer storage cluster in access cloud, and proxy service in local system, which are necessary to the HybridCloud system. The cms-access will then configure the HybridCloud system and the installed component.
The CMS-ADDCLOUDENGINE use different install driver to install component in different cloud.

***AWS-DRIVER***

AWS-DRIVER is utilized to install the components in AWS cloud.

***vCloud-DRIVER***
vcloud-installer-adapter is utilized to install the components in vmwarw private cloud.
OpenStack-DRICER: OpenStack-install-adapter is utilized to install the components in OpenStack cloud.
CMS-CONFENGINE
CMS-CONFENGINE does the main work of configurating the HybridCloud system and the installed component.
### Interfaces Description

# Object Design

# Key Feature Design

**add aws cloud**

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/Cloud-Management-Service/image/cms-add-aws-cloud.PNG)

**delete aws cloud**

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/Cloud-Management-Service/image/cms-delete-aws-cloud.PNG)

# Feature Specifications

## Function

## Performance

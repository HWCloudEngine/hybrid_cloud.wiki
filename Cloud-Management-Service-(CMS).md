# Architecture Design

## Layer 0

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/Cloud-Management-Service/image/cms-level-0.PNG)

### Modules Description

Cloud Management Service (CMS) is the main project in the HybridCloud Orchestration program. It implements an orchestration engine to access multiple types of cloud, such as aws public cloud, Vmware private cloud, and Openstack cloud, to the HybridCloud system, and then, the HybridCloud system can mange the resource in the accessed cloud. Cloud Management Service provides standard Restful interface, but you can also use heat to call the private python interface to use it.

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

vCloud-DRIVER is utilized to install the components in vmwarw private cloud.

***OpenStack-DRICER***

OpenStack-DRICER is utilized to install the components in OpenStack cloud.

**CMS-CONFENGINE**

CMS-CONFENGINE does the main work of configurating the HybridCloud system and the installed component.

### Interfaces Description
#### heat resource type
We add a new resource type in Heat, so we can also use heat-engine to add a cloud to hybrid cloud system.

** Cloud
#### Parameters
|Parameter|Type|Description|
|:--|:--|:--|:--
|CLOUD_TYPE|string|"AWS", "vCloud", "OpenStack".
|REGION_NAME|plain|string|Region name.
|AVAILABILITY_ZONE|string|Availability zone.
|AZNAME|string|The name of the Availability zone.
|ACCESS_KEY|string|Acesskey of aws.
|SECRET_KEY|string|Secretkey of aws.
|public_ip|plain|string|Public ip of the cloud.
|ENABLE_NETWORK_CROSS_CLOUDS|boolean|Layer 2 HyperNet over this cloud to others.
|DRIVER_TYPE|string|"agent"or"agentless".

see [[Cloud Management Service (CMS) API v1.0|Cloud Management Service (CMS) API v1.0]] for api details.

# Object Design

**AWS CLOUD**

|Object|Description|
|:--|:--
|cloud_id|id of the cloud.
|region_name|the region name on AWS cloud the cloud install.
|az|the availability zone id on AWS cloud the cloud install.
|az_name|the name of the cloud in hybrid cloud system.
|EnableNetworkCrossClouds|whether the cloud can connect to other cloud.

# Key Feature Design

**add aws cloud**

1. distribute network configuration, such as subnet and IP, for each component. Each cloud should have different network configuration.
2. Install vpn, HybridCloud cascaded vm, over layer storage cluster in aws cloud, and install proxy service in local system.
3. Configure the HybridCloud system and the installed components.
4. Register cloud to the CMS-OBJMAP.

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/Cloud-Management-Service/image/cms-add-aws-cloud.PNG)

**delete aws cloud**

1. Uninstall components which we installed on AWS cloud.
2. Configure cascading host and proxy service, delete the cloud information.
3. Unregister cloud from the CMS-OBJMAP.

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/Cloud-Management-Service/image/cms-delete-aws-cloud.PNG)

# Feature Specifications

## Function

|Function|AWS|vCloud|Openstack|
|:--|:--|:--|:--
|add cloud|Y|-|-
|2 layer network connectivity|Y|-|-|
|disaster recovery|Y|-|-

## Performance

|Resource|Specification|
|:--|:--
|vCpu|4|
|Memory|8G|
|Disk|250G|
|IOPS of the Disk|150|
|Bandwidth of vNic|1G|
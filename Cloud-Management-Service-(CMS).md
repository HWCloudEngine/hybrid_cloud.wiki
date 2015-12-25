# Architecture Design

## Layer 0

### Modules Description
Cloud Management Service (CMS) is the main project in the HybridCloud Orchestration program. It implements an orchestration engine to access multiple types of cloud, such as aws public cloud, Vmware private cloud, and Openstack cloud, to the HybridCloud system, and then, the HybridCloud system can mange the resource in the accessed cloud. Cloud Management Service provides standard Restful interface, but you can also use heat to call the private python interface to use it.
### Interfaces Description

## Layer 1

### Modules Description
**cms-api**

The cms-api component provides a native ReST API that processes API requests by sending them to the cms-access-manager and cms-object-manager over RPC.

**cms-access-manager**

The cms-access-manager does the main work of installing the component, i.e., vpn, HybridCloud cascaded vm, over layer storage cluster in access cloud, and proxy service in local system, which are necessary to the HybridCloud system. The cms-access will then configure the HybridCloud system and the installed component.
The cms-access-manager use different install driver to install component in different cloud.

**aws-installer-adapter**

aws-installer-adapter is utilized to install the components in AWS cloud.

**vcloud-installer-adapter**

vcloud-installer-adapter is utilized to install the components in vmwarw private cloud.

**OpenStack-install-adapter**

OpenStack-install-adapter is utilized to install the components in OpenStack cloud.

**Proxy-install-adapter**

Proxy-install-adapter is utilized to install the proxy service in local system.

**Configuration-manager**

Configuration-manager does the main work of configurating the HybridCloud system and the installed component.

**cms-object-manager**

cms-object-manager map the object of the HybridCloud system to the object of another access cloud.
### Interfaces Description

# Object Design

# Key Feature Design

# Feature Specifications

## Function

## Performance

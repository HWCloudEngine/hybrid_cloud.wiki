# Architecture Design

## Layer 0
[[https://raw.githubusercontent.com/llhuii/hybrid_cloud_images/master/fs_gw_arch.png]]

### Modules Description
#### Proxy

It intercepts the requests which the hybrid proxy could forward to the private cloud api(i.e. FusionSphere openstack), renews hybrid resource(currently Project, Flavor, Image) with the corresponding private resource, and dispatches the request to the private cloud.

#### Rest API
It accepts the private cloud resource association requests from Cloud Manager Service(CMS), and stores the association into database where the FS Gateway Proxy can retrieve the association from.

### Interfaces Description
#### Proxy
It is a restful proxy.

#### Rest API
All objects involve five operators: list, create, get, update, delete.

|Object|Description|
|:--|:--
|User|The user of the cloud, contain these information:  name, password, region, description(optional).
|Project Association|The project Association, contain these information: hybrid project id, project id, region name, user object.
|Image Association|The image Association, contain these information: hybrid image id, image id, region name.
|Flavor Association|The flavor Association, contain these information: hybrid flavor id, flavor id, region name.
|Network Association|The network Association, contain these information: hybrid network id, network id, region name.

See [[FS Gateway API v1.0|https://github.com/Hybrid-Cloud/hybrid_cloud/wiki/FS-Gateway-API-v1.0]] for more details.

# Object Design

# Key Feature Design



# Feature Specifications

## Function

## Performance


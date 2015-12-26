# Architecture Design

## Layer 0
[[https://raw.githubusercontent.com/llhuii/hybrid_cloud_images/master/fs_gw_arch.png]]

### Modules Description
#### Forwarding hybrid requests

1. Intercept the requests which the hybrid proxy could forward to the private cloud api
2. Obtain hybrid resource ids(currently Project, Flavor, Image, Network)
3. Rename it with the corresponding cloud resource id
4. Dispatches the request to the private cloud

#### Object Mapping Manager API
1. Accepts the private cloud resource association requests from Cloud Manager Service(CMS)
2. Stores the resource association into database where the FS Gateway Proxy can retrieve the association from.

### Interfaces Description
|Interface|Model|Description
|:--|:--|:--
|ITF-FS-GWI|Restful|Forwarding API and Object Mapping Manager.

## Layer 1

[[https://raw.githubusercontent.com/llhuii/hybrid_cloud_images/master/fs_gw_arch_1.png]]
### Modules Description
|Resouce|Forwarding|Mapping Manager|Description
|:--|:--|:--|:--
|Project|ProjectHint|User, Project|Implement project mapping.
|Flavor|FlavorHint|Flavor|Implement flavor mapping.
|Image|ImageHint|Image|Implement image mapping.
|Network|NetworkHint|Network|Implement network mapping.
### Interfaces Description


# Object Design
All objects involve five operators: list, create, get, update, delete.


|Object|Description|
|:--|:--
|User|The user of the cloud: name, password, region, description(optional).
|Project Association|Hybrid project id, project id, region name, user object.
|Image Association|Hybrid image id, image id, region name.
|Flavor Association|Hybrid flavor id, flavor id, region name.
|Network Association|Hybrid network id, network id, region name.

See [[FS Gateway API v1.0|https://github.com/Hybrid-Cloud/hybrid_cloud/wiki/FS-Gateway-API-v1.0]] for api details.

# Key Feature Design

The main parts to be replaced are url path, request body, header, and response body.

|Part|Hybrid Resource|Description
|:--|:--|:--
|Path|Project|Replace it with the cloud project id.
||Image|Replace it with the cloud image id.
|Header|HTTP_X_AUTH_TOKEN|Replace it with the cloud token.
|Request body|Project|Replace it with the cloud project id.
||Image|Replace it with the cloud image id.
||Flavor|Replace it with the cloud flavor id.
|Response|None|None|

How to get the hybrid resource id:

|Resource|Part|Retrieve Rule|
|:--|:--|:--|:--
|Project|Path|regexp: '^/+(v[-0-9.]+)/(?P\<project_id>[0-9a-f]{32})'|
||Path|Keystone api [[/tokens/{HTTP_X_AUTH_TOKEN}|http://developer.openstack.org/api-ref-identity-v2.html]]
||Request body|regexp: '"tenant_id": "(?P\<project_id>[0-9a-f]{32})"'
|Image|Path|regexp: '^/+(v[-0-9.]+)/images/(?P\<image_id>[-0-9a-zA-Z]+)'
||Request body|regexp: '"imageRef": "(?P\<image_id>[-0-9a-zA-Z]+)"'
|Flavor|Request body|regexp: '"flavorRef": "(?P\<flavor_id>[-0-9a-zA-Z]+)"'


# Feature Specifications

## Function

## Performance


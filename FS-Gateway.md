# Architecture Design

## Layer 0
[[https://raw.githubusercontent.com/llhuii/hybrid_cloud_images/master/fs_gw_arch.png]]

### Modules Description
Two main functions:
- Forwarding hybrid requests

 1\. Intercept the requests which the hybrid proxy could forward to the private cloud api.
   
 2\. Obtain hybrid resource ids(currently Project, Flavor, Image, ExtNet).
     
 3\. Rename it with the corresponding cloud resource id.

 4\. Dispatches the request to the private cloud.

- Object mapping manager

  1\. Accepts the private cloud resource association requests from Cloud Manager Service(CMS).

  2\. Stores the resource association into database where the FS Gateway Proxy can retrieve the association from.

### Interfaces Description
|API|Type|Description
|:--|:--|:--
|ITF-FSGI|Restful|Forwarding hybrid request and Object mapping manager.
|ITF-OpenStack|Restful|Call openstack api.
|ITF-Sql||

## Layer 1

[[https://raw.githubusercontent.com/llhuii/hybrid_cloud_images/master/fs_gw_arch_1.png]]
### Modules Description
|Model|Description
|:--|:--
|FSG-APIRouter|API router to forwarding framework and mapping manager.
|FSG-APIFwdFrk|Request forwarding framework.
|FSG-APIAstMng|Object mapping manager.
|Project Hint|Project replacement rule.
|Flavor Hint|Flavor replacement rule.
|Image Hint|Image replacement rule.
|ExtNet Hint|External network replacement rule.
### Interfaces Description


# Object Design
All objects involve five operators: list, create, get, update, delete.


|Object|Description|
|:--|:--
|User|The user of the cloud: name, password, region, description(optional).
|Project Association|Hybrid project id, project id, region name, user object.
|Image Association|Hybrid image id, image id, region name.
|Flavor Association|Hybrid flavor id, flavor id, region name.
|ExtNet Association|Hybrid external network id, external network id, region name.

See [[FS Gateway API v1.0|https://github.com/Hybrid-Cloud/hybrid_cloud/wiki/FS-Gateway-API-v1.0]] for api details.

# Key Feature Design

The main parts to be replaced are url path, request body, header, and response body. 
We can define rules by modifying a configuration file instead of code.

    # Example of config file
    # [name]
    ## header is field name, others is a python regular expression
    # path = regexp
    # header = field name
    # request = regexp
    # response = regexp
    
    [project]
    path = (?<=^/+v[-0-9.]+/)[0-9a-f]{32}
    request = (?<="tenant_id": ")[0-9a-f]{32}\b


The following table shows currently internal rules.

|Resource|Part|Rule|
|:--|:--|:--|:--
|Project|Path|regexp: (?<=^/+v[-0-9.]+/)[0-9a-f]{32}
||Path|Keystone api [[/tokens/{HTTP_X_AUTH_TOKEN}|http://developer.openstack.org/api-ref-identity-v2.html]]
||Request body|regexp: (?<="tenant_id": ")[0-9a-f]{32}\b
|Header|HTTP_X_AUTH_TOKEN|Replace it with the new generated cloud token.
|Image|Path|regexp: (?<=^/+v[-0-9.]+/images/)[-0-9a-zA-Z]+
||Request body|regexp: (?<="imageRef": ")[-0-9a-zA-Z]+
|Flavor|Request body|regexp: (?<="flavorRef": ")[-0-9a-zA-Z]+


# Feature Specifications

## Function
|Object|Action|Description|
|:--|:--|:--
|User|Add|Add a cloud user object.|
||List|List all users.|
||Show|Show a user detail.|
||Update|Update a user information.|
||Delete|Delete a user.|
|Association|Add|Add a resource association object(project, flavor, image, network).|
||List|List all the specified resouce association.|
||Show|Show an association detail.|
||Update|Update an association information.|
||Delete|Delete an association.|


## Performance

|Resource|Specification|Description|
|:--|:--|:--
|Request|Parallel = 500| Support 500 parallel requests.|
|Availability Zone|Number = 100| Support 100 AZs.|
|||
|User|name = 255|user name at most 255 characters.|
||password = 255|password at most 255.|
||description = 1023|optional description at most 1023.|
|Project association|hproject = 36|hybrid project id at most 36.|
||project = 36|cloud project id at most 36.|
||region = 255|cloud region name at most 255.|
|Flavor association|hflavor = 36|hybrid flavor id at most 36.|
||flavor = 36|cloud flavor id at most 36.|
||region = 255|cloud region name at most 255.|
|Image association|himage = 36|hybrid image id at most 36.|
||image = 36|cloud image id at most 36.|
||region = 255|cloud region name at most 255.|
|Network association|hnetwork = 36|hybrid network id at most 36.|
||network = 36|cloud network id at most 36.|
||region = 255|cloud region name at most 255.|
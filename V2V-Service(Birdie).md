
# Architecture Design

## Layer 0
[[https://raw.githubusercontent.com/llhuii/hybrid_cloud_images/master/v2v_service_0.png]]

### Modules Description
V2V service as a independent service in hybrid-cloud,which is used to migrate virtual machines and data volume cross different cloud.The
service can Significantly improve migration performance and don't depend on the function of export/import image of provider cloud
 
#### v2v service manager
the manager manage all v2v service at clouds,the entrance of Virtual machine clone

#### v2v service
* Providing virtual machine migrating and transaction list interface for v2v service manager.
* Interacting with openstack to do vm/volume operators.
* Telling v2v gateway to do data operators.

#### v2v gateway
Do truly data operators, mainly transferring and compressing data.

### Interfaces Description

|Interface|Model|Description
|:--|:--|:--
|ITF-V2VCOMI|Restful|V2V Composite interface.
|ITF-V2VI|Restful|Forwarding hybrid request and Object mapping manager.
|ITF-V2VGWI|RPC|Telling v2v gateway to do data operators.
|ITF-OpenStack|Restful|Call openstack api.

## Layer 1
[[https://raw.githubusercontent.com/llhuii/hybrid_cloud_images/master/v2v_service_1.png]]
### Modules Description
#### V2VAPI
Providing virtual machine migrating and transaction list interface for v2v service manager.
#### V2VTM
V2V service transaction manager
* Interacting with openstack to do vm/volume operators: create/delete vm/volume.
* Telling v2v gateway to do data operators: copying volume to file, compressing and sending/receiving the file

### Interfaces Description

# Object Design
Transaction object

|Name|Type|Description|
|:--|:--|:--
|Type|String|Action type of the Transaction(i.e. export, import).
|Status|String|The status of Transaction(i.e. creating, progressing, finished).
|Objects|list| The handle objects of Transaction.


# Key Feature Design




# Feature Specifications

## Function

## Performance
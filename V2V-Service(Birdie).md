
# Architecture Design

## Layer 0
[[https://raw.githubusercontent.com/llhuii/hybrid_cloud_images/master/v2v_service_0.png]]

### Modules Description
V2V service as a independent service in hybrid-cloud,which is used to migrate virtual machines and data volume cross different cloud.The
service can Significantly improve migration performance and don't depend on the function of export/import image of provider cloud.
 
#### ResCloneAccrosClouds Service
the resCloneAccrosClouds service call VMCloneAccrossClouds service's api to clone a tenant's resources to others cloud 

#### VMCloneAccrossClouds Service
* Providing virtual machine migrating and transaction list interface for external calls.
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
Providing virtual machine migrating and transaction list interface for external calls.
#### V2VTM
V2V service transaction manager
* Preparing the v2v gateway agent vm and data transferring network
* Interacting with openstack to do vm/volume operators: create/delete vm/volume.
* Telling v2v gateway to do data operators: copying volume to file, compressing and sending/receiving the file

### Interfaces Description

# Object Design
Transaction object

|Name|Type|Description|
|:--|:--|:--
|Type|String|Action type of the Transaction(i.e. export, import).
|Status|String|The status of Transaction(i.e. creating, progressing, finished).
|Objects|Dict| The handle objects of Transaction.


# Key Feature Design

## transaction manager 

1. Operate database,creating a record of the transaction
2. Create v2v gateway agent vm and prepare data transferring network
3. export_transaction: 
      * generate transferred file of transaction object and update transaction status
      * query import_transaction's status
      * clear agent vm and data transferring network
      * delete Transaction object
4. import_transaction:
      * query export_transaction's status
	  * pull data file form other agent vm
	  * create transaction object and update transaction status
	  * clear agent vm and data transferring network

[[https://raw.githubusercontent.com/llhuii/hybrid_cloud_images/master/v2v_service_2.png]]

# Feature Specifications

## Function

|object|specifications|Description
|:--|:--|:--
|vms|100|the count of clone vms in a transaction
|data volumes |100|the count of clone date volumes in a transaction
|transaction |50|the count of parallel transactions between different cloud
 
## Function

## Performance
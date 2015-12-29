# V2V service API v1.0
This page describes the rest api of V2V service ,V2V service mainly provides five interfaces for user: 
* [Add Transaction](#add-transaction)
* [Delete Transaction](#delete-transaction)
* [Update Transaction](#update-transaction)
* [List Transaction](#list-transaction)
* [Show Transaction](#show-transaction)


## Object Design
Transaction object

|Name|Type|Description|
|:--|:--|:--
|id|UUID|The id of the transaction in a cloud.
|Type|String|Action type of the transaction(i.e. export, import).
|Status|String|The status of transaction(i.e. creating, processing, finished).
|Objects|List| The handle objects of transaction.

Transaction status

a transaction can be different status,When you create, list, update, or delete transactions, the possible status values are:

|Status|Description|
|:--|:--
|creating| the transaction is being created
|processing| the transaction is processing services
|error| the transaction processed services failed
|finished| the transaction processed services finished


##Add Transaction 
	
###POST           _/v1.0/transaction            **Add transaction**

Preconditions:
* The objects of transaction must exist  

Normal response codes: 201

Error response codes:  Conflict(409)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|type|plain|xsd:string|The type of a transaction(i.e. export, import)
|status|plain|xsd:string|The status of transaction
|Objects|plain|xsd:list|The clone objects of transaction(i.e. vm, volume).

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|id|plain|csapi:uuid|The id of the transaction.
|type|plain|xsd:string|The type of a transaction
|status|plain|xsd:string|The status of transaction
|Objects|plain|xsd:list|The clone objects of transaction(i.e. vm, volume).

Request body:
>
    {
        "transaction": {
           "resouces": [ 
		   {
                           "resource_type":"server"
			   "uuid"=[] 
                           "filter": "project_id=" & "availablity_zone=""
			   "no_sys_vol": "True",
                           "des_availability_zone":
                   },
                   {
                           "resource_type":"server"
			   "uuid"=[] 
                           "filter": "project_id=" & "availablity_zone=""
			   "no_sys_vol": "True",
                           "des_availability_zone":
                   },
                   {
			   "resource_type"="volume"
                           "uuid"=[] 
                           "filter": "project_id=" & "availablity_zone=""
                           "des_availability_zone":
		   },
                   {
			   "resource_type"="network"
                           "uuid"=[] 
                           "filter": "project_id="
		   },
                   {
			   "resource_type"="vRouter"
                           "uuid"=[]
                           "filter": "project_id="
                           "ext_net":
		   },
		   {
			   "resource_type"="loadbalancer"
                           "uuid"=[]
                           "filter": "project_id="
		   },
		   {
			   "resource_type"="floatingip"
                           "uuid"=[]
                           "filter": "project_id="
		   },
                   {
			   "resource_type"="stack"
                           "uuid"=[]
                           "filter": "..."
		   },
	    ]
       }
    }

Response body:
>
    {
       "transaction": {
	    "id":"a6aaf189-3e36-4f2d-90f9-48b7b5fde459",
           "status": "creating",
           "resouces": [ 
		   {
                           "resource_type":"server"
			   "uuid"=[] 
                           "filter": "project_id=" & "availablity_zone=""
			   "no_sys_vol": "True",
                           "des_availability_zone":
                   },
                   {
                           "resource_type":"server"
			   "uuid"=[] 
                           "filter": "project_id=" & "availablity_zone=""
			   "no_sys_vol": "True",
                           "des_availability_zone":
                   },
                   {
			   "resource_type"="volume"
                           "uuid"=[] 
                           "filter": "project_id=" & "availablity_zone=""
                           "des_availability_zone":
		   },
                   {
			   "resource_type"="network"
                           "uuid"=[] 
                           "filter": "project_id="
		   },
                   {
			   "resource_type"="vRouter"
                           "uuid"=[]
                           "filter": "project_id="
                           "ext_net":
		   },
		   {
			   "resource_type"="loadbalancer"
                           "uuid"=[]
                           "filter": "project_id="
		   },
		   {
			   "resource_type"="floatingip"
                           "uuid"=[]
                           "filter": "project_id="
		   },
                   {
			   "resource_type"="stack"
                           "uuid"=[]
                           "filter": "..."
		   },
	    ]
        }
    }
	
##Delete Transaction 
	
###DELETE           _/v1.0/transactions/{transaction_id}_            **Delete a transaction**

Preconditions:
* The transaction must exist.
* The transaction can't be processing
 

Normal response codes: 200

Error response codes:  In processing(409) , Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|transaction_id|URI|capi:uuid|The transaction_id ID.

#### No Response parameters

##Update Transaction 

###PUT            _/v1.0/transactions/{transaction_id}_            **Update a transaction**

Preconditions:
* The transaction must exist.
* You can't delete clone finished objects of transaction
 

Normal response codes: 200

Error response codes:  Conflict(409), Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|id|plain|csapi:uuid|The id of the transaction.
|Objects(Optional)|plain|xsd:list|The clone objects of transaction(i.e. vm, volume).

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|id|plain|csapi:uuid|The id of the transaction.
|type|plain|xsd:string|The type of a transaction
|status|plain|xsd:string|The status of transaction
|Objects|plain|xsd:dict|The clone objects of transaction(i.e. vm, volume).

Request body:
>
    {
        "transaction": {
		   "id":"a6aaf189-3e36-4f2d-90f9-48b7b5fde459",
           "status": "processing",
           "objects": [ 
		   {
			   "object_type": "server",
			   "uuid": "d30518514fa246f48d3cf57db4d2c593",
			   "no_sys_vol": "True",
			   "clone_progress_rate":"finished"
                   },
		   {
			   "object_type": "server",
			   "uuid": "b04bb77b34a84e4499718e81a31af646",
			   "no_sys_vol": "False",
			   "clone_progress_rate":"scheduling"
		   },
		   {
			   "object_type": "volume",
			   "uuid": "f611f1ac-1f32-4572-8f7e-f88cb2cba204",
			   "clone_progress_rate":"scheduling"
		   }  
	    ]
        }
    }

Response body:
>
    {
       "transaction": {
	       "id":"a6aaf189-3e36-4f2d-90f9-48b7b5fde459",
           "type": "export",
            "status": "processing",
           "objects": [ 
		   {
			   "object_type": "server",
			   "uuid": "d30518514fa246f48d3cf57db4d2c593",
			   "no_sys_vol": "True",
			   "clone_progress_rate":"finished"
                   },
		   {
			   "object_type": "server",
			   "uuid": "b04bb77b34a84e4499718e81a31af646",
			   "no_sys_vol": "False",
			   "clone_progress_rate":"scheduling"
		   },
		   {
			   "object_type": "volume",
			   "uuid": "f611f1ac-1f32-4572-8f7e-f88cb2cba204",
			   "clone_progress_rate":"scheduling"
		   }   
	   ]
       }
    }
	
##List Transaction 
	
###GET           _/v1.0/transactions           **List transactions**

Normal response codes: 200

#### No Request parameters

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|transactions|plain|csapi:List|a list of the transactions.

Response body:
>
    {
       "transactions": 
		   [
			 {
			   "id":"a6aaf189-3e36-4f2d-90f9-48b7b5fde459",
			   "type": "export",
				"status": "processing",
			   "objects": [ 
			   {
				   "object_type": "server",
				   "uuid": "d30518514fa246f48d3cf57db4d2c593",
				   "no_sys_vol": "True",
				   "clone_progress_rate":"finished"
			   },
			   {
				   "object_type": "server",
				   "uuid": "b04bb77b34a84e4499718e81a31af646",
				   "no_sys_vol": "False",
				   "clone_progress_rate":"scheduling"
			   },
			   {
				   "object_type": "volume",
				   "uuid": "f611f1ac-1f32-4572-8f7e-f88cb2cba204",
				   "clone_progress_rate":"scheduling"
			   }   
			 ]
		      },
		      {
			   "id":"a6aaf189-3e36-4f2d-90f9-48b7b5fde459",
			   "type": "import",
				"status": "processing",
			   "objects": [ 
			   {
				   "object_type": "server",
				   "uuid": "d30518514fa246f48d3cf57db4d2c593",
				   "no_sys_vol": "True",
				   "clone_progress_rate":"finished"
			   },
			   {
				   "object_type": "server",
				   "uuid": "b04bb77b34a84e4499718e81a31af646",
				   "no_sys_vol": "False",
				   "clone_progress_rate":"scheduling"
			   },
			   {
				   "object_type": "volume",
				   "uuid": "f611f1ac-1f32-4572-8f7e-f88cb2cba204",
				   "clone_progress_rate":"scheduling"
			   }  
			 ]
		    }
	   ]
      }
	
##Show Transaction 

	
###GET           _/v1.0/transactions/{transaction_id}_            **Show transaction details**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|transaction_id|URI|capi:uuid|The transaction_id ID.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|id|plain|csapi:uuid|The id of the transaction.
|type|plain|xsd:string|The type of a transaction
|status|plain|xsd:string|The status of transaction
|Objects|plain|xsd:dict|The clone objects of transaction(i.e. vm, volume).

Response body:
>
    {
       "transaction": {
	       "id":"a6aaf189-3e36-4f2d-90f9-48b7b5fde459",
           "type": "export",
            "status": "processing",
           "objects": [ 
		   {
			   "object_type": "server",
			   "uuid": "d30518514fa246f48d3cf57db4d2c593",
			   "no_sys_vol": "True",
			   "clone_progress_rate":"finished"
                   },
		   {
			   "object_type": "server",
			   "uuid": "b04bb77b34a84e4499718e81a31af646",
			   "no_sys_vol": "False",
			   "clone_progress_rate":"scheduling"
		   },
		   {
			   "object_type": "volume",
			   "uuid": "f611f1ac-1f32-4572-8f7e-f88cb2cba204",
			   "clone_progress_rate":"scheduling"
		   }  
	    ]
       }
     }

	





# V2V service API v1.0
This page describes the rest api of V2V service ,V2V service mainly provides six interfaces for users: 
* [Add Transaction](#add-transaction)
* [Delete Transaction](#delete-transaction)
* [Update Transaction](#update-transaction)
* [List Transactions](#list-transactions)
* [Show Transaction](#show-transaction)
* [Transaction Action](#transaction-action)


## Object Design
Transaction object

|Name|Type|Description|
|:--|:--|:--
|id|UUID|The id of the transaction in a cloud.
|status|String|The status of transaction(i.e. creating, processing,stopped,failed, successful).
|resources|List| The handle resources of transaction.

Transaction status

a transaction can be different status,When you create, list, update, or delete transactions, the possible status values are:

|Status|Description|
|:--|:--
|inactive| the transaction is being creating or stopped
|processing| the transaction is processing services
|fail| the transaction processed services failed
|success| the transaction processed services successfully


## clone principle
*  volumes in the resources of transaction must be available,clone server will clone the volumes which attach to the         server
*  when clone server,if the network of server clone too ,the network will use the network after clone,else use the origin network


##Add Transaction 
	
###POST           _/v1.0/transactions_            **Add transaction**

Preconditions:
* The resources of transaction must exist  

Normal response codes: 201

Error response codes:  Conflict(409)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|status|plain|xsd:string|The status of transaction
|resources|plain|xsd:list|The clone resources of transaction(i.e. server, volume, network, vRouter, floatingip, loadbalancer, stack).

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|id|plain|csapi:uuid|The id of the transaction.
|status|plain|xsd:string|The status of transaction
|resources|plain|xsd:list|The clone resources of transaction(i.e. server, volume, network, vRouter, floatingip, loadbalancer, stack).

Request body:
>
    {
        "transaction": {
           "resources": [ 
		           {
					  "resource_type": "server",
					  "uuid": ["8195065c-fea4-4d57-b93f-5c5c63fe90e8","da61f94c-284a-4bb6-b789-d752b0964627"],  
					  "no_sys_vol": "True",
					  "des_availability_zone": "az31.california--aws"
                    },
                   {
                      "resource_type":"server",
                      "filter": {
						 "project_id": "214207d88e134db2804c9d900c44d043",
						 "availablity_zone": "az11.shenzhen--vcloud"
						},
			          "no_sys_vol": "True",
                      "des_availability_zone": "az01.shenzhen--fusionsphere"
                   },
                   {
			          "resource_type": "volume",
                      "uuid": ["efa9fdba-ed1c-46c3-84fa-bec764e70b6a"], 
                      "des_availability_zone": "az31.california--aws"
		           },
				   {
			          "resource_type": "volume",
                      "filter": {
						 "project_id": "214207d88e134db2804c9d900c44d043",
						 "availablity_zone": "az11.shenzhen--vcloud"
						},
                      "des_availability_zone": "az31.california--aws"
		           },
                   {
			          "resource_type": "network",
                      "uuid": ["e1a992d5-8c30-4c8b-99ff-affdf2e344ce"],
		           },
				   {
			          "resource_type": "network",
                       "filter": {
						 "project_id": "214207d88e134db2804c9d900c44d043",
						 "availablity_zone": "az11.shenzhen--vcloud"
						}
		           },
                   {
			          "resource_type": "vRouter",
                      "uuid": ["0e4892f7-ce23-41dd-a774-61d51eaa4d17"],
                      "ext_net": "c822af73-1842-4d10-9233-12a9a6e11009"
		           },
				    {
			          "resource_type": "vRouter",
                       "filter": {
						 "project_id": "214207d88e134db2804c9d900c44d043",
						 "availablity_zone": "az11.shenzhen--vcloud"
						},
                      "ext_net": "c822af73-1842-4d10-9233-12a9a6e11009"
		           },
				    {
			          "resource_type": "loadbalancer",
                      "uuid": ["0e4892f7-ce23-41dd-a774-61d51eaa4d17"]
		           },
				    {
			          "resource_type": "loadbalancer",
                      "filter": {
						 "project_id": "214207d88e134db2804c9d900c44d043",
						 "availablity_zone": "az11.shenzhen--vcloud"
						}
		           },
		           {
			          "resource_type":"floatingip"
                      "uuid":["0e4892f7-ce23-41dd-a774-61d51eaa4d17"]
		           },
				   {
			          "resource_type": "floatingip",
                       "filter": {
						 "project_id": "214207d88e134db2804c9d900c44d043",
						 "availablity_zone": "az11.shenzhen--vcloud"
						}
		           },
                   {
			          "resource_type"="stack"
                      "uuid"=["6d2969dc-7e2a-4b92-8cde-b9423721525"]
		           },
				   {
			          "resource_type": "floatingip",
                       "filter": {
						  ...
						}
		           }
	        ]
       }
    }

Response body:
>
    {
       "transaction": {
	    "id":"a6aaf189-3e36-4f2d-90f9-48b7b5fde459",
        "status": "creating",
        "resources": [ 
		           {
					  "resource_type": "server",
					  "uuid": ["8195065c-fea4-4d57-b93f-5c5c63fe90e8","da61f94c-284a-4bb6-b789-d752b0964627"],  
					  "no_sys_vol": "True",
					  "des_availability_zone": "az31.california--aws"
                    },
                   {
                      "resource_type":"server",
                      "filter": {
						 "project_id": "214207d88e134db2804c9d900c44d043",
						 "availablity_zone": "az11.shenzhen--vcloud"
						},
			          "no_sys_vol": "True",
                      "des_availability_zone": "az01.shenzhen--fusionsphere"
                   },
                   {
			          "resource_type": "volume",
                      "uuid": ["efa9fdba-ed1c-46c3-84fa-bec764e70b6a"], 
                      "des_availability_zone": "az31.california--aws"
		           },
				   {
			          "resource_type": "volume",
                      "filter": {
						 "project_id": "214207d88e134db2804c9d900c44d043",
						 "availablity_zone": "az11.shenzhen--vcloud"
						},
                      "des_availability_zone": "az31.california--aws"
		           },
                   {
			          "resource_type": "network",
                      "uuid": ["e1a992d5-8c30-4c8b-99ff-affdf2e344ce"],
		           },
				   {
			          "resource_type": "network",
                       "filter": {
						 "project_id": "214207d88e134db2804c9d900c44d043",
						 "availablity_zone": "az11.shenzhen--vcloud"
						}
		           },
                   {
			          "resource_type": "vRouter",
                      "uuid": ["0e4892f7-ce23-41dd-a774-61d51eaa4d17"],
                      "ext_net": "c822af73-1842-4d10-9233-12a9a6e11009"
		           },
				    {
			          "resource_type": "vRouter",
                       "filter": {
						 "project_id": "214207d88e134db2804c9d900c44d043",
						 "availablity_zone": "az11.shenzhen--vcloud"
						},
                      "ext_net": "c822af73-1842-4d10-9233-12a9a6e11009"
		           },
				    {
			          "resource_type": "loadbalancer",
                      "uuid": ["0e4892f7-ce23-41dd-a774-61d51eaa4d17"]
		           },
				    {
			          "resource_type": "loadbalancer",
                      "filter": {
						 "project_id": "214207d88e134db2804c9d900c44d043",
						 "availablity_zone": "az11.shenzhen--vcloud"
						}
		           },
		           {
			          "resource_type":"floatingip"
                      "uuid":["0e4892f7-ce23-41dd-a774-61d51eaa4d17"]
		           },
				   {
			          "resource_type": "floatingip",
                       "filter": {
						 "project_id": "214207d88e134db2804c9d900c44d043",
						 "availablity_zone": "az11.shenzhen--vcloud"
						}
		           },
                   {
			          "resource_type"="stack"
                      "uuid"=["6d2969dc-7e2a-4b92-8cde-b9423721525"]
		           },
				   {
			          "resource_type": "floatingip",
                       "filter": {
						  ...
						}
		           }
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
|resources(Optional)|plain|xsd:list|The clone resources of transaction(i.e. vm, volume).

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|id|plain|csapi:uuid|The id of the transaction.
|status|plain|xsd:string|The status of transaction
|resources|plain|xsd:list|The clone resources of transaction(i.e. vm, volume).

Request body:
>
    {
        "transaction": {
		   "id":"a6aaf189-3e36-4f2d-90f9-48b7b5fde459",
           "status": "processing",
           "resources": [ 
		           {
					  "resource_type": "server",
					  "uuid": ["8195065c-fea4-4d57-b93f-5c5c63fe90e8","da61f94c-284a-4bb6-b789-d752b0964627"],  
					  "no_sys_vol": "True",
					  "des_availability_zone": "az31.california--aws"
                    },
                   {
                      "resource_type":"server",
                      "filter": {
						 "project_id": "214207d88e134db2804c9d900c44d043",
						 "availablity_zone": "az11.shenzhen--vcloud"
						},
			          "no_sys_vol": "True",
                      "des_availability_zone": "az01.shenzhen--fusionsphere"
                   },
                   {
			          "resource_type": "volume",
                      "uuid": ["efa9fdba-ed1c-46c3-84fa-bec764e70b6a"], 
                      "des_availability_zone": "az31.california--aws"
		           },
			]
        }
    }

Response body:
>
    {
       "transaction": {
	       "id":"a6aaf189-3e36-4f2d-90f9-48b7b5fde459",
            "status": "processing",
            "resources": [ 
		            {
					  "resource_type": "server",
					  "successful": ["8195065c-fea4-4d57-b93f-5c5c63fe90e8","da61f94c-284a-4bb6-b789-d752b0964627"],  
					  "scheduling": ["0e4892f7-ce23-41dd-a774-61d51eaa4d17","ade5ff3a-2a1d-4bcc-ab89-afb3bb2fe485"], 
					},
					{
			          "resource_type": "volume",
                      "scheduling": ["efa9fdba-ed1c-46c3-84fa-bec764e70b6a"]    
		           }
			]
       }
    }
	
##List Transactions 
	
###GET           _/v1.0/transactions_           **List transactions**

Normal response codes: 200

#### No Request parameters

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|transactions|plain|csapi:List|a list of the transaction objects.
|id|plain|csapi:uuid|The id of the transaction.
|status|plain|xsd:string|The status of transaction
|resources|plain|xsd:dict|The clone resources of transaction(i.e. vm, volume).

Response body:
>
    {
		 "transactions": [
		 {
			"id":"a6aaf189-3e36-4f2d-90f9-48b7b5fde459",
			"status": "processing",	
		 },
		 {
			"id":"a6aaf189-fea4-4d57-90f9-48b7b5fde459",
			"status": "successful",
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
|transaction|plain|csapi:dict|a transaction object
|id|plain|csapi:uuid|The id of the transaction.
|status|plain|xsd:string|The status of transaction
|resources|plain|xsd:dict|The clone resources of transaction(i.e. vm, volume).

Response body:
>
	{
      "transaction": 
		 {
			"id":"a6aaf189-3e36-4f2d-90f9-48b7b5fde459",
			"status": "successful",
			"resources": [ 
						   {
							  "resource_type": "network",
							  "successful": ["8195065c-fea4-4d57-b93f-5c5c63fe90e8","da61f94c-284a-4bb6-b789-d752b0964627"]
							  "filter": {
									 "project_id": "214207d88e134db2804c9d900c44d043",
									 "availablity_zone": "az11.shenzhen--vcloud"
									},
							},   
						   {
							  "resource_type": "server",
							  "successful": ["8195065c-fea4-4d57-b93f-5c5c63fe90e8","da61f94c-284a-4bb6-b789-d752b0964627"],  
							  "scheduling": ["0e4892f7-ce23-41dd-a774-61d51eaa4d17"],
							  "failed": ["214207d88e134db2804c9d900c44d043"]
							  "uuid":["8195065c-fea4-4d57-b93f-5c5c63fe90e8","da61f94c-284a-4bb6-b789-d752b0964627","0e4892f7-ce23-41dd-a774-61d51eaa4d17","214207d88e134db2804c9d900c44d043"],  
					          "no_sys_vol": "True",
					          "des_availability_zone": "az31.california--aws"
							},
						    {
							  "resource_type": "volume",
							  "successful": ["8195065c-fea4-4d57-b93f-5c5c63fe90e8","da61f94c-284a-4bb6-b789-d752b0964627"],  
							  "scheduling": ["0e4892f7-ce23-41dd-a774-61d51eaa4d17"],
							  "failed": ["214207d88e134db2804c9d900c44d043"]
							  "uuid":["8195065c-fea4-4d57-b93f-5c5c63fe90e8","da61f94c-284a-4bb6-b789-d752b0964627","0e4892f7-ce23-41dd-a774-61d51eaa4d17","214207d88e134db2804c9d900c44d043"],  
							} 	
					 ]
		     }
	 }
	 
##Transaction Action 

Performs actions on a transaction. Specify the action in the request body.

###POST          _/v1.0/transactions/{transaction_id}/action_            **Start a transaction**

Specify the start action in the request body.the action changes the transaction status to processing

Normal response codes: 200

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|transaction_id|URI|capi:uuid|The transaction_id ID.
|start|plain|xsd:string|The action
	
#### No Response parameters

###POST          _/v1.0/transactions/{transaction_id}/action_            **Stop a transaction**

Specify the stop action in the request body.the action changes the transaction status to stopped

Normal response codes: 200

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|transaction_id|URI|capi:uuid|The transaction_id ID.
|stop|plain|xsd:string|The action
	
#### No Response parameters

###POST          _/v1.0/transactions/{transaction_id}/action_            **Rollback a transaction**

Specify the rollback action in the request body.the action will rollback the transaction ,will delete the cloned resources

Normal response codes: 200

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|transaction_id|URI|capi:uuid|The transaction_id ID.
|rollback|plain|xsd:string|The action
	
#### No Response parameters





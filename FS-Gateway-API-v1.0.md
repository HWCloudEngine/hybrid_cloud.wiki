# FS Gateway API v1.0
This page lists the FS Gateway API operations in the following order:
* [Users](#users)
* [Project Association](#project-association)
* [Flavor Association](#flavor-association)
* [Image aSsociation](#image-association)
* [Network aSsociation](#network-association)

##Users
	
###GET           _/v1.0/users_            **List users**

Normal response codes: 200

#### No Request parameters

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|users|plain|xsd:list|A list of User objects.
|id|plain|csapi:uuid|The id of the user.
|name|plain|xsd:string|The user name.
|region|plain|xsd:string|The region name that the user belongs to.
|description|plain|xsd:string| The user description.

Response body:
>
    {
        "users": [ 
		   {
			   "name": "test",
			   "region": az01.authgateway--fusionsphere",
			   "description": "user test", 
			   "id": "1d254859-a54d-472c-b39b-5c6b85d1ebc3"
           }, 
		   {
			   "name": "test12",
			   "region": az01.authgateway--fusionsphere",
			   "description": "user test12", 
			   "id": "92355545-cde3-4d66-9d5d-08f22a403916"
           },
		]
    }
	
###POST            _/v1.0/users_            **Create a user**

Normal response codes: 201

Error response codes:  Conflict(409)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|user|plain|xsd:dict|A map with keys and values that specify the details for the user to be created.
|name|plain|xsd:string|The user name.
|password|plain|xsd:string|The user password.
|region|plain|xsd:string|The region name the user belongs to.
|description|plain|xsd:string| The user description.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|user|plain|xsd:dict|The user object.
|id|plain|csapi:uuid|The id of the user.
|name|plain|xsd:string|The user name.
|region|plain|xsd:string|The region name that the user belongs to.
|description|plain|xsd:string| The user description.

Request body:
>
    {
        "user": {
           "name": "test",
           "region": "az01.authgateway--fusionsphere",
           "description": "user test", 
           "password": "test123"
        }
    }

Response body:
>
    {
        "user": {
           "name": "test",
           "region": az01.authgateway--fusionsphere",
           "description": "user test", 
           "id": "1d254859-a54d-472c-b39b-5c6b85d1ebc3"
        }
    }
	
	
###GET           _/v1.0/users/{user_id}_            **Show user details**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|user|URI|capi:uuid|The user ID.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|user|plain|xsd:dict|The user object.
|id|plain|csapi:uuid|The id of the user.
|name|plain|xsd:string|The user name.
|region|plain|xsd:string|The region name that the user belongs to.
|description|plain|xsd:string| The user description.

Response body:
>
    {
        "user": {
           "name": "test",
           "region": az01.authgateway--fusionsphere",
           "description": "user test", 
           "id": "1d254859-a54d-472c-b39b-5c6b85d1ebc3"
        }
    }


###PUT            _/v1.0/users/{user_id}_            **Update a user**

Normal response codes: 200

Error response codes:  Conflict(409), Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|user_id|URI|capi:uuid|The user ID.
|user|plain|xsd:dict|The user object.
|name(Optional)|plain|xsd:string|The user name.
|password(Optional)|plain|xsd:string|The user password.
|region(Optional)|plain|xsd:string|The region name the user belongs to.
|description(Optional)|plain|xsd:string| The user description.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|user|plain|xsd:dict|The user object.
|id|plain|csapi:uuid|The id of the user.
|name|plain|xsd:string|The user name.
|region|plain|xsd:string|The region name that the user belongs to.
|description|plain|xsd:string| The user description.

Request body:
>
    {
        "user": {
           "password": "test123456"
        }
    }

Response body:
>
    {
        "user": {
           "name": "test",
           "region": az01.authgateway--fusionsphere",
           "description": "user test", 
           "id": "1d254859-a54d-472c-b39b-5c6b85d1ebc3"
        }
    }
	
###DELETE           _/v1.0/users/{user_id}_            **Delete a user**

Normal response codes: 200

Error response codes:  In Use(409), Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|user_id|URI|capi:uuid|The user ID.

#### No Response parameters

##Project Association
	
###GET           _/v1.0/project_association_            **List project associations**

Normal response codes: 200

#### No Request parameters

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|associations|plain|xsd:list|A list of association objects.
|id|plain|csapi:uuid|The id of the association.
|hproject|plain|xsd:string|The hybrid project.
|project|plain|xsd:string|The project.
|region|plain|xsd:string|The region name that the project belongs to.
|userid|plain|capi:uuid|The user id.

Response body:
>
    {
        "associations": [ 
		   {
			   "hproject": "d39518514fa246f48d3cf57db4d2c593",
			   "region": "az01.authgateway--fusionsphere",
			   "project": "d30518514fa246f48d3cf57db4d2c593", 
			   "id": "1e258859-f54d-572c-b39b-8c6b85d2ebc4"
			   "userid": "786d4723-9a49-4f77-ba63-c0814f19b8f8"
           },
		   {
			   "hproject": "b04bb77b34a84e4499718e81a31af646",
			   "id": "75607e38-f14e-43f1-976f-84f7cd54205a",
			   "project": "b9340111eae24f36918dd1883c8cb54f",
			   "region": "az01.authgateway--fusionsphere",
			   "userid": "786d4723-9a49-4f77-ba63-c0814f19b8f8"
		   },
		]
    }
	
###POST            _/v1.0/project_association_            **Create a project association**

Normal response codes: 201

Error response codes:  Conflict(409)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association|plain|xsd:dict|A association object.
|hproject|plain|xsd:string|The hybrid project.
|project|plain|xsd:string|The project.
|region|plain|xsd:string|The region name that the project belongs to.
|userid|plain|capi:uuid|The user id.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association|plain|xsd:dict|A association object.
|id|plain|csapi:uuid|The id of the association.
|hproject|plain|xsd:string|The hybrid project.
|project|plain|xsd:string|The project.
|region|plain|xsd:string|The region name that the project belongs to.
|userid|plain|capi:uuid|The user id.

Request body:
>
    {
        "association": {
			   "hproject": "d39518514fa246f48d3cf57db4d2c593",
			   "region": "az01.authgateway--fusionsphere",
			   "project": "d30518514fa246f48d3cf57db4d2c593", 
			   "userid": "786d4723-9a49-4f77-ba63-c0814f19b8f8"
        }
    }

Response body:
>
    {
        "association": {
			   "hproject": "d39518514fa246f48d3cf57db4d2c593",
			   "region": "az01.authgateway--fusionsphere",
			   "project": "d30518514fa246f48d3cf57db4d2c593", 
			   "userid": "786d4723-9a49-4f77-ba63-c0814f19b8f8",
			   "id": "75607e38-f14e-43f1-976f-84f7cd54205a"
        }
    }
	
	
###GET           _/v1.0/project_association/{association_id}_            **Show project association details**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association_id|URI|capi:uuid|The project association ID.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association|plain|xsd:dict|A association object.
|id|plain|csapi:uuid|The id of the association.
|hproject|plain|xsd:string|The hybrid project.
|project|plain|xsd:string|The project.
|region|plain|xsd:string|The region name that the project belongs to.
|userid|plain|capi:uuid|The user id.

Response body:
>
    {
        "association": {
           "hproject": "b04bb77b34a84e4499718e81a31af646",
           "id": "75607e38-f14e-43f1-976f-84f7cd54205a",
           "project": "b9340111eae24f36918dd1883c8cb54f",
           "region": "az01.authgateway--fusionsphere",
           "userid": "786d4723-9a49-4f77-ba63-c0814f19b8f8"
        }
    }


###PUT            _/v1.0/project_association/{association_id}_            **Update a project association**

Normal response codes: 200

Error response codes:  Conflict(409), Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association_id|URI|capi:uuid|The project association ID.
|association|plain|xsd:dict|A association object.
|hproject(Optional)|plain|xsd:string|The hybrid project.
|project(Optional)|plain|xsd:string|The project.
|region(Optional)|plain|xsd:string|The region name that the project belongs to.
|userid(Optional)|plain|capi:uuid|The user id.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association|plain|xsd:dict|A association object.
|id|plain|csapi:uuid|The id of the association.
|hproject|plain|xsd:string|The hybrid project.
|project|plain|xsd:string|The project.
|region|plain|xsd:string|The region name that the project belongs to.
|userid|plain|capi:uuid|The user id.

Request body:
>
    {
        "association": {
           "hproject": "b04bb77b34a84e4499718e81a31af646",
           "project": "b9340111eae24f36918dd1883c8cb54f",
           "region": "az01.authgateway--fusionsphere",
           "userid": "786d4723-9a49-4f77-ba63-c0814f19b8f8"
        }
    }

Response body:
>
    {
        "association": {
           "hproject": "b04bb77b34a84e4499718e81a31af646",
           "project": "b9340111eae24f36918dd1883c8cb54f",
           "region": "az01.authgateway--fusionsphere",
           "userid": "786d4723-9a49-4f77-ba63-c0814f19b8f8"
           "id": "1d87b4ec-4a2e-4f23-9ab8-050a5faeb0c9"
        }
    }
	
###DELETE           _/v1.0/project_association/{association_id}_            **Delete a project association**

Normal response codes: 200

Error response codes:  Not Found(404)

####Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association_id|URI|capi:uuid|The id of the association.

#### No Response parameters

##Flavor Association
	
###GET           _/v1.0/flavor_association_            **List flavor associations**

Normal response codes: 200

#### No Request parameters

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|associations|plain|xsd:list|A list of association objects.
|id|plain|csapi:uuid|The id of the association.
|hflavor|plain|xsd:string|The hybrid flavor.
|flavor|plain|xsd:string|The flavor.
|region|plain|xsd:string|The region name that the flavor belongs to.

Response body:
>
    {
        "associations": [ 
		   {
			   "hflavor": "1",
			   "region": "az01.authgateway--fusionsphere",
			   "flavor": "2", 
			   "id": "d8b0fcd1-0938-4fd8-a5b5-8adbdbf769bc"
           },
		   {
			   "hflavor": "1",
			   "id": "65d8644c-cd81-4e72-ae0b-22df702e7dea",
			   "flavor": "1",
			   "region": "az01.authgateway--fusionsphere"
		   },
		]
    }
	
###POST            _/v1.0/flavor_association_            **Create a flavor association**

Normal response codes: 201

Error response codes:  Conflict(409)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association|plain|xsd:dict|A association object.
|hflavor|plain|xsd:string|The hybrid flavor.
|flavor|plain|xsd:string|The flavor.
|region|plain|xsd:string|The region name that the flavor belongs to.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association|plain|xsd:dict|A association object.
|id|plain|csapi:uuid|The id of the association.
|hflavor|plain|xsd:string|The hybrid flavor.
|flavor|plain|xsd:string|The flavor.
|region|plain|xsd:string|The region name that the flavor belongs to.

Request body:
>
    {
        "association": {
			   "hflavor": "1",
			   "region": "az01.authgateway--fusionsphere",
			   "flavor": "2" 
        }
    }

Response body:
>
    {
        "association": {
			   "hflavor": "1",
			   "region": "az01.authgateway--fusionsphere",
			   "flavor": "2", 
			   "id": "d8b0fcd1-0938-4fd8-a5b5-8adbdbf769bc"
        }
    }
	
	
###GET           _/v1.0/flavor_association/{association_id}_            **Show flavor association details**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association_id|URI|capi:uuid|The flavor association ID.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association|plain|xsd:dict|A association object.
|id|plain|csapi:uuid|The id of the association.
|hflavor|plain|xsd:string|The hybrid flavor.
|flavor|plain|xsd:string|The flavor.
|region|plain|xsd:string|The region name that the flavor belongs to.

Response body:
>
    {
        "association": {
           "hflavor": "1",
           "id": "d8b0fcd1-0938-4fd8-a5b5-8adbdbf769bc",
           "flavor": "1",
           "region": "az01.authgateway--fusionsphere"
        }
    }


###PUT            _/v1.0/flavor_association/{association_id}_            **Update a flavor association**

Normal response codes: 200

Error response codes:  Conflict(409), Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association_id|URI|capi:uuid|The flavor association ID.
|association|plain|xsd:dict|A association object.
|hflavor(Optional)|plain|xsd:string|The hybrid flavor.
|flavor(Optional)|plain|xsd:string|The flavor.
|region(Optional)|plain|xsd:string|The region name that the flavor belongs to.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association|plain|xsd:dict|A association object.
|id|plain|csapi:uuid|The id of the association.
|hflavor|plain|xsd:string|The hybrid flavor.
|flavor|plain|xsd:string|The flavor.
|region|plain|xsd:string|The region name that the flavor belongs to.

Request body:
>
    {
        "association": {
           "hflavor": "1",
           "flavor": "2",
           "region": "az01.authgateway--fusionsphere"
        }
    }

Response body:
>
    {
        "association": {
           "hflavor": "1",
           "flavor": "2",
           "region": "az01.authgateway--fusionsphere",
           "id": "1d254859-a54d-472c-b39b-5c6b85d1ebc3"
        }
    }
	
###DELETE           _/v1.0/flavor_association/{association_id}_            **Delete a flavor association**

Normal response codes: 200

Error response codes:  Not Found(404)

####Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association_id|URI|capi:uuid|The id of the association.

#### No Response parameters

##Image Association
	
###GET           _/v1.0/image_association_            **List image associations**

Normal response codes: 200

#### No Request parameters

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|associations|plain|xsd:list|A list of association objects.
|id|plain|csapi:uuid|The id of the association.
|himage|plain|xsd:string|The hybrid image.
|image|plain|xsd:string|The image.
|region|plain|xsd:string|The region name that the image belongs to.

Response body:
>
    {
        "associations": [ 
		   {
			   "himage": "bbe586a4-aa4b-4721-b334-b6a806616473"
			   "region": "az01.authgateway--fusionsphere",
			   "image": "e32db476-b918-4c00-a10c-ec73cde6b356"
			   "id": "1e258859-f54d-572c-b39b-8c6b85d2ebc4"
           },
		   {
			   "himage": "3dbda3da-6dcf-47a8-b2ea-8f15843af97d"
			   "id": "75607e38-f14e-43f1-976f-84f7cd54205a",
			   "image": "e32db476-b918-4c00-a10c-ec73cde6b356"
			   "region": "az01.authgateway--fusionsphere"
		   },
		]
    }
	
###POST            _/v1.0/image_association_            **Create a image association**

Normal response codes: 201

Error response codes:  Conflict(409)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association|plain|xsd:dict|A association object.
|himage|plain|xsd:string|The hybrid image.
|image|plain|xsd:string|The image.
|region|plain|xsd:string|The region name that the image belongs to.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association|plain|xsd:dict|A association object.
|id|plain|csapi:uuid|The id of the association.
|himage|plain|xsd:string|The hybrid image.
|image|plain|xsd:string|The image.
|region|plain|xsd:string|The region name that the image belongs to.

Request body:
>
    {
        "association": {
			   "himage": "bbe586a4-aa4b-4721-b334-b6a806616473"
			   "region": "az01.authgateway--fusionsphere",
			   "image": "e32db476-b918-4c00-a10c-ec73cde6b356"
        }
    }

Response body:
>
    {
        "association": {
			   "himage": "bbe586a4-aa4b-4721-b334-b6a806616473"
			   "region": "az01.authgateway--fusionsphere",
			   "image": "e32db476-b918-4c00-a10c-ec73cde6b356"
			   "id": "75607e38-f14e-43f1-976f-84f7cd54205a"
        }
    }
	
	
###GET           _/v1.0/image_association/{association_id}_            **Show image association details**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association_id|URI|capi:uuid|The image association ID.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association|plain|xsd:dict|A association object.
|id|plain|csapi:uuid|The id of the association.
|himage|plain|xsd:string|The hybrid image.
|image|plain|xsd:string|The image.
|region|plain|xsd:string|The region name that the image belongs to.

Response body:
>
    {
        "association": {
           "himage": "bbe586a4-aa4b-4721-b334-b6a806616473"
           "id": "75607e38-f14e-43f1-976f-84f7cd54205a",
           "image": "e32db476-b918-4c00-a10c-ec73cde6b356"
           "region": "az01.authgateway--fusionsphere"
        }
    }


###PUT            _/v1.0/image_association/{association_id}_            **Update a image association**

Normal response codes: 200

Error response codes:  Conflict(409), Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association_id|URI|capi:uuid|The image association ID.
|association|plain|xsd:dict|A association object.
|himage(Optional)|plain|xsd:string|The hybrid image.
|image(Optional)|plain|xsd:string|The image.
|region(Optional)|plain|xsd:string|The region name that the image belongs to.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association|plain|xsd:dict|A association object.
|id|plain|csapi:uuid|The id of the association.
|himage|plain|xsd:string|The hybrid image.
|image|plain|xsd:string|The image.
|region|plain|xsd:string|The region name that the image belongs to.

Request body:
>
    {
        "association": {
           "himage": "bbe586a4-aa4b-4721-b334-b6a806616473"
           "region": "az01.authgateway--fusionsphere"
        }
    }

Response body:
>
    {
        "association": {
           "himage": "bbe586a4-aa4b-4721-b334-b6a806616473"
           "image": "e32db476-b918-4c00-a10c-ec73cde6b356"
           "region": "az01.authgateway--fusionsphere",
           "id": "44d9990a-8bd0-4235-a287-254c53968b62"
        }
    }
	
###DELETE           _/v1.0/image_association/{association_id}_            **Delete a image association**

Normal response codes: 200

Error response codes:  Not Found(404)

####Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association_id|URI|capi:uuid|The id of the association.

#### No Response parameters

##Network Association
	
###GET           _/v1.0/network_association_            **List network associations**

Normal response codes: 200

#### No Request parameters

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|associations|plain|xsd:list|A list of association objects.
|id|plain|csapi:uuid|The id of the association.
|hnetwork|plain|xsd:string|The hybrid network.
|network|plain|xsd:string|The network.
|region|plain|xsd:string|The region name that the network belongs to.

Response body:
>
    {
        "associations": [ 
		   {
			   "hnetwork": "bbe586a4-aa4b-4721-b334-b6a806616473"
			   "region": "az01.authgateway--fusionsphere",
			   "network": "e32db476-b918-4c00-a10c-ec73cde6b356"
			   "id": "1e258859-f54d-572c-b39b-8c6b85d2ebc4"
           },
		   {
			   "hnetwork": "3dbda3da-6dcf-47a8-b2ea-8f15843af97d"
			   "id": "75607e38-f14e-43f1-976f-84f7cd54205a",
			   "network": "e32db476-b918-4c00-a10c-ec73cde6b356"
			   "region": "az01.authgateway--fusionsphere"
		   },
		]
    }
	
###POST            _/v1.0/network_association_            **Create a network association**

Normal response codes: 201

Error response codes:  Conflict(409)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association|plain|xsd:dict|A association object.
|hnetwork|plain|xsd:string|The hybrid network.
|network|plain|xsd:string|The network.
|region|plain|xsd:string|The region name that the network belongs to.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association|plain|xsd:dict|A association object.
|id|plain|csapi:uuid|The id of the association.
|hnetwork|plain|xsd:string|The hybrid network.
|network|plain|xsd:string|The network.
|region|plain|xsd:string|The region name that the network belongs to.

Request body:
>
    {
        "association": {
			   "hnetwork": "bbe586a4-aa4b-4721-b334-b6a806616473"
			   "region": "az01.authgateway--fusionsphere",
			   "network": "e32db476-b918-4c00-a10c-ec73cde6b356"
        }
    }

Response body:
>
    {
        "association": {
			   "hnetwork": "bbe586a4-aa4b-4721-b334-b6a806616473"
			   "region": "az01.authgateway--fusionsphere",
			   "network": "e32db476-b918-4c00-a10c-ec73cde6b356"
			   "id": "75607e38-f14e-43f1-976f-84f7cd54205a"
        }
    }
	
	
###GET           _/v1.0/network_association/{association_id}_            **Show network association details**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association_id|URI|capi:uuid|The network association ID.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association|plain|xsd:dict|A association object.
|id|plain|csapi:uuid|The id of the association.
|hnetwork|plain|xsd:string|The hybrid network.
|network|plain|xsd:string|The network.
|region|plain|xsd:string|The region name that the network belongs to.

Response body:
>
    {
        "association": {
           "hnetwork": "bbe586a4-aa4b-4721-b334-b6a806616473"
           "id": "75607e38-f14e-43f1-976f-84f7cd54205a",
           "network": "e32db476-b918-4c00-a10c-ec73cde6b356"
           "region": "az01.authgateway--fusionsphere"
        }
    }


###PUT            _/v1.0/network_association/{association_id}_            **Update a network association**

Normal response codes: 200

Error response codes:  Conflict(409), Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association_id|URI|capi:uuid|The network association ID.
|association|plain|xsd:dict|A association object.
|hnetwork(Optional)|plain|xsd:string|The hybrid network.
|network(Optional)|plain|xsd:string|The network.
|region(Optional)|plain|xsd:string|The region name that the network belongs to.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association|plain|xsd:dict|A association object.
|id|plain|csapi:uuid|The id of the association.
|hnetwork|plain|xsd:string|The hybrid network.
|network|plain|xsd:string|The network.
|region|plain|xsd:string|The region name that the network belongs to.

Request body:
>
    {
        "association": {
           "hnetwork": "bbe586a4-aa4b-4721-b334-b6a806616473"
           "region": "az01.authgateway--fusionsphere"
        }
    }

Response body:
>
    {
        "association": {
           "hnetwork": "bbe586a4-aa4b-4721-b334-b6a806616473"
           "network": "e32db476-b918-4c00-a10c-ec73cde6b356"
           "region": "az01.authgateway--fusionsphere",
           "id": "44d9990a-8bd0-4235-a287-254c53968b62"
        }
    }
	
###DELETE           _/v1.0/network_association/{association_id}_            **Delete a network association**

Normal response codes: 200

Error response codes:  Not Found(404)

####Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|association_id|URI|capi:uuid|The id of the association.

#### No Response parameters

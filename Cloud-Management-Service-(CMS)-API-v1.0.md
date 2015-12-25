# Cloud Management Service (CMS) API v1.0
This page lists the CMS API operations in the following order:
* [Clouds](#clouds)
* [Users](#users)
* [Project Association](#project-association)
* [Flavor Association](#flavor-association)
* [Image Association](#image-association)
* [Network Association](#network-association)

##Clouds
#### Parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|clouds|plain|xsd:list|A list of Cloud objects.
|id|plain|csapi:uuid|The id of the cloud.
|availability_zone|plain|xsd:string|Availability zone.
|region|plain|xsd:string|Region name.
|cloud_type|plain|xsd:string|"AWS", "vCloud", "OpenStack"
|cloud_info|plain|xsd:dict|The cloud information.
|aws_availabilityzone|plain|xsd:string|
|acesskey|plain|xsd:string|Acesskey of aws.
|secretkey|plain|xsd:string|Secretkey of aws.
|vpn_info|plain|xsd:dict|The vpn information of openstack or vcloud.
|public_ip|plain|xsd:string|Public ip of the cloud.
|api_ip|plain|xsd:string|Api ip of the cloud.
|api_subnet|plain|xsd:string|Api subnet of the cloud.
|data_ip|plain|xsd:string|Data(tunnel) ip of the cloud.
|data_subnet|plain|xsd:string|Data(tunnel) subnet of the cloud.
|vCloud_info|plain|xsd:dict|The extra information of vcloud.
|org|plain|xsd:string|Org of vcloud.
|vdc|plain|xsd:string|Vdc of vcloud.
|username|plain|xsd:string|User name of vcloud.
|password|plain|xsd:string|User password of vcloud.
|external_id|plain|xsd:string|External id of vcloud.

	
###GET           _/v1.0/clouds_            **List clouds**

Normal response codes: 200

Response body:
>
    {
        "clouds": [
            { 
              "id": uuid,
              "availability_zone": string,
              "region": string,
              "cloud_type": "AWS",
              "cloud_info": {
                      "aws_availabilityzone": string,
                      "accesskey": string,
                      "secretkey": string
              }
            }, 
            {
              "id": uuid,
              "availability_zone": string,
              "region": string,
              "cloud_type": "vCloud",
              "cloud_info": {
                   "vpninfo": {
                        "public_ip": string,
                        "api_ip": string,
                        "api_subnet": string,
                        "data_ip": string,
                        "data_subnet": string
                   },
                   "vCloud_info": {
                      "org": string,
                      "vdc": string,
                      "username": string,
                      "password": string,
                      "external_id": string
                   }
              }
            }, 
            { 
              "id": uuid,
              "availability_zone": string,
              "region": string,
              "cloud_type": "OpenStack",
              "cloud_info": {
                   "cloud_urlinfo":{
                      "domainname": string      # "openstack.huawei.com"
                   },
                   "vpninfo": {
                      "public_ip": string,
                      "api_ip": string,
                      "api_subnet": string,
                      "data_ip": string,
                      "data_subnet": string
                   }
              }
            }
        ]
    }
	
###POST            _/v1.0/clouds_            **Create a cloud**

Normal response codes: 201

Error response codes:  Conflict(409)

Request body:
>
    {
        "cloud": {
            "availability_zone": string,
            "region": string,
            "cloud_type": "OpenStack",
            "cloud_info": {
                 "cloud_urlinfo":{
                    "domainname": string
                 },
                 "vpninfo": {
                    "public_ip": string,
                    "api_ip": string,
                    "api_subnet": string,
                    "data_ip": string,
                    "data_subnet": string
                 }
            }
        }
    }

Response body:
>
    {
        "cloud": {
            "id": uuid,
            "availability_zone": string,
            "region": string,
            "cloud_type": "OpenStack",
            "cloud_info": {
                 "cloud_urlinfo":{
                    "domainname": string
                 },
                 "vpninfo": {
                    "public_ip": string,
                    "api_ip": string,
                    "api_subnet": string,
                    "data_ip": string,
                    "data_subnet": string
                 }
            }
        }
    }
	
	
###GET           _/v1.0/clouds/{cloud_id}_            **Show cloud details**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.

Response body:
>
    {
        "cloud": {
            "id": uuid,
            "availability_zone": string,
            "region": string,
            "cloud_type": "vCloud",
            "cloud_info": {
                 "vpninfo": {
                      "public_ip": string,
                      "api_ip": string,
                      "api_subnet": string,
                      "data_ip": string,
                      "data_subnet": string
                 },
                 "vCloud_info": {
                    "org": string,
                    "vdc": string,
                    "username": string,
                    "external_id": string
                 }
            }
        }
    }


###PUT            _/v1.0/clouds/{cloud_id}_            **Update a cloud**

Normal response codes: 200

Error response codes:  Conflict(409), Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
|cloud|plain|xsd:dict|A cloud object.

Request body:
>
    {
      "cloud": {
        "public_ip": "172.8.2.22"
      }
    }

Response body:
>
    {
        "cloud": {
            "id": uuid,
            "availability_zone": string,
            "region": string,
            "cloud_type": "vCloud",
            "cloud_info": {
                 "vpninfo": {
                      "public_ip": "172.8.2.22",
                      "api_ip": string,
                      "api_subnet": string,
                      "data_ip": string,
                      "data_subnet": string
                 },
                 "vCloud_info": {
                    "org": string,
                    "vdc": string,
                    "username": string,
                    "external_id": string
                 }
            }
        }
    }
	
###DELETE           _/v1.0/clouds/{cloud_id}_            **Delete a cloud**

Normal response codes: 200

Error response codes:  In Use(409), Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.

#### No Response parameters

##Users
	
###GET           _/v1.0/{cloud_id}/users_            **List users**

Normal response codes: 200

#### No Request parameters

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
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
	
###POST            _/v1.0/{cloud_id}/users_            **Create a user**

Normal response codes: 201

Error response codes:  Conflict(409)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
|user|plain|xsd:dict|A map with keys and values that specify the details for the user to be created.
|name|plain|xsd:string|The user name.
|password|plain|xsd:string|The user password.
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
	
	
###GET           _/v1.0/{cloud_id}/users/{user_id}_            **Show user details**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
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


###PUT            _/v1.0/{cloud_id}/users/{user_id}_            **Update a user**

Normal response codes: 200

Error response codes:  Conflict(409), Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
|user_id|URI|capi:uuid|The user ID.
|user|plain|xsd:dict|A user object.
|name(Optional)|plain|xsd:string|The user name.
|password(Optional)|plain|xsd:string|The user password.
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
	
###DELETE           _/v1.0/{cloud_id}/users/{user_id}_            **Delete a user**

Normal response codes: 200

Error response codes:  In Use(409), Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
|user_id|URI|capi:uuid|The user ID.

#### No Response parameters

##Project Association

Note: API of listing hproject/project to be discussed.

###GET           _/v1.0/hprojects_            **List hybrid projects**

Normal response codes: 200

#### No Request parameters

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|hprojects|plain|xsd:list|A list of hybrid projects.
|hproject|plain|xsd:string|The hybrid project.

Response body:
>
    {
        "hprojects": [ 
		   {
			   "hproject": "d39518514fa246f48d3cf57db4d2c593"
           },
		   {
			   "hproject": "b04bb77b34a84e4499718e81a31af646"
		   },
		]
    }

###GET           _/v1.0/{cloud_id}/projects_            **List cloud projects**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|projects|plain|xsd:list|A list of projects.
|project|plain|xsd:string|The project.

Response body:
>
    {
        "projects": [ 
		   {
			   "project": "d30518514fa246f48d3cf57db4d2c593"
           },
		   {
			   "project": "b9340111eae24f36918dd1883c8cb54f"
		   },
		]
    }

###GET           _/v1.0/{cloud_id}/projects/{user_id}_            **List projects of a user**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
|user_id|URI|capi:uuid|The user ID.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|projects|plain|xsd:list|A list of projects.
|project|plain|xsd:string|The project.

Response body:
>
    {
        "projects": [ 
		   {
			   "project": "d30518514fa246f48d3cf57db4d2c593"
           },
		   {
			   "project": "b9340111eae24f36918dd1883c8cb54f"
		   },
		]
    }


###GET           _/v1.0/{cloud_id}/project_association_            **List project associations**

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
	
###POST            _/v1.0/{cloud_id}/project_association_            **Create a project association**

Normal response codes: 201

Error response codes:  Conflict(409)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
|association|plain|xsd:dict|A association object.
|hproject|plain|xsd:string|The hybrid project.
|project|plain|xsd:string|The project.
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
	
	
###GET           _/v1.0/{cloud_id}/project_association/{association_id}_            **Show project association details**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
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


###PUT            _/v1.0/{cloud_id}/project_association/{association_id}_            **Update a project association**

Normal response codes: 200

Error response codes:  Conflict(409), Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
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
	
###DELETE           _/v1.0/{cloud_id}/project_association/{association_id}_            **Delete a project association**

Normal response codes: 200

Error response codes:  Not Found(404)

####Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
|association_id|URI|capi:uuid|The id of the association.

#### No Response parameters

##Flavor Association
Note: API of listing hflavor/flavor to be discussed.

###GET           _/v1.0/hflavors_            **List hybrid flavors**

Normal response codes: 200

#### No Request parameters

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|hflavors|plain|xsd:list|A list of hybrid flavors.
|hflavor|plain|xsd:string|The hybrid flavor.

Response body:
>
    {
        "hflavors": [ 
		   {
			   "hflavor": "1"
           },
		   {
			   "hflavor": "2"
		   },
		]
    }

###GET           _/v1.0/{cloud_id}/flavors_            **List cloud flavors**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|flavors|plain|xsd:list|A list of flavors.
|flavor|plain|xsd:string|The flavor.

Response body:
>
    {
        "flavors": [ 
		   {
			   "flavor": "2"
           },
		   {
			   "flavor": "3"
		   },
		]
    }
	
###GET           _/v1.0/{cloud_id}/flavor_association_            **List flavor associations**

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
	
###POST            _/v1.0/{cloud_id}/flavor_association_            **Create a flavor association**

Normal response codes: 201

Error response codes:  Conflict(409)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
|association|plain|xsd:dict|A association object.
|hflavor|plain|xsd:string|The hybrid flavor.
|flavor|plain|xsd:string|The flavor.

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
	
	
###GET           _/v1.0/{cloud_id}/flavor_association/{association_id}_            **Show flavor association details**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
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


###PUT            _/v1.0/{cloud_id}/flavor_association/{association_id}_            **Update a flavor association**

Normal response codes: 200

Error response codes:  Conflict(409), Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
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
	
###DELETE           _/v1.0/{cloud_id}/flavor_association/{association_id}_            **Delete a flavor association**

Normal response codes: 200

Error response codes:  Not Found(404)

####Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
|association_id|URI|capi:uuid|The id of the association.

#### No Response parameters

##Image Association

Note: API of listing himage/image to be discussed.

###GET           _/v1.0/himages_            **List hybrid images**

Normal response codes: 200

#### No Request parameters

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|himages|plain|xsd:list|A list of hybrid images.
|himage|plain|xsd:string|The hybrid image.

Response body:
>
    {
        "himages": [ 
		   {
			   "himage": "d39518514fa246f48d3cf57db4d2c593"
           },
		   {
			   "himage": "b04bb77b34a84e4499718e81a31af646"
		   },
		]
    }

###GET           _/v1.0/{cloud_id}/images_            **List cloud images**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|images|plain|xsd:list|A list of images.
|image|plain|xsd:string|The image.

Response body:
>
    {
        "images": [ 
		   {
			   "image": "d30518514fa246f48d3cf57db4d2c593"
           },
		   {
			   "image": "b9340111eae24f36918dd1883c8cb54f"
		   },
		]
    }
	
###GET           _/v1.0/{cloud_id}/image_association_            **List image associations**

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
	
###POST            _/v1.0/{cloud_id}/image_association_            **Create a image association**

Normal response codes: 201

Error response codes:  Conflict(409)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
|association|plain|xsd:dict|A association object.
|himage|plain|xsd:string|The hybrid image.
|image|plain|xsd:string|The image.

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
	
	
###GET           _/v1.0/{cloud_id}/image_association/{association_id}_            **Show image association details**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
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


###PUT            _/v1.0/{cloud_id}/image_association/{association_id}_            **Update a image association**

Normal response codes: 200

Error response codes:  Conflict(409), Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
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
	
###DELETE           _/v1.0/{cloud_id}/image_association/{association_id}_            **Delete a image association**

Normal response codes: 200

Error response codes:  Not Found(404)

####Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
|association_id|URI|capi:uuid|The id of the association.

#### No Response parameters

##Network Association

Note: API of listing hnetwork/network to be discussed.

###GET           _/v1.0/hnetworks_            **List hybrid networks**

Normal response codes: 200

#### No Request parameters

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|hnetworks|plain|xsd:list|A list of hybrid networks.
|hnetwork|plain|xsd:string|The hybrid network.

Response body:
>
    {
        "hnetworks": [ 
		   {
			   "hnetwork": "d39518514fa246f48d3cf57db4d2c593"
           },
		   {
			   "hnetwork": "b04bb77b34a84e4499718e81a31af646"
		   },
		]
    }

###GET           _/v1.0/{cloud_id}/networks_            **List cloud networks**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|networks|plain|xsd:list|A list of networks.
|network|plain|xsd:string|The network.

Response body:
>
    {
        "networks": [ 
		   {
			   "network": "d30518514fa246f48d3cf57db4d2c593"
           },
		   {
			   "network": "b9340111eae24f36918dd1883c8cb54f"
		   },
		]
    }
	
###GET           _/v1.0/{cloud_id}/network_association_            **List network associations**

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
	
###POST            _/v1.0/{cloud_id}/network_association_            **Create a network association**

Normal response codes: 201

Error response codes:  Conflict(409)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
|association|plain|xsd:dict|A association object.
|hnetwork|plain|xsd:string|The hybrid network.
|network|plain|xsd:string|The network.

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
	
	
###GET           _/v1.0/{cloud_id}/network_association/{association_id}_            **Show network association details**

Normal response codes: 200

Error response codes:  Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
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


###PUT            _/v1.0/{cloud_id}/network_association/{association_id}_            **Update a network association**

Normal response codes: 200

Error response codes:  Conflict(409), Not Found(404)

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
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
	
###DELETE           _/v1.0/{cloud_id}/network_association/{association_id}_            **Delete a network association**

Normal response codes: 200

Error response codes:  Not Found(404)

####Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|cloud_id|URI|capi:uuid|The cloud ID.
|association_id|URI|capi:uuid|The id of the association.

#### No Response parameters

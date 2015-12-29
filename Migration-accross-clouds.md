# Migrate accross clouds supporting multi_export_gateway api

POST   /v2.1/​{tenant_id}​/servers/​{server_id}​/action     Migrate server (migrate action)

Normal response codes 202

### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|tenant_id|URI|csapi:UUID|The UUID of the tenant in a multi-tenancy cloud.
|server_id|URI|csapi:UUID|The UUID of the server.
|migrate|URI|xsd:string|The action.

	body:
	{
		"migrate": {
			"az": "az11--shenzhen--vcloud"
			"no_sys_vol": "True"
			"nic":[
					 {
						"uuid":"8195065c-fea4-4d57-b93f-5c5c63fe90e8",		
						"fixed_ip":"192.168.3.100"
					 },
					{
						"uuid":"8195065c-fea4-4d57-b93f-5c5c63f4adsc
						"fixed_ip":"192.168.4.100"
					}
				  ],
			"security_groups":[
				{
					"name": "default"
				}
			],
			"user-data":"dddd"
		}
	}

This operation does not return a response body.
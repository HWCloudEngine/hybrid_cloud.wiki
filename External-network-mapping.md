#Draft


	 
networks: add/update/get/list/delete  /v2.0/networks.json
	{u'networks': [{u'admin_state_up': True,
	   u'id': u'74c4fd28-8c4d-4aa1-8ac1-ff02dd6a7c59',
	   u'name': u'network@3a9616ca-5007-402f-bdbc-5c2364551492',
	   u'provider:network_type': u'vxlan',
	   u'provider:physical_network': None,
	   u'provider:segmentation_id': 5010,
	   u'router:external': False,
	   u'shared': False,
	   u'status': u'ACTIVE',
	   u'subnets': [u'fbbcbfcc-8b74-432a-a5f9-e531e62f30b7'],
	   u'tenant_id': u'bf9e2c9f62b345649beeb50853bff686'}]}
	   
ports: add/update/get/list /v2.0/ports.json
  {'port': {'admin_state_up': True,
          'binding:profile': {},
          'device_id': 'dhcp4ebd0208-8328-5d69-8c44-ec50939c0967-74c4fd28-8c4d-4aa1-8ac1-ff02dd6a7c59',
          'device_owner': 'network:dhcp',
          'fixed_ips': [{'ip_address': '192.168.0.2',
                         'subnet': 'fbbcbfcc-8b74-432a-a5f9-e531e62f30b7'}],
          'mac_address': 'fa:16:3e:f5:b0:0b',
          'name': 'port@069f989d-2ce9-4170-8bd0-e80f7ddec8d1',
          'network_id': '74c4fd28-8c4d-4aa1-8ac1-ff02dd6a7c59',
          'tenant_id': 'bf9e2c9f62b345649beeb50853bff686'}}
subnets: add/update/get/list  /v2.0/subnets.json
    {u'subnets': [{u'allocation_pools': [{u'end': u'192.168.3.254',
                                      u'start': u'192.168.3.2'}],
               u'cidr': u'192.168.3.0/24',
               u'dns_nameservers': [],
               u'enable_dhcp': False,
               u'gateway_ip': u'192.168.3.1',
               u'host_routes': [],
               u'id': u'32e022e1-9b49-4372-bfa4-a43b3986d5d0',
               u'ip_version': 4,
               u'ipv6_address_mode': None,
               u'ipv6_ra_mode': None,
               u'name': u'subnet@2c586f6b-5601-4b17-b764-21e8ced43b08',
               u'network_id': u'98dd756c-f5a2-4cba-8a0c-287a00893d15',
               u'tenant_id': u'bf9e2c9f62b345649beeb50853bff686'}]}

	   
	   
	 '{"subnet_id": "00cd9538-4947-4104-bc47-1a0993d3fac4"}'

routers:  add/update/get/list   /v2.0/routers
(
router-create  /v2.0/routers   -X POST
router-interface-add /v2.0/routers/e9366a99-f981-47f0-b94c-8ae7aa1255c5/add_router_interface  -X PUT   ## {'subnet_id': 'f14941be-8ef8-496f-990a-3d0e695c6c96'}


router-gateway-set  /v2.0/routers/e9366a99-f981-47f0-b94c-8ae7aa1255c5     -X  PUT   ## {'router': {'external_gateway_info': {'network_id': '3a9616ca-5007-402f-bdbc-5c2364551492'}}}

)
	{'routers': [{'admin_state_up': True,
              'distributed': True,
              'external_gateway_info': {'enable_snat': True,
                                        'external_fixed_ips': [{'ip_address': '162.3.134.201',
                                                                'subnet_id': '00ecdd0b-a0b8-406b-9f69-2e4a9b3a9001'}],
                                        'network_id': 'bcb8bd89-e3f1-4cf0-8fe2-dd94516d4190'},
              'ha': False,
              'id': '7ef38986-2269-43aa-92a2-d5cf76a38553',
              'name': 'router-test',
              'routes': [],
              'status': 'ACTIVE',
              'tenant_id': 'bf9e2c9f62b345649beeb50853bff686'}]}

create server:	 v2/bf9e2c9f62b345649beeb50853bff686/servers
  {'server': {'availability_zone': 'az01.shenzhen--fusionsphere',
            'flavorRef': '1',
            'imageRef': 'de543bb3-8fe3-49de-89ce-52db07678237',
            'max_count': 1,
            'min_count': 1,
            'name': 'dddd',
            'networks': [{'uuid': '3a9616ca-5007-402f-bdbc-5c2364551492'}]}}





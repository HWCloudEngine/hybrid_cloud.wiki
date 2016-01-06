Do ***network*** and ***subnet*** mapping between hybrid cloud and the private/public cloud.

Because the hybrid cloud proxies already have a layer mapping of network/subnet,
and use **network@hybrid\_network\_id** as fusionsphere private cloud network name,
**subnet@hybrid\_subnet_id** as subnet name , we only need to twiddle name instead of id:
  1. Url(%40 is the character @'s url encoding):

   |Old|New|
   |:--|:--|
   |*name=network%40hybrid\_network_id*| id=\<the corresponding hybrid network id>|
   |*name=subnet%40hybrid\_subnet_id*|id=\<the corresponding hybrid subnet id>|


  2. Response body: For network/subnet list/get operations

   |Old|New|
   |:--|:--|
  |network name field|network@hybrid_id|
   |subnet name field|subnet@hybrid_id|

***
 
Below APIs are related to networks/subnets.
###Networks: add/update/get/list/delete  _/v2.0/networks_
Network object: **id**, **subnets**
```python
{'network': {'admin_state_up': True,
             'id': 'bcb8bd89-e3f1-4cf0-8fe2-dd94516d4190',
             'name': 'ci-ext-net',
             'provider:network_type': 'vlan',
             'provider:physical_network': 'physnet2',
             'provider:segmentation_id': 1000,             
             'router:external': True,
             'shared': False,
             'status': 'ACTIVE',
             'subnets': ['00ecdd0b-a0b8-406b-9f69-2e4a9b3a9001'],
             'tenant_id': 'bf9e2c9f62b345649beeb50853bff686'}}

```
	   
###Subnets: add/update/get/list  _/v2.0/subnets_
Subnet object: **network_id**, **id** 
```python
{'subnet': {'allocation_pools': [{'end': '162.3.134.240',
                                  'start': '162.3.134.200'}],
            'cidr': '162.3.0.0/16',
            'dns_nameservers': [],
            'enable_dhcp': False,
            'gateway_ip': '162.3.110.1',
            'host_routes': [],
            'id': '00ecdd0b-a0b8-406b-9f69-2e4a9b3a9001',
            'ip_version': 4,
            'ipv6_address_mode': None,
            'ipv6_ra_mode': None,
            'name': 'ci-ext-subnet',
            'network_id': 'bcb8bd89-e3f1-4cf0-8fe2-dd94516d4190',
            'tenant_id': 'bf9e2c9f62b345649beeb50853bff686'}}

```

###Ports: add/update/get/list _/v2.0/ports_
Port object: **network_id**, **subnet** 
```python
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

```



###Routers:  add/update/get/list   _/v2.0/routers_
Route object:**network_id**, **subnet_id** 
```python
{'router': {'admin_state_up': True,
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
            'tenant_id': 'bf9e2c9f62b345649beeb50853bff686'}}
```



###Create a server:	 _v2/{tenant_id}/servers_
Server object: **networks.uuid**
```python
{'server': {'availability_zone': 'az01.shenzhen--fusionsphere',
          'flavorRef': '1',
          'imageRef': 'de543bb3-8fe3-49de-89ce-52db07678237',
          'max_count': 1,
          'min_count': 1,
          'name': 'dddd',
          'networks': [{'uuid': '3a9616ca-5007-402f-bdbc-5c2364551492'}]}}
```

### Floating ip: add/update/get/list _/v2/{tenant_id}/os-floating-ips_
Floating ip object: **floating_network_id**
```python
{'floatingip': {'fixed_ip_address': '192.168.0.4',
              'floating_ip_address': '162.3.134.203',
              'floating_network_id': 'bcb8bd89-e3f1-4cf0-8fe2-dd94516d4190',
              'id': '3e02619d-72e0-4349-9928-62159352e063',
              'port_id': 'daaf4c58-4329-42ea-818c-9591cddec1fa',
              'router_id': '7ef38986-2269-43aa-92a2-d5cf76a38553',
              'status': 'ACTIVE',
              'tenant_id': 'bf9e2c9f62b345649beeb50853bff686'}}
```

###Load Balancer Pool: add/update/get/list _/v2.0/lb/pools_
Pool object: **subnet_id**
```python
{'pool': {'admin_state_up': True,
          'description': 'Load balancer of Emall web front',
          'health_monitors': ['63ee0461-a7c0-4989-8895-a40dbd49fb95'],
          'health_monitors_status': [{'monitor_id': '63ee0461-a7c0-4989-8895-a40dbd49fb95',
                                      'status': 'ACTIVE',
                                      'status_description': None}],
          'id': '64b5671a-22e7-40e0-ab72-6fe1d374abac',
          'lb_method': 'ROUND_ROBIN',
          'members': [],
          'name': 'lb-emall',
          'protocol': 'HTTP',
          'provider': 'haproxy',
          'status': 'ACTIVE',
          'status_description': None,
          'subnet_id': '78f7a580-cebf-4ca8-a5ce-1963bbfece7b',
          'tenant_id': 'b5445e71aef34678bce8e5d0a2c495da',
          'vip_id': '8a09298a-7c53-48a8-8867-3aca737c454c'}}

```

###Load Balancer VIP: add/update/get/list _/v2.0/lb/vips_
VIP object: **subnet_id**
```python
{'vip': {'address': '10.10.0.106',
         'admin_state_up': True,
         'connection_limit': -1,
         'description': '',
         'extra_listeners': [],
         'id': '8a09298a-7c53-48a8-8867-3aca737c454c',
         'name': 'vip-01',
         'pool_id': '64b5671a-22e7-40e0-ab72-6fe1d374abac',
         'port_id': 'eab4c71f-ad2e-4725-87f1-3fc38a34e349',
         'protocol': 'HTTP',
         'protocol_port': 80,
         'session_persistence': {'type': 'HTTP_COOKIE'},
         'status': 'ACTIVE',
         'status_description': None,
         'subnet_id': '78f7a580-cebf-4ca8-a5ce-1963bbfece7b',
         'tenant_id': 'b5445e71aef34678bce8e5d0a2c495da'}}

```

### VPN Service: _/v2.0/vpn/vpnservices_
VPN service object: **subnet_id**
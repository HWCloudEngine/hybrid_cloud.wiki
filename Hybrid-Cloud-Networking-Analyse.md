# The Logical Network Planes in Hybrid Cloud

There are six types of logical network planes in our system.

|Type|Function|Is used in the hybrid-cloud technical project?|Can it share the physical network with the same VLAN?|
|:--|:--|:--|:--|:--
|Base|It is used to the system components' connecting. There is only one Base plane in the system.|Y|No
|API|It is used to call the cascaded/cascading OpenStack's APIs. There is only one API plane in the system.|Y|Yes. It can share the physical network with External or OM.
|Data(Tunnel)|It is used as the VxLan tunnel. There is only one Tunnel plane in the system. (In fact, there will be not only one Tunnel plane, but in our version we just support only one.)|Y|No
|External|It is used as the tenants' external network. There will be not only one External plane in the system.|Y|Yes. It can share the physical network with API or OM.
|OM|It is used to maintain the system. There will be not only one OM plane in the system.|N|Yes. It can share the physical network with External or API.
|Storage|It is used to connect the storage devices or software distributed storage system. There will be not only one Storage plane in the system.|N|No

# Current Version's Networking introduction

Now in our hybrid-technical project, we deploy the cascading OpenStack in the physical server.

## Base Plane

Cascading OpenStack, AZ01(private OpenStack cloud), AZ11(cascaded OpenStack in vCenter), AZ31(cascaded OpenStack in AWS) has the independent and different Base plane.

## API Plane

Cascading OpenStack, AZ01, AZ11 use one layer 2 physical network as the API plane, and they communicate with AZ31 through one VPN gateway VM running in vCenter.

## Data Plane

Cascading OpenStack, AZ01, AZ11 use one layer 2 physical network as the Data plane, and they communicate with AZ31 through one VPN gateway VM running in vCenter. And the VPN gateway VM for API plane and Data plane is just the same one.

## External Plane

The External plane just exists in the cascading OpenStack, and we just create only one External plane. Now the External plane shares the physical network(the same VLAN) with the API plane. 

![Current Networking](http://d3.freep.cn/3tb_1512231147371sem558034.png)

# The Networking Analysis

## The New Demands from The New Deplyment Solution and The Independent External Network Solution
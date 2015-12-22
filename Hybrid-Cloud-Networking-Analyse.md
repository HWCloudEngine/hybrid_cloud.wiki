# The Logical Network Plane in Hybrid Cloud

There are six types of logical network plan in our system.

|Type|Function|Is used in the hybrid-cloud technical project?|Can it share the physical network with the same VLAN?|
|:--|:--|:--|:--|:--
|Base|It is used to the system components' connecting. There is only one Base plane in the system.|Y|No
|API|It is used to call the cascaded/cascading OpenStack's APIs. There is only one API plane in the system.|Y|Yes. It can share the physical network with External or OM.
|Tunnel(Data)|It is used as the VxLan tunnel. There is only one Tunnel plane in the system. (In fact, there will be not only one Tunnel plane, but in our version we just support only one.)|Y|No
|External|It is used as the tenants' external network. There will be not only one External plane in the system.|Y|Yes. It can share the physical network with API or OM.
|OM|It is used to maintain the system. There will be not only one OM plane in the system.|N|Yes. It can share the physical network with External or API.
|Storage|It is used to connect the storage devices or software distributed storage system. There will be not only one Storage plane in the system.|N|No

# Current Version's Networking introduction

# The Networking Analysis
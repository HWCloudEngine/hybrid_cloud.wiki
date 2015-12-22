# The Logical Network Plane in Hybrid Cloud

There are six types of logical network plan in our system.

|Type|Function|Is used in hybrid-cloud?|Can it share the physical network with the same VLAN?|
|:--|:--|:--|:--|:--
|Base|It is used to the system components' connecting.|Y|No
|API|It is used to call the cascaded/cascading OpenStack's APIs.|Y|Yes. It can share the physical network with External or OM.
|Tunnel(Data)|It is used as the VxLan tunnel.|Y|No
|External|It is used as the tenants' external network.|Y|Yes. It can share the physical network with API or OM.
|OM|It is used to maintain the system.|N|Yes. It can share the physical network with External or API.
|Storage|It is used to connect the storage devices or software distributed storage system.|N|No

# Current Version's Networking introduction

# The Networking Analysis
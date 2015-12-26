# The Logical Network Planes in Hybrid Cloud

There are six types of logical network planes in our system.

|Type|Function|Communication Demand|Used?|Share the physical layer 2 network?|
|:--|:--|:--|:--|:--|:--
|Base|It is used to the system components' connecting. There is only one Base plane in the system.|Just visit each component of the cascading OpenStack **in layer 2 network**|Y|No
|API|It is used to call the cascaded/cascading OpenStack's APIs. Except the above demand, cascading need visit Amazon via API plane(for Add Cloud Feature), cascaded in vCloud need visit vCloud management, cascaded in AWS need visit Amazon. There is only one API plane in the system.|**Cascading OpenStack:**1)visit each cascaded OpenStack 2)visit Amazon and other public clouds **cascaded OpenStack in vCloud:**1) visit cascading OpenStack 2)visit vCloud **cascaded OpenStack in AWS :** 1) visit cascading OpenStack 2)visit Amazon |Y|Yes. It can share the physical network with External or OM.
|Data(Tunnel)|It is used as the VxLan tunnel. There is only one Data plane in the system. (In fact, there will be not only one Data plane, but in our version we just support only one.)|Each Openstack's Data plane can visit each other **in layer 3**|Y|No
|External|It is used as the tenants' external network. There will be not only one External plane in the system.|Connect with the external network defined by cloud manager **directly**|Y|Yes. It can share the physical network with API or OM.
|OM|It is used to maintain the system. There will be not only one OM plane in the system.|Manager can visit the system **in layer 3**|N|Yes. It can share the physical network with External or API.
|Storage|It is used to connect the storage devices or software distributed storage system. There will be not only one Storage plane in the system.|Can visit storage **in layer 3**|N|No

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

## Why need we modify the networking?

There are some reasons why we need modify the networking as following:

* Cascading OpenStack will be deployed in the public cloud instead of the servers in a DC.

* OpenStack private cloud and vCloud private cloud maybe exist before using hybrid cloud, so, first maybe OpenStack private cloud is not in the same DC with the vCloud private cloud, they can't share the VPN gateway, or the communications between them need via VPN; the second maybe the External plane can't share the physical network with API plane.

* We will deploy the cascaded OpenStack for vCloud private cloud in vCloud instead of vCenter.

* If we add L2-gateway component, the Data plane will not need connect with each OpenStack's Data plane in layer 3.

* DR function has not been added in the networking.

Now, we will give the networking of the hybrid cloud, and we will observe the following rules:

* **When the networking can be controlled by ourselves, we will give just one solution which is the most reasonable and uses the least resources.** For example, cascading OpenStack will be deployed in public cloud, so we can control the networking.

* **We will try not to modify the networking which can't be controlled by ourselves, and we will give the corresponding solution according to each existing case.**

## Networking Design of Cascading OpenStack

In fact, there are no differences between cascading OpenStack deployed in the servers and in public cloud. Because the networking can be controlled by ourselves.
Ofcause, it is the best way to seprate the API plane and the External plane to avoid interacting each other. But we just use the External plane in some demo shows, and the more money will cost when we seprate the two plane. So we will keep the networking design in cascading OpenStack without l2-gateway. (We will give the networking design of l2-gateway in a seprate section.)

![CASCADINGOPENSTACK_NETWORKING_DESIGN_WITHOUT_L2GATEWAY](http://d3.freep.cn/3tb_151223154945c0y8558034.png)

## Networking Design of Private Cloud

### Cascaded OpenStacks' Communications with Cascading OpenStack Analysis

There are two cases:

*  One is that all private clouds are not in the same one DC, and the private clouds can not share one VPN gateway, they need use the seprate VPN gateway belonged to themselves.

![CASCADEDOPENSTACK_COMMUNICATE_WITH_CASCADINGOPENSTACK](http://d2.freep.cn/3tb_151223163204jhl5558034.png)

* The other one is that private clouds can share one VPN gateway. Ofcause we can use the VPN function of OpenStack or vCloud, now we just give the networking design of the seprate VPN gateway, and it will be easy to chage when we use the VPN function of the private clouds.

![CASE1](http://d3.freep.cn/3tb_15122316404718iq558034.png)
![CASE2](http://d3.freep.cn/3tb_151223164048bdlf558034.png)

_Notice: Maybe the External plane and API plane are seprate in private clouds, so VPN gateway will have 3 vnics at this time._

### Cascaded OpenStacks' Communications between Each Other Analysis

There are three cases, too:

* One is that API and Data plane of each private cloud is connective in layer 2. This time the private clouds will be connective with doing nothing, and in vCloud the API/Data plane network should be the direct network. 

![4](http://d2.freep.cn/3tb_151223173936k92b558034.png)

* The second one is that API and Data plane of each private cloud is connective in layer 3. This time we need use vCloud Edge component to avaoid modifying the route rules in each VM.

![3](http://d3.freep.cn/3tb_151223171549ltah558034.png)

* The other one is that API and Data plane of each private cloud need connect using VPN.

![5](http://d2.freep.cn/3tb_151223171550kb1n558034.png)

_Notice: Big layer 2 accross clouds need Data plane connecting with the one in other clouds, and migrationg & DR need API plane connecting with the one in other clouds._

# Solution

## External & API Plane in Cascaded OpenStack

About the External & API plane in OpenStack private cloud, we need not modify the networking design of the existing OpenStack cloud.

About the External & API plane in vCloud, it will have the best performance if the directly connected network is offered to the cascaded OpenStack VM. But in our demo, I suggest that the External and API network connect to one vCloud Edge, we set the route ruls in the vCloud Edge. And the API and External planes in cascaded OpenStack in vCloud can share one virtual network connectting to the vCloud Edge. This way, we can simplify the networking design.

## VPN Gateway

When vCloud cloud and OpenStack cloud are in the same DC and they can connect with each other in layer 3, it is the best to share the same VPN gateway. But we suggest that each cloud have the seprate VPN gateway to simplify the networking design. 

![7](http://d3.freep.cn/3tb_151225152017ob8i558034.png)

![8](http://d3.freep.cn/3tb_151225152018i3bq558034.png)

## Communications between Private Clouds

There are two cases, one case is that OpenStack cloud can communicate with vCloud in layer 3, the other one is not. 

Case 1: we set the route rules in the vCloud Edge and vRouter in OpenStack to make the API & Data planes connective.

Case 2: we make the API & Data planes connective via VPN gateway.

# Suggestion Solution

![9](http://d3.freep.cn/3tb_151225160502aqtt558034.png)

**VPN Gateway**

VPN Gateway need support two vnics and three vnics, because in OpenStack cloud there will be a seprate external network from API network.

**About the Data network of Cascaded OpenStack in vCloud**

In fact we need the hybrid-cloud manager to offer a directly connected network and a segment IP addresses for the cascaded OpenStack in vCloud as the Data plane, because if they want the big layer 2 between the OpenStack cloud and vCloud in the same DC. To simplify the networking desgin, we just need the manager offer one virtual network which is connected with OpenStack cloud Data network in layer3 and one IP address, and we make the VPN gateway as a router to  make the vCloud Data plane connected with OpenStack cloud in layer 3.
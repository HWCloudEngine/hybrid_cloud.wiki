# Architecture Design
Architeture as following:
![](http://f1.freep.cn/558151/IndependentExternalNetwork.jpg)

## Modules Description
- neutron server in cascading openstack:
  - Accepts API requests from user, then routes API requests to the appropriate OpenStack Networking plug-in for action.
  - Networking plug-ins Plugs and unplugs ports, creates networks or subnets.
  - The Layer-3 networking extension enables OpenStack Networking API users to route packets between subnets, forward packets from internal networks to external ones, and access instances from external networks through Floating IPs.
and provides IP addressing
  - Based on some policy, neutron server select an appropriate l3_proxy, send the proxy the related layer-3 operation, include create router、add interface to router、update router gw info、create floatingip.....
- l3 proxy:
  - receive request from cascading openstack by messaging queue,convert the request to restful request,send to the responding cascaded openstack
  - mapping objects between cascading openstack and cascaded openstack
  - synchronization between cascading openstack and cascaded openstack
- neutron server in cascaded openstack:
  - similar as neturon server in cascading openstack, the difference is the reqeust from l3 proxy, not direct from user.
- l3 agent:
  - in floating ip operation && router gw operation, map aws elastic ip to internal ip,then map internal ip to user vm ip
  - use boto libary to operate aws network
  - use namespace to operate user router
- boto libary
  - Boto makes it easy to integrate your Python application, library, or script with AWS services including Amazon S3, Amazon EC2, Amazon DynamoDB, and more.
- router in namespace:
  - Each router has one gateway that is connected to a network and many interfaces that are connected to user subnets.
  - To user，like a physical router, subnets can access machines on other subnets that are connected to the same router, and machines can access the outside network through the gateway for the router.
- aws router:
  - the aws network function as the underlay physical network in the hybrid cloud.
  - the aws router function as the physical router in overlay network.
- aws IGW:
  - The IGW is an egress point from a customer's VPC that allows public Elastic IP (EIP) addresses to be mapped to VPC instances. IGW provides public address mapping that allows VPN instances in each VPC to communicate with each other. 
- user vm:
  - the virtual machine of user

## Interfaces Description
**ITF-1 :** Fully compatible with standard openstack neutron north restful APIs

**ITF-2 :** extended openstack l3 agent rpc message

**ITF-3 :** Fully compatible with standard openstack neutron north restful APIs

**ITF-4 :** Fully compatible with standard openstack l3 agent rpc messgae

**ITF-5 :** the resful api provided by boto library.

**ITF-6 :** Helper method to shell out and execute a command through subprocess

# Object Design
   Based on the tricile project, no addtional object added

# Key Feature Design
Work flow as following:
## Create Router
![](http://f1.freep.cn/558151/CreateRouter.jpg)
Create Router as following:
  - user send openstack restful api request to neutron server for creating a router.
  - Nuetron server receive api request,create openstack object, and store them in database

## Update external Gw info
![](http://f1.freep.cn/558151/UpdateRouterGWInfo.jpg)
Create Router as following:
  - user send openstack restful api request to neutron server in cascading for update router gw info.
  - nuetron server receive api request,then update openstack ojbect and database
  - neutron server based on the gateway_external_network_id info of proxy and the ext net of router, schedule the router to an appropriate l3 proxy, inform the proxy the info of the router
  - the proxy receive the router's info from cascading openstack neutron server by message queue, mapping the object between cascanding openstack and cascadedd openstack, convert the rpc message to stand openstack api request and send them to cascaded openstack
  - cascaded openstack receive restful api request, creating openstack object and store them in database. inform l3 agent a router has been update
  - the l3 agent receive the router's info by message queue, convert the cloud's pulic ip to cloud private ip, by boto(aws) or restful api to inform cloud address association, use linux namespace to create user's router

##Create Floating IP
![](http://f1.freep.cn/558151/CreateFloatingIP.jpg)
  - similar as the process of creating router

# Feature Specifications
## Function
|OpenStack API|Sub API|Support|
|:--|:--|:--|:--
|Create Router||
||add interface to router|Y
||delete interface to router|Y
||update gw info|Y
||enable snat|Y
|floatingip operation||Y
|The ExtraRoute Extension| |Y
|L3 Agent Scheduler||Y


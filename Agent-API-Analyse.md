# Challenges of the agents running in the VM using MQ

There are some challenges of the agents running in the VM using MQ as following:

* Difficult to upgrade:  Commonly MQ messages are as the inner communications between the components, and each version will bring the changes, so there maybe will be a problem to upgrade. When we upgrade the system, maybe we will impact the users' operation.

* Difficult to scale out: MQ messages need the short timeout. When the system has multi-accounts management, MQ messages will be transported through the VPN tunnel via internet, so that there will be many fail cases of messages time out.

* Unsafe: If the applications running in the container have cracked the VM, they can crack the hybrid cloud system through the MQ messages easily.

* Difficult to decouple with the cloud: Agents running in the container need some configuations, but each cloud maybe can't offer the same way to transport the configuations. For example, in AWS we used metadata to transport the configuations, but vCloud can't offer the service, and we need transport it using ISO.

# Messages Analysis

We can change the model of the agents running in the container, and we will change the model of "agents push the messages to the server" to the model "the server pull the data through the Restful API offered by the agents". So that we can solve the above three chanleges.

* Easy to upgrade: Using Restful API, we will decouple the agent and OpenStack. Each agent will be an independent service, and OpenStack's driver can adapte the agent API of the old version and the one of the new version easily.

* Easy to scale out: Using Restful API, we change the MQ messages' sync model to the async model, so that we need not the strict time out demands.

* Safely: We pull data from the agent, so that the applications can not crack our system.

* Decouple with the cloud: First agents need not find the server, and they don't need the related server information. If agents need some necessary configuations, we can call the APIs offed by agents.

In OpenStack, there three kinds of commnications between OpenStack agents and OpenStack servers:
* Controle Messages: OpenStack server will call the functions offered by the agents. This kind of messages can be changed to Restful API through "PUT/POST/DELETE + GET(optional)" method. This king messages just be sent when users operate the virtual resources.

* Status Messages: OpenStack agents(nova-compute/neutron-openvswitch-agent/...) will send the status to OpenStack server periodly. This kind of messages will be a large number.

* Metrics Messages: Ceilometer will collect the data of virtual resources periodly. This kind of messages are a largest number.

## Analysis about the MQ messages from the OpenStack's agent

### Compute

|Message Description|Message Type|Period|Used in Hybrid Cloud's Agent
|:--|:--|:--|:--
|Create Server|Control Message|-|Y
|Delete Server|Control Message|-|Y
|Stop Server|Control Message|-|Y
|Start Server|Control Message|-|Y
|Pause Server|Control Message|-|Y
|Restart Server|Control Message|-|Y
|Attach/Detach Volume|Control Message|-|Y
|Attach/Detach Port|Control Message|-|Y
|Create Image|Control Message|-|N
|Service Status|Status Report|10s|Y(we can adjust the period to 60s, and just use the server status as the service status)
|Server Status|Status Report|60s|Y
|Resources|Status Report|60s|N

### Block Storage

|Message Description|Message Type|Period|Used in Hybrid Cloud
|:--|:--|:--|:--
|Service Status|Status Report|60s|N
|Create/Delete Volume|Control Message|-|Y
|Create/Delete Snapshot|Control Message|-|N
|Create/Delete/Restaore Backup|Control Message|-|N
|Create/Delete Image|Control Message|-|N

### Network

**neutron-openvswitch-agent**

|Message Description|Message Type|Period|Used in Hybrid Cloud
|:--|:--|:--|:--
|Port Status|Status Report|120s|Y
|Create/Delete/Update Port|Control Message|-|Y
|Create/Delete/Update Security Group|Control Message|-|Y

**neutron-l3-agent**

|Message Description|Message Type|Period|Used in Hybrid Cloud
|:--|:--|:--|:--
|Create/Delete Router|Control Message|-|Y
|Add/Remove Interface|Control Message|-|Y
|Create/Delete/Update FloatingIP|Control Message|-|Y
|l3 service Status|Status Report|120s|Y

**neutron-dhcp-agent**

|Message Description|Message Type|Period|Used in Hybrid Cloud
|:--|:--|:--|:--
|service Status|Status Report|120s|N
|Create/Delete/Update Network/Subnet/Port|Control Message|-|N

**neutron-metadata-agent**

|Message Description|Message Type|Period|Used in Hybrid Cloud
|:--|:--|:--|:--
|service Status|Status Report|120s|N

### Metrics

**ceilometer-agent-central**

|Message Description|Message Type|Period|Used in Hybrid Cloud
|:--|:--|:--|:--
|Volume Info|Resource Report|60s|N

**ceilometer-agent-hardware**

|Message Description|Message Type|Period|Used in Hybrid Cloud
|:--|:--|:--|:--
|Host Info|Resource Report|60s|N

**ceilometer-agent-compute**

|Message Description|Message Type|Period|Used in Hybrid Cloud
|:--|:--|:--|:--
|Server Info|Resource Report|60s|Y

### Summary

If there are 10,000 VMs which have two virtual nics, 1000 tenants which have 2 vRouters, one status report package is 1KB, the flow of status reports per minute will be:
 
   Server Status(Service Status): 10,000 * 60s/60s * 1KB = 10MB

   `Port Status: 10,000 * 2 * 60s/120s * 1KB = 10MB`

   `vRouter Status: 1000 * 2 * 60s/120s * 1KB = 1MB`

If we just get the changed status, the flow maybe just be the half.

the flow of resources reports per minute will be:

    Resources report: 10,000 * (1 + 2) * 60s/60s * 1KB = 30MB

Totally, the flow per minute will be:

    status report: < 20MB + resources report: 30MB = 50MB

It means, each 10,000 VMs will cost < 50MB flow per minute.

## Suggested Solution
### Networking connective

Three are four solutions:

* via public IP:

Each VM has one public IP, the control command and the data getting via public IP to access the agents with the security group setting.

* via EIP: 

When accessing the service of agents, we allocate one EIP to associate with the VM.

* via VPN: 

Set up the VPN tunnel between OpenStack controllers and VMs. Notice, we need not set up between all nodes, just between the OpenStack controllers and VMs managed by controllers.

* via DNAT

Using DNAT to map the VMs' https service with the same IP and the different port.

**Suggestions:**

We suggest using VPN solution. 

### Control Message

**About Sync Messages**

Using "PUT/POST/DELETE + GET" to implement the sync control messages.

**About Async Messages**

Using "PUT/POST/DELETE" to implement the async control messages.

**About the OVS control**

In fact, we can use openflow to control the OVS instead of the Restful APIs.

### Status & Resources Report Message

Status and resources report is the most largest flow. We can use the "Server -> Agent -> Client" model to implemet a framework to collect the status. OpenStack drivers will be the server. Each VM will be deployed the "Agent/Client". Each period, "Server" will collect the status of each dozens of VMs in bulk, and "Server" will send a list to any one of the batch, the one will the "Agent", and it will collect all status of VMs in the list then response to the "Server".
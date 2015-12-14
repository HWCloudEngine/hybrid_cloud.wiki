# Challenges of the agents running in the VM using MQ

There are some challenges of the agents running in the VM using MQ as following:

* Difficult to upgrade:  Commonly MQ messages are as the inner communications between the components, and each version will bring the changes, so there maybe will be a problem to upgrade. When we upgrade the system, maybe we will impact the users' operation.

* Difficult to scale out: MQ messages need the short timeout. When the system has multi-accounts management, MQ messages will be transported through the VPN tunnel via internet, so that there will be many fail cases of messages time out.

* Unsafe: If the applications running in the container have cracked the VM, they can crack the hybrid cloud system through the MQ messages easily.

# Solution Analysis

We can change the model of the agents running in the container, and we will change the model of "agents push the messages to the server" to the model "the server pull the data through the Restful API offered by the agents". So that we can solve the above three chanleges.

* Easy to upgrade: Using Restful API, we will decouple the agent and OpenStack. Each agent will be an independent service, and OpenStack's driver can adapte the agent API of the old version and the one of the new version.

In OpenStack, there two kinds of commnications between OpenStack agents and OpenStack servers:
* Controle Messages: This use the 
## Analysis about the MQ messages from the OpenStack's agent

### Compute

### Block Storage

### Network

### Metrics

## Suggested Solution

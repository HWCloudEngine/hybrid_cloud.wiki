# Backgroud

There are compute-agent, v2v-agent, blockstorage-agent and network-agent in the MicroVM (Notice: The names of the components mayebe are not accuracy). 

They offer the following functions:

* comoute-agent: agent of Jacket, offer the management of container.

* v2v-agent: agent of v2v-gateway, offer the data clone of the volumes.

* blockstorage-agent: agent of dr, offer attach/detach volume to a MicroVM (Notice: according to the current dr data plane solution, the agent will offer the function).

Maybe these agents will offer the Restful API. So we need to analyse which API framework can meet our demands, when they offer the Restful API.

## Use Case Analyse

We have the following use cases:

* support agent solution and agent-less solution: The differences between the two solutions are that in agent-less solution there will no comoute-agent and blockstorage-agent, and network-agent and v2v-agent will be deployed in  seprate VMs which are part of hybrid cloud system.



# Paste + Routes

## 简单介绍

## Uses

## template
# Backgroud

There are compute-agent, v2v-agent, dr-agent and network-agent in the MicroVM (Notice: The names of the components mayebe are not accuracy). 

They offer the following functions:

* comoute-agent: agent of Jacket, offer the management of container.

* v2v-agent: agent of v2v-gateway, offer the data clone of the volumes.

* dr-agent: agent of dr, offer attach/detach volume to a MicroVM (Notice: according to the current dr data plane solution, the agent will offer the function).

Maybe these agents will offer the Restful API. So we need to analyse which API framework can meet our demands, when they offer the Restful API.

## Use Case Analyse

We have the following use cases:

* support agent solution and agent-less solution: The differences between the two solutions are:
** safd

# Paste + Routes
# Backgroud

There are compute-agent, v2v-agent, blockstorage-agent and network-agent in the MicroVM (Notice: The names of the components maybe not accuracy). 

They offer the following functions:

* compute-agent: agent of Jacket, offer the management of container.

* v2v-agent: agent of v2v-gateway, offer the data clone of the volumes.

* blockstorage-agent: agent of dr, offer attach/detach volume to a MicroVM (Notice: according to the current dr data plane solution, the agent will offer the function).

Maybe these agents will offer the Restful API. So we need to analyse which API framework can meet our demands, when they offer the Restful API.

## Use Case Analyse

We have the following use cases:

* **support agent solution and agent-less solution:** The differences between the two solutions are that in agent-less solution there will no comoute-agent and blockstorage-agent, and network-agent and v2v-agent will be deployed in  seprate VMs which are part of hybrid cloud system.

## Requirments Summary

* Support each agent to deploy the http server independently, also can support agents use one http server to resuce the reources cost.

* It is better to use the same programe language.

# Suggest Solution1: Paste + Routes

## Introduction
[[Paste|http://pythonpaste.org/deploy/]] deploys WSGI applications for HTTP service(e.g. Restful API), has a config file defining a series of pipelines which contains some filters and a application (these are python class formats). 

**Filters** filter out request to response early and postprocess response.

**Applications** define the actions for different HTTP paths with different HTTP methods. 

And [[Routes|https://routes.readthedocs.org/en/latest/]] define the rules mapping path/method to the specific application  actions.
[[https://raw.githubusercontent.com/llhuii/hybrid_cloud_images/master/paste_flow.png]]

## Example

# Paste config file
	[filter:sizelimit]
	paste.filter_factory = example.sizelimit:RequestBodySizeLimiter.factory

	[app:compute_agent_app]
	paste.app_factory = example.computeagent:APIRouter.factory

	[app:v2v_agent_app]
	paste.app_factory = example.v2vagent:APIRouter.factory


	[pipeline:compute_agent_api]
	pipeline = sizelimit compute_agent_app

	[pipeline:v2v_agent_api]
	pipeline = sizelimit v2v_agent_app

	[composite:agent]
	use = egg:Paste#urlmap
	/compute_agent  = compute_agent_api
	/v2v_agent = v2v_agent_api

URL path beginning with /compute_agent goes with the pipeline _compute_agent_api_ : 

1. A filter _sizelimit_ filtes out the request with a large body.
1. A application _compute_agent_app_ defining the specific compute agent url actions. 

URL path starting with /v2v_agent goes with another pipeline _v2v_agent_.

Below python code snippet defines the mapper rules of _example.computeagent_ actions:
```python
container_controller = ContainerController()
mapper.connect('/containers',
               controller=container_controller,
               action='list',
               conditions=dict(method=['GET']))
mapper.connect('/containers',
               controller=container_controller,
               action='create_container',
               conditions=dict(method=['POST']))
mapper.connect('/containers/{container_id}',
               controller=container_controller,
               action='get_container',
               conditions=dict(method=['GET']))
mapper.connect('/containers/{container_id}',
               controller=container_controller,
               action='update_container',
               conditions=dict(method=['PUT']))
mapper.connect('/containers/{container_id}',
               controller=container_controller,
               action='delete_container',
               conditions=dict(method=['DELETE']))

```
When client initiates a request with _GET /computeagent/containers_, the server will call _ContainerController.list_ method;

_PUT /computeagent/containers/id_test_ results in _ContainerController.update_container_ called with _id_test_ and _body_ as arguments.
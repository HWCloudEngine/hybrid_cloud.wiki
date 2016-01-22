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

# Sugeest Solution1:Paste + Routes

## Introduction
[[Paste|http://pythonpaste.org/deploy/]] deploys WSGI applications for HTTP service(e.g. Restful API), has a config file defining a series of pipelines which contain some filters and a application (these are python class formats). 

**Filters** filter out request to response early and postprocess response. 

**Applications** define the actions for different HTTP methods and URLs. 

And [[Routes|https://routes.readthedocs.org/en/latest/]] defines the rules mapping URLs to the application actions.

## Example

```
# Paste config
[app:public_service]
paste.app_factory = test.service:public_app_factory

[app:public_service_v2]
paste.app_factory = test.service:public_app_factory_v2

[filter:json_body]
paste.filter_factory = test.util:JsonBodyMiddleware.factory

[pipeline:public_api]
pipeline = json_body public_service

[pipeline:public_api_v2]
pipeline = json_body public_service_v2

[composite:rest]
use = egg:Paste#urlmap
/v1.0 = public_api
/v2.0 = public_api_v2
```
URL path beginning with /v1.0 goes with the pipeline _public\_api_ : 

1. A filter _json\_body_ making client body into python dict
1. A application _public\_service_ defining the specific actions such as POST/PUT/GET. 

URL path starting with /v2.0 goes with another pipeline _public_api_v2_.

_test.service:public_app_factory_ sets the routes mapper rules:
```python
user_controller = UserController()
mapper.connect('/users',
               controller=user_controller,
               action='list',
               conditions=dict(method=['GET']))
mapper.connect('/users',
               controller=user_controller,
               action='create_user',
               conditions=dict(method=['POST']))
mapper.connect('/users/{user_id}',
               controller=user_controller,
               action='get_user',
               conditions=dict(method=['GET']))
mapper.connect('/users/{user_id}',
               controller=user_controller,
               action='update_user',
               conditions=dict(method=['PUT']))
mapper.connect('/users/{user_id}',
               controller=user_controller,
               action='delete_user',
               conditions=dict(method=['DELETE']))

```
So when client initiates a request with _GET /v1.0/users_, the server will call _UserController.list_ method;

_PUT /v1.0/users/id_test_ results in _UserController.delete_user_ called with id_test as an argument.
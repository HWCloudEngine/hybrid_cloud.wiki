# Solution Introduction in Brief

This solution makes the application of the user run in the container, and the basic idea is to get the image of the user and make the container run on the data volume from the image. There is a generic agent running in the provider vm to control all the actions of the container, it can run in any provider cloud we support, and provide the unified restful api to the hybrid cloud. 

Based on the ability of the provider cloud, if the provider clouds like AWS/HWS provide the ability of using image or volume_snapshot to create volumes:

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/container_based_solution.PNG)

- **Nova-Jacket-driver:** A nova-compute driver, responsible for creating vm, interact with the container running in the vm.
- **Cinder-Jacket-driver:** A cinder-volume driver, responsible for creating volume, attach volume to the vm.
- **Agent:** A agent running in the vm, accept the request from jacket driver and then interact with the container implementation.
- **Container implementation:** The Container implementation technology(LXC, Docker and others)

The basic flow diagram of spawn vm as follows:

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/container_based_solution2.PNG)

Main process:
- Find the associated base image in the provider cloud.
- Use the image to create base vm in provider cloud.
- Find the associated tenant image in the provider cloud. If not find, download the image, and create the provider image from it.
- Create volume from the tenant image.
- Attach the volume to the base vm.
- Create the container.
- Config the container(add vnic if needed, set the rootfs path and others)
- Start the container.


Some other provider clouds like VMware vCloud Director don't provide the volumes operations(create volume/disk from image), we need to generate this volume from image by ourselves:

The basic flow diagram of spawn vm as follows:

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/container_based_solution2.PNG)

Main process(TODO):

The agent exposes the restful api for the jacket driver to do the following things:
 - Plug and unplug vifs for tenant vm when create vm, destroy vm. The agent will add or remove a virtual nic for the container running in the vm.

 - Container operation. Create/Start/Stop/Destroy/Pause/Resume container.

 - Container configuration. Execute command or modify the configuration of the container to support rootfs path modify, cgroup's devices control and so on.

## [Agent API Analysis](https://github.com/Hybrid-Cloud/hybrid_cloud/wiki/Agent-API-Analyse)

## User resource limitations consideration
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/container_based_solution4.PNG)

Some provider cloud(like AWS) contains a account user instance limitations. We can use more user account to solve it. The driver can call the rest api from the agent through the vpn.
    
Considering the scale and performance, the agent in one account can collect the status of other agent. So if the nova driver synchronize the status of the vm, it just need only one rest api call to the selected agent.
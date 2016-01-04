# Solution Introduction in Brief
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/container_based_solution.PNG)
- **Nova-Jacket-driver:** A nova-compute driver, responsible for creating vm, interact with the container running in the vm.
- **Cinder-Jacket-driver:** A cinder-volume driver, responsible for creating volume, attach volume to the vm.
- **Agent:** A agent running in the vm, accept the request from jacket driver and then interact with the container implementation.
- **Based VM Image/Template:** The image or template for the tenant vm. The agent and container will running on it. 
- **Container rootfs volumes:** Mapping to the real tenant vm image. All the rootfs of the container will be link to the volume.
- **Container implementation:** The Container implementation technology(LXC, Docker and others)

The agent exposes the restful api for the jacket driver to do the following things:

 - Plug and unplug vifs for tenant vm when create vm, destroy vm. The agent will add or remove a virtual nic for the container running in the vm.

 - Container operation. Create/Start/Stop/Destroy/Pause/Resume container.

 - Container configuration. Execute command or modify the configuration of the container to support rootfs path modify, cgroup's devices control and so on.

## [Agent API Analysis](https://github.com/Hybrid-Cloud/hybrid_cloud/wiki/Agent-API-Analyse)

## User resource limitations consideration

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/container_based_solution3.PNG)

    Some provider cloud(like AWS) contains a account user instance limitations. We can use more user account to solve it. The driver can call the rest api from the agent through the vpn.
    
    Considering the scale and performance, every agent in the account can collect the status of other agent. So if driver want to synchronize the status of the vm, it just need only one rest api call to the selected agent, like follows:

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/container_based_solution4.PNG)
 
## User Experience

### User spawn vm from image

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/container_based_solution2.PNG)

Main process:
- Find the associated based image or template in provider cloud.
- Use the image or template to create vm in provider cloud.
- When the vm is start, it will init itself and start the restful server.
- Driver will find the volume snapshot in the provider cloud which associate with the real image. If there is no associated volume snapshot, the new associated volume snapshot will be created.
- Driver will copy a new volume from the snapshot.
- Driver will attach the volume to the vm.
- Call the agent api to create the container, config it and start it.


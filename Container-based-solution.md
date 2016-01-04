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

## User Experience

### User spawn vm from image

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/container_based_solution2.PNG)

# [Agent API Analysis](https://github.com/Hybrid-Cloud/hybrid_cloud/wiki/Agent-API-Analyse)

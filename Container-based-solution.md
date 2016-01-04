# Solution Introduction in Brief

[[image here]]

- **Nova-Jacket-driver:** A nova-compute driver, responsible for creating vm, interact with the container running in the vm.
- **Cinder-Jacket-driver:** A cinder-volume driver, responsible for creating volume, attach volume to the vm.
- **Agent:** A agent running in the vm, accept the request from jacket driver and then interact with the container implementation.
- **Based VM Image/Template:** The image or template for the tenant vm. The agent and container will running on it. 
- **Container rootfs volumes:** Mapping to the real tenant vm image. All the rootfs of the container will be link to the volume.
- **Container implementation:** The Container implementation technology(LXC, Docker and others)

The agent exposes the Restful api for the jacket driver to do the following things:

 -- asdfasdf

 -- asdfasdf

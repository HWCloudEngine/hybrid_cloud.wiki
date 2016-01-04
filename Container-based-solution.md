# Solution Introduction in Brief

[[image here]]

- Nova-Jacket-driver: A nova-compute driver, responsible for creating vm, interact with the container running in the vm.
- Cinder-Jacket-driver: A cinder-volume driver, responsible for creating volume, attach volume to the vm.
- Agent: A agent running in the vm, accept the request from jacket driver and then interact with the container implementation.
- Container implementation: The Container implementation technology(LXC, Docker and others)



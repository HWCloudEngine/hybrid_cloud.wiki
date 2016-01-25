# Need OpenStack Private Cloud Use Container?

Now we will run a container in a VM to isolate the application and the agents of hybrid cloud in AWS public cloud, vCloud private cloud and so on. Is it necessary to run a container in the VM in OpenStack private cloud?

## If Not, What Problems Will There Be?

From our analyse, if there is no container in OpenStack private cloud, it will impact the implement of the following four features:

*** Migration System Volume:** Because the micro VM in OpenStack private cloud is still a common VM and its system volume is still a common VM's system volume which includes the OS kernel and drivers, it is different from the one in AWS private cloud which is the system volume of a container and it doesn't include the OS kernel and drivers. If there will be a conainer running in the VM of OpenStack private cloud, they will be the same, and the migration of the system volume will be the same with the migration of the data volume.

* **Migration with tenants' business interrupted in seconds supported in OpenStack private cloud:** Because of the reason described in point one, if we run a container in the VM of OpenStack private cloud, we can run a v2v-gateway agent in the VM, and we can support the data is exported from the VM with tenants' business interrupted in seconds.

* Unify

* System volume's DR supported in OpenStack: Because of the same reason above, if we run a container 
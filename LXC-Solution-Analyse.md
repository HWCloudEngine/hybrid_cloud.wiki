# LXC Solution
We will analyse the LXC solution from the following respects:
* What are the differences between applications running in a LXC container and in a VM?
* Call all OpenStack APIs be supported in the LXC solution?
* Can the hybrid-cloud APIs be supported?
* The analysis about jeVM(vmWare)
* The LXC solution that we suggest

# What are the differences between applications running in a LXC container and in a VM?
The applications running in a LXC container will feel the following differences rather than the applications running in the VMs:
* top

The "top" command in LXC container will show the cpu utilization of the host not the processes in the LXC container.
* udev

[http://lxc.teegra.net/](http://lxc.teegra.net/) says that “udevd will not work in the container”。
* more space used in sys-volume

The LXC container has the different rootfs with the host os, so more space will be taked.

**Conclusion**

The container has the same kernel with the host, and it has no virtual-hardware layer, so the differences must be known by the applications running in the container.
From this view, we suggest that we offer the "Container VM" in the hybrid-cloud rather than "Common VM".

# Call all OpenStack APIs be supported in the LXC solution?
## Compute
### API Analysis
|OpenStack API|Sub API|Support|Solution|
|:--|:--|:--|:--|:--
|Create Server|from Image|Y|Create VM + lxc-create
||from volume|Y|Create + Attach Volume to Server + lxc-create
||with multi-volume|Y|Create + Attach Volume to Server + lxc-create
||with multi-port|Y|Create + Attach Port to Server + lxc-create
||with fixed IP|Y|depend on the overlay network
||DHCP|Y|depend on the overlay network
||Security Group|Y|depend on the overlay network
|Delete Server|Terminate Volumes|Y|Delete Server
||Not Terminate Volumes|Y|Delete Server
|Start Server||Y|Start Sever + lxc-start
|Stop Server||Y|lxc-stop + Stop Server
|Pause ||Y|lxc-freeze
|Restart Server||Y|lxc-stop + Retart Server + lxc-start
|Resize||Y|Create New Server + Data Copy + Delete Old Server
|Attach Volume||Y|Attach Volume
|Detach Volume||Y|Detach Volume
|Attach Port||Y|OVS/BR command + modify lxc configuation
|Detach Port||Y|OVS/BR command + modify lxc configuation
|Create Image|Create from Image|lxc-stop + copy rootfs
||Create from Volume|lxc-stop + Create Image
|MetaData||Y|depend on the overlay network
|Keypair||Y|depend on the overlay network

## Block Storage
### API Analysis
|OpenStack API|Sub API|Support|Solution|
|:--|:--|:--|:--|:--
|Create Volume|Empty Volume|Y|Create Volume
||from Image|Y|Create Volume
|Delete Volume||Y|Delete Volume
|Attach Volume||Y|Attach Volume
|Detach Volume||Y|Detach Volume
|Create Image||Y|Create Image
|Create Snapshot||Y|Create Snapshot
|Create Backup||Y|Create Backup
|Restore Backup||Y|Restore Backup
|Set Bootable||Y|Modify LXC configuation

## Network
### API Analysis
We just analyse the APIs of PORT, and other functions just depend on the overlay network.

|OpenStack API|Sub API|Support|Solution|
|:--|:--|:--|:--|:--
|Create Port|Fixed IP|Y|Create Port(depend on the overlay network)
||Fixed MAC|Y|Create Port + modify the lxc configuations
|Delete Port||Y|Delete Port
|Update Port||Y|Update Port

## Orchestration
### API Analysis
Heat just depend on the APIs of Nova/Neutron/Cinder. Because we haven't modified the APIs of Nova/Neutron/Cinder, yet all APIs of Heat can be supported.

#Can the hybrid-cloud APIs be supported?
## Images Sync accross Clouds
**Solution 1: The same model in all clouds**

We will offer the micro-VM in hybrid cloud, and in the OpenStack private cloud there will be one LXC container in a VM. In this solution, we tell users that their images will run in a LXC container, so they need use our image transfer tool to change thire VM's image to a LXC image. So that, we will sync the LXC image from one cloud to another cloud.

Advantages:
* Easy to implement: We need not change the images automatically, so that the way is more safty and easy to implement.

Shortages:
* Performances reduce: We will run a container in a VM of OpenStack private cloud, this way will reduce the performances of compute and network. **(The detail data will be given)**

**Solution 2: Change the image automatically**

We will use a tool to change the common VM's image to the LXC container's image or change the LXC container's image to the common VM's image automatically.

Advantages:
* Best performance

Shortages:
* Complex implement
* Different limits when applications running in a LXC container: When the applications running in micro-VM(a LXC container), "top" command will give differnet result and "udev" can't be used.

**Sugestion**

Select solution 1.

## Migrate accross Clouds
### Data Volume Migration

There will be two differences from the current implement:
* Deployment: We can run the agent in the VM, and using the agent to implement migration.
* Reduce the applications stopping time: We can migrate the data volume incrementally, so that we can reduce the applications stopping time.

### System Volume Migration

Just like the "Images Sync accross Clouds" feature.

## Scaling accross Clouds

We implement the scaling group accross clouds
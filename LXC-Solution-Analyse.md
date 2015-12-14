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
|Create Port|Fixed IP|Y|Create Port
||Fixed MAC|Y|Create Port
|Delete Port||Y|Delete Port
|Update Port||Y|Update Port

## Orchestration
### API Analysis
Heat just depend on the APIs of Nova/Neutron/Cinder. Because we haven't modified the APIs of Nova/Neutron/Cinder, yet all APIs of Heat can be supported.


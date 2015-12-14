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

|OpenStack API|Sub API|Support|Solution|
|:--|:--|:--|:--|:--
|Create Server|from Image|Y|Create VM + lxc-create
||from volume|Y|


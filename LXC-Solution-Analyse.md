# Inroduction
We will analyse the LXC solution from the following respects:
* What are the differences between applications running in a LXC container and in a VM?
* Call all OpenStack APIs be supported in the LXC solution?
* Can the hybrid-cloud APIs be supported?
* Analysis about LXD
* The analysis about jeVM(vmWare)
* The LXC solution that we suggest

# What are the differences between applications running in a LXC container and in a VM?
The applications running in a LXC container will feel the following differences rather than the applications running in the VMs:
* top

The "top" command in LXC container will show the cpu utilization of the host not the processes in the LXC container.

* date

"date" command can't be permitted to execute in the LXC container.
* udev

[http://lxc.teegra.net/](http://lxc.teegra.net/) says that “udevd will not work in the container”。
* more space used in sys-volume

The LXC container has the different rootfs with the host os, so more space will be taked.

**Conclusion**

The container has the same kernel with the host, and it has no virtual-hardware layer, so the differences must be known by the applications running in the container.
From this view, we suggest that we offer the "Container VM" in the hybrid-cloud rather than "Common VM".

# Call all OpenStack APIs be supported in the LXC solution?
## Compute
### Summary

There are two solutins about the sys-volume of a container.

**Solution 1: Share the sys-volume with the VM**

The container shares the sys-volume with the VM, and put the container's rootfs in the VM's sys-volume.

Advantages:
* Reduce the expense of hybrid agents: Share the space of the sys-volume, when the agents'peak occurs.

Shortages:
* Difficult to create the image of the container: We need copy the rootfs of the container as the image.
* Difficult to create the snapshot: The agents can not store the local status, otherwise the new volume created by the snapshot will bring the mess.
* Poor reliability: Applications maybe impact the agents when applications cost more resources at the exception time.

**Solution 2: Create an independent volume as the sys-volume of the container**

We create an independent volume as the sys-volume of the container.

Advantages:
* Isolate the disk space well
* Easy to create the image and snapshot: We can just use the VM volume's function to create snapshot and image.

Shortages:
* More system expenses than Solution 1

**Suggestion**

We will give the real data about the disk space needed by the agents. I think Solution 2 is better.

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
|Create Image|Create from Image|Y|lxc-stop + copy rootfs
||Create from Volume|Y|lxc-stop + Create Image
|MetaData||Y|depend on the overlay network
|Keypair||Y|depend on the overlay network

## Block Storage
### Summary

There are two solutions to attach a volume.

**Solution 1: Mount the VM's "/dev" directory**

The container mounts the VM's "/dev" directory. When a new volume attaching or detaching a volume, the container will attach a volume or detach a volume.

Shortages:
* Applications running in the container will see the VM's sys-volume but can't access it.
* Can't modify the dev name in the container: The dev name in the container will be the same with the dev name in the VM. **The Cinder Attach API's dev name function will not be supported**

**Solution 2: Using "lxc-device" command to attach a volume to the container**

We can use "lxc-device add" command to attach a volume to the container with a specfied dev name. But there is no "lxc-device delete" or "lxc-device remove" command.

Advantages:
* We can support user to name the device using OpenStack API.
* Applications running in the container just see volumes belonging to the container.

Shortages:
* Can't detach the volume.

**Suggestion**

I suggest that we use the solution 1 now, and maybe LXC will support "lxc-device delete" soonly, then we will change our solution.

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

There will be two differences from the current solution:
* Deployment: We can deploy a "V2V" agent in the VM.
* Reduce the applications stopping time: We can migrate the data volume incrementally, so that we can reduce the applications stopping time.

### System Volume Migration

Just like the "Images Sync accross Clouds" feature.

## Scaling accross Clouds

We implement the scaling group accross clouds using Heat, so it is the same with the current solution.

## DR accross Clouds

There will be two differences from the current solution:
* Deployment: We can deploy a "DR" agent in the VM.
* Not related with storage: We can use the "IO Replication" technoligy to implement the DR accross clouds.

## Docker accross Clouds

There is no differences from the current solution, and we just create a common VM without LXC container.

# Analysis about LXD
LXD offers the Restful APIs. These APIs support to create containers, import the image and get the state of the container. The functions offered by LXD maybe are not enough (lack of the lxc-cgroup API). Next step we will test the functions.

LXD's Restful APIs as following:

    /1.0/certificates

        /1.0/certificates/<fingerprint>

    /1.0/containers

        /1.0/containers/<name>

            /1.0/containers/<name>/exec

        /1.0/containers/<name>/files

        /1.0/containers/<name>/snapshots

        /1.0/containers/<name>/snapshots/<name>

        /1.0/containers/<name>/state

        /1.0/containers/<name>/logs

        /1.0/containers/<name>/logs/<logfile>

    /1.0/events

    /1.0/images

        /1.0/images/<fingerprint>

            /1.0/images/<fingerprint>/export

    /1.0/images/aliases

        /1.0/images/aliases/<name>

    /1.0/networks

        /1.0/networks/<name>

    /1.0/operations

        /1.0/operations/<uuid>

            /1.0/operations/<uuid>/wait

        /1.0/operations/<uuid>/websocket

    /1.0/profiles

        /1.0/profiles/<name>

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
|Create Image|Create from Image|Y|lxc-stop + copy rootfs
||Create from Volume|Y|lxc-stop + Create Image
|MetaData||Y|depend on the overlay network
|Keypair||Y|depend on the overlay network

# The analysis about jeVM(vmWare)

The container wrapper is something VMware has dubbed "jeVM", for "just enough virtual machine". We have not found other more informations about that, just the introduction in brief:
> The container wrapper is something VMware has dubbed “jeVM,” for “just enough virtual machine.” Not only does jeVM wrap itself around the container component, but it also isolates that component unto itself. New versions of vSphere will actually serve as the Linux kernel and as the Docker engine, for the benefit of vSphere containers. These resources will become available within a resource pool inside the vCenter monitoring portal, as "Virtual Container Host". The jeVM wrapper will include the new version of Photon OS, which effectively "knows" it’s being run within vSphere. It’s Photon OS that serves as the vSphere container’s link with vSphere.

# The LXC solution that we suggest

We suggest that the container(LXC or LXD?) will be runed in all clouds, and tell the users that we will offered a new type VM called "micro VM", and users need use our tool to change thire VM's images to the container, finnaly they will use the hybrid cloud using the OpenStack APIs.

# APPENDIX
## Container Storage Options
LXC is file system neutral and doesn't care about the underlying file system, but supports a number of file system functions internally so when you create, clone or snapshot containers in a btrfs, zfs, and other supported file system for instance LXC will automatically use the native functions of the file system for these operations.

So if you are using Btrfs for instance LXC supports subvolume clones. Similarly for LVM Thinpools, LXC supports thinly provisioned volumes and thin snapshots. For disk quota support in LXC you need to use either Btrfs or LVM.


### Directory
The default directory based storage of LXC containers is simple, fast, and flexible. By abstracting storage away you take away one of the chief headaches of virtualization and make containers simple to use. Users don't have to think about storage, at all. Containers simply work wherever you put them.


### Btrfs
Btrfs(B-tree) is next generation file system, use BTree to manage the metadata, support efficient search, insert and delete, benefits:
* High scalability
* Data integrity, support checksum
* Quick snapshot and clone
* Subvolume, Delay allocation, Inline file, SSD optimization

LXC with Btrfs, the benefit here is containers in Btrfs subvolumes gives users a great degree of flexibility. With COW transaction and checksum, instance cloning and snapshots becomes near instantaneous and with near zero extra cost in space.


### ZFS
ZFS(Last word in file system) developed by Sun(now Oracle), combined filesystem, logical volume manager and RAID, benefits:
* COW sequentializes random writes
* Single volume size limit of 16 EiB
* Zero fsck time
* Expensive RAID controllers are unnecessary

LXC with ZFS, just like the Btrfs, due to the COW, the benefit here is you can quickly clone your containers without taking up any extra space.

But due to licensing issues ZFS is not in the mainline kernel so users are on their own.

### LVM
Logical Volume Management utilizes the kernel's device-mapper feature to provide a system of partitions independent of underlying disk layout.

LXC with LVM, the benefit here is you get LVM thinly provisioned volumes and thin snapshots thanks to the new device mapper thin volume and snapshot capabilities. EXT4 with LVM thin volumes gives you the same instant efficient CoW snapshots you would get from Btrfs, and without the performance issues around databases.

But with LVM you need to create a volume group and pool and define container sizes upfront, you are instantly give up storage flexibility.

### Union Filesystems
Overlayfs(or Unionfs) is a filesystem service that uses union mount to mount different filesystems hierarchies to appear as one unified filesystem. The overlay-filesystem overlays one  filesystem above the other into a layered representation. 

When a directory appears in both layers, overlayfs forms a merged directory for both of them. In case of two files have the same name in both layers, only one is served from the  upper or the lower layer, but if a file only exists in the lower layer and an edit needs to be done on that file, a copy of this file is created on the upper layer to be edited.

LXC with overlayfs, you get the additional benefits of layered snapshots.
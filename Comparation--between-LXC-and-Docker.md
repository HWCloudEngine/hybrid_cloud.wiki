# The Satisfaction of Function
## LXC
### Solution Introduction in Brief

![LXC Solution in Brief](http://d3.freep.cn/3tb_151231120710y33v558034.png)

Container can not isolate the disk space, so we need use LVM or seprate volume to isolate the disk space. In the solution, we sugest to use the seprate volume, so that we can use the backup/snapshot function of the clouds to implement the backup/snapshot of the "MicroVM", at the same time we can solve the problem in vCloud that system volume can not be attached/detached gracefully.

### The Key Features Analysis

|Feature|Satisfaction|Description|
|:--|:--|:--|:--
|create server from Image|Y|Create VM + lxc-create
|create serverfrom volume|Y|Create + Attach Volume to Server + lxc-create
|name the volume|N|In fact, we can use lxc-device to name the volume in the container, but lxc-device can not support remove the volume. We can modify the lxc code to support this function.
|attach/detach volumes dynamically|Y|Attach/detach Volume + lxc-cgroup
|attach/detach port dynamically|Y|OVS/BR command + modify lxc configuation
|create the volume from the image|Y|Just use the function of clouds' volume management. If the cloud can't support this function(for example, vCloud), Jacket will create the volume then the agent will copy the image to the volume when attaching volume.
|volume's backup/snapshot|Y|Just use the function of clouds' data volume management.
|the sys-volume detached from a server attach to another VM as the sys-volume|Y|Just use the function of clouds' data volume management, at the same time config the configuations of lxc container.
|the sys-volume detached from a server attach to another VM as the data-volume|Y|Just use the function of clouds' data volume management.
|the data-volume detached from a server attach to another VM as the data-volume|Y|Just use the function of clouds' data volume management.

Meta data/keypaire and other network functions just depend on the overlay network, they can be supported and we will not describe these.

### What's The Difference between Applications Running in Lxc-container and in VM?

Now we just find the differences as following:

* top

The "top" command in LXC container will show the cpu utilization of the host not the processes in the LXC container.

* date

"date" command can't be permitted to execute in the LXC container.
* udev

[http://lxc.teegra.net/](http://lxc.teegra.net/) says that “udevd will not work in the container”。

## Docker
Please ZhangNi give the analysis.

## Conclution

# The Resources Cost
## LXC
### Physical Deployment Analysis

LXC is composed by "cgoup + namespace + chroot + vtep". It is a software installed in a host, and it has no running processes, so lxc just cost some disk space to install the software. So lxc will take no other resources otherwise it takes some cpu and memory performance when creating the lxc container.

![lxc](http://d3.freep.cn/3tb_151231153059us9j558034.png)

## Docker
Please ZhangNi give the analysis.

## Conclution

# Community
## LXC
### Liveness

The lxc community is most active in 2013 and 2014. In 2015, there are about five persons to commit the code frequently. 

![lxc01](http://d3.freep.cn/3tb_1512311605055nf8558034.png)

By this time, there will be a new version each 2 or 3 monthes.

![lxc02](http://d3.freep.cn/3tb_1512311616550swt558034.png)
### Ecology

In Github, there are several projects related with lxc which maybe will be used by us as following:

|project|Description|
|:--|:--
|lxcfs|lxc container supports Filesystem in Userspace.
|lxc-tools|simply the command of lxc in ubuntu and debian, upport halt a lxc container(close the lxc container SAFELY).
|LXC-Monitor|LXC Monitoring collects cpu and memory statistics for several Linux Containers, and creates pretty charts with it. Although it is intended for LXC containers, it can be used to monitor any type of cgroup. Optionally it can be configured to send a daily/weekly/... mail with those charts.
|lxc-centos|script for making centos 6 lxc guest.
|ansible-lxc|Configure and manage LXC environment on a host .
|lxc-ubuntu-x|A utility for creating Ubuntu or Debian LXC containers.
|LXCLite|Python LXC Library Lite.
|lxc-server|Web API for LXC container management.
|

## Docker
Please ZhangNi give the analysis.

## Conclution

# Sugesstion Solution

# Appendix
## LXC Soultion Detail Analysis

|OpenStack API|Sub API|Satisfaction|Description|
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

|OpenStack API|Sub API|Support|Solution|
|:--|:--|:--|:--|:--
|Create Port|Fixed IP|Y|Create Port(depend on the overlay network)
||Fixed MAC|Y|Create Port + modify the lxc configuations
|Delete Port||Y|Delete Port
|Update Port||Y|Update Port

## Docker ...
Please ZhangNi give the analysis.
# The Satisfaction of Function
## LXC
### Solution Introduction in Brief

![LXC Solution in Brief](http://d3.freep.cn/3tb_151231120710y33v558034.png)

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
## Docker
Please ZhangNi give the analysis.

## Conclution

# The Resources Cost
## LXC
### Physical Deployment Analysis

## Docker
Please ZhangNi give the analysis.

## Conclution

# Community
## LXC
### Liveness

### Ecology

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
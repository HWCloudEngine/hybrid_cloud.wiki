### Docker 容器（已开启--privileged模式）存在以下问题：

1. 当添加新卷的时候，容器在有些环境下（aws、hws无法看到，vcloud可以看到）无法查看到该设备，即/dev/不存在相应的块设备

1. 格式化并分区磁盘后，无法查看到子设备

1. 不存在 /sys/class/net/eth0/device 目录

   host的信息（vcloud）：
    
   /sys/class/net/eth0 ==> /sys/devices/pci0000:00/0000:00:15.0/0000:03:00.0/net/eth0

   /sys/class/net/eth0/device ==> /sys/devices/pci0000:00/0000:00:15.0/0000:03:00.0

1. 不存在 /proc/sys/net/ipv4/neigh 目录

1. 非root用户无法监听系统端口，比如tcp/udp 53, 会转到其他端口

问题1和2可以通过bind 主机的/dev目录到容器/dev目录来解决


## LXC 容器：
1. 没有docker Privileged/Normal 模式， 默认就是Privileged模式
1. 可以动态添加卷(_lxc-device_)
1. 但是可在容器通过mknod对主机卷（比如/dev/sda）进行操作
1. 不存在 /sys/class/net/eth0/device 目录
1. 非root用户无法监听系统端口，比如tcp/udp 53，也会转到其他端口

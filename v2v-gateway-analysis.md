
# 当前虚拟机迁移方案

![1](http://d2.freep.cn/3tb_151226113128uniw558034.png)

**缺点：**

上传镜像和下载镜像经过Glance和公有云服务，路径长，并且镜像转化依赖厂商云，时间不确定，只能实现小时级迁移。


# v2v gateway逻辑架构设计

![2](http://d3.freep.cn/3tb_1512261131284ndy558034.png)

v2v gateway的功能负责虚拟机镜像跨云端对端迁移，逻辑架构分为三部分：
* vga：部署在迁移的目的VM中，其运行在内存中，作用是启动http server，将源端虚拟机镜像压缩复制到目的端
* vgcm：一个vgc与多个vga形成一个cluster，监控cluster内vga的状态，根据规模一般一个云AZ中部署一个
* vgm：对多个vgcm的域名管理


# 使用v2v gateway实现迁移

![3](http://d3.freep.cn/3tb_151226113128jogs558034.png)

**缺点：**

路径为：被级联层上传镜像->Proxy下载镜像->拷贝镜像到目的虚拟机，中间通过了Proxy进行中转，路径不是最优。

**优点：**
使用标准OpenStack接口实现，被级联层可以是第三方OpenStack。


# 使用v2v gateway实现迁移（优化）

![4](http://d2.freep.cn/3tb_1512261131287uc9558034.png)

**优化说明：**

修改Nova Compute Driver/Cinder Driver实现，支持导出v2v的action；直接将源虚拟机的镜像上传到目的虚拟机，路径优化为：源虚拟机镜像->目的虚拟机，路径最短。

**缺点：**

需要扩展OpenStack接口支持向v2v gateway上传镜像，需要推入到社区后第三方OpenStack才能支持。


# VGA镜像直接拷贝实现方案(以LVM为例)

![5](http://d2.freep.cn/3tb_1512261131305njq558034.png)
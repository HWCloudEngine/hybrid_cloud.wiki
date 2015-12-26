# 背景
## 当前版本实现被级联AZ独立外网的流程

当前版本通过创建dvr-snat模式的router实现独立外网：

1. 创建external network也是先在数据生成一条数据;

2. 创建dvr-snat的router时只在数据库生成一条数据；

3. 当对router进行add interface操作时进行判断subnet上的Port在哪个host（对应被级联AZ），以此进行l3-agent（l3-proxy）的调度；

4. 当对router进行set gateway操作时，对应的的l3-proxy在被级联层创建对应的外网，并set gateway。

![1](http://d2.freep.cn/3tb_15122611080230lr558034.png)

## 混合云独立外网的挑战

OpenStack的实现是由neutron server在创建port的时候，根据subnet的IP pool计算一个IP地址分配给port，而对接的公有云外网IP地址是创建EIP时动态分配的，因此混合云支持独立外网的最主要挑战是外网IP地址的管理。包括以下几个问题：

* External network创建时provider的指定，创建subnet时CIDR/IP pool的指定

* Router进行set gateway操作时router的外网IP地址分配， router-gateway-set的response消息中会包含router分配的外网IP地址

* Floating IP创建时外网IP地址分配， floatingip-create的response消息中会包含floattingip中分配的外网IP地址

# 备选概念

## Solution1:external Ips pre-allocation

该方案通过从公有云预申请EIP并注入到hybrid cloud的external network IP pool的方式实现外网IP地址的管理，但是需要为每个租户创建一个外网。具体操作步骤如下：
1. 通过Cloud Manager进行hybrid cloud Project A与HWS account映射时：
1.1 Cloud Manager使用HWS的account申请所有的EIP
1.2 Cloud Manager调用Neutron接口为Project A创建一个外网ext_net_A，其中provider中network_type设置为flat，physical_network设置为provider_HWS_A，将申请的EIP作为外网subnet的CIDR/IP pool
1.3 Cloud Manager将ext_net_A的ID和HWS EIP的IP地址和EIP ID注册到HWS gateway
2. 用户进行router-set-gateway时走cascading的流程，HWS gateway接收到request后不做任何处理（HWS的VPC创建后即可联通外网，不像AWS需要创建和关联IGW）
需要注意的是，HWS公有云不支持获取router的外网地址，因此按照最小对应原则，混合云不支持router外网IP地址的获取。建议不修改OpenStack的代码，仅作为一个限制说明。
3.用户申请floating ip 时，neutron server为floating ip分配一个外网IP，HWS gateway收到request后根据IP生成一条hybrid cloud floating ip ID与EIP ID的对应关系。

![2](http://d2.freep.cn/3tb_1512261108034ndy558034.png)

优点：
1.该方案无需修改OpenStack和tricircle的代码，完全解耦。
缺点：
1.router-set-gateway时会占用一个EIP；
2.HWS的EIP收费原则是按照EIP的数量+流量进行收费的，预分配的方式会导致用户没有申请floating ip时，HWS已经开始对用户收费了。

## Solution2:modify neutron-server ip allocation work flow

该方案通过provider:physical_network进行区分是否属于public cloud，如果是public cloud则通过调用public cloud的API申请EIP的方式进行IP地址分配：
加云时创建一个外网， provider:physical_network的命名为public_cloud:regionname，并创建一个169的locallink的subnet用于router IP地址的分配；
进行router-set-gateway操作时，router的外网地址从169网段中进行IP地址分配；
创建floating ip时，neutron-server中进行判断，如果是external network并且provider:physical_network为publick_cloud就会根据regionname获取对应公有云的endpoint创建EIP，为hybrid cloud的floating ip分配对应EIP的IP地址。

![3](http://d2.freep.cn/3tb_151226110803jogs558034.png)

![4](http://d3.freep.cn/3tb_151226110803ryg7558034.png)

![5](http://d3.freep.cn/3tb_151226110803my17558034.png)

优点：
1.避免solution 1中公有云EIP按照数量收费的问题，并且无需为每个租户单独创建一个外部网络。
缺点：
1.需要修改neutron server的l3-plugin代码。

# 结论

演示方案建议走方案一，正式落地方案走方案二。
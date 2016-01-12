# Background
Since we adopt ceph as the storage backend to implement our overlay storage solution, we need to measure the performance penalty we will suffer when we run ceph in a virtualization environment.

However, under virtualization environment, it's difficult to get an accurate hardware configuration: no matter the hdd IOPS or the network latency could not be guranteed.  It's unfair to compare a high end hardware environment with virtualization environment which can't provide comparable hardware performance. 

To give a fair view of ceph performance in virtualization environment, we give two comparing standards:

1. We give a high end hardware configuration to ceph, and compare it with Huawei's high end storage: Dsware.

2. We give a low end hardware configuration to ceph, and compare it with ceph cluster running above Vmware EsxServer and AWS with comparable virtualization configuration.

# Baseline test

## Deployment graph

### Ceph

![](https://raw.githubusercontent.com/Hybrid-Cloud/hybrid_cloud/master/doc/image/storage/perf-test/ceph.png)

### DsWare

![](https://raw.githubusercontent.com/Hybrid-Cloud/hybrid_cloud/master/doc/image/storage/perf-test/dsware.png)

## Hardware configuration

### Ceph

|hardware|number|details|
|:--|:--|:--
|mon node (2288)| 1 instance share with osd node|2 CPU: intel xeon 152620, 96G memory,  8 hdd (sata per 60 IOPS, 4T), 1 ssd(100K IOPS, 1.6T)
|osd node (2288)| 3 PCS|2 CPU: intel xeon 152620, 96G memory,  8 hdd (sata per 60 IOPS, 4T), 1 ssd(100K IOPS, 1.6T)
|network| 3 PCS|10GE

### DsWare

|hardware|number|details|
|:--|:--|:--
|management node（CH121)|1 PCS|半宽单高2P计算刀片CH121（2*CPU【E5-2600系列】 + 8*Mem【16GB】+ 2*2.5" SAS)
|compute node（CH121)|4 PCS|半宽单高2P计算刀片CH121（2*CPU【E5-2600系列】+ 16*Mem【16GB】 + 2*2.5" SAS +1*10GE网卡+1*IB网卡）
|storage node（CH222）|4 PCS|全宽单高2P存储刀片CH222（2*CPU【E5-2600系列】+ 8*Mem【16GB】 + 1 * SSD卡+15*2.5" SAS +1*10GE网卡+1*IB网卡）
|network| 4 PCS|2*XCUB(24*10GE),2*XCUD（IB switch）

## Software optimization

### Ceph

**Journaling optimization:**

 we have configured each hdd as one ceph osd, each ssd per node will work as journal of those 8 osds;

**Cache tiering:**

we have made one partition of each ssd to be a separate osd, 3 OSDs based on 3 SSD partitions made osds to compose a cache pool.  We overlayed this cache pool above the 24 HDD based osd pool.

**Ceph client:** 

we tried 2 ways:  1.ceph rbd client with rbd cache; 2.ceph volume as TGT backend and client attach it through iscsi.  

### DsWare

unknown

## Test result

### Ceph

**Single volume**

|test case|IOPS|MBPS|Latency(msec)|description|
|:--|:--|:--|:--|:--
|min latency(8K_100% seq write)|9646|204|20.05| 	　
|1024K_100% seq read|689|706||	　	　
|1024K_100% seq write|405|415||
|8K_100% random read|17243|138||
|8K_100% random write|2971|24||
	
### DsWare

**Single volume**

|test case|IOPS|MBPS|Latency(us)|description|
|:--|:--|:--|:--|:--
|min latency(8K_100% seq write)|1115|8.7|890|
|1024K_100% seq read|528|528||	　	　
|1024K_100% seq write|983|983||
|8K_100% random read|37709|/||
|8K_100% random write|40290|/||

## Conclusion

**1. Big sequential IO**

From the single volume test, we can find that with big IO, ceph performs in the same level with DsWare, better in read(30% increase), worse in write (60% loss). 

**2. Small random IO**

However, with small IO, ceph performs much worse than DsWare which seems not comparable.  As the high IOPS depends on the utilization of ssd, this result indicates that ceph doesn't play the full of ssd. It's also proved in the result of resource util that in each ceph node, the ssd util is below 50%.

**3.Latency analysis**

Ceph has almost 20 times latency of DsWare. This result shows a low efficiency of ceph software stack. When we tried to check more details of ceph stack, we find that ceph client costs about 80% of the latency while on osd side each IO costs about 4ms on average.

# Virtualization Test

## Configuration

### physical
|item|number|details|
|:--|:--|:--
|cpu|3 PCs| e6000 bh622, each with 2 * Intel(R) Xeon(R) CPU E5-2620 @ 2.00GHz
|mem|3 PCs| e6000 bh622, each with 12 * DIMM000,Ramaxel, 8192 MB, 1600 MHz
|hdd|3 PCs| e6000 bh622, each with 2 300G SAS
|network|3 PCs|1GE

### virtualization on vmware EsxServer
|item|number|details|
|:--|:--|:--
|cpu| 3 PCs| each with 2 vcpus
|mem| 3 PCs| each with 2G mem
|hdd| 3 PCs| each with 100G hdd
|network|3 PCs|1GE

### virtualization on AWS t2.small
|item|number|details|
|:--|:--|:--
|cpu| 3 PCs| each with 1 vcpu
|mem| 3 PCs| each with 2G mem
|hdd| 3 PCs| each with 100G EBS, each with 300~3000 IOPS
|network|3 PCs|low to medium

## Software configuration
In each test group, each node we have one osd on its only hdd, together with its journaling and data. There's no software optimization on all groups.

## Test result
### ceph physical
|test case|IOPS|MBPS|Latency(us)|description|
|:--|:--|:--|:--|:--
|4k rand read|18805|77|1590||
|4k rand write|470|1.81|63776||
|1M seq read|111|114|269||
|1M seq write|108|111|276||

### original volume perf on vsphere
|test case|IOPS|MBPS|Latency(us)|description|
|:--|:--|:--|:--|:--
|4k rand read|1990|7.9|15065||
|4k rand write|25|0.1|1173355||
|1M seq read|757|775|13188||
|1M seq write|53|54|187280||

### ceph virtualization on vsphere
|test case|IOPS|MBPS|Latency(us)|description|
|:--|:--|:--|:--|:--
|4k rand read|11335|45|877||
|4k rand write|311|1.24|32140||
|1M seq read|106|108|94180||
|1M seq write|76|78|130840||

### original volume perf on Aws
AWS claims that the IOPS of 100g EBS could varies from 300 ~ 3000.

|test case|IOPS|MBPS|Latency(ms)|description|
|:--|:--|:--|:--|:--
|4k rand read|3000|12|9.9||
|4k rand write|3006|16|9.7||
|1M seq read|63|65|156||
|1M seq write|61|63|161||

### ceph virtualization on Aws 
|test case|IOPS|MBPS|Latency(ms)|description|
|:--|:--|:--|:--|:--
|4k rand read|7203|28.8|36||
|4k rand write|4239|16.9|42||
|1M seq read|27|27|900||
|1M seq write|15|16|1911||

## Comparison and conclusion
###Compare **ceph virtualization on vsphere** with **ceph physical**###

|test case|IOPS|MBPS|Latency(us)|description|
|:--|:--|:--|:--|:--
|4k rand read|-40% |-40% |-45%||
|4k rand write|-34%|-34%|-50%||
|1M seq read|-5%|-%5|+350||
|1M seq write|-30%|-30%|+473||

####conclusion####
1. Basically, the visualization number drops in IOPS about 30%~40%, but plays better in small IO latency which we guess related to the cache layer for VMs in vSphere.  

2. However, in big IO test, this cache layer doesn't get any advantage. Check this with original volume perf of vSphere, we can see this long latency is related to the visualization of vShpere itself.

###Compare **ceph virtualization on vsphere** with **original volume perf on vsphere**:###

|test case|IOPS|MBPS|Latency(ms)|description|
|:--|:--|:--|:--|:--
|4k rand read|+4.69|+4.69|-95%||
|4k rand write|+11.44|+11.44|-98%||
|1M seq read|-86%|-86%|+614%||
|1M seq write|43%|43%|-30%||


####conclusion####
1. For vSphere users, with ceph, they could get higher IOPS and lower IO latency. 

2. For big IO read, the base number of vSphere disk reaches local disk perf, but ceph is limited to the network bandwidth: 1Gb, about 120MB, so we can see a big drop in 1M seq read, where user need build better inner network to enhance big read IO perf.

###Compare **ceph virtualization on aws** with **original volume perf on aws**:###

|test case|IOPS|MBPS|Latency(ms)|description|
|:--|:--|:--|:--|:--
|4k rand read|+1.4|+1.4|+2.6||
|4k rand write|+0.4|+0.4|+3.2||
|1M seq read|-58%|-58%|+4.76||
|1M seq write|-76%|-76%|+10.86||

####conclusion####
1.User could get better single volume IOPS in small IO but limited to inner network bandwidth in big IO (EBS is not attached through the inter-EC2 networks, while t2.micro only guarantees low to medium network perf, no bandwidth no latency guarantee);

2.IO latency increases in times. Since the absolute big IO latency of AWS is 100ms level, ceph makes it worse to 1s level, which is not applicable for latency sensitive scenario; 

3.We guess this IO latency is caused by the low end network provided in t2.micro configuration. To reach better latency and better IOPS in big IO, user is required to buy higher end network with bigger bandwidth and reliable latency.
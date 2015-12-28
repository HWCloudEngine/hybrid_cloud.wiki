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

### hardware
|item|number|details|
|:--|:--|:--

### virtualization on vmware EsxServer
|item|number|details|
|:--|:--|:--

## Software configuration
### hardware

### virtualization
same as hardware software configuration

## Test result
### hardware
### virtualization

## Conclusion
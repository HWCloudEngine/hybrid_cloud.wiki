# Background and challenges:
There’s lack of a universal solution to backup and restore workloads across different cloud providers.  

The desired solution should be efficient on data transmission cross wan.   

The solution should have no limitation to move data back and forth across clouds (aws storage gateway doesn’t allow move data out).

# Solution and techniques:
Overlaying providers’ storage, we provide a universal storage  solution by distributed storage system.
  
Making use of delta snapshot transmission of ceph, we provide efficient incremental backup across clouds.  Comparing ceph with DsWare, DsWare is lack of snapshot diff import/export interface.  Plus DsWare is not universal on all virtualization platforms.  

Since we have control of the storage, there’s no limitation to move data out of any cloud provider.

# Architecture description:
![](https://raw.githubusercontent.com/Hybrid-Cloud/hybrid_cloud/master/doc/image/storage/overlay.png)
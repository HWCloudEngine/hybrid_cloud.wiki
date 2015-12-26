# Background
When we distribute workloads across different cloud providers, it's important that we are able to backup workloads across different cloud providers to survive from severe disasters. 
However, each cloud provider is used to conceive disaster recovery solution inside its own cloud clusters, which is powerful but not powerful enough: it's not able to defend from the whole cloud crash.
For hybrid cloud, there’s lack of a universal solution to backup and restore workloads across different cloud providers.  
The desired solution should be efficient on data transmission across wan.   
The solution should have no limitation to move data back and forth across clouds.
The solution should be generic, which should not be dependent on any specific cloud providers.

# Alternative 1: Adapt to storage of different cloud providers 
In this solution, we have openstack cinder driver works as an adapter, which delegate commands to one storage gateway provided by a specific cloud provider.  The storage gateway could be AWS storage gateway or Microsoft Storsimple, and thus the volume provided  by those adapters is able to backup and restore in AWS or Azure.
## pros: 
It's simple adapter way, VM could directly attach to the storage of providers. There's no performance lost due to visualization. 
## cons:
Not generic, dependent on the storage gateway product of cloud providers;
Limited data transition, only upload is allowed;
![](https://raw.githubusercontent.com/Hybrid-Cloud/hybrid_cloud/master/doc/image/storage/adapt.png)
# Alternative 2: Overlay storage of different cloud providers (ceph)
Above providers' storage, we build a common storage cluster, shared by all of the tenants of hybrid cloud. Instead of directly attaching to providers' storage, we provide a type of 'hybrid' volume  from this overlay storage cluster.
We considered several options for the storage cluster, such as ZFS or softnas. Both of them are limited to its scalability, which couldn't sustain the whole storage shared by all tenants. Since ceph is an opensource and distributed storage system, it becomes an ideal candidate for our overlay storage.
## pros:
Generic solution, no dependency on any specific storage gateway product.
No limitation, able to transit data between any two clouds.
## cons:
To enable backup, VM has to attach to the overlay storage volume, where it may suffer a performance issue.
![](https://raw.githubusercontent.com/Hybrid-Cloud/hybrid_cloud/master/doc/image/storage/overlay.png)
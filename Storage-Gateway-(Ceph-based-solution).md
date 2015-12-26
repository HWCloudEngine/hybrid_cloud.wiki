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

## Control plane
We use cinder backup and restore as control plane API. 

### synchronize backup metadata across AZ
Currently, cinder backup and restore doesn't support cross sites backup well. 

For example, With tricircle solution, we backup volume in AZ01 (private cloud in FusionSphere) to AZ31. Here, the backup includes two parts: backup data (described in 'Data plane' item), backup metadata.  Control plane is responsible for synchronizing backup metadata to AZ31, which is implemented in module 'cinder backup proxy'.

### automatically attach volume in provider's cloud
In provider's cloud, we have no control of the compute node and thus we have no way to control the VM to attach our hybrid volume automatically.

We have to build a way so that our Nova compute driver could be able to talk with the VMs. This is a generic issue for hybrid cloud when we want to control the VMs in provider's cloud.  A generic solution is to build an agent in VM, and thus the Agent could talk with openstack drivers through protocols like RPC. 

The solution we adopt for now is to have a customized account for storage, which will be used to ssh the VM and attach volume when nova attach volume is called. This temporary solution will be enhanced with an open source RPC agent later.

## Data plane
For  data plane, we use ceph as its storage backend to build overlay storage in hybrid cloud.

### Ceph incremental backup
Ceph supports build snapshot and export/import diff between snapshots.  Ceph backup driver is based on this feature, and make two rbd images separately in source and destination clusters. 

It will align the base images in first backup. Next time when backup is triggered, it will make a snapshot of source rbd image and compare it with last one. The diff data will be transferred to the destination cluster and imported as another snapshot in destination cluster.

### Attach ceph volume through iscsi
The other problem hybrid storage has to solve is：in provider's cloud, not all VM will install with ceph client. We have to build a more generic way for VM to attach volume.  

Here the solution we adopt is to build a TGT server which will provide ISCSI volumes with backend as ceph rbd.  Usually, linux or windows images will bring with ISCSI initiator.  In this way, VM is able to attach to the storage provided by our overlay storage.
 
### Backup and restore between any two AZs
Ceph original backup driver doesn't support backup and restore in two different clusters.

In hybrid cloud, we need backup data across sites. Take AZ01 and AZ31 as example, we backup AZ01 to AZ31 and backup AZ31 to AZ01. In this case, backup cluster and restore cluster should be different.

The solution we adopt is having admin to configure two AZs as backup pair in CMS. Now, solutions we have verified including: backup FS <-> AWS, FS <-> VCloud, VCloud <-> AWS.

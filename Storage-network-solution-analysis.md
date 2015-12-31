# Background and requirements
With overlay storage solution, we deploy one storage cluster (ceph) in each availability zone. 

1. Inside the ceph cluster, those ceph nodes will talk each other to exchange crush map and write data copies;

2. Inside each AZ, VMs need connect with TGT server (also located in ceph node as one process) through ISCSI;

3. Inside each AZ, cinder volume service needs talk with each ceph node to control volume create/delete/attach/detach etc. through http;

4. Inside each AZ, cinder backup service needs talk with each ceph node to create snapshot and read diff between snapshots;

5. Externally, across AZs, cinder backup service needs talk with each ceph node in the backup-peer AZ, to create base image and write the diff of snapshots.

![requirements](https://raw.githubusercontent.com/Hybrid-Cloud/hybrid_cloud/master/doc/image/storage/storage-network/Requirement%20of%20Storage%20Network.png)

# Without L2 gateway
In current implementation, where L2 gateway hasn't been ready yet, tenant VMs across AZs are fully connected inside Tunnel bearing network.

Although there is obvious limitation in the fully connected Tunnel bearing network, it provides a facility for storage network to work: no matter inside AZ or across AZs, ceph node could talk with any node with Tunnel bearing network. 

**pros:** simple, no extra network interface introduced;

**cons: **storage data is mixed with data between VMs, control msg is mixed with data, no Qos control.

![tunnel bearing solution](https://raw.githubusercontent.com/Hybrid-Cloud/hybrid_cloud/master/doc/image/storage/storage-network/Storage%20Network%20without%20L2%20gateway.png)


# With L2 gateway
## externally connected through api network

## isolate among tenant networks

# Reduce external connections



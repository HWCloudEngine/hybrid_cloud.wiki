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
With L2 gateway, we group Tunnel bearing connections across AZ into L2 gateway where L2 gateway will delegate those connections. Thus our external connection requirements couldn't be satisfied by tunnel bearing. 

Under this case, we divide external network from internal network:
![with l2 gateway](https://raw.githubusercontent.com/Hybrid-Cloud/hybrid_cloud/master/doc/image/storage/storage-network/sotarage%20network%20with%20l2%20gateway%20and%20tenant%20isolation.png)

## externally connected through api network
API network is still fully connected among openstack controller nodes, which is acceptable considering the limited number of controller nodes.  

**pros:** simple, no extra external network to connect cascaded controller nodes with ceph nodes. BTW, migration feature also externally connected with API network, which could be re-designed together with storage if it's required.

**cons:** obviously we mix the data with API messages, and it's hard to control Qos. 

## internally isolate among tenant networks

Internally to isolate among tenant networks, we add TGT access control in TGT server, which will isolate users to discover and connect to others' ISCSI targets.

To separate storage data flow from data among VMs, we add one network called 'storage network'connecting with ceph nodes and VMs.

**pros**: VM data and strorage data are separated, convenient for Qos control;

**cons**: add one more network interface for each VM, which will increase the cost of VM especially in the third party public cloud.

# Reduce storage nodes' external connections
Until now, each ceph nodes need be connected with its backup-peer cascaded openstack node.  Exposing all internal storage nodes to external network will increase security risk and will increase the API network fully connected nodes/connections.

One alternative solution is to deploy a forward/reverse proxy node for each storage cluster inside one AZ.  This proxy node will group those external access together for better management and control.

![reduce connection](https://raw.githubusercontent.com/Hybrid-Cloud/hybrid_cloud/master/doc/image/storage/storage-network/reduce%20external%20connections.png)


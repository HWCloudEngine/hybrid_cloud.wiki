# Background and requirements(TBD)

# Alternatives 

## snapshots

frequently taking snapshots based on udnerlayer file system would be a way to implement replication.

The pros is the simplicity of implementation, but the cons are the cost of snapshot management and the write fan out.

## log-structured block device

  The simplest way to keep writes in order is to only write them in order, by appending to a log of rados objects. This is great for mirroring, but vastly complicates everything else. This would require all the usual bells and whistles of a log-structured filesystem, including garbage collection, reference tracking, a new block device level snapshot mechanism, and more. Custom fsck-like tools for consistency checking and repair would be needed, and the I/O paths would be much more complex. This is a good research project, but it would take a long time to develop and stabilize.

## journaling

  Journaling is an intermediate step between snapshots and log stuctured block device. The idea is that each volume has a log of all writes (including data) and metadata changes, like resize, snapshot create/delete, etc. This journal is stored as a series of apend only files, where those files are based on distributed storage for high availability and good extensibility. A write would first be appended to the journal, acked to the volume user at that point, and laterwritten out to the actual volume (mounted as some udev device). Here the stale read issue needs to be carefully handled however.

# Architecture 
![arch](https://raw.githubusercontent.com/Hybrid-Cloud/hybrid_cloud/master/doc/image/storage/storage-gateway/arch.png)

# Sequence Analysis

## Journal write sequence
![journal write sequence](https://raw.githubusercontent.com/Hybrid-Cloud/hybrid_cloud/master/doc/image/storage/storage-gateway/journal-write-seq.jpg)

### sync steps for write
only step1 to step2, and step10 to step14 are sync steps for write, which are critical steps for write IO path.

### async steps for write preparation

step4 to step9 are steps to prepare open for write journal files, which could be executed by prefetched on background;

step15 to step19 are steps to seal journal files, which could be executed by in background or sealed by DR server;

### restart and crush handling

Each journal writer will maintain a session/lease with DR server.  

If the lease times out, DR server will close all of those opened journal files opened for those journal writers and seal them.  

Journal replayer will verify and check the end of those forced sealed journal files.

### parallelism
1. thread pool for journal writer;

2. blocking queue for IO hooker and Journal writer

3. option: single thread to get multiple volumes journal files and seal multiple volumes journal files.

### technique issues

3. options for IOhooker and journal writer communication: (step2, and step13) (TBD: wujing)

3.1 character device

3.2 socket/netlink

3.3 uio

4. options to hook IO (TBD: wujing):

4.1 estimate work effort of iscsi qcmd (TBD: wangliuan, wujing) 

4.2 3.18 after kernel, LIO support user mode iscsi target;

4.3 TGT support user mode iscsi target (First choice);
check TGT versions for latest kernels.

## Journal replay sequence
![journal replay sequence](https://raw.githubusercontent.com/Hybrid-Cloud/hybrid_cloud/master/doc/image/storage/storage-gateway/journal-replay-seq.jpg)

### Technique Issues:
1. Need persist volumeid-2-device mapping(TBD):

1.1 DR server;

1.2 zoo keeper;

2. Journal replayer flush journal to device directly, no notification to IO hooker

3. development details:
IO hooker: TGT c
journal writer+journal replayer: storage gateway client process; 

DR server: c++
journal replicator (sender): read journal, replicate;
journal replicator (receiver): receive, write journal;
process independent (localhost, unix domain socket)

DR service: java
communication: TGT target(c) -> journal writer (c++) (user mode process communication)
journal replayer/journal replicator: c++

4. assignment
IO hooker: wujing
journal writer: wangliuan
journal replayer: luobin
DR server: liangyu

ceph env prepare: luobin;
ceph object client: liangyu, luobin;
lease/session: wangliuan, liangyu, luobin;
journal object: file? rbd? object?: first choice file (easy write/read)

## Start hook
1. cinder create volume (replication enabled):
1.1 create volume (ebs/lvm);
1.2 attach volume to storagegateway instance;
1.3 notify io hooker to hook device;
1.4 io hooker expose tgt target;

2. attach:
iscsi target attach vm; (manual/auto)

# Class Diagram (TBD)
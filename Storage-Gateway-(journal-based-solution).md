# Background and requirements(TBD)

# Alternatives (TBD)

# Architecture (TBD)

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

### technique issues
1. confirm if we can hook IO for aws EBS from bio  

2. confirm if we can hook IO for openstack volumes (lvm?)

## Journal replay sequence
![journal replay sequence](https://raw.githubusercontent.com/Hybrid-Cloud/hybrid_cloud/master/doc/image/storage/storage-gateway/journal-replay-seq.jpg)

# Class Diagram (TBD)
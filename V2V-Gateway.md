# Architecture Design

## Layer 1
[[https://raw.githubusercontent.com/llhuii/hybrid_cloud_images/master/v2v_gateway_1.png]]
### Modules Description
V2V gateway is the data layer management of V2V service.
#### V2VAPI
Providing V2V service with data management api.
#### V2V DataMng
V2V gateway Data manager

**VToF**: copy the vm or data volume to disk file

**FToV**: copy the disk file to volume

**Compress**: compress disk file 

**Snd-Recv**: pull disk file from the other cloud


### Interfaces Description

|Interface|Model|Description
|:--|:--|:--
|ITF-V2VGWI|RPC|Telling v2v gateway to do data operators.


# Object Design


# Key Feature Design
The main procedure:
1\. copy the vm or data volume to disk file
   
2\. compress disk file 
     
3\. pull disk file from the other cloud

4\. copy the disk file to volume


# Feature Specifications

## Function

## Performance



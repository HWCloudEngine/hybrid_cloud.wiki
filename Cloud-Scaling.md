# Architecture Design

We use the Hear resource type to implement the scaling group accross clouds and the scaling policy.

![1](http://d2.freep.cn/3tb_151228145417py4v558034.png)

## Modules Description

|Module|Duty|Description
|:--|:--|:--
|Scaling Group accross Clouds|The difference between the scaling group accross clouds and scaling group is that users can set the desired capacity in the availability zones.|We implement the scaling group accross clouds using the Heat resource type.
|Regular Scaling Policy|The difference between the regular scaling prolicy and the scaling policy is that users can set the triggering time and the desired capacity in the availability zones.|We implement the regular scaling policy using the Heat resource type.
|RglTskMng|Set the timer in the host according the time set by the users. At the time, RglTskMng will call Heat API to send the triggering event.| This will be a seprate service offering Restful APIs, and it will call the Linux Crond commands to set the timer.

## Interfaces Description

|API|Type|Description
|:--|:--|:--
|INF-HeatRes|Heat Resource Type Definition|According to the Heat Resource Type Mechanism to implement the new resource type.
|INF-RTMI|Restful|Regular Scaling Policy Resourcetype will call the restful APIs offered by RglTskMng to set the trigger time.
|INF-LCI|Linux Shell Command|RglTskMng will call the Linux shell command to set the trigger time in hostos.

# Object Design

![2](http://d2.freep.cn/3tb_151228111402x6lf558034.png)

We add two new resource types in Heat, one is ScalingGroupAccrossClouds based on ServerGroup, the other one is RegularScalingPolicy based ScalingPolicy. Their propertiries and attributes are almost same with ScalingGroup and ScalingPolicy, we just descript the differences.

## ScalingGroupAccrossClouds

|property|type|Description
|:--|:--|:--
|desired_capacity|String|The desired capacity in the avaiability zones. In the string, users can use the list to describe the capacity in each az, but the total capacity need be less than or equal the max_size, just like:"[az1:2, az2:3]".
|max_size|Integer|The total max size in the scaling group.
|min_size|Integer|The total min size in the scaling group.
|loadbalancer|UUID|Just like the property in AutoScalingGroup.
|vpc_identify|UUID|Just like the property in AutoScalingGroup.

## RegularScalingPolicy

|property|type|Description
|:--|:--|:--
|adjustment_type|String|Just like the property in ScalingPolicy. But we just support "exact_capacity".
|auto_scaling_group_id|String|The name of the ScalingGroupAccrossClouds.
|trigger_time|String|The string will give the trigger time, like "2015-07-01 12:00". We just support the minites given.
|scaling_adjustmen|String|The capacity will be updated. In the string, users can use the list to describe the capacity in each az, but the total capacity need be less than or equal the max_size, just like:"[az1:2, az2:3]".

# Key Feature Design

## Create/Update/Delete A ScalingGroupAccross Clouds

![3](http://d2.freep.cn/3tb_1512281111151w5d558034.png)

Just like the flow above. We implement the methods of ScalingGroupAccross resource type: handle_create, handle_update and handle_delete.

* handle_create: When we create a stack with the ScalingGroupAccross resouces, we will create a nested stack with the template. In the template, we will description multiply ServerGroups, and each ServerGroup will be give the desired capacity in the avaiability zone.
* handle_update: When users modify the template of ScalingGroupAccross, handle_update will analyse which properties are modified, and modify the properties in the template of the nested stack.
* handle_delete: In this method, we will destory the nested stack, and the ServerGroups will be destroied the same time.

## ReglarScalingPolicy

![4](http://d3.freep.cn/3tb_151228113248lxff558034.png)

When create/delete/update the policy, it will call the restful APIs offered by RglTskMng module to create/delete/update the timer. RglTskMng module will call the command to create the timer offred by Crond.

## Trigger

![5](http://d3.freep.cn/3tb_151228113248opbs558034.png)

When the Crond timer trigger, it will call the singal_url offered by the ReglarScalingPolicy. In the handle_signal of ReglarScalingPolicy, it will call the update the template of ScalingGroupAccross, at last the capacity of the ServerGroup in each avaiability zone will be updated.

# Feature Specifications

## Function

|Specification|Supported?|Description
|:--|:--|:--
|Scale out/in at the same time|Y|Scaling Group can scale out/in in the different availability zones.
|Independent external network|N|Support each availability zone has the independent external network.
|DNSaaS|N|Support DNS service associating with scaling groups.
|Auto Scaling|N|Support scaling according to the workload of the VMs.
|Timeout immediately|Y|When users set a passed time, it will be timeout immediately.

## Performance

|Specification|Value|Description
|:--|:--|:--
|Max groups|1000*100|Each tenant can has 1000 scaling groups.
|Precision|5 minutes|The period can be set using minute, but it will work in the +-5minutes.
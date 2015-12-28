# Architecture Design

We use the Hear resource type to implement the scaling group accross clouds and the scaling policy.

![1](http://d3.freep.cn/3tb_15122808522691cf558034.png)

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

![2](http://d2.freep.cn/3tb_151228102934kxtv558034.png)

# Key Feature Design

# Feature Specifications

## Function

## Performance

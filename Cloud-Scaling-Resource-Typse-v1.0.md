# OS::Heat::ScalingGroupAccrossClouds

An scaling group accross clouds that can scale arbitrary resources.

## Required Properties

### max_size

Maximum number of resources in the group.

Integer value expected.

Can be updated without replacement.

The value must be at least 0.

### min_size

Minimum number of resources in the group.

Integer value expected.

Can be updated without replacement.

The value must be at least 0.

### resource

Resource definition for the resources in the group, in HOT format. The value of this property is the definition of a resource just as if it had been declared in the template itself.

Map value expected.

Can be updated without replacement.

## Optional Properties

### desired_capacity

Desired initial number of resources in each availability zone, such as "[az1:1, az2:2, az3:3]".

String value expected.

Can be updated without replacement.

## Attributes

### current_size

The current size of resources in the ScalingGroupAccrossClouds.

### outputs

A map of resource names to the specified attribute of each individual resource. Requires heat_template_version: 2014-10-16 or higher.

### outputs_list

A list of the specified attribute of each individual resource. Requires heat_template_version: 2014-10-16 or higher.
show

## HOT Syntax

> heat_template_version: 2015-04-30
>  
>  ...
>  
>  resources:
>  
>    ...
>  
>    the_resource:
>  
>      type: OS::Heat::AutoScalingGroup
>  
>      properties:
>  
>        cooldown: Integer

>        desired_capacity: Integer

>        max_size: Integer

>        min_size: Integer

>        resource: {...}

>        rolling_updates: {"min_in_service": Integer, "max_batch_size": Integer, "pause_time": Number}


# OS::Heat::ReglarScalingPolicy

A resource to manage scaling of OS::Heat::ScalingGroupAccrossClouds.

## Required Properties
### adjustment_type

Type of adjustment (absolute or percentage).

String value expected.

Can be updated without replacement.

Allowed values: Now just support exact_capacity

### auto_scaling_group_id

Scaling group accross clouds ID to apply policy to.

String value expected.

Updates cause replacement.

### scaling_adjustment

A string to describe the size of each availability zone of adjustment.

String value expected.

Can be updated without replacement.

## Attributes
### alarm_url

A signed url to handle the alarm.

### show

Detailed information about resource.

### signal_url

A url to handle the alarm using native API.

## HOT Syntax

>  heat_template_version: 2015-04-30

>  resources:

>    the_resource:

>      type: OS::Heat::ReglarScalingPolicy

>      properties:

>        adjustment_type: String

>        auto_scaling_group_id: String

>        scaling_adjustment: String


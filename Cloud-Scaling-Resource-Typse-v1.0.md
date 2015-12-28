# OS::Heat::ScalingGroupAccrossClouds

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

> heat_template_version: 2015-04-30

 resources:

   the_resource:

     type: OS::Heat::ReglarScalingPolicy

     properties:

       adjustment_type: String

       auto_scaling_group_id: String

       scaling_adjustment: String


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

> heat_template_version: 2015-04-30
 resources:

   the_resource:

     type: OS::Heat::ReglarScalingPolicy

     properties:

       adjustment_type: String

       auto_scaling_group_id: String

       scaling_adjustment: String


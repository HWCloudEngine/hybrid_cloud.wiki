
OS::Heat::ScalingPolicy

A resource to manage scaling of OS::Heat::AutoScalingGroup.

Note while it may incidentally support AWS::AutoScaling::AutoScalingGroup for now, please don’t use it for that purpose and use AWS::AutoScaling::ScalingPolicy instead.
Required Properties
adjustment_type

Type of adjustment (absolute or percentage).

String value expected.

Can be updated without replacement.

Allowed values: change_in_capacity, exact_capacity, percent_change_in_capacity
auto_scaling_group_id

AutoScaling group ID to apply policy to.

String value expected.

Updates cause replacement.
scaling_adjustment

Size of adjustment.

Number value expected.

Can be updated without replacement.
Optional Properties
cooldown

Cooldown period, in seconds.

Number value expected.

Can be updated without replacement.
min_adjustment_step

Minimum number of resources that are added or removed when the AutoScaling group scales up or down. This can be used only when specifying percent_change_in_capacity for the adjustment_type property.

Integer value expected.

Can be updated without replacement.

The value must be at least 0.
Attributes
alarm_url

A signed url to handle the alarm.
show

Detailed information about resource.
signal_url

Note

Available since 5.0.0 (Liberty)

A url to handle the alarm using native API.
HOT Syntax

heat_template_version: 2015-04-30
...
resources:
  ...
  the_resource:
    type: OS::Heat::ScalingPolicy
    properties:
      adjustment_type: String
      auto_scaling_group_id: String
      cooldown: Number
      min_adjustment_step: Integer
      scaling_adjustment: Number


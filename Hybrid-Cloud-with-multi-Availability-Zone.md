##nova proxy
nova proxy is a nova compute service, belongs to a host which can only be in one [availability zone(AZ)](http://docs.openstack.org/developer/nova/aggregates.html#availability-zones-azs).

####Method 1: modify AZ validating rule, so that the requests with AZ having the region suffix can pass.

1. Modify `nova/compute/api.py:API._validate_and_build_base_options` AZ validating rule.
2. Modify `nova/scheduler/filters/availability_zone_filter.py:AvailabilityZoneFilter` AZ filter rule.

  [[https://raw.githubusercontent.com/llhuii/hybrid_cloud_images/master/Nova%20boot.jpg]]

  This has a serious issuse: without AZ management, any AZ with region suffix can succeed.

####Method 2: AZ management with aggregate API

1. Comment the check `nova/compute/api.py:AggregateAPI._check_az_for_host`, so cmd _nova aggregate-add-host_ can add a set of zone into a host. nova-proxy can be multi zones.

  [[https://raw.githubusercontent.com/llhuii/hybrid_cloud_images/master/Aggregate%20Add%20Host.jpg]]

2. Modify `nova/availability_zones.py:get_availability_zones` since the nova-proxy has multi zones.

  [[https://github.com/llhuii/hybrid_cloud_images/raw/master/Show%20AZs.jpg]]

In additional:

1. Modify `nova/api/openstack/compute/contrib/extended_availability_zone.py:ExtendedAZController._extend_server`, so _nova show \<instance\>_ has the right AZ.

2. Modify `nova/api/openstack/compute/contrib/availability_zone.py:AvailabilityZoneController._describe_availability_zones_verbose`, so _nova availability-zone-list_ has the right output for the compute service having multi AZs.

##cinder proxy

####Method 1: Modify AZ validating rule.
1. `cinder/volume/flows/api/create_volume.py:ExtractVolumeRequestTask._extract_availability_zone`
2. `cinder/openstack/common/scheduler/filters/availability_zone_filter.py:AvailabilityZoneFilter.host_passes`

####Method 2: Modify the configuration option `storage_availability_zone` to support multi zones.
Because cinder has no similar aggregate API, we try to make cinder proxy support multi zones.

Original `storage_availability_zone` means one az, and uses `str` comparsion, we needs to update it into `list` comparsion.

1. In `cinder/volume/api.py:API.create`, modify the rule to extract availability zone.
2. `cinder/openstack/common/scheduler/filters/availability_zone_filter.py:AvailabilityZoneFilter.host_passes`
3. In `cinder/proxy/cinder_proxy.py:CinderProxy.create_volume`, propagate the requst arg `availability_zone` instead of `storage_availability_zone`
4. `cinder/proxy/cinder_proxy.py:CinderProxy.splice_hosts` update `CONF.storage_availability_zone` comparsion

##neutron proxy
Because neutron has no AZ, there is nothing to modify.


##Cascaded openstack
####Proposal 1: One compute node for an AZ.
   No need to modify in Cascaded openstack.

####Proposal 2: One compute node for multi AZs.
1. The change of nova compute is similar with nova proxy.

   In addition for the cloud provider with the no-cross-AZ subnets(e.g. AWS), Jacket driver needs to change the AZ into the corresponding subnet.
2. The change of cinder volume is same with cinder proxy.

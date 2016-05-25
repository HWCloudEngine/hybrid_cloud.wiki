##Nova compute rpc api:

### Build Instance:
     def build_and_run_instance(self, ctxt, instance, host, image, request_spec,
     def run_instance(self, ctxt, instance, host, request_spec,   # deprecated

     def rebuild_instance(self, ctxt, instance, new_pass, injected_files,


### [Start/stop instance](http://docs.openstack.org/user-guide/cli_stop_and_start_an_instance.html)

     def start_instance(self, ctxt, instance):
     def stop_instance(self, ctxt, instance, do_cast=True):

     def pause_instance(self, ctxt, instance):
     def unpause_instance(self, ctxt, instance):

     def suspend_instance(self, ctxt, instance):
     def resume_instance(self, ctxt, instance):

     def shelve_instance(self, ctxt, instance, image_id=None):
     def shelve_offload_instance(self, ctxt, instance):
     def unshelve_instance(self, ctxt, instance, host, image=None,

### [Reboot instance](http://docs.openstack.org/user-guide/cli_reboot_an_instance.html):

     def reboot_instance(self, ctxt, instance, block_device_info,  

     def rescue_instance(self, ctxt, instance, rescue_password,
     def unrescue_instance(self, ctxt, instance):

### Delete instance
     def soft_delete_instance(self, ctxt, instance, reservations=None):
     def terminate_instance(self, ctxt, instance, bdms, reservations=None):

### Backup instance

     def backup_instance(self, ctxt, instance, image_id, backup_type,
     def restore_instance(self, ctxt, instance):  

### [Snapshot instance](http://docs.openstack.org/openstack-ops/content/snapshots.html)
     def snapshot_instance(self, ctxt, instance, image_id):

### [Resize instance](http://docs.openstack.org/user-guide/cli_change_the_size_of_your_server.html):
     def prep_resize(self, ctxt, image, instance, instance_type, host,
     def confirm_resize(self, ctxt, instance, migration, host,
     def finish_resize(self, ctxt, instance, migration, image, disk_info,
     def finish_revert_resize(self, ctxt, instance, migration, host,
     def resize_instance(self, ctxt, instance, migration, image, instance_type,
     def revert_resize(self, ctxt, instance, migration, host,


### Network related:
     def attach_interface(self, ctxt, instance, network_id, port_id,
     def detach_interface(self, ctxt, instance, port_id):

     def inject_network_info(self, ctxt, instance): # inject the new network info into vm
     def reset_network(self, ctxt, instance):  # resetting network

     def refresh_provider_fw_rules(self, ctxt, host): # Refresh common rules 

     def add_fixed_ip_to_instance(self, ctxt, instance, network_id):
     def remove_fixed_ip_from_instance(self, ctxt, instance, address): # remove fixed ip 


### Volume related
     def attach_volume(self, ctxt, instance, volume_id, mountpoint, bdm=None):
     def detach_volume(self, ctxt, instance, volume_id):
     def remove_volume_connection(self, ctxt, instance, volume_id, host):  # remove the volume from host, but not mark the volume detached
     def swap_volume(self, ctxt, instance, old_volume_id, new_volume_id): # swap new_volume_id into the mountpoint
     def volume_snapshot_create(self, ctxt, instance, volume_id,  #  create volume snapshot via libvirt
     def volume_snapshot_delete(self, ctxt, instance, volume_id, snapshot_id,  #

 
### Console:
     def get_console_output(self, ctxt, instance, tail_length):
     def get_console_pool_info(self, ctxt, console_type, host):
     def get_console_topic(self, ctxt, host):
     def get_vnc_console(self, ctxt, instance, console_type):
     def get_spice_console(self, ctxt, instance, console_type):
     def get_rdp_console(self, ctxt, instance, console_type):
     def get_serial_console(self, ctxt, instance, console_type):
     def validate_console_port(self, ctxt, instance, port, console_type):

### Live migration:
     def live_migration(self, ctxt, instance, dest, block_migration, host,
     def post_live_migration_at_destination(self, ctxt, instance,
     def pre_live_migration(self, ctxt, instance, block_migration, disk,
     def rollback_live_migration_at_destination(self, ctxt, instance, host,
     def check_can_live_migrate_destination(self, ctxt, instance, destination,
     def check_can_live_migrate_source(self, ctxt, instance, dest_check_data):


### Instance diagnostics: cpu/mem/disk/net
     def get_diagnostics(self, ctxt, instance):
     def get_instance_diagnostics(self, ctxt, instance):


### Aggregate: used for XenAPI
     def add_aggregate_host(self, ctxt, aggregate, host_param, host,     # Notify hypervisor of change (for hypervisor pools).
     def remove_aggregate_host(self, ctxt, aggregate, host_param, host,


### Others:

     def change_instance_metadata(self, ctxt, instance, diff):  # change metadata
     def set_admin_password(self, ctxt, instance, new_pass): # 

     def host_maintenance_mode(self, ctxt, host_param, mode, host):  # Start/Stop host maintenance window. On start, it triggers guest VMs evacuation.
     def host_power_action(self, ctxt, action, host):  # Reboots, shuts down or powers up the host.

     def check_instance_shared_storage(self, ctxt, instance, data):  # Check if the instance files are shared

     def set_host_enabled(self, ctxt, enabled, host):   # set host's ability to accept new instances

     def get_host_uptime(self, ctxt, host):   # get vm up time

     def reserve_block_device_name(self, ctxt, instance, device, volume_id, # get an availabile device name for instance.

     def external_instance_event(self, ctxt, instances, events):    # Some event types are handled by the manager, such as when we're asked to update the instance's info_cache.

### Huawei additional interface:
     def update_vif_pg_info(self, ctxt, instance):
     def delete_localinstance(self, ctxt, instance, bdms, host=None):
     def add_vms_to_affinity_group(self, ctxt, affinity_group_id, instances):
     def remove_vms_from_affinity_group(self, ctxt, affinity_group_id,
     def reschedule_instance(self, ctxt, instance, new_pass, injected_files,

## Initialization:
	1. driver.init_host
	2. init_virt_events: register callback ``handle_events'' for notifications from hypervisors.
	3. init_virt_resource_tracker: ``_get_resource_tracker'', Track resources like memory and disk for a compute host for nova scheduler.
	4. _destroy_evacuated_instances: Destroys evacuated instances.
	5. _init_instance: fix instances with inconsistent state.


## build_and_run_instance:

[VM state](https://wiki.openstack.org/wiki/VMState) transform during build_and_run_instance:

	vm_state:    BUILDING      BUILDING    BUILDING     BUILDING              BUILDING     ACTIVE
	task_state:  SCHEDULING    None        NETWORKING   BLOCK_DEVICE_MAPPING  SPAWNING     None
	power_state: None          None        None         None                  None         RUNNING(call driver.get_info)

Steps:

	1. update state(task state=>None), decode inject files
	2. notify_about_instance_usage(create.start, use notifier rpc)
	3. resource_tracker.instance_claim(claim resource of the host)
	4. _validate_instance_group_policy
	5. _build_resources: allocate network(NETWORKING), verify bdms(BLOCK_DEVICE_MAPPING).
	6. driver.spawn
	7. update state: _notify_about_instance_usage(create.end)

## [Periodic tasks](https://github.com/Hybrid-Cloud/hybrid_cloud/wiki/NovaCompute-%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1%E5%88%86%E6%9E%90):
	1. _auto_update_vm_tools_of_instances ==> Upgrade vmtools
	2. _run_emulatorpin_update ==> supports_emulatorpin_update capabilities
	3. pull_instances_with_exceptional_state ==> Pull instances with power_state is shutdown and vm_state is error because storage node initialization delay
	4. _cycle_change_vnc_passwd  ==> supports_vnc_passwd # change the vnc password when it is expired

	5. _check_instance_build_time ==> timeout for instance build
	6. _heal_instance_info_cache ==> update db table instance_info_caches
	7. _poll_rebooting_instances ==> reboot timeout check
	8. _poll_rescued_instances ==> rescue_timeout  
	9. _poll_unconfirmed_resizes ==> Automatically confirming migration http://docs.openstack.org/user-guide/cli_change_the_size_of_your_server.html
	10. _poll_shelved_instances ==> shelve offload instance http://docs.openstack.org/user-guide/cli_stop_and_start_an_instance.html
	11. _instance_usage_audit ==> instance usage audit, db table task_log
	12. _poll_bandwidth_usage ==> Updating bandwidth usage cache objects.BandwidthUsage, db table bw_usage_cache
	13. _poll_volume_usage ==> Updates the volume usage, db table volume_usage_cache
	14. _sync_power_states ==> Align power states between the database and the hypervisor
	15. _reclaim_queued_deletes ==> Reclaim instances that are queued for deletion
	16. update_available_resource ==> Periodic process that keeps that the compute host's understanding of resource availability and usage in sync with the underlying hypervisor
	17. _cleanup_running_deleted_instances ==> CONF.running_deleted_instance_action, Cleanup any instances which are erroneously still running after having been deleted.
	18. _run_image_cache_manager_pass ==> CONF.image_cache_manager_interval, CONF.image_cache_manager_interval
	19. _run_pending_deletes ==> CONF.instance_delete_interval, Retry any pending instance file deletes.

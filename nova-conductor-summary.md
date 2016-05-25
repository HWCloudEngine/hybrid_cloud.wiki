##Nova conductor task rpc api:

### Build Instance:
     def build_instances(self, context, instances, image, filter_properties，
     def rebuild_instance(self, ctxt, instance, new_pass, injected_files,
     def unshelve_instance(self, context, instance):

### Migrate Server:
     def migrate_server(self, context, instance, scheduler_hint, live, rebuild,

##Nova conductor rpc api:

     def provider_fw_rule_get_all(self, context):

### Object:
     def object_class_action(self, context, objname, objmethod, objver,
     def object_class_action_versions(self, context, objname, objmethod,
     def object_action(self, context, objinst, objmethod, args, kwargs):
     def object_backport_versions(self, context, objinst, object_versions):


## How to (not) use it?
     If you decide not to, put the following in your nova.conf on each compute node:
     [conductor]
     use_local=true
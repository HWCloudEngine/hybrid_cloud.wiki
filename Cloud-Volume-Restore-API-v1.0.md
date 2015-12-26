# Summary
Add two optional parameters to specify availability_zone and volume_type for cinder backup restore API when the volume_id is not specified.  Backup across availability_zones is a typical scenario for disaster recovery.  Under this case, the availability_zone parameter will enable user to create a restore volume to a specified availability_zone where the backup data actually locate in.  While with the volume_type parameter, the backup restore API can provide more options for user to create a restore volume, say, compared with LVM, user could choose to restore a rbd backup to a rbd volume, where restore will do diff copy instead of full copy and thus enhance restore efficiency.

# Problem description

Currently, when user makes a request to restore a backup without volume_id, the backup-restore API will use the volume API to create a restore volume with default volume_type (none) to default availability_zone (none) . 

As the availability_zone is none, cinder scheduler will randomly pick up one availability_zone to create this restore volume.  In one typical disaster recovery scenario: backup volume across availability_zones (where original volume and the backup data locate in different availability_zones), restore volume with randomly selected availability_zone may locate in an availability_zone different from backup data.  In this way, restore might fail if the backup driver could not access backup data across availability_zones.  Even if backup driver could read backup data from different availability_zone, cross-wan IO will have a performance issue.  No matter for the sake of correctness or efficiency, user should have control to specify which availability_zone the restore volume would locate.

Without volume type option, the restore volume will be created with default volume type and thus default volume backend.  Since the default volume backend may not understand the backup data format, the backup driver may not be able to take the most efficient way to restore from the backup data but will do a full copy.  It is better to give user more options to enhance restore performance.

# Proposed change

In order to solve this problem, we add two optional parameters to specify volume_type and availability_zone for the backup-restore API.  The volume_type parameter is to specify the volume backend of the restore volume.  The availability_zone parameter is to specify the availability_zone where the restore volume would locate in.  Thus, user could choose restore volume type according to backup backend and choose restore volume location close to the backup data location.  This change will give user more options to ensure restore correctness and enhance restore efficiency.

# Alternativesres

None

# Data model impact

None

# REST API impact

Modify REST API to restore backup:

POST /v2/{tenant_id}/backups/{id}/action

Add volume_type and availability_zone in request body

JSON request schema definition:

    "backup-restore": {
        "volume_id": volume_id,  
        "volume_type": volume_type,
        "availability_zone": availability_zone,
        "name": name
    }

# Security impact
None

# Notifications impact
None

Other end user impact
---------------------------

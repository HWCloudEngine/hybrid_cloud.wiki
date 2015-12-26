# REST API 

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


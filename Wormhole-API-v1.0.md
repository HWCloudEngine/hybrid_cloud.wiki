# Wormhole API v1.0

###GET           _/v1.0/container/status_            **Query the container status**

Normal response codes: 200

#### No Request parameters

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|status|plain|xsd:string|status of the container.

Response body:
>
    {
      "status": "Up 7 days"
    }

###POST           _/v1.0/container/create_            **Create the container**

Normal response codes: 204

Error response codes: 404, 500

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|image_name|plain|xsd:string|The image name.
|root_volume_id(Optional)|plain|xsd:string|The source volume id if create VM from volume.
|network_info(Optional)|plain|xsd:dict|The network info, check openstack for details.
|block_device_mapping(Optional)|plain|xsd:dict|The block device mapping, check openstack for details.
|admin_password(Optional)|plain|xsd:dict|The root password(plain).
|inject_files(Optional)|plain|xsd:list|The inject files.


#### No Response parameters

Request body:
>
    {
        "image_name": "ubuntu-upstart",
        "admin_password": "root123",
        "inject_files": [
                           ("/opt/myfile_with_absolute_path" : "the plain content"),
                           ("/opt/myfile" : "the plain content")
                        ],
    }


###POST           _/v1.0/container/start_            **start the container**

Normal response codes: 204

Error response codes: 404, 500

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|network_info(Optional)|plain|xsd:dict|The network info.
|block_device_mapping(Optional)|plain|xsd:dict|The block device mapping.

#### No Response parameters

Request body:
>
    { "network_info" : [{
        "profile": { "cascading_port_id": "5eba2fd7-07f2-4d66-96c7-68edf540b562"},
        "ovs_interfaceid": "ae001e8a-f06e-429c-a59b-aada7680dd20",
        "network": {
                     "bridge": "br-int",
                     "subnets": [
                                  {
                                    "ips": [{
                                      "meta": {}, 
                                      "version": 4, 
                                      "type": "fixed", 
                                      "floating_ips": [], 
                                      "address": "10.0.1.17" }],
                                    "version": 4, "meta": {"dhcp_server": "10.0.1.2"},
                                    "dns": [],
                                    "routes": [],
                                    "cidr": "10.0.1.0/24",
                                    "gateway": {
                                      "meta": {}, 
                                      "version": 4, 
                                      "type": "gateway", 
                                      "address": "10.0.1.1"
                                    }
                                  }
                               ],
                     "meta": {"injected": False, "tenant_id": "52957ad92b2146a0a2e2b3279cdc2c5a"},
                     "id": "31cb58d2-2363-4fa7-9c42-6b18e183a644",
                     "label": "network@96425606-c5b2-4c83-9f6d-0687d7b9c60d"
                  },
        "devname": "tapae001e8a-f0",
        "vnic_type": "normal",
        "qbh_params": None,
        "meta": {"pci_slotnum": 3},
        "details": {"port_filter": True, "ovs_hybrid_plug": True},
        "address": "fa:16:3e:dc:0d:cd",
        "active": False,
        "type": "ovs",
        "id": "ae001e8a-f06e-429c-a59b-aada7680dd20",
        "qbg_params": None}
      ]}

###POST           _/v1.0/container/restart_            **restart the container**

Normal response codes: 204

Error response codes: 404, 500

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|network_info(Optional)|plain|xsd:dict|The network info.
|block_device_mapping(Optional)|plain|xsd:dict|The block device mapping.

#### No Response parameters

Request body:
>
    {
      "block_device_mapping" : [
         {"guest_format": None,
          "boot_index": 0,
          "mount_device": "/dev/vda",
          "connection_info": {
             "driver_volume_type": "vcloud_volume",
             "serial": "a1c1433f-21d4-4271-baef-a41e1eeebef4",
             "data": {
                  "access_mode": "rw",
                  "qos_specs": None,
                  "display_name": "volume@c081564a-3cbe-415e-997a-e7c26a7bd4c2",
                  "volume_id": "a1c1433f-21d4-4271-baef-a41e1eeebef4",
                  "backend": "vcloud"
                  }
           },
          "disk_bus": None,
          "device_type": None,
          "delete_on_termination": False
         }
      ]
    }

###POST           _/v1.0/container/stop_            **Stop the container**

Normal response codes: 204

Error response codes: 404, 500

#### No Request parameters

#### No Response parameters

###POST           _/v1.0/container/pause_            **Pause the container**

Normal response codes: 204

Error response codes: 404, 500

#### No Request parameters

#### No Response parameters

###POST           _/v1.0/container/unpause            **Unpause the container**

Normal response codes: 204

Error response codes: 404, 500

#### No Request parameters

#### No Response parameters

###POST           _/v1.0/container/inject-files_            **Inject multiple files into the container**

Normal response codes: 204

Error response codes: 404, 500

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|inject_files|plain|xsd:list|The inject files.

#### No Response parameters

Request body:
>
    {
        "inject_files": [
          ("/opt/myfile_with_absolute_path" : "the plain content"),
          ("/opt/myfile" : "the plain content"),
          ]
    }

###POST           _/v1.0/container/admin-password_            **Change the root password**

Normal response codes: 204

Error response codes: 404, 500

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|inject_files|plain|xsd:list|The inject files.

#### No Response parameters

Request body:
>
    {
        "admin_password": "password encoded with base64"
    }

###POST           _/v1.0/container/attach-interface_            **attach an interface into the container**

Normal response codes: 204

Error response codes: 404, 500

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|vif|plain|xsd:dict|The interface information.

#### No Response parameters

Request body:
>
    {
      "vif": {
        "profile": { "cascading_port_id": "5eba2fd7-07f2-4d66-96c7-68edf540b562"},
        "ovs_interfaceid": "ae001e8a-f06e-429c-a59b-aada7680dd20",
        "network": {
                     "bridge": "br-int",
                     "subnets": [
                                  {
                                    "ips": [{
                                      "meta": {}, 
                                      "version": 4, 
                                      "type": "fixed", 
                                      "floating_ips": [], 
                                      "address": "10.0.1.17" }],
                                    "version": 4, "meta": {"dhcp_server": "10.0.1.2"},
                                    "dns": [],
                                    "routes": [],
                                    "cidr": "10.0.1.0/24",
                                    "gateway": {
                                      "meta": {}, 
                                      "version": 4, 
                                      "type": "gateway", 
                                      "address": "10.0.1.1"
                                    }
                                  }
                               ],
                     "meta": {"injected": False, "tenant_id": "52957ad92b2146a0a2e2b3279cdc2c5a"},
                     "id": "31cb58d2-2363-4fa7-9c42-6b18e183a644",
                     "label": "network@96425606-c5b2-4c83-9f6d-0687d7b9c60d"
                  },
        "devname": "tapae001e8a-f0",
        "vnic_type": "normal",
        "qbh_params": None,
        "meta": {"pci_slotnum": 3},
        "details": {"port_filter": True, "ovs_hybrid_plug": True},
        "address": "fa:16:3e:dc:0d:cd",
        "active": False,
        "type": "ovs",
        "id": "ae001e8a-f06e-429c-a59b-aada7680dd20",
        "qbg_params": None
      }
    }

###POST           _/v1.0/container/detach-interface_            **detach an interface for the container**

Normal response codes: 204

Error response codes: 404, 500

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|vif|plain|xsd:dict|The interface information.

#### No Response parameters

Request body:
>
    {
      "vif": {
        "id": "ae001e8a-f06e-429c-a59b-aada7680dd20",
      }
    }

###POST           _/v1.0/container/attach-volume_            **attach a volume for the container**

Normal response codes: 204

Error response codes: 404, 500

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|volume|plain|xsd:string|The volume id.
|device|plain|xsd:string|The host path for the volume.
|mount_device|plain|xsd:string|The mount path in the container.

#### No Response parameters

Request body:
>
    {
      "volume": "3ea62deb-aab5-4688-bd29-e195a91e5794",
      "device": "/dev/sdi",
      "mount_device": "/dev/sde",
    }
 
###POST           _/v1.0/container/detach-volume_            **detach a volume**

Normal response codes: 204

Error response codes: 404, 500

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|volume|plain|xsd:string|The volume id.

#### No Response parameters

Request body:
>
    {
      "volume": "3ea62deb-aab5-4688-bd29-e195a91e5794",
    }

###GET           _/v1.0/container/console-output_            **Get the container logs**

Normal response codes: 200

#### No Request parameters

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|logs|plain|xsd:string|status of the container.

Response body:
>
    {
      "logs": ""
    }

###POST           _/v1.0/container/create-image_            **Create an image from the container**

Normal response codes: 200

Error response codes: 404, 500

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|image_name|plain|xsd:string|The image name.
|image_id|plain|xsd:string|The image id.


#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|task_id|plain|xsd:string|The task id.

Request body:
>
    {
        "image_name": "ubuntu-upstart",
        "image_id": "1fde-99",
    }

Response body:
>
    { "task_id": "0" }

###GET           _/v1.0/volumes_            **List all device of the VM host**

Normal response codes: 200

Error response codes: 500

#### No Request parameters

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|devices|plain|xsd:list|All devices in the VM host.


Response body:
>
    {
      "devices": [ "/dev/sda", "/dev/sdb", "/dev/sde" ]
    }

###POST           _/v1.0/volumes/clone_            **clone a volume**

Normal response codes: 204

Error response codes:  404, 500

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|volume|plain|xsd:dict|The destination volume.
|src_vref|plain|xsd:dict|The source volume.
|id|plain|xsd:string|The volume id.
|size|plain|xsd:string|The volume size in gigabytes.

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|task_id|plain|xsd:string|The task id.

Request body:
>
    {
      "volume": { "id" : "3ea62deb-aab5-4688-bd29-e195a91e5794", "size" : "3" } 
      "src_vref": { "id" : "fbcf278e-843f-4d30-9db3-62c443823102", "size" : "3" } 
    }

Response body:
>
    { "task_id": "0" }

###GET           _/v1.0/tasks/{task_id}_            **Query a task status**

Normal response codes: 200

Error response codes: 404, 500

#### Request parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|task_id|plain|URI:string|The task id

#### Response parameters
|Parameter|Style|Type|Description|
|:--|:--|:--|:--|:--
|status|plain|xsd:string|status of the task: 0 ==> DOING, 1 ==> SUCCESS, 2 ==> ERROR

Response body:
>
    {
      "status": 0
    }


###GET           _/_            **Get version**

Normal response codes: 200

Response body:
>
    {
      "versions": [ { "status": "CURRENT", "id": "v1.0" } ]
    }


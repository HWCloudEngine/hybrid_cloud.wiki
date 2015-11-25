* Asterisks(\*): hybrid cloud extended features
* Phase 1 and Phase 2: Huawei technical research project phase 1 and 2


|Services|Features|Phase 1|Phase 2|Can HyperVM Support?|
|:--|:--|:--|:--|:--
|Computing|
||VM Management(CRUD)|Y|Y|Y
||VM scale up/down|N|N|Y
||Create image from VM|Y|Y|Partial
||Flavor Management|Y|Y|Y
||Cold Migration between clouds\*|Y|Y|Y
|Network|
||Network/Subnet/Port|Y|Y|Y
||Floating IP|Y|Y|Y
||Virtual Router|Y|Y|Y
||Security Group|Y|Y|Y
||LBaaS|Y|Y|Y
||VPNaaS|Y|Y|Y
||FWaaS|N|Y|Y
||Network Metrics Metering|Y|Y|Y
||Layer 3 HyperNet over clouds\*|Y|Y|Y
||Layer 2 HyperNet over clouds\*|Y|Y|Y
||DVR across clouds\*|Y|Y|Y
||DNSaaS\*|Y|Y|Y
|Block Device Mngt|											
||Volume Management|Y|Y|Y
||Snapshot Management|Y|Y|Y
||Create Image from Volume|Y|Y|Y
||Create Backup from Volume|Y|Y|Y
||Disaster Recovery across clouds|Y|Y|Y
|Image Mngt|
||List/Show Images|Y|Y|Y
||Upload Image|Y|Y|Y
||Synchronize Image between clouds|Y|Y|Y
|Identity Mngt|
||User/Tenant Mngt|Y|Y|Y
||Quota Mngt|Y|Y|Y
||Domain Mngt|Y|Y|Y
||Service/Endpoint Mngt|Y|Y|Y
||Token Mngt|Y|Y|Y
|Service Orchestration|
||Compute/Network/Block Device resource type|Y|Y|Y
||Scheduled Scaling Group across clouds\*|Y|Y|Y
||Load-triggered Auto Scaling Group across clouds\*|N|Y|Y
|Metering|
||Tenant's resource Metering/Alerting|N|Y|Y
||Physical resource Metering/Alerting|N|N|Y
|System Maintain|
||Add cloud/region dynamically(at runtime)\*|Y|Y|Y
||Deploy/Upgrade/Patch|N|N|Y
||Log/Health Check|N|N|Y
|Billing|
||Billing|N|Y|Y
|PaaS
||Big Data|N|Y|Y
|SaaS|
||DBaaS|N|Y|Y
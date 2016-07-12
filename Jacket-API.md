### Jacket Nova API

|Category|API
|:--|:--
|API versions|List API versions
|Limits|List limits
|Extensions|List extensions
||Get extension
|Servers|List servers
||Create server
||List details for servers
||Get server details
||Update server
||Delete server
|Server metadata|Show server metadata
||Create or replace server metadata items
||Update server metadata items
||Show server metadata item details
||Create or update server metadata item
||Delete server metadata item
|Server addresses|List addresses
||List addresses by network
|Server actions|Change password
||Reboot server
||Rebuild server
||Resize server
||Confirm resized server
||Revert resized server
||Create image
|Flavors|List flavors
||List details for flavors
||Get flavor details
|Images|List images
||List images details
||Get image details
||Delete image
|Image metadata|Show image metadata
||Create or replace image metadata
||Update image metadata items
||Show image metadata item details
||Create or update image metadata item
||Delete image metadata item
|Servers with block device mapping format (servers)|List servers
||Create server
|Servers with configuration drive (servers)|Create server with configuration drive
||Get server information with configuration drive
||Get server details with configuration drive
|Servers console (servers)|Get console
|Servers console output (servers)|Get console output for an instance
|Servers extended attributes (servers)|List servers with extended server attributes
||Show extended server attributes
|Servers with extended availability zones (servers)|Show server
||List details for servers
|Servers extended status (servers)|Show server extended status
||List extended status for servers
|Servers with IP type (servers)|Show IP type
||List servers with IP type
|Servers multiple create (servers)|Create multiple servers
|Servers deferred delete (servers, action)|Force delete server
||Restore server
|Servers rescue and unrescue (servers, action)|Rescue server
||Unrescue server
|Servers shelve (servers, action)|Shelve server
||Remove a shelved instance
||Restore shelved server
|Servers start and stop (servers, action)|Start server
||Stop server
|Servers diagnostics (servers, diagnostics)|Get server diagnostics
|Servers and images with disk config (servers, images)|Create server
||Show server information
||Update server
||Resize server
||Rebuild server
||List servers
||Get image information
||List images
|Servers availability zones (servers, os-availability-zone)|Create server with availability zone
||List availability zones
||List availability zones with details
||Show availability zone information
|Servers password (servers, os-server-password)|Get server password
||Clear server password
|Servers virtual interfaces (servers, os-virtual-interfaces)|List virtual interfaces
||Show virtual interface and attached network
|Servers with volume attachments (servers, os-volume_attachments)|Attach volume
||List volume attachments
||Show volume attachment details
||Detach volume
|Server boot from volume (os-volumes_boot)|Create server
|Flavors create and delete (flavors)|Create flavor
||Delete flavor
|Flavors with disabled attribute (flavors)|Get flavor disabled status details
||List flavors with flavor disabled status
|Flavors with extended attributes (flavors)|Create flavor with extra data
||Get flavor extra data details
||List flavors with extra data
|Flavors with rxtx_factor extended attribute (flavors)|Create flavor with rxtx_factor
||Get flavor with rxtx_factor
||Get flavor Details with rxtx_factor
|Flavors with extra-specs (flavors, os-extra-specs)|List flavor extra specs
||Create flavor extra specs
||Get flavor extra spec details
||Update flavor extra specs
||Delete flavor extra specs
|Flavors access (flavors, os-flavor-access)|List flavors with access type
||Create private flavor
||Show flavor access type
||List tenants with access to private flavor
||Add access to private flavor
||Delete access from private flavor
|Flavors swap (flavors, os-flavor-swap)|List flavor extra specs
||Create flavor extra specs
|Limits with project usage (limits)|Get limits
|Limits with project usage for administrators (limits)|Get customer limits
|Attach interfaces (os-interface)|Create interface
||List interfaces
||Show attached interface information
||Detach interface
|Keypairs (os-keypairs)|List keypairs
||Create or import keypair
||Delete keypair
||Show keypair information
|Quota class (os-quota-class-sets)|Show quota
||Update quota
|Quota sets (os-quota-sets)|Show quotas
||Update quotas
||Delete quotas
||Get default quotas
||Show quotas for user
||Update quotas for user
||Delete quotas for user
||Show quota details for user
|Usage reports (os-simple-tenant-usage)|List usage information for all tenants
||Get tenant usage information
|Servers administrative actions (servers, action)|Pause server
||Unpause server
||Suspend server
||Resume server
||Inject network information
||Lock server
||Unlock server
||Create server backup
||Reset server state
||Add floating IP address

### Jacket Cinder API

|Category|API
|:--|:--
|API versions|List API versions
||Show API version details
|API extensions (extensions)|List API extensions
|Limits (limits)|Show absolute limits
|Volumes (volumes)|Create volume
||List volumes
||List volumes (detailed)
||Show volume information
||Update volume
||Delete volume
|Volume actions (volumes, action)|Reset volume statuses
||Set image metadata for volume
||Remove image metadata from volume
||Attach volume
|Backups (backups)|Create backup
||List backups
||List backups (detailed)
||Show backup details
||Delete backup
||Restore backup
|Backup actions (backups, action)|Force-delete backup
|Quota sets extension (os-quota-sets)|Show quotas
||Update quotas
||Delete quotas
||Get default quotas
||Show quotas for user
||Update quotas for user
||Delete quotas for user
||Show quota details for user
|Volume types (types)|List volume types
||Create volume type
||Update volume type
||Update extra specs for a volume type
||Show volume type information
||Delete volume type
|Volume snapshots (snapshots)|Create snapshot
||List snapshots
||List snapshots (detailed)
||Show snapshot information
||Update snapshot
||Delete snapshot
||Show snapshot metadata
||Update snapshot metadata
|Volume image metadata extension (os-vol-image-meta)|Show image metadata for volume
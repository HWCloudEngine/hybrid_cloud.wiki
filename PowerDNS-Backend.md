### Designate Configuration
````````````
[service:pool_manager]
periodic_sync_interval = 1800
periodic_recovery_interval = 120
cache_driver = memcache
pool_id = 794ccc2c-d751-44fe-b57f-8894c9f5c842

[pool:794ccc2c-d751-44fe-b57f-8894c9f5c842]
nameservers = 8b0cfdb5-3ed4-4860-9cad-7a4b8cfe1a8c
targets = f26e0b32-736f-4f0a-831b-039a415c481e

[pool_target:f26e0b32-736f-4f0a-831b-039a415c481e]
options = connection: mysql+pymysql://root:secrete@162.4.110.51/designate_pdns?charset=utf8, host: 162.4.110.51, port: 53
masters = 162.4.110.51:5354
type = powerdns

[pool_nameserver:8b0cfdb5-3ed4-4860-9cad-7a4b8cfe1a8c]
port = 53
host = 162.4.110.51
````````````

### PowerDNS Configuration
````````````
# General Config
setgid=pdns
setuid=pdns
config-dir=/etc/powerdns
socket-dir=/var/run
guardian=yes
daemon=yes
disable-axfr=no
local-address=0.0.0.0
local-port=53
master=no
slave=yes
cache-ttl=0
query-cache-ttl=0
negquery-cache-ttl=0
out-of-zone-additional-processing=no

# recursor      If recursion is desired, IP address of a recursing nameserver
recursor=162.3.110.1

# Launch gmysql backend
launch=gmysql

# gmysql parameters
gmysql-host=162.4.110.51
gmysql-user=root
gmysql-password=secrete
gmysql-dbname=designate_pdns
gmysql-dnssec=yes
# BGW HA

The BGW image will contain a lunching script which will upon execution, recreate the ovs-vtep db and run the ovs-vtep service. The script will be executed remotely by l2agent extension using ssh.
The same public key will be used for all the BGW remote access.

The common usage scenario:
l2gw montors the db connection to the ovs db on the BGW,  upon connection termination detection,
The l2gw extension will use one the inactive BGW vm's and trigger it's startup using the vtep_mon script
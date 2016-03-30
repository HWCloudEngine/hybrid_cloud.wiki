|Command In Container|Run Options|Effect|
|:--|:--|:--|:--
|Shutdown|Default|Exit from shell, but container is not stopped|
|| --cap-add SYS_ADMIN|Exit from shell, but container is not stopped|
||--privileged|Exit fro shell, and container is stopped|
|Reboot|Default|Exit from shell, but container is not reboot|
|| --cap-add SYS_ADMIN|Exit from shell, but container is not reboot|
||--privileged|Exit fro shell, and container is stopped, but it can't restart|
|Docker restart container|Default|Container restart, startup scripts started|
|| --cap-add SYS_ADMIN|Container restart, startup scripts started|
||--privileged|Container restart, startup scripts started|
|Date|Default|UTC time and timezone, but users can't set time in container|
||-v /etc/localtime:/etc/localtime:ro|keep the same time and timezone with Host time, but users can't set time in container|
||--privileged|UTC time and timezone, users can set time in container, and at the same time, host time is also changed|
|Disk view|Default|Can't see host disks|
||--privileged|Can operate all disks in host|

## Constraint of hypervm
1. Container is created with priviledged=True, because the issue of dynamically attaching volume.
2. Due to 1, users can operate all disks in host include the host root disk.
3. Due to 1, the mount point of volume may be inconsistent with the user supplied mount point.
4. Users can't shutdown/restart in the container, because it would lose the volumes/networks information.
5. Users can only shutdown/restart the container by openstack api/command calling the jacket driver.
6. System volume can't be attached as a data volume, because the system volume is the root dir of docker, shouldn't be visible to users.

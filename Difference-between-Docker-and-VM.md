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
|Date|Default|UTC time, Can't update host time|
||-v /etc/localtime:/etc/localtime:ro|same with Host time|
||--privileged|Can update time, i.e. host time|
|Disk view|Default|Can't see host disks|
||--privileged|Can see all host disks|

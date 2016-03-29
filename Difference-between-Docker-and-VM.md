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
||--privileged|keep the same time and timezone with Host time, users can set time in container, and at the same time, host'time is also changed|
|Disk view|Default|Can't see host disks|
||--privileged|Can operate all disks in host|

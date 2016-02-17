|Command In Container|Run Options|Effect|
|:--|:--|:--|:--
|Shutdown|Default|Exit from shell|
|| --cap-add SYS_ADMIN|Exit from shell|
||--privileged|Exit fro shell, and container is stopped|
|Reboot|Default|Exit from shell|
|| --cap-add SYS_ADMIN|Exit from shell|
||--privileged|Exit fro shell, and container is stopped|
|Docker restart container|Default|Container restart, startup scripts started|
|| --cap-add SYS_ADMIN|Container restart, startup scripts started|
||--privileged|Container restart, startup scripts started|
|Date|Default|UTC time|
||-v /etc/localtime:/etc/localtime:ro|Host time|
|COMMAND|Run Authority|Effect|
|:--|:--|:--|:--
|Shutdown in container|Normal|Exit from shell|
|| --cap-add SYS_ADMIN|Exit from shell|
||--privileged|Exit fro shell, and container is stopped|
|Reboot in container|Normal|Exit from shell|
|| --cap-add SYS_ADMIN|Exit from shell|
||--privileged|Exit fro shell, and container is stopped|
|Docker restart|Normal|Container restart, startup scripts started|
|| --cap-add SYS_ADMIN|Container restart, startup scripts started|
||--privileged|Container restart, startup scripts started|

[oracle@server ~]$ xclock


[oracle@server ~]$ xauth list


[oracle@server ~]$ exit
logout
[root@server ~]# clear
[root@server ~]# su - oracle
[oracle@server ~]$ echo $DISPLAY

[oracle@server ~]$ xauth list


[oracle@server ~]$ xauth add 125.19.55.169:10  MIT-MAGIC-COOKIE-1  66031830
[oracle@server ~]$ xauth add server/unix:15  MIT-MAGIC-COOKIE-1  eb37184d24701c7db77795bfed9af579
[oracle@server ~]$ xauth add server/unix:14  MIT-MAGIC-COOKIE-1  7e505ff8e2de4567cfe65d6bddc5d93a
[oracle@server ~]$ xauth add server:1  MIT-MAGIC-COOKIE-1  d95dd3db41186094ee0d671e64a44ff7
[oracle@server ~]$ xauth add server/unix:1  MIT-MAGIC-COOKIE-1  d95dd3db41186094ee0d671e64a44ff7
[oracle@server ~]$ xauth add server:2  MIT-MAGIC-COOKIE-1  ff29a32ce738cac2dbe7aad4848e9682
xauth add server/unix:2  MIT-MAGIC-COOKIE-1  ff29a32ce738cac2dbe7aad4848e9682
[oracle@server ~]$ xauth add server/unix:2  MIT-MAGIC-COOKIE-1  ff29a32ce738cac2dbe7aad4848e9682
[oracle@server ~]$ xauth add server:3  MIT-MAGIC-COOKIE-1  a656d62c2b2603bc02dba93c10b78e8b
[oracle@server ~]$ xauth add server/unix:3  MIT-MAGIC-COOKIE-1  a656d62c2b2603bc02dba93c10b78e8b
[oracle@server ~]$ xauth add server:4  MIT-MAGIC-COOKIE-1  1c54c42994a89e22abfd5089c9b10fa4
[oracle@server ~]$ xauth add server/unix:4  MIT-MAGIC-COOKIE-1  1c54c42994a89e22abfd5089c9b10fa4
[oracle@server ~]$ xauth add server/unix:11  MIT-MAGIC-COOKIE-1  7704cfe94e295e41f11e3c8f01527914
[oracle@server ~]$ xauth add server/unix:12  MIT-MAGIC-COOKIE-1  0cbc8d293903f71eb56ab7550f0dbaaa
[oracle@server ~]$ xauth add server/unix:13  MIT-MAGIC-COOKIE-1  0f531aa7acd04e0d584cc75572499160
[oracle@server ~]$ xauth add server/unix:10  MIT-MAGIC-COOKIE-1  911d3d441cbe434e9eb00d897d94fbb2
[oracle@server ~]$ export DISPLAY=localhost:10.0
[oracle@server ~]$ xclock
Xlib: connection to "localhost:10.0" refused by server
Xlib: PuTTY X11 proxy: wrong authentication protocol attempted
Error: Can't open display: localhost:10.0
[oracle@server ~]$
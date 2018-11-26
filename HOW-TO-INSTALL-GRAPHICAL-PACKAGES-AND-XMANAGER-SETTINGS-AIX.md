/etc/inittab

id:5:initdefault:

First, edit the file /etc/gdm/custom.conf and add the following two entries:

[xdmcp] 
Enable=true

[security] 
DisallowTCP=false

AllowRemoteRoot=true

[root@racnode1 ~]# reboot

==========================================
HOW TO INSTALL GRAPHICAL PACKAGES AND XMANAGER SETTINGS

#vi /etc/ssh/sshd_config

X11Forwarding yes

Save file and restart sshd service

#stopsrc –s sshd
#startsrc –s sshd

#smit nim

List packages Esc+4
Enter / and put the string for the searching.

Select package Esc+7
Enter to proceed

#cd /usr/dt/bin
#./dtconfig –e
#/etc/rc.dt


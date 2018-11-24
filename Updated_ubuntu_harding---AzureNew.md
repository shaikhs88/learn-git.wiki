#!/bin/sh


mkdir -p /root/Desktop/BackupB4Hardening/

/bin/echo "Creating Directory /root/Desktop/BackupB4Hardening for Backup of critical files"
/bin/echo "Creating Directory /root/Desktop/BackupB4Hardening for Backup of critical files" > /root/Desktop/BackupB4Hardening/output.txt
sleep 2

/bin/echo "mkdir /root/Desktop/BackupB4Hardening" >> /root/Desktop/BackupB4Hardening/output.txt
sleep 2
echo "Directory /root/Desktop/BackupB4Hardening created." >> /root/Desktop/BackupB4Hardening/output.txt
echo "Directory /root/Desktop/BackupB4Hardening created."
sleep 2
/bin/echo "######################################################"
/bin/echo "Backup for system files is in progress , it may take few seconds ...!!!"
sleep 3
/bin/echo "tar -zcvf /root/Desktop/BackupB4Hardening/etc.tar.gz /etc /boot" >> /root/Desktop/BackupB4Hardening/output.txt
/bin/echo "tar -zcvf /root/Desktop/BackupB4Hardening/etc.tar.gz /etc /boot" 
sleep 2
tar -zcvf /root/Desktop/BackupB4Hardening/osbackup.tar.gz /etc /boot 2> /root/Desktop/BackupB4Hardening/output.txt1
sleep 40
if [ $? -eq 0 ]; then  /bin/echo "Files have been copied to /root/Desktop/BackupB4Hardening directory " >> /root/Desktop/BackupB4Hardening/output.txt ; 
else /bin/echo /bin/echo -e "\n" >> /root/Desktop/BackupB4Hardening/output.txt ; fi

echo "############################################" >> /root/Desktop/BackupB4Hardening/output.txt
echo "############################################"
sleep 3
echo  "Taking Backups of Following Files"
echo  "Taking Backups of Following Files" >> /root/Desktop/BackupB4Hardening/output.txt
echo  "/etc/sysctl.conf
/etc/resolv.conf
/etc/security/limits.conf
/etc/rsyslog.conf
/etc/at.deny
/etc/pam.d/su
/etc/init/rc-sysinit.conf
/etc/login.defs
/etc/ssh/ssh_config
/etc/ssh/sshd_config
/etc/issue.net
/etc/inittab
/etc/issue
/etc/fstab
/etc/grub.d/40_custom
/etc/grub.d/10_linux 
/etc/passwd
/etc/securetty"
echo -e "/etc/sysctl.conf
/etc/resolv.conf
/etc/security/limits.conf
/etc/rsyslog.conf
/etc/at.deny
/etc/pam.d/su
/etc/login.defs
/etc/ssh/ssh_config
/etc/ssh/sshd_config
/etc/issue.net
/etc/inittab
/etc/issue
/etc/fstab
/etc/init/rc-sysinit.conf
/etc/grub.d/40_custom
/etc/grub.d/10_linux
/etc/passwd
/etc/securetty" >> /root/Desktop/BackupB4Hardening/output.txt


echo "cp -rfp /etc/sysctl.conf /root/Desktop/BackupB4Hardening/sysctl.conf
cp -rpf /etc/resolv.conf /root/Desktop/BackupB4Hardening/resolv.conf
cp -rpf /etc/security/limits.conf /root/Desktop/BackupB4Hardening/limits.conf
cp -rfp /etc/rsyslog.conf /root/Desktop/BackupB4Hardening/rsyslog.conf
cp -rfp /etc/at.deny /root/Desktop/BackupB4Hardening/at.deny
cp -rfp /etc/pam.d/su  /root/Desktop/BackupB4Hardening/su
cp -rfp /etc/init/rc-sysinit.conf /root/Desktop/BackupB4Hardening/etc/init/rc-sysinit.conf
cp -rfp /etc/login.defs /root/Desktop/BackupB4Hardening/login.defs
cp -rfp /etc/ssh/ssh_config /root/Desktop/BackupB4Hardening/ssh_config
cp -rfp /etc/ssh/sshd_config /root/Desktop/BackupB4Hardening/sshd_config
cp -rfp /etc/issue.net /root/Desktop/BackupB4Hardening/issue.net
cp -rfp /etc/issue /root/Desktop/BackupB4Hardening/issue
cp -rfp /etc/fstab /root/Desktop/BackupB4Hardening/fstab
cp -rfp /etc/grub.d/40_custom  /root/Desktop/BackupB4Hardening/etc/grub.d/40_custom
cp -rfp /etc/grub.d/10_linux  /root/Desktop/BackupB4Hardening/etc/grub.d/10_linux
cp -rfp /etc/passwd /root/Desktop/BackupB4Hardening/passwd
cp -rfp /etc/securetty /root/Desktop/BackupB4Hardening/securetty" >> /root/Desktop/BackupB4Hardening/output.txt
sleep 1
cp -rfp /etc/sysctl.conf /root/Desktop/BackupB4Hardening/sysctl.conf
cp -rpf /etc/resolv.conf /root/Desktop/BackupB4Hardening/resolv.conf
#cp -rpf /etc/yum.repos.d/client.repo /root/Desktop/BackupB4Hardening/client.repo
#cp -rpf /etc/ntp.conf /root/Desktop/BackupB4Hardening/ntp.conf
cp -rpf /etc/security/limits.conf /root/Desktop/BackupB4Hardening/limits.conf
cp -rfp /etc/rsyslog.conf /root/Desktop/BackupB4Hardening/rsyslog.conf
cp -rfp /etc/at.deny /root/Desktop/BackupB4Hardening/at.deny
#cp -rfp /etc/cron.deny /root/Desktop/BackupB4Hardening/cron.deny
cp -rfp /etc/pam.d/su  /root/Desktop/BackupB4Hardening/su
#cp -rfp /root/.bash_profile /root/Desktop/BackupB4Hardening/.bash_profile
#cp -rfp /etc/bashrc /root/Desktop/BackupB4Hardening/bashrc
#cp -rfp /etc/init.d/functions /root/Desktop/BackupB4Hardening/functions
cp -rfp /etc/init/rc-sysinit.conf /root/Desktop/BackupB4Hardening/rc-sysinit.conf
cp -rfp /etc/login.defs /root/Desktop/BackupB4Hardening/login.defs
cp -rfp /etc/ssh/ssh_config /root/Desktop/BackupB4Hardening/ssh_config
cp -rfp /etc/ssh/sshd_config /root/Desktop/BackupB4Hardening/sshd_config
cp -rfp /etc/issue.net /root/Desktop/BackupB4Hardening/issue.net
#cp -rfp /etc/motd /root/Desktop/BackupB4Hardening/motd
cp -rfp /etc/issue /root/Desktop/BackupB4Hardening/issue
#cp -rfp /etc/pam.d/system-auth-ac /root/Desktop/BackupB4Hardening/system-auth-ac
cp -rfp /etc/grub.d/40_custom /root/Desktop/BackupB4Hardening/40_custom 
cp -rfp /etc/grub.d/10_linux /root/Desktop/BackupB4Hardening/10_linux 
cp -rfp /etc/securetty /root/Desktop/BackupB4Hardening/securetty
cp -rfp /etc/fstab /root/Desktop/BackupB4Hardening/fstab
cp -rfp /etc/passwd /root/Desktop/BackupB4Hardening/passwd
cp -rfp /etc/shadow /root/Desktop/BackupB4Hardening/shadow
#cp -rfp /etc/inittab /root/Desktop/BackupB4Hardening/inittab

echo  "#######################################" >> /root/Desktop/BackupB4Hardening/output.txt
echo  " FILE PERMISSION IN BACKUP DIRECTORY" >> /root/Desktop/BackupB4Hardening/output.txt
echo  "#######################################" >> /root/Desktop/BackupB4Hardening/output.txt

/bin/ls -l /root/Desktop/BackupB4Hardening/su >> /root/Desktop/BackupB4Hardening/output.txt
/bin/ls -l /root/Desktop/BackupB4Hardening/resolv.conf >> /root/Desktop/BackupB4Hardening/output.txt
#/bin/ls -l /root/Desktop/BackupB4Hardening/client.repo >> /root/Desktop/BackupB4Hardening/output.txt
#/bin/ls -l /root/Desktop/BackupB4Hardening/ntp.conf >> /root/Desktop/BackupB4Hardening/output.txt
/bin/ls -l /root/Desktop/BackupB4Hardening/limits.conf >> /root/Desktop/BackupB4Hardening/output.txt
/bin/ls -l /root/Desktop/BackupB4Hardening/rsyslog.conf >> /root/Desktop/BackupB4Hardening/output.txt
/bin/ls -l /root/Desktop/BackupB4Hardening/at.deny >> /root/Desktop/BackupB4Hardening/output.txt
#/bin/ls -l /root/Desktop/BackupB4Hardening/cron.deny >> /root/Desktop/BackupB4Hardening/output.txt
/bin/ls -l /root/Desktop/BackupB4Hardening/login.defs >> /root/Desktop/BackupB4Hardening/output.txt
#/bin/ls -l /root/Desktop/BackupB4Hardening/.bash_profile >> /root/Desktop/BackupB4Hardening/output.txt
#/bin/ls -l /root/Desktop/BackupB4Hardening/bashrc >> /root/Desktop/BackupB4Hardening/output.txt
#/bin/ls -l /root/Desktop/BackupB4Hardening/functions >> /root/Desktop/BackupB4Hardening/output.txt
/bin/ls -l /root/Desktop/BackupB4Hardening/ssh_config >> /root/Desktop/BackupB4Hardening/output.txt
/bin/ls -l /root/Desktop/BackupB4Hardening/sshd_config >> /root/Desktop/BackupB4Hardening/output.txt
/bin/ls -l /root/Desktop/BackupB4Hardening/rc-sysinit.conf >> /root/Desktop/BackupB4Hardening/output.txt
/bin/ls -l /root/Desktop/BackupB4Hardening/issue.net >> /root/Desktop/BackupB4Hardening/output.txt
/bin/ls -l /root/Desktop/BackupB4Hardening/issue >> /root/Desktop/BackupB4Hardening/output.txt
#/bin/ls -l /root/Desktop/BackupB4Hardening/motd >> /root/Desktop/BackupB4Hardening/output.txt
/bin/ls -l /root/Desktop/BackupB4Hardening/passwd >> /root/Desktop/BackupB4Hardening/output.txt
/bin/ls -l /root/Desktop/BackupB4Hardening/sysctl.conf >> /root/Desktop/BackupB4Hardening/output.txt
#/bin/ls -l /root/Desktop/BackupB4Hardening/system-auth-ac >> /root/Desktop/BackupB4Hardening/output.txt
/bin/ls -l /root/Desktop/BackupB4Hardening/40_custom >> /root/Desktop/BackupB4Hardening/output.txt
/bin/ls -l /root/Desktop/BackupB4Hardening/10_linux >> /root/Desktop/BackupB4Hardening/output.txt
/bin/ls -l /root/Desktop/BackupB4Hardening/securetty >> /root/Desktop/BackupB4Hardening/output.txt
/bin/ls -l /root/Desktop/BackupB4Hardening/fstab >> /root/Desktop/BackupB4Hardening/output.txt

/bin/echo "######################################################"
/bin/echo "Files have been copied to /root/Desktop/BackupB4Hardening directory "
/bin/echo "######################################################"

echo  "###### Verify passwd, shadow and group file permissions #######"
echo  "###### Verify passwd, shadow and group file permissions #######" >> /root/Desktop/BackupB4Hardening/output.txt

echo  "Set permission of /etc/passwd 0444"
echo  "Set permission of /etc/passwd 0444" >> /root/Desktop/BackupB4Hardening/output.txt
echo  "chmod 0444 /etc/passwd" >> /root/Desktop/BackupB4Hardening/output.txt
echo  "chmod 0444 /etc/passwd"
chmod 0444 /etc/passwd
echo  "ls -l /etc/passwd /etc/group /etc/shadow"
echo  "ls -l /etc/passwd /etc/group /etc/shadow" >> /root/Desktop/BackupB4Hardening/output.txt
sleep 2
ls -l /etc/passwd /etc/group /etc/shadow
ls -l /etc/passwd /etc/group /etc/shadow >> /root/Desktop/BackupB4Hardening/output.txt
echo  "#####################################"
echo  "#####################################" >> /root/Desktop/BackupB4Hardening/output.txt
sleep 2

echo   "##### Verify that no UID 0 Account exists Other than root #####"
echo  "###### Verify that no UID 0 Account exists Other than root #####" >> /root/Desktop/BackupB4Hardening/output.txt
awk -F: '($3 == 0) { print "UID 0 Accounts are Below. Please do block if its not neccessary\n" $1 }' /etc/passwd
sleep 3
awk -F: '($3 == 0) { print "UID 0 Accounts are Below. Please do block if its not neccessary\n" $1 }' /etc/passwd >> /root/Desktop/BackupB4Hardening/output.txt
echo  "#####################################" >> /root/Desktop/BackupB4Hardening/output.txt
echo  "#####################################"
sleep 2

######Banner#####
echo "Updating the banner in /root/banner file" >> /root/Desktop/BackupB4Hardening/output.txt
cat > /root/banner << EOF
##################################################################
|This system is for the use of authorized users only.            |
|Individuals using this computer system without authority, or in |
|excess of their authority, are subject to having all of their   |
|activities on this system monitored and recorded by system      |
|personnel.                                                      |
|In the course of monitoring individuals improperly using this   |
|system, or in the course of system maintenance, the activities  |
|of authorized users may also be monitored.                      |
|Anyone using this system expressly consents to such monitoring  |
|and is advised that if such monitoring reveals possible         |
|evidence of criminal activity, system personnel may provide the |
|evidence of such monitoring to law enforcement officials.       |
##################################################################
EOF
cat /root/banner >> /root/Desktop/BackupB4Hardening/output.txt
cat /root/banner
sleep 2
#cp -rfp /etc/issue.net /root/Desktop/BackupB4Hardening/issue.net
#cp -rfp /etc/motd /root/Desktop/BackupB4Hardening/motd
#cp -rfp /etc/issue /root/Desktop/BackupB4Hardening/issue

cat /root/banner > /etc/issue.net
echo "Banner for /etc/issue.net"
cat /etc/issue.net
echo "Banner for /etc/issue"
cat /root/banner > /etc/issue
cat /etc/issue
echo "Banner for /etc/motd"
cat /root/banner > /etc/motd
cat /etc/motd
rm -rf /root/banner


echo  "############### Default RRunlevel ###########################"
echo  "############### Default RRunlevel ###########################" >> /root/Desktop/BackupB4Hardening/output.txt
echo  "Change the default Run level to 3"
echo  "Change the default Run level to 3" >> /root/Desktop/BackupB4Hardening/output.txt
sleep 3
#cp -rfp /etc/inittab /root/Desktop/BackupB4Hardening/inittab
#echo -e "cp -rfp /etc/inittab /root/Desktop/BackupB4Hardening/inittab" >> /root/Desktop/BackupB4Hardening/output.txt
echo  "sed -i 's/env DEFAULT_RUNLEVEL=2/env DEFAULT_RUNLEVEL=3/g' /etc/init/rc-sysinit.conf"
echo  "sed -i 's/exec shutdown -r now "Control-Alt-Delete pressed"/#exec shutdown -r now "Control-Alt-Delete pressed"/g' /etc/init/control-alt-delete.conf"
echo  "sed -i 's/env DEFAULT_RUNLEVEL=2/env DEFAULT_RUNLEVEL=3/g' /etc/init/rc-sysinit.conf" >> /root/Desktop/BackupB4Hardening/output.txt
echo  "sed -i 's/exec shutdown -r now "Control-Alt-Delete pressed"/#exec shutdown -r now "Control-Alt-Delete pressed"/g' /etc/init/control-alt-delete.conf" >> /root/Desktop/BackupB4Hardening/output.txt
sed -i 's/env DEFAULT_RUNLEVEL=2/env DEFAULT_RUNLEVEL=3/g' /etc/init/rc-sysinit.conf
sed -i 's/exec shutdown -r now "Control-Alt-Delete pressed"/#exec shutdown -r now "Control-Alt-Delete pressed"/g' /etc/init/control-alt-delete.conf

sleep 2 
runlevel
echo  "Runlevel has been changed to `runlevel `"
echo  "Runlevel has been changed to `runlevel `" >> /root/Desktop/BackupB4Hardening/output.txt

sleep 3
:
echo  "##### Setting Password Expiry Time for users ...#####"
echo  "##### Setting Password Expiry Time for users ...#####" >> /root/Desktop/BackupB4Hardening/output.txt
#cp -rfp /etc/login.defs /root/Desktop/BackupB4Hardening/login.defs
sleep 2
/bin/sed -i 's/99999/45/g' /etc/login.defs
echo  "Maximum number of days a password may be used is set to 45" >> /root/Desktop/BackupB4Hardening/output.txt
echo  "Maximum number of days a password may be used is set to 45"

#/bin/sed -i 's/PASS_MIN_LEN\s5/PASS_MIN_LEN\t8/g' /etc/login.defs
echo  "##### Setting Minimum password length for users ...#####"
echo  "##### Setting Minimum password length for users ...#####" >> /root/Desktop/BackupB4Hardening/output.txt
sed -i 's/sha512/sha512 minlen=8/g' /etc/pam.d/common-password
echo  "Setting Minimum password length 8 in /etc/pam.d/common-password"
echo "############################################" >> /root/Desktop/BackupB4Hardening/output.txt
echo "############################################################"
sleep 2

echo "Configuring SSH service"
echo "Configuring SSH service" >> /root/Desktop/BackupB4Hardening/output.txt
sleep 3

#cp -rfp /etc/ssh/ssh_config /root/Desktop/BackupB4Hardening/ssh_config
#cp -rfp /etc/ssh/sshd_config /root/Desktop/BackupB4Hardening/sshd_config

cp -p /etc/ssh/sshd_config /etc/ssh/org.sshd_config

sed -i 's/PermitRootLogin without-password/PermitRootLogin yes/g' /etc/ssh/sshd_config

sleep 3 

service ssh restart
#service ssh restart  >> /root/Desktop/BackupB4Hardening/output.txt 2>/dev/null


echo 'Banner /etc/issue' >> /etc/ssh/sshd_config

echo "############################################" >> /root/Desktop/BackupB4Hardening/output.txt
echo "############################################"
sleep 2
echo "##########################ADDITIONAL LINES#######################################" >>/etc/sysctl.conf
echo "##########################ADDITIONAL LINES IN /etc/sysctl.conf #######################" >> /root/Desktop/BackupB4Hardening/output.txt
echo "net.ipv4.conf.all.rp_filter = 1
kernel.exec-shield = 1
kernel.randomize_va_space = 2
fs.inotify.max_user_watches = 65536
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.icmp_ignore_bogus_error_responses = 1
net.ipv4.icmp_igNore_bogus_error_messages= 1
net.ipv4.tcp_max_syn_backlog = 4096
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.icmp_echo_igNore_broadcasts=1
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.secure_redirects = 0
net.ipv4.conf.all.secure_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.tcp_syncookies = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.default.accept_source_route = 0
net.ipv4.ip_forward = 0
net.ipv4.ip_local_port_range = 40000 65300
net.ipv4.conf.default.promote_secondaries = 1
net.ipv4.conf.all.promote_secondaries = 1
net.core.rmem_default = 64000000" >> /root/Desktop/BackupB4Hardening/output.txt

echo "net.ipv4.conf.all.rp_filter = 1
kernel.exec-shield = 1
kernel.randomize_va_space = 2
fs.inotify.max_user_watches = 65536
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.icmp_ignore_bogus_error_responses = 1
net.ipv4.icmp_igNore_bogus_error_messages= 1
#echo #net.ipv4.tcp_max_syn_backlog = 4096
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.icmp_echo_igNore_broadcasts=1
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.secure_redirects = 0
net.ipv4.conf.all.secure_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.tcp_syncookies = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.default.accept_source_route = 0
net.ipv4.ip_forward = 0
net.ipv4.ip_local_port_range = 40000 65300
net.ipv4.conf.default.promote_secondaries = 1
net.ipv4.conf.all.promote_secondaries = 1
net.core.rmem_default = 64000000" 

echo "net.ipv4.conf.all.rp_filter = 1" >> /etc/sysctl.conf
echo "kernel.exec-shield = 1" >> /etc/sysctl.conf
echo "kernel.randomize_va_space = 2" >> /etc/sysctl.conf
echo "fs.inotify.max_user_watches = 65536"  >> /etc/sysctl.conf
echo "net.ipv4.conf.all.send_redirects = 0" >> /etc/sysctl.conf
echo "net.ipv4.conf.default.send_redirects = 0" >> /etc/sysctl.conf
echo "net.ipv4.icmp_ignore_bogus_error_responses = 1" >> /etc/sysctl.conf
echo "net.ipv4.icmp_igNore_bogus_error_messages= 1" >> /etc/sysctl.conf
#echo "net.ipv4.tcp_max_syn_backlog = 4096" >> /etc/sysctl.conf
echo "net.ipv4.tcp_max_syn_backlog = 4096" >> /etc/sysctl.conf
echo "net.ipv4.icmp_echo_ignore_broadcasts = 1" >> /etc/sysctl.conf
echo  "net.ipv4.icmp_echo_igNore_broadcasts=1" >> /etc/sysctl.conf
echo "net.ipv4.conf.all.accept_source_route = 0" >> /etc/sysctl.conf
echo "net.ipv4.conf.all.accept_redirects = 0" >> /etc/sysctl.conf
echo "net.ipv4.conf.default.secure_redirects = 0" >> /etc/sysctl.conf
echo "net.ipv4.conf.all.secure_redirects = 0" >> /etc/sysctl.conf
echo "net.ipv4.conf.default.accept_redirects = 0" >> /etc/sysctl.conf
echo "net.ipv4.tcp_syncookies = 1" >> /etc/sysctl.conf
echo "net.ipv4.conf.default.rp_filter = 1" >> /etc/sysctl.conf
echo "net.ipv4.conf.default.accept_source_route = 0" >> /etc/sysctl.conf
echo "net.ipv4.ip_forward = 0" >> /etc/sysctl.conf 
echo "net.ipv4.ip_local_port_range = 40000 65300" >> /etc/sysctl.conf 
echo "net.ipv4.conf.default.promote_secondaries = 1" >> /etc/sysctl.conf
echo "net.ipv4.conf.all.promote_secondaries = 1" >> /etc/sysctl.conf
echo  "net.core.rmem_default = 64000000" >> /etc/sysctl.conf
sleep 3
####################################################################
echo  "############ TCP optimization Add This entries in to /etc/sysctl.conf ############"
echo  "############ TCP optimization Add This entries in to /etc/sysctl.conf ############" >> /root/Desktop/BackupB4Hardening/output.txt
echo "# TCP optimization Add This entries in to /etc/sysctl.conf" >> /root/Desktop/BackupB4Hardening/output.txt
echo "net.core.rmem_default = 64000000
net.core.rmem_max = 64000000
net.core.wmem_default = 32000000
net.core.wmem_max = 32000000
net.ipv4.tcp_timestamps = 0
net.ipv4.tcp_sack = 0"
sleep 2
echo "# TCP optimization
net.core.rmem_default = 64000000
net.core.rmem_max = 64000000 
net.core.wmem_default = 32000000 
net.core.wmem_max = 32000000 
net.ipv4.tcp_timestamps = 0 
net.ipv4.tcp_sack = 0" >>  /root/Desktop/BackupB4Hardening/output.txt
sleep 1
echo "# TCP optimization" >> /etc/sysctl.conf
echo "net.core.rmem_default = 64000000" >> /etc/sysctl.conf
echo "net.core.rmem_max = 64000000" >>  /etc/sysctl.conf
echo "net.core.wmem_default = 32000000" >> /etc/sysctl.conf
echo "net.core.wmem_max = 32000000" >>  /etc/sysctl.conf
echo "net.ipv4.tcp_timestamps = 0" >>  /etc/sysctl.conf
echo "net.ipv4.tcp_sack = 0" >>  /etc/sysctl.conf
sleep 2
echo  "#Parameters recommended for Mellanox/RDMA cards
net.ipv4.tcp_max_orphans = 562144
net.ipv4.tcp_max_tw_buckets = 1440000
net.ipv4.tcp_max_syn_backlog = 2048
net.ipv4.tcp_mem = 100000000    100000000       100000000"

echo "#Parameters recommended for Mellanox/RDMA cards
net.ipv4.tcp_max_orphans = 562144
net.ipv4.tcp_max_tw_buckets = 1440000
net.ipv4.tcp_max_syn_backlog = 2048
net.ipv4.tcp_mem = 100000000    100000000       100000000" >>  /root/Desktop/BackupB4Hardening/output.txt

sleep 2

echo "#Parameters recommended for Mellanox/RDMA cards" >> /etc/sysctl.conf
echo "net.ipv4.tcp_max_orphans = 562144" >> /etc/sysctl.conf
echo "net.ipv4.tcp_max_tw_buckets = 1440000" >> /etc/sysctl.conf
#echo "net.ipv4.tcp_max_syn_backlog = 2048" >> /etc/sysctl.conf
echo "net.ipv4.tcp_mem = 100000000    100000000       100000000" >>  /etc/sysctl.conf


echo "############################################" >> /root/Desktop/BackupB4Hardening/output.txt
echo "############################################"
sleep 3

echo  "Adding Entries in /etc/sysctl.conf"
echo  "Adding Entries in /etc/sysctl.conf" >> /root/Desktop/BackupB4Hardening/output.txt
sleep 1
echo "net.ipv4.tcp_wmem = 100000000   100000000       100000000
net.ipv4.tcp_rmem = 100000000   100000000       100000000
net.core.netdev_max_backlog = 600000
net.core.somaxconn=4096
net.core.optmem_max = 640000000
net.ipv4.tcp_app_win = 31
net.ipv4.tcp_adv_win_scale = 2
net.ipv4.tcp_no_metrics_save = 1
net.ipv4.tcp_moderate_rcvbuf = 1
net.ipv4.udp_wmem_min = 16384
kernel.panic_on_io_nmi = 1
kernel.sysrq = 1
kernel.panic = 10
kernel.panic_on_oops = 1
kernel.unknown_nmi_panic = 1
kernel.panic_on_unrecovered_nmi = 1
vm.pagecache_limit_mb = 4096
vm.pagecache_limit_ignore_dirty = 2
kernel.shmmax = 9223372036854775807
kernel.sem = 1250 256000 100 8192
kernel.shmall = 1152921504606846720
vm.max_map_count=607000000
fs.file-max=20000000
vm.memory_failure_early_kill=1"

echo "net.ipv4.tcp_wmem = 100000000   100000000       100000000
net.ipv4.tcp_rmem = 100000000   100000000       100000000
net.core.netdev_max_backlog = 600000
net.core.somaxconn=4096
net.core.optmem_max = 640000000
net.ipv4.tcp_app_win = 31
net.ipv4.tcp_adv_win_scale = 2
net.ipv4.tcp_no_metrics_save = 1
net.ipv4.tcp_moderate_rcvbuf = 1
net.ipv4.udp_wmem_min = 16384
kernel.panic_on_io_nmi = 1
kernel.sysrq = 1
kernel.panic = 10
kernel.panic_on_oops = 1
kernel.unknown_nmi_panic = 1
kernel.panic_on_unrecovered_nmi = 1
vm.pagecache_limit_mb = 4096
vm.pagecache_limit_ignore_dirty = 2
kernel.shmmax = 9223372036854775807
kernel.sem = 1250 256000 100 8192
kernel.shmall = 1152921504606846720
vm.max_map_count=607000000
fs.file-max=20000000
vm.memory_failure_early_kill=1" >> /root/Desktop/BackupB4Hardening/output.txt

echo "net.ipv4.tcp_wmem = 100000000   100000000       100000000" >> /etc/sysctl.conf
echo "net.ipv4.tcp_rmem = 100000000   100000000       100000000" >> /etc/sysctl.conf
echo "net.core.netdev_max_backlog = 600000"  >> /etc/sysctl.conf
echo "net.core.somaxconn=4096"  >> /etc/sysctl.conf
echo "net.core.optmem_max = 640000000" >> /etc/sysctl.conf
echo "net.ipv4.tcp_app_win = 31" >> /etc/sysctl.conf
echo "net.ipv4.tcp_adv_win_scale = 2" >> /etc/sysctl.conf
echo "net.ipv4.tcp_no_metrics_save = 1" >> /etc/sysctl.conf
echo "net.ipv4.tcp_moderate_rcvbuf = 1" >> /etc/sysctl.conf
echo "net.ipv4.udp_wmem_min = 16384" >> /etc/sysctl.conf
echo "kernel.panic_on_io_nmi = 1" >> /etc/sysctl.conf
echo "kernel.sysrq = 1" >>  /etc/sysctl.conf
echo "kernel.panic = 10" >> /etc/sysctl.conf
echo "kernel.panic_on_oops = 1"  >> /etc/sysctl.conf
echo "kernel.unknown_nmi_panic = 1 " >> /etc/sysctl.conf
echo "kernel.panic_on_unrecovered_nmi = 1"  >> /etc/sysctl.conf
echo "vm.pagecache_limit_mb = 4096" >> /etc/sysctl.conf
echo "vm.pagecache_limit_ignore_dirty = 2" >> /etc/sysctl.conf
echo "kernel.shmmax = 9223372036854775807" >> /etc/sysctl.conf
echo "kernel.sem = 1250 256000 100 8192" >> /etc/sysctl.conf
echo "kernel.shmall = 1152921504606846720" >> /etc/sysctl.conf
echo "vm.max_map_count=607000000" >> /etc/sysctl.conf
echo "fs.file-max=20000000" >> /etc/sysctl.conf
echo "vm.memory_failure_early_kill=1" >> /etc/sysctl.conf

##############################################################
echo "############################################" >> /root/Desktop/BackupB4Hardening/output.txt
echo "############################################"
sleep 3
#cp -rpf /etc/security/limits.conf /root/Desktop/BackupB4Hardening/limits.conf
sleep 2
echo "@sapsys          soft    nofile          32800 >> /etc/security/limits.conf
@sapsys          hard    nofile          32800  >> /etc/security/limits.conf
@sdba            soft    nofile          32800 >> /etc/security/limits.conf
@sdba            hard    nofile          32800 >> /etc/security/limits.conf
@dba             soft    nofile          32800  >> /etc/security/limits.conf
@dba             hard    nofile          32800 >> /etc/security/limits.conf" >> /root/Desktop/BackupB4Hardening/output.txt

echo "@sapsys          soft    nofile          32800" >> /etc/security/limits.conf
echo "@sapsys          hard    nofile         32800"  >> /etc/security/limits.conf
echo "@sdba            soft    nofile          32800" >> /etc/security/limits.conf
echo "@sdba            hard    nofile          32800" >> /etc/security/limits.conf
echo "@dba             soft    nofile          32800"  >> /etc/security/limits.conf
echo "@dba             hard    nofile          32800" >> /etc/security/limits.conf

echo "@sapsys          soft    nofile          32800 >> /etc/security/limits.conf
@sapsys          hard    nofile          32800  >> /etc/security/limits.conf
@sdba            soft    nofile          32800 >> /etc/security/limits.conf
@sdba            hard    nofile          32800 >> /etc/security/limits.conf
@dba             soft    nofile          32800  >> /etc/security/limits.conf
@dba             hard    nofile          32800 >> /etc/security/limits.conf"

##############################################################################################################
#echo -e "Adding Parameters in /etc/sysctl.conf"
#echo -e "Adding Parameters in /etc/sysctl.conf" >> /root/Desktop/BackupB4Hardening/output.txt
#sleep 2
#echo -e "kernel.exec-shield = 1" >> /root/Desktop/BackupB4Hardening/output.txt
#echo -e "kernel.randomize_va_space = 2" >>  /root/Desktop/BackupB4Hardening/output.txt
#/etc/sysctl.conf
#cat << 'EOF' >> /etc/sysctl.conf
#/bin/sysctl -p
# CIS Benchmark Adjustments
#kernel.exec-shield = 1
#kernel.randomize_va_space = 2
#EOF
/sbin/sysctl -p /etc/sysctl.conf

###################################
echo  "#############  rsyslog.conf ###################"
echo  "#############rsyslog.conf ###################" >> /root/Desktop/BackupB4Hardening/output.txt
sleep 2
#cp -rfp /etc/rsyslog.conf /root/Desktop/BackupB4Hardening/rsyslog.conf
/bin/ls -l /root/Desktop/BackupB4Hardening/rsyslog.conf >> /root/Desktop/BackupB4Hardening/output.txt

#echo -e "*.=info;*.=notice;*.=warn;\\
#auth,authpriv.none;\\
#cron,daemon.none;\\
#mail,news.none          -/var/log/messages" >> /etc/rsyslog.d/50-default.conf

#sleep 5 

#service rsyslog restart 

#echo "# The authpriv file has restricted access." >> /etc/rsyslog.conf
echo "auth.*,user.*             /var/log/messages" >> /etc/rsyslog.conf
sleep 2


echo  "######### pam.d/su ############################" >> /root/Desktop/BackupB4Hardening/output.txt
sleep 2
echo  "auth       required   pam_wheel.so.*use_uid" >>  /etc/pam.d/su


#cp -rfp /etc/pam.d/su  /root/Desktop/BackupB4Hardening/su 
#/bin/sed -r 's/^#(.*required\s+pam_wheel\.so use_uid.*)/\1/' /etc/pam.d/su > /etc/pam.d/su1
#rm -rf /etc/pam.d/su
#mv /etc/pam.d/su1 /etc/pam.d/su

#echo -e "auth required pam_wheel.so use_uid Add This to /etc/pam.d/su" >> /root/Desktop/BackupB4Hardening/output.txt
#echo "auth required pam_wheel.so use_uid" >> /etc/pam.d/su
echo "############################################" >> /root/Desktop/BackupB4Hardening/output.txt
echo "############################################"
sleep 3
echo "############################################" >> /root/Desktop/BackupB4Hardening/output.txt
echo "############################################################"
sleep 2

echo -e "####### Confirm Permissions On System Log files ########"
echo -e "####### Confirm Permissions On System Log files ########" >> /root/Desktop/BackupB4Hardening/output.txt
/bin/chmod 0751 /var/log
ls -l  /var/log
ls -l  /var/log >> /root/Desktop/BackupB4Hardening/output.txt
echo  "#####################################"
echo  "#####################################" >> /root/Desktop/BackupB4Hardening/output.txt
sleep 2
#echo "###########################################################################################
###########################Services Should be on ##########################################"
#echo "###########################################################################################
###########################Services Should be on ##########################################">> /root/Desktop/BackupB4Hardening/output.txt
sleep 2

#echo "#sysv-rc-conf --level 0123456 acpid on
#sysv-rc-conf --level 0123456 anacron on
#sysv-rc-conf --level 0123456 lvm2-monitor on
#sysv-rc-conf --level 0123456  messagebus on
#sysv-rc-conf --level 0123456  network on
#sysv-rc-conf --level 0123456  readahead_early on
#sysv-rc-conf --level 0123456 readahead_later on
#sysv-rc-conf --level 0123456 syslog on
#sysv-rc-conf --level 0123456 rsyslog on
#sysv-rc-conf --level 0123456 sshd on
#sysv-rc-conf --level 0123456 auditd on
#sysv-rc-conf --level 0123456 crond on
#sysv-rc-conf --level 0123456 ntpd on
#sysv-rc-conf --level 0123456 ntpdate on
#sysv-rc-conf --level 0123456 sysstat on" 
sleep 4
#echo "#sysv-rc-conf --level 0123456 acpid on
#sysv-rc-conf --level 0123456 anacron on
#sysv-rc-conf --level 0123456 lvm2-monitor on
#sysv-rc-conf --level 0123456  messagebus on
#sysv-rc-conf --level 0123456  network on
#sysv-rc-conf --level 0123456  readahead_early on
#sysv-rc-conf --level 0123456 readahead_later on
#sysv-rc-conf --level 0123456 syslog on
#sysv-rc-conf --level 0123456 rsyslog on
#sysv-rc-conf --level 0123456 sshd on
#sysv-rc-conf --level 0123456 auditd on
#sysv-rc-conf --level 0123456 crond on
#sysv-rc-conf --level 0123456 ntpd on
#sysv-rc-conf --level 0123456 ntpdate on
#sysv-rc-conf --level 0123456 sysstat on" >> /root/Desktop/BackupB4Hardening/output.txt

##sysv-rc-conf --level 0123456 acpid on
##sysv-rc-conf --level 0123456 anacron on
##sysv-rc-conf --level 0123456 lvm2-monitor on
##sysv-rc-conf --level 0123456  messagebus on
##sysv-rc-conf --level 0123456  network on
##sysv-rc-conf --level 0123456  readahead_early on
##sysv-rc-conf --level 0123456 readahead_later on
##sysv-rc-conf --level 0123456 syslog on
##sysv-rc-conf --level 0123456 rsyslog on
##sysv-rc-conf --level 0123456 sshd on
##sysv-rc-conf --level 0123456 auditd on
##sysv-rc-conf --level 0123456 crond on
##sysv-rc-conf --level 0123456 ntpd on
##sysv-rc-conf --level 0123456 ntpdate on
##sysv-rc-conf --level 0123456 sysstat on

echo "############################################" >> /root/Desktop/BackupB4Hardening/output.txt
echo "############################################"
sleep 3
touch /etc/cron.allow
chmod 0400 /etc/cron.allow

#mkdir /etc/postfix/
#touch /etc/postfix/main.cf
echo  "########################### Modify owner and group ###############"
echo  "########################### Modify owner and group ###############" >> /root/Desktop/BackupB4Hardening/output.txt

echo -e "chown root:root /boot/grub/grub.conf
chown root:root /etc/cron.d
chown root:root /etc/cron.hourly
chown root:root /etc/cron.daily 
chown root:root /etc/cron.weekly 
chown root:root /etc/cron.monthly 
chown root:root /etc/ssh/sshd_config
chown root:root /etc/rsyslog.conf
chown root:root /etc/motd
chown root:root /etc/issue
chown root:root /etc/issue.net
chown root:root /etc/passwd
chown root:root /etc/shadow
chown root:root /etc/gshadow
chown root:root /etc/group
chown root:root /var/log/btmp
chown root:root /var/log/wtmp
chown root:root /var/log/lastlog
chown root:root /etc/cron.allow"
sleep 3
echo "chown root:root /boot/grub/grub.conf
chown root:root /etc/cron.d
chown root:root /etc/cron.hourly
chown root:root /etc/cron.daily 
chown root:root /etc/cron.weekly 
chown root:root /etc/cron.monthly 
chown root:root /etc/ssh/sshd_config
chown root:root /etc/rsyslog.conf
chown root:root /etc/motd
chown root:root /etc/issue
chown root:root /etc/issue.net
chown root:root /etc/passwd
chown root:root /etc/shadow
chown root:root /etc/gshadow
chown root:root /etc/group
chown root:root /var/log/btmp
chown root:root /var/log/wtmp
chown root:root /var/log/lastlog
chown root:root /var/log/messages
chown root:root /etc/cron.allow" >> /root/Desktop/BackupB4Hardening/output.txt

chown root:root /etc/cron.d
chown root:root /etc/cron.hourly
chown root:root /etc/cron.daily 
chown root:root /etc/cron.weekly 
chown root:root /etc/cron.monthly 
chown root:root /etc/ssh/sshd_config
chown root:root /etc/rsyslog.conf
chown root:root /etc/motd
chown root:root /etc/issue
chown root:root /etc/issue.net
chown root:root /etc/passwd
chown root:root /etc/shadow
chown root:root /etc/gshadow
chown root:root /etc/group
chown root:root /var/log/btmp
chown root:root /var/log/wtmp
chown root:root /var/log/lastlog

echo  "############### Change The Permission Of Follwing Files ############"
echo  "############### Change The Permission Of Follwing Files ############" >> /root/Desktop/BackupB4Hardening/output.txt

echo "chmod 0600 /etc/cron.d
chmod 0751 /var/log
chmod og-rwx /etc/cron.hourly
chmod og-rwx /etc/cron.daily
chmod og-rwx /etc/cron.weekly
chmod og-rwx /etc/cron.monthly
chmod og-rwx /etc/cron.allow
chmod 0600 /etc/ssh/sshd_config
chmod 0644 /etc/motd
chmod 0644 /etc/issue
chmod 0644 /etc/issue.net
chmod 0400 /etc/shadow
chmod 0644 /etc/group
chmod 0444 /etc/passwd
chmod 0400 /etc/gshadow
chmod 0644 /var/log/btmp
chmod 0600 /var/log/wtmp
chmod 0644 /var/log/lastlog
chmod 0644 /etc/crontab
chmod 700 /etc/rsyslog.conf
chmod 0644 /etc/sysctl.conf
chmod 750 /etc/pam.d
chmod 644 /etc/hosts.allow
chmod 644 /etc/hosts.deny
chmod 0644 /var/spool/cron
chmod 0600 /etc/securetty"


echo  "chmod 0600 /etc/cron.d
chmod 0751 /var/log
chmod og-rwx /etc/cron.hourly
chmod og-rwx /etc/cron.daily
chmod og-rwx /etc/cron.weekly
chmod og-rwx /etc/cron.monthly
chmod og-rwx /etc/cron.allow
chmod 0600 /etc/ssh/sshd_config
chmod 0644 /etc/motd
chmod 0644 /etc/issue
chmod 0644 /etc/issue.net
chmod 0400 /etc/shadow
chmod 0644 /etc/group
chmod 0444 /etc/passwd
chmod 0400 /etc/gshadow
chmod 0644 /var/log/btmp
chmod 0600 /var/log/wtmp
chmod 0644 /var/log/lastlog
chmod 0644 /etc/crontab
chmod 0644 /etc/inittab
chmod 700 /etc/rsyslog.conf
chmod 0644 /etc/sysctl.conf
chmod 750 /etc/pam.d
chmod 644 /etc/hosts.allow
chmod 644 /etc/hosts.deny
chmod 0644 /var/spool/cron
chmod 0600 /etc/securetty" >> /root/Desktop/BackupB4Hardening/output.txt

chmod 0600 /etc/cron.d
chmod 0751 /var/log
chmod og-rwx /etc/cron.hourly
chmod og-rwx /etc/cron.daily
chmod og-rwx /etc/cron.weekly
chmod og-rwx /etc/cron.monthly
chmod og-rwx /etc/cron.allow
chmod 0600 /etc/ssh/sshd_config
chmod 0644 /etc/motd
chmod 0644 /etc/issue
chmod 0644 /etc/issue.net
chmod 0400 /etc/shadow
chmod 0644 /etc/group
chmod 0444 /etc/passwd
chmod 0400 /etc/gshadow
chmod 0644 /var/log/btmp
chmod 0644 /var/log/wtmp
chmod 0644 /var/log/lastlog
chmod 0644 /etc/crontab
chmod 700 /etc/rsyslog.conf
chmod 0644 /etc/sysctl.conf
chmod 750 /etc/pam.d
chmod 644 /etc/hosts.allow
chmod 644 /etc/hosts.deny
chmod 0644 /var/spool/cron
chmod 0600 /etc/securetty

touch /etc/cron.allow
chmod 0400 /etc/cron.allow
echo  "########################### Modify owner and group ###############"
echo  "########################### Modify owner and group ###############" >> /root/Desktop/BackupB4Hardening/output.txt

echo  "chown root:root /boot/grub/grub.conf
chown root:root /etc/cron.d
chown root:root /etc/cron.hourly
chown root:root /etc/cron.daily 
chown root:root /etc/cron.weekly 
chown root:root /etc/cron.monthly 
chown root:root /etc/ssh/sshd_config
chown root:root /etc/rsyslog.conf
chown root:root /etc/motd
chown root:root /etc/issue
chown root:root /etc/issue.net
chown root:root /etc/passwd
chown root:root /etc/shadow
chown root:root /etc/gshadow
chown root:root /etc/group
chown root:root /var/log/btmp
chown root:root /var/log/wtmp
chown root:root /var/log/lastlog
chown root:root /etc/cron.allow"
sleep 3
echo "chown root:root /etc/cron.d
chown root:root /etc/cron.hourly
chown root:root /etc/cron.daily 
chown root:root /etc/cron.weekly 
chown root:root /etc/cron.monthly 
chown root:root /etc/ssh/sshd_config
chown root:root /etc/rsyslog.conf
chown root:root /etc/motd
chown root:root /etc/issue
chown root:root /etc/issue.net
chown root:root /etc/passwd
chown root:root /etc/shadow
chown root:root /etc/gshadow
chown root:root /etc/group
chown root:root /var/log/btmp
chown root:root /var/log/wtmp
chown root:root /var/log/lastlog
chown root:root /etc/cron.allow" >> /root/Desktop/BackupB4Hardening/output.txt

chown root:root /etc/cron.d
chown root:root /etc/cron.hourly
chown root:root /etc/cron.daily 
chown root:root /etc/cron.weekly 
chown root:root /etc/cron.monthly 
chown root:root /etc/ssh/sshd_config
chown root:root /etc/rsyslog.conf
chown root:root /etc/motd
chown root:root /etc/issue
chown root:root /etc/issue.net
chown root:root /etc/passwd
chown root:root /etc/shadow
chown root:root /etc/gshadow
chown root:root /etc/group
chown root:root /var/log/btmp
chown root:root /var/log/wtmp
chown root:root /var/log/lastlog

echo  "############### Change The Permission Of Follwing Files ############"
echo  "############### Change The Permission Of Follwing Files ############" >> /root/Desktop/BackupB4Hardening/output.txt

echo "chmod 0600 /etc/cron.d
chmod 0751 /var/log
chmod og-rwx /etc/cron.hourly
chmod og-rwx /etc/cron.daily
chmod og-rwx /etc/cron.weekly
chmod og-rwx /etc/cron.monthly
chmod og-rwx /etc/cron.allow
chmod 0600 /etc/ssh/sshd_config
chmod 0644 /etc/motd
chmod 0644 /etc/issue
chmod 0644 /etc/issue.net
chmod 0400 /etc/shadow
chmod 0644 /etc/group
chmod 0444 /etc/passwd
chmod 0400 /etc/gshadow
chmod 0644 /var/log/btmp
chmod 0644 /var/log/wtmp
chmod 0622 /var/log/lastlog
chmod 0600 /var/log/messages
chmod 0600 /var/log/secure
chmod 0644 /etc/crontab
chmod 700 /etc/rsyslog.conf
chmod 0644 /etc/sysctl.conf
chmod 750 /etc/pam.d
chmod 644 /etc/hosts.allow
chmod 644 /etc/hosts.deny
chmod 0644 /var/spool/cron
chmod 0600 /etc/securetty"


echo -e "chmod 0600 /etc/cron.d
chmod 0751 /var/log
chmod og-rwx /etc/cron.hourly
chmod og-rwx /etc/cron.daily
chmod og-rwx /etc/cron.weekly
chmod og-rwx /etc/cron.monthly
chmod og-rwx /etc/cron.allow
chmod 0600 /etc/ssh/sshd_config
chmod 0644 /etc/motd
chmod 0644 /etc/issue
chmod 0644 /etc/issue.net
chmod 0400 /etc/shadow
chmod 0644 /etc/group
chmod 0444 /etc/passwd
chmod 0400 /etc/gshadow
chmod 0644 /var/log/btmp
chmod 0644 /var/log/wtmp
chmod 0622 /var/log/lastlog
chmod 0600 /var/log/messages
chmod 0600 /var/log/secure
chmod 0644 /etc/crontab
chmod 0644 /etc/inittab
chmod 700 /etc/rsyslog.conf
chmod 0644 /etc/sysctl.conf
chmod 750 /etc/pam.d
chmod 644 /etc/hosts.allow
chmod 644 /etc/hosts.deny
chmod 0644 /var/spool/cron
chmod 0600 /etc/securetty" >> /root/Desktop/BackupB4Hardening/output.txt

chmod 0600 /etc/cron.d
chmod 0751 /var/log
chmod og-rwx /etc/cron.hourly
chmod og-rwx /etc/cron.daily
chmod og-rwx /etc/cron.weekly
chmod og-rwx /etc/cron.monthly
chmod og-rwx /etc/cron.allow
chmod 0600 /etc/ssh/sshd_config
chmod 0644 /etc/motd
chmod 0644 /etc/issue
chmod 0644 /etc/issue.net
chmod 0400 /etc/shadow
chmod 0644 /etc/group
chmod 0444 /etc/passwd
chmod 0400 /etc/gshadow
chmod 0644 /var/log/btmp
chmod 0644 /var/log/wtmp
chmod 0622 /var/log/lastlog
chmod 0600 /var/log/messages
chmod 0600 /var/log/secure
chmod 0644 /etc/crontab
chmod 700 /etc/rsyslog.conf
chmod 0644 /etc/sysctl.conf
chmod 750 /etc/pam.d
chmod 644 /etc/hosts.allow
chmod 644 /etc/hosts.deny
chmod 0644 /var/spool/cron
chmod 0600 /etc/securetty


echo  "########################### configure apt-get repo   ###############"
echo  "########################### configure apt-get repo    ###############" >> /root/Desktop/BackupB4Hardening/output.txt

/bin/cp -rp /etc/apt/sources.list /etc/apt/org.sources.list

printf '%s\n%s\n%s\n' 'deb http://10.128.96.206/ubuntu trusty universe' 'deb http://10.128.96.206/ubuntu trusty main restricted' 'deb http://10.128.96.206/ubuntu trusty-updates main restricted' > /etc/apt/sources.list


/usr/bin/apt-get update


echo  "####################################"
echo  "####################################" >> /root/Desktop/BackupB4Hardening/output.txt


echo  "########################### Install ntp and sysstat   ###############"
echo  "########################### Install ntp and sysstat   ###############" >> /root/Desktop/BackupB4Hardening/output.txt

/usr/bin/apt-get install ntp

/usr/bin/apt-get install sysstat

sed -i 's/ENABLED="false"/ENABLED="true"/g' /etc/default/sysstat
/usr/sbin/service sysstat status


echo  "########################### install aide    ###############"
echo  "########################### install aide    ###############" >> /root/Desktop/BackupB4Hardening/output.txt

/usr/bin/apt-get install aide


echo -e "New points added"

awk -F: '($3 == 0) { print "UID 0 Accounts are Below. Please do block if its not neccessary\n" $1 }' /etc/passwd

echo -e "Crontab allow deny setting"

touch /etc/at.allow
chmod 0400 /etc/at.allow
rm -rf /etc/cron.deny
rm -rf /etc/at.deny


echo -e "Disable unwanted Services"

for i in rhnsd finger rstatd systat xinetd  telnet rsh rexecd rlogind ypbind tftp avahi  abrtd atd ntpdate  oddjobd  qpidd  rdisc  netconsole  rsync vsftpd autofs; do systemctl disable $i ; systemctl stop $i ;done

echo -e "sshd_config settings"

echo -e "ClientAliveCountMax 0" >> /etc/ssh/sshd_config
echo -e "IgnoreRhosts yes" >> /etc/ssh/sshd_config
echo -e "HostbasedAuthentication no" >> /etc/ssh/sshd_config
echo -e "Ciphers aes128-ctr,aes192-ctr,aes256-ctr" >> /etc/ssh/sshd_config
echo -e "ClientAliveInterval 300" >> /etc/ssh/sshd_config
echo -e "LogLevel INFO" >> /etc/ssh/sshd_config

#sed -i 's/^PermitRootLogin/#PermitRootLogin/g' /etc/ssh/sshd_config
#echo -e 'PermitRootLogin no' >> /etc/ssh/sshd_config

sed -i 's/^Protocol/#Protocol/g' /etc/ssh/sshd_config
echo -e 'Protocol 2' >> /etc/ssh/sshd_config
/etc/init.d/sshd restart

chown syslog:syslog /var/log/auth.log
chmod 0640 /var/log/auth.log

chown root:root /var/log

sed -i 's/create 06/#create 06/g' /etc/logrotate.conf
sed -i '/create/a create 0644 root utmp' /etc/logrotate.conf

echo -e "Shutdown the X process"
pkill X11

echo -e "initdefault runlevel to boot in to multiuser mode"
sed -i 's/id:5:initdefault:/id:3:initdefault:/g' /etc/inittab

echo -e "Remove any XDM, KDM, or GDM startup scripts from system run directory"
cd /etc/rc3.d;rm S*gdm;rm S*kdm;rm S*xdm

service ssh restart

echo  "###########################Hardening complete ###############"
echo  "########################### Hardening complete ###############" >> /root/Desktop/BackupB4Hardening/output.txt

echo "nameserver 10.21.35.75
nameserver 10.21.35.76" >> /etc/resolv.conf

echo "time.ril.com" >> /etc/ntp.com

service ntp restart
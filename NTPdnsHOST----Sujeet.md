x541uv go638t    h6n0cx155833246   A171236223  case ID
To check server status
To check server Internet status
To check Filesystem space and copy password.
To configure IP, HOST and resolve putty issue.
to troubleshoot kernel panic issue.
-------------+++++++++++++---------
 dmidecode -s system-serial-number
su - orasm5, xauth list, xclock,  echo $DISPLAY, export DISPLAY=localhost:10.0
after user login:
chmod 755 .Xauthority
xauth add SRDCB2104DSSMS/unix:11 MIT-MAGIC-COOKIE-1 72ee5c8ddd86f60ba8418b66332e7409

==========================================
biosdevname=1  for physical server installation
Edit file /etc/default/grub
GRUB_CMDLINE_LINUX=" crashkernel=auto net.ifnames=0 biosdevname=0 rhgb quiet"
grub2-mkconfig -o /boot/grub2/grub.cfg    after success reboot server

4377485656802949    05/22  39021212   HELP 5676791  REG MOB  shubhyatra@irctc.co.in loyalti number..4 u.p.
############## NTP DNS ..############################ 33333360279  feedback@sbicard.com  sub:card no...

HYDerabad DNS Server :
shdrd002.in.ril.com [10.66.226.177]
shdrd001.in.ril.com [10.66.226.176]

cp -p /etc/resolv.conf /etc/resolv.conf-BKP
echo "nameserver 10.66.226.176
nameserver 10.66.226.177" > /etc/resolv.conf
cat /etc/resolv.conf

cp -pv /etc/ntp.conf /etc/ntp.conf.BKP
echo "server  time.ril.com" >> /etc/ntp.conf
cat /etc/ntp.conf
chkconfig ntpd on
/etc/init.d/ntpd restart
ntpq -p

cp -pv /etc/resolv.conf /etc/resolv.conf.BKP
cat /etc/resolv.conf
echo "nameserver 10.66.15.201
nameserver 10.66.9.204" > /etc/resolv.conf
cat /etc/resolv.conf

sed -e "s/^server/#server/g" /etc/ntp.conf > test ; cat test > /etc/ntp.conf
rm -rf test
cp -pv /etc/ntp.conf /etc/ntp.conf.BKP
echo "server idc1ntp.idc.ril.com
server idc1ntp1.idc.ril.com
server  time.ril.com" >> /etc/ntp.conf
cat /etc/ntp.conf
chkconfig ntpd on
/etc/init.d/ntpd restart
ntpq -p
for cent & : systemctl enable ntpd.service; systemctl start ntpd.service

 date --set "16 Jun 2017 14:04 IST"
 dpkg-reconfigure tzdata  
 sudo timedatectl set-timezone Australia/Melbourne

################ Ubuntu 16.4 repo ######################
cp -p /etc/apt/sources.list /etc/apt/sources.list.orig
echo "deb [arch=amd64] http://10.128.96.206/ubuntu xenial main restricted universe multiverse
deb [arch=amd64] http://10.128.96.206/ubuntu xenial-security main restricted universe multiverse
deb [arch=amd64] http://10.128.96.206/ubuntu xenial-updates main restricted universe multiverse" > /etc/apt/sources.list 

########### Centos  Repo ########
http://10.128.21.250/repo/centos6.8repo
http://10.128.21.250/repo/centos5repo/
http://10.128.21.250/repo/centos5repo_32/
http://10.128.21.250/repo/centos7repo/

yum update --downloaddir=/yum  (Download in different dir)
-------------------------------
installonly_limit=5
exclude=kernel* redhat-release* php* mysql* httpd*

########### VM Tool  Installation ######
mount /dev/cdrom /mnt/
cd /mnt/
cp -p VMwareTools-* /opt/
cd /opt/
umount /mnt/
ls
tar -zxvf VMwareTools-*
cd vmware-tools-distrib/
./vmware-install.pl

########################## REPOSITORY ###################################
10.128.96.95  RHEL6 REPO2
10.128.96.90  RHEL6 REPO (INTERNET FACING)
10.128.96.206 Ubuntu Repo Server
###############################################

Main Repo server : 10.128.96.90  for RHEL 6
/usr/bin/reposync -n -p /var/www/html/repo/
/usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/* root@10.128.96.91:/var/www/html/repo/
/usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/* root@10.128.96.95:/var/www/html/repo/
crontab -l  (take only needed)
5 23 4 */2 * /usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/rhel-6-server-rpms/Packages/* root@10.128.96.91:/var/www/html/repo/rhel-6-server-rpms/ &
5 2 4 */2 * /usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/
-6-server-rpms/Packages/* root@10.128.96.95:/var/www/html/repo/rhel-6-server-rpms/ &
execute command on main server 10.128.96.90: 
/usr/bin/reposync -n -p /var/www/html/repo/   run on 10.128.96.90 for repo update
rsync -avzhe ssh --progress /var/www/html/repo root@10.128.96.91:/var/www/html/repo/
then run below command on server : 10.128.96.91
/usr/bin/createrepo --database /var/www/html/repo/
/usr/bin/createrepo --update /var/www/html/repo
-------------------===============-------------------

wget -N http://vault.centos.org/5.11/os/x86_64/CentOS/*
wget -N ftp://vault.centos.org/5.11/os/x86_64/CentOS/*
wget -N http://mirror.centos.org/centos/6.9/os/x86_64/Packages/*
wget -c -N http://mirror.centos.org/centos/7.4.1708/os/x86_64/Packages/*
wget -c -N http://mirror.centos.org/centos/7.4.1708/os/x86_64/Packages/*.rpm
wget -c -N http://mirror.centos.org/centos/7.4.1708/updates/x86_64/Packages/

createrepo --database /var/www/html/repo/centos5.11repo && createrepo --database /var/www/html/repo/centos6.9repo && createrepo --database /var/www/html/repo/centos6.9-updatesrepo

----------- New Update --------------
rsync /var/www/html/repo/centos6.9repo/ 10.128.21.250:/var/www/html/repo/centos6.9repo/
rsync -azvh  10.128.21.250:/var/www/html/repo/centos6.9repo/ /var/www/html/repo/centos6.9repo/
rsync -azvh  10.128.21.250:/var/www/html/repo/centos6.9-updatesrepo/ /var/www/html/repo/centos6.9-updatesrepo/
createrepo --database /var/www/html/repo/centos6.9repo/ && createrepo --database /var/www/html/repo/centos6.9-updatesrepo/
createrepo --database /var/www/html/repo/centos7.4.1708repo/ && createrepo --database /var/www/html/repo/centos7.4.1708-updatesrepo/

--------------------------------------------------------------
createrepo --database /var/www/html/RHEL7REPO/rhel-7-server-rpms/
systemctl restart httpd.service

wget -N --directory-prefix=/var/centos/mirror.centos.org/centos/6.9/os/x86_64/Packages/ http://mirror.centos.org/centos/6.9/os/x86_64/Packages/
wget -N --directory-prefix=/var/centos/mirror.centos.org/centos/6.9/updates/x86_64/Packages/ http://mirror.centos.org/centos/6.9/updates/x86_64/Packages/
createrepo --database /var/centos/mirror.centos.org/centos/6.9/os/x86_64/Packages/
createrepo --database /var/centos/mirror.centos.org/centos/6.9/updates/x86_64/Packages/

*****************************************************************
createrepo --update /var/www/html/RHEL7REPO/rhel-7-server-rpms/   can be
wget -r --directory-prefix=/var/centos/mirror.centos.org/centos/7.4.1708/os/x86_64 http://mirror.centos.org/centos/7.4.1708/os/x86_64/Packages
wget -r --directory-prefix=/var/centos/mirror.centos.org/centos/7.4.1708/updates/x86_64 http://mirror.centos.org/centos/7.4.1708/updates/x86_64/Packages
createrepo --database /var/centos/mirror.centos.org/centos/7.4.1708/os/x86_64/mirror.centos.org/centos/7.4.1708/os/x86_64/Packages
createrepo --database /var/centos/mirror.centos.org/centos/7.4.1708/updates/x86_64/mirror.centos.org/centos/7.4.1708/updates/x86_64/Packages

===================================================================

/usr/bin/reposync -n -p /var/www/html/RHEL7REPO/rhel-7-server-rpms
createrepo --update  /var/www/html/RHEL7REPO/rhel-7-server-rpms

--------------------------------------------------------
scp -r root@10.128.96.90:/var/www/html/repo/*  /var/www/html/repo 
on 10.128.96.95  /usr/bin/createrepo -v --update /var/www/html/repo 

##################################################

mkdir /yumfilesBKP
mv /etc/yum.repos.d/* /yumfilesBKP/
echo "[client]
name="Local Repository"
#baseurl=http://sidclinrepo06.ril.com/repo
#baseurl=http://10.128.96.93/rhelupdate5
#baseurl=http://10.128.96.94/rhelupdate5
#baseurl=http://sidclinrepo05.ril.com/rhelupdate5
baseurl=http://10.128.96.91/repo
#baseurl=http://10.128.96.95/repo
gpgcheck=0
enabled=1" >> /etc/yum.repos.d/client.repo
yum repolist
yum clean all
yum update -x kernel* y
yum update -x kernel* -x irqbalance*
---------------
yum install createrepo --setopt=protected_multilib=false
package-cleanup --dupes list duplicate packages
package-cleanup --cleandupes if multilib issue is there	`
################## Centos Repos ###############

mkdir /yumfilesBKP
mv /etc/yum.repos.d/* /yumfilesBKP/
echo "[client]
name="Local Repository"
baseurl=http://10.128.21.250/repo/centos6.9repo
#baseurl=http://10.128.21.250/repo/centos6.9-updatesrepo
gpgcheck=0
enabled=1" > /etc/yum.repos.d/client.repo
yum repolist
yum clean all
----------------

#$#$################ RHEL 7 ***###$$$$$$$########
sed -i 's/enforcing/disabled/g' /etc/selinux/config
cp -pv /etc/resolv.conf /etc/resolv.conf.BKP
cat /etc/resolv.conf
echo "nameserver 10.66.15.201 
nameserver 10.66.9.204" > /etc/resolv.conf
mkdir /yumfilesBKP
mv /etc/yum.repos.d/* /yumfilesBKP/
echo "[client]
name="Local Repository"
#baseurl=http://10.128.96.233/RHEL7REPO/rhel-7-server-rpms/
#baseurl=http://10.131.30.141/RHEL7REPO/rhel-7-server-rpms/
baseurl=http://10.131.30.140/RHEL7REPO/rhel-7-server-rpms/
gpgcheck=0
enabled=1" > /etc/yum.repos.d/client.repo
yum repolist
yum clean all
******************************************

############ CentOS 7 Repo ###########
mkdir /yumfilesBKP
mv /etc/yum.repos.d/* /yumfilesBKP/
echo "[client]
name="Local Repository"
#baseurl=http://10.128.21.250/repo/centos7.3.1611repo/
#baseurl=http://10.128.21.250/repo/centos7.3.1611-updatesrepo/ 
#baseurl=http://10.128.21.250/repo/centos7.4.1708repo/
baseurl=http://10.128.21.250/repo/centos7.4.1708-updatesrepo/
gpgcheck=0
enabled=1" > /etc/yum.repos.d/client.repo
yum repolist
yum clean all

====================================
rsync  port number =873;  scp Port Number= 3820; SNMP=161
************************************************************
for i in `ll | awk -F' ' '{print$9}'` ; do rpm -Uvh $i --nodeps; done 
By Aj: rpm -ivh * --nodeps

rpm -Uvh * --nodeps

for i in `ll | awk -F' ' '{print$9}'` ; do rpm -ivh $i  --nodeps ; done

for i in `ll | awk -F' ' '{print$9}'` ; do rpm -Uvh $i  --nodeps ; done

yum update -x kernel* --setopt=protected_multilib=false

######################## After Cloning do it##################

Jamanager Vcenter:SJDCVMWVC1.in.ril.com-10.21.34.11 
(login Server-10.128.27.204 sidc2008sps)
raccess.ril.com
https://sidc2008sps.in.ril.com/RDWeb/Pages/en-US/login.aspx?ReturnUrl=default.aspx
====================

Jamnagar Datacenter

DNS:-  10.4.53.31   10.4.53.32  10.4.53.33

###############################################

/etc/udev/rules.d/70-persistent-net  Hash Tag old line(eth0)

vim ifcfg-eth0

DEVICE=eth1
TYPE=Ethernet
UUID=4ed75e60-c6ed-43a2-ba3e-7ccf67104529
ONBOOT=yes
NM_CONTROLLED=yes
BOOTPROTO=none
#HWADDR=00:50:56:98:61:67
IPADDR=10.131.71.45
GATEWAY=10.131.71.1
DEFROUTE=yes
IPV4_FAILURE_FATAL=yes
IPV6INIT=no
NAME="System eth1"
NETMASK=255.255.255.0
USERCTL=no
PEERDNS=yes

10.128.96.91    sidclinrepo06.ril.com   sidclinrepo06

Yum server  IP: 10.128.21.250   for CentOS

=========++++++++++++++++++++===========
	RHEL  7 settings
more /etc/sysconfig/network-scripts/ifcfg-eth0
TYPE=Ethernet
BOOTPROTO=none
DEVICE=eth0
ONBOOT=yes
IPADDR=10.128.97.67
NETMASK=255.255.255.0
GATEWAY=10.128.97.1

#######################################
chkconfig iptables off
chkconfig ip6tables off
chkconfig NetworkManager off
vim /etc/sysconfig/selinux
vim /etc/sysconfig/network
systemctl status firewalld
systemctl status NetworkManager
=================================
RHEL 7 after update make default kernel version
uname -sr ; vim /etc/default/grub ; 
grub2-mkconfig -o /boot/grub2/grub.cfg ; reboot' uname -a


#############################################
BAckup IP on RHEL 6.8 (Data IP 10.129.22.34)
DEVICE=eth1
TYPE=Ethernet
ONBOOT=yes
NM_CONTROLLED=yes
BOOTPROTO=none
HWADDR=00:50:56:98:1b:9f
IPADDR=10.129.100.251
NETMASK=255.255.254.0
USERCTL=no
-------------------
/sbin/route add -net 10.131.99.0 netmask 255.255.255.224  gw 10.129.100.1
/sbin/route add -net 10.128.99.0 netmask 255.255.255.224 gw 10.131.116.1
vim /etc/rc.local
##############################

root root@123----> linux-vm-phy both for VA
idcadm -------> linux_phy

credential create 
#########################################

**VMware TOOl***************
mount -t ext3 /dev/hdb1 /u01
mount /dev/cdrom /mnt
cd /mnt
cp VMwareTools-9.4.12-12124.tar.gz /tmp
cd /tmp
tar -zxvf VMwareTools-9.4.12-12124.tar.gz
cd vmware-tools-distrib/
./vmware-install.pl
remove vmeare tool from /tmp
cd /tmp
rm VMwareTools-9.4.12-12124.tar.gz
rm -rf vmware-tools-distrib/ 

############ HIPS Installation Steps###########

cd /tmp/
./agent64-linux-rhel6.bin
Do you agree to the License terms (yes or no)? : Yes
Enter the Primary Management Server hostname or IP address [127.0.0.1]: SIDCHIPS01.ril.com
Use "SIDCHIPS01.ril.com" as the Primary Management Server hostname (Yes/No)? [Yes]: yes
Enter Path to Management Server Certificate [/tmp/agent-cert.ssl]: /tmp/agent-cert.ssl
Enter Agent Name [sidcpimpspm2]: 10.131.36.22 (Client Server IP)
ENTER to continue, or 'q' to quit the installation (1-20,q): 4
Use 'c' to clear current list, <ENTER> to keep current list [keep]: SIDCHIPS02.ril.com

then press enter again to installation
the restart

############################
FIRST SAVE IP ADDRESS OF PERTICULAR IN WHICH WE R INSTALLING HIPS
ip r
cd /tmp/

chmod 777 agent64-linux-rhel6.bin
./agent64-linux-rhel6.bin

yes
   
SIDCHIPS01.ril.com   paste IP only 10.131.30.107


yes

paste IP address of current server

4

SIDCHIPS02.ril.com  paste IP only 10.131.30.108 

yes
-----------------------------
Check HIPS in other way:
cd /opt/Symantec/sdcssagent/IPS   ; su - sisips ; ./sisipsconfig.sh -test  ; ./sisipsconfig.sh -view
Login with user : ./sisipsconfig.sh -h 10.131.30.107,10.131.30.108; ./sisipsconfig.sh -view/test
########################## SA Agen ########################## 
./opsware-agent-70.0.74584.0-linux-6SERVER-X86_64 -s --opsw_gw_addr_list 10.131.40.141:3001 --force_new_device
/etc/rc.d/init.d/opsware-agent status
#############################   comment server line before reboot in grub file.
cat /etc/grub.conf

sed -i 's/password/#password/g' /boot/grub/grub.conf

reboot

sed -i 's/#password/password/g' /boot/grub/grub.conf
cat /etc/grub.conf
##############################
mkt4g0, root@123  !Octg0

#################$## VG EXTEND #############$
Create partiton in LVM format on given row HDD space, use below
partprob /dev/sdb
partx /dev/sdb
mkfs.ext4 /dev/sdb1
pvcreate /dev/sdb1
vgextend VG_00 /dev/sdb1
lvextend -L 80G /dev/mapper/VG_00-LogVol01   or
lvextend -L +79G /dev/mapper/VG_00-LogVol01
resize2fs /dev/mapper/VG_00-LogVol01  		or
lvextend -L +19G /dev/mapper/VG_00-LogVol01
lvs
vgcreate vg00 /dev/hda{6,7,8} && pvscan &&  vgreduce vg00 /dev/hda6 && pvscan
vgchange -l 110 /dev/vg00 && 

=========================== Backup Ip ==================

Note : Do not restart Network Service

Do only    ====> Ifdown eth3/  ifup eth3 .

refer this server already configure properly  =====?  SGH523W5XD  

Run below command as well  as add route in /etc/rc.local

route add -net 10.129.99.0 netmask 255.255.255.224 gw 10.129.100.1

Example as below
@@@@@@@@@@@@@@@@@@@@@@@@@@

10.128.3.65

[root@SIDCRNM1N01 ~]# cat /etc/sysconfig/network-scripts/ifcfg-em3
DEVICE=em3
HWADDR=28:80:23:9E:33:22
TYPE=Ethernet
UUID=db462c2c-d55d-4917-99c7-a6c16227c224
ONBOOT=yes
IPADDR=10.128.100.221
NETMASK=255.255.254.0

ifdown em3;  ifup em3
===================================

vi /etc/rc.local

/sbin/route add -net 10.128.99.0 netmask 255.255.255.224 gw 10.128.100.1


[root@SIDCRNM1N01 ~]# route
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
10.128.99.0     10.128.100.1    255.255.255.224 UG    0      0        0 em3
192.168.2.0     *               255.255.255.0   U     0      0        0 p3p1
192.168.1.0     *               255.255.255.0   U     0      0        0 em1
10.128.3.0      *
================================================================

yum update --exclude=libxml2\* --exclude=ImageMagick\* --setopt=protected_multilib=false -y
yum -x kernel*,java*,samba*,tomcat*,krb*,openssl*,glibc*,sqlite*,wcg*,libxml*,gnome*,gvfs* update --skip-broken

troubleshooting yum
cd /var/lib/rpm/
rm -rf __db.00* ;  yum clean metadata ; yum clean all; yum update
--------------------------------
for 256 error (yum repolist not working)
install python-hashlib and try yum repolist  It will resolve 100%.

============================================================================================
VLAN info 10.131.74.xx  311

----------------------------

SIDCVMWVC02
================================
yum install libgcc* -y
yum install libXext* -y
yum install libXi* -y
yum install libXrender* -y
yum install libXtst* -y
yum install libXfont* -y
yum install gdm* -y
yum install xorg* -y

---------------------------------------------------------
vi /etc/gdm/custom.conf (X manager setting path)

[xdmcp]
Enable=true

[security]
DisallowTCP=false
AllowRemoteRoot=true

Keep disabled firewall etc. and set init 5 then reboot server
telnet 10.131.11.110 177  to check port open issue. if not up then kill all gdm services
/etc/init.d/messagebus status/stop checka nd do as per issue
/etc/init.d/haldaemon stop   then reboot server.
ls -lstrh /lib64/dbus-1/dbus-daemon-launch-helper  check permission
==================================================================
		DEAFAULT DNS
====================================================================
IP:- 10.128.23.233
IP:- 10.128.23.234
===================================

RF77813  internet access for ubuntu

Destination IP 

http://in.archive.ubuntu.com/ubuntu/ http://security.ubuntu.com/ubuntu 

Direct internet for Sever   Ports 80/443   Source IP  10.128.96.206 

URL  http://in.archive.ubuntu.com/ubuntu/ http://security.ubuntu.com/ubuntu

deb http://10.128.96.206/ubuntu xenial universe
deb http://10.128.96.206/ubuntu xenial main restricted
deb http://10.128.96.206/ubuntu xenial-updates main restricted
============= KALI LInux Commands =======================
systemctl start firewalld; sudo ufw status/enable/disable; /etc/init.d/networking restart;update-rc.d networking enable
vi /etc/network/interfaces
auto eth0 #interface name
allow-hotplug eth0 #link detection
iface eth0 inet static # define IPV4 the ip using static method
address 192.168.0.252 # IP address
netmask 255.255.254.0 # subnet mask
gateway 192.168.0.253 # gateway (router)    :Save & Exit!

************Bonding in Ubuntu *************

cat /etc/network/interfaces
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback
auto enp3s0f0
iface enp3s0f0 inet manual
        bond-master bond0

auto enp4s0f0
iface enp4s0f0 inet manual
        bond-master bond0

auto bond0
iface bond0 inet static
        address 10.131.30.210
        gateway 10.131.30.1
        netmask 255.255.254.0

        # bond0 uses standard IEEE 802.3ad LACP bonding protocol
        bond-mode 4
        bond-miimon 100
        bond-lacp-rate  1
        bond-slaves enp3s0f0 enp4s0f0


----------------------------
vi /etc/resolv.conf
nameserver 10.66.15.201
nameserver 10.66.9.204
------------------------------
ifconfig eth0 down
ifocnfig eth0 up

==================NTP Conf... ===================
Primary NTP:- idc1ntp.idc.ril.com  --->  IPAddress:- 10.144.0.200

Secondary NTP:- idc1ntp1.idc.ril.com ---> IPAddress:- 10.144.0.201

Rahul1 Hulawale: 

#server time1.uni.rjil.ril.com true
#server time2.uni.rjil.ril.com

#server time1.uni.rjil.ril.com true
#server time2.uni.rjil.ril.com

=========================================================================
######### SETFACL   &    GetFACL #################
setfacl -m u:user:rwx foldername  #Providing ACL for an individual User
setfacl -m g:grp:wx foldername    #Providing ACL for all users of a group
setfacl -x u:user,g:grp dirName   #Revoking acl of a user/group

*****************************************************************
/etc/security/limits.d/90-nproc.conf    change 1024 in higher 
If normal user troubled to login and excute command


#############Veritas Cluster in VG Resize commands##################

df -h |grep R4GDATA2
/opt/VRTS/bin/vxresize -F vxfs  -g reics09-reics10-datadg MFSDATA5 +200g

df -h |grep R4GDATA2
---------------
New Update
################################
cd /sys/class/scsi_host
 ll
 echo "- - -" > /sys/class/scsi_host/host0/scan
 echo "- - -" > /sys/class/scsi_host/host1/scan
 echo "- - -" > /sys/class/scsi_host/host2/scan
 echo "- - -" > /sys/class/scsi_host/host3/scan
 echo "- - -" > /sys/class/scsi_host/host4/scan
 echo "- - -" > /sys/class/scsi_host/host5/scan
 echo "- - -" > /sys/class/scsi_host/host6/scan
 echo "- - -" > /sys/class/scsi_host/host7/scan
 echo "- - -" > /sys/class/scsi_host/host8/scan
 rescan-scsi-bus.sh
 vxdisk scandisks
 df -hk
 vxdisk -f -g TIBCOora resize emc_clariion0_707  
              Disk grp              lun
 /opt/VRTS/bin/vxresize -t vxfs -g TIBCOora TIBCOora1 +200g
                                   DG         Volume 
 /opt/VRTS/bin/vxresize -t vxfs -g TIBCOora TIBCOora2 +200g
 df -hk

******************Bonding Info*******************
http://www.linuxtechi.com/configure-nic-bonding-in-centos-7-rhel-7/

Different Modes used in bonding.conf file .

balance-rr or 0 — round-robin mode for fault tolerance and load balancing.
active-backup or 1 — Sets active-backup mode for fault tolerance.
balance-xor or 2 — Sets an XOR (exclusive-or) mode for fault tolerance and load balancing.
broadcast or 3 — Sets a broadcast mode for fault tolerance. All transmissions are sent on all slave interfaces.
802.3ad or 4 — Sets an IEEE 802.3ad dynamic link aggregation mode. Creates aggregation groups that share the same speed & duplex settings.
balance-tlb or 5 — Sets a Transmit Load Balancing (TLB) mode for fault toleran
ce & load balancing.
balance-alb or 6 — Sets an Active Load Balancing (ALB) mode for fault tolerance & load balancing.
*****************************************************************************************
10.128.3.16/17  Syslog Server user root  pass: TQYPo%Z2,3.17=root@123
###################################################################################
SMTP Mail shoot by command line
====================================
 telnet 10.128.3.23 25
Trying 10.128.3.23...
Connected to SIDCSMTP01 (10.128.3.23).
Escape character is '^]'.
220 IDCSMTP1.ril.com ESMTP Sendmail 8.14.4/8.14.4; Sun, 13 Nov 2016 21:16:08 +0530
mail from:emailsmtp.ril.com
250 2.1.0 emailsmtp.ril.com... Sender ok
rcpt to:sujeet.prajapati@ril.com
250 2.1.5 sujeet.prajapati@ril.com... Recipient ok
data
354 Enter mail, end with "." on a line by itself
Test mail
.
250 2.0.0 uADFk8Lw002644 Message accepted for delivery
quit
============================================================
%%%%%%%%%%%%%%%%%%%% SSH Configu $###########################
sudo sed -i 's/prohibit-password/yes/' /etc/ssh/sshd_config
FROM:
PermitRootLogin prohibit-password
TO:
PermitRootLogin yes
sudo systemctl restart sshd
Note; after change conf file change root password and reload service.
sed '/^#\|^$\| *#/d' test   for remove all spaces between lines

--------------------
usermod -aG wheel payment
Sudo access for normal user
vi /etc/sudoers  and add in last :    payment ALL=NOPASSWD: ALL
===============================================================
NFS mount way..  10.131.95.19 /20  both in cluster
mount -t nfs sidc1isln03.in.ril.com:/ifs/PETRO_RETAIL/PETRETPDBKP /PETRORETAIL_DBBKP

showmount -e sidc1isln03.in.ril.com | grep 10.131.95.19

sidc1isln03.in.ril.com:/ifs/PETRO_RETAIL/PETRETPDBKP    /PETRORETAIL_DBBKP  
nfs     rw,bg,hard,nointr,rsize=32768,wsize=32768,tcp,nfsvers=3,timeo=600,actimeo=0     0 0

/etc/init.d/rpcbind start ; service nfs start/status
mount -t  nfs -o vers=3 sidc1isln04nfs.in.ril.com:/ifs/RETAILSAP/FNL_HYBRIS_PROD   latest

mount -t nfs -o hard,bg,proto=tcp,vers=3,suid,rsize=32768,wsize=32768,intr,noac,nolock sjmnisln01nfs.in.ril.com:/ifs/RETAILSAP/JM_DEVQA_BKP  /JM_DEVQA_BKP wrong infor from Vineet S. Purohit

egadmin p@ssw0rd
rcadmin p@ssw0rd
idcadm  ROX13r!l5
============================ Cluster Command ================================
for increase HDD space as per user request
/dev/vx/dsk/reics01-reics02-datadg/BECRELDATA2   650G   647G  3.0G   100%    /P07_BECRELDATA2
                Volume Group        LVM need to increase
/opt/VRTS/bin/vxresize -g reics01-reics02-datadg BECRELDATA2 +100g<SIZE>

for System Status:  /opt/VRTSvcs/bin/hastatus -sum    on 10.128.3.68 cluster server 

*************************************************************************************
date -s "2 OCT 2006 18:00:00"    #timedatectl
************ Date Change Command ********************

useradd pravinb ; echo "pravin@123" | passwd --stdin pravinb

=============== Reread sysctl.conf file  without reboot==========
Type the following command to reload settings from config files without rebooting the box:
# sysctl --system
-----------------------
# vi /etc/sysctl.conf
Modify or add in the file. Close and save the file. To Load in sysctl settings from the file specified or /etc/sysctl.conf if none given, enter:
# sysctl -p
-----------------------
 chage -M 99999 -E -1 root   never expire password set.

useradd -ou 0 -g 0 john  with root access

userdel -r idcadm
useradd -ou 0 -g 0 idcadm
id idcadm
passwd idcadm
cat /etc/passwd | grep -i :x:0:0:: to check permission as ROOT User.

“/etc/security/limits.conf” file:
oracle soft nofile 1024
oracle hard nofile 65536
oracle soft nproc 2047
oracle hard nproc 16384
oracle soft stack 10240
oracle hard stack 32768 

==========================================================
echo "DOMAIN="ril.com sidc.ril.com"" >> /etc/sysconfig/network  check SIDCECOM1
echo "- - -" > /sys/class/scsi_host/host0/scan   to scan new LUN
multipath -ll |grep -i 600507680C80839CA00000000000009A
multipath -ll |grep -i "dm-" |wc -l
=====================================================
********** Test Server *******
10.22.133.89   server for internet access 
10.128.25.32   test server for linux practice
-----------------------------------------------
*** Not able to change root password and auto drop when try to change ****

"/usr/share/cracklib/pw_dict: error reading header"
Of course the password was not changed .

Solution :
Reinstall the cracklib-dicts package .
Run the command :
 rpm -e cracklib-dicts --nodeps
Then run :
 yum install cracklib-dicts    Now all is well -- Done by this....
---------------------------------------------------------------
************ For Solaris user as root ***********

useradd -c "Super-User" -g 0 -d /idcadm idcadm
--------------------------------------------------

20480 oracledg  oraclevol    emc0_451d
200GB sapdatadg sapdatavol   emc0_451e
100GB oraarchdg oraarchvol   emc0_451f
6GB   origlogAdg origlogAvol emc0_4520
6GB   origlogBdg origlogBvol emc0_4521
6GB   mirrlogAdg mirrlogAvol emc0_4522
6Gb   mirrlogBdg mirrlogBvol emc0_4523
50Gb  sapmntdg   sapmntvol   emc0_4525

vi .bash_profile
PATH=$PATH:$HOME/bin:/opt/VRTS/bin:/opt/VRTSvcs/bin

vxdisk -o alldgs -e list
vxdisk list

vxdisksetup -i emc0_4522
vxdisksetup -i Deevice name

vxdisk -o size list|more

echo "- - -" > /sys/class/scsi_host/host_X/scan

vxdisk scandisks

 vxdg init sapdatadg emc0_451e
 vxdg init oraarchdg emc0_451f
 vxdg init origlogAdg emc0_4520

 vxassist -g sapdatadg make sapdatavol 199.5g
 vxassist -g oraarchdg make oraarchvol 99.5g

 vxassist -g sapmntdg make  sapmntvol 49.5g

mkfs.vxfs /dev/vx/rdsk/oraarchdg/oraarchvol

mkfs.vxfs /dev/vx/rdsk/ DG name /VOL name
================= Solaris 10 non-cluster ============================
df -kh
zfs list | grep -i /usr/sap
zfs set quota=50G data-pool/usrsap (Give total size which is want to increase)

====================================================
when root user will show in read only then use below:
mount -o remount,rw /
mount -r -t iso9660 -o loop mount -r -o loop /mnt/RHEL6.9-SrvDVD.iso /mnt/repo
---------------------------------------
**** High CPU Utilization cmd **********

ps aux | sort -nrk 3,3 | head -n 5
=========================================
********* User add script line **********

vi 1
sed -i 's/ /\n/g' 1
vi 1
for i in `cat 1` ; do useradd -d /logs/syslog-ng $i ; echo $i@123 | passwd --stdin $i ; done
for i in `cat 21` ; do  echo $i | passwd --stdin $i ; done  keep same password as user name
for i in `cat us` ; do echo $i ; echo $i"@1234" | passwd --stdin "$i" ; echo "user $i password changed" ; done (Direct changed pass)
for i in `cat 1` ; do rpm -qa | grep $i; echo "--------------------";done
for i in `cat 12` ; do yum install -y $i;

for i in `more userlist.txt ` ; do echo $i | adduser $i ; done
for i in `more userlist.txt ` ; do echo $i ; echo $i"123" | passwd –-stdin "$i" ; echo "User $username’s password changed!" ; done
for i in rcadmin egadmin ; do adduser -o -u 0 -g 0 $i; echo p@ssw0rd | passwd --stdin $i ; done

for i in reuters.user ; do useradd -ou 0 -g 0 -e 2017-07-15 $i; echo user@123 | passwd --stdin $i ; done 

vi 2
awk -F':' '{print$1}' 2
awk -F':' '{print$1}' 2 > 3
awk -F':' '{print$2}' 2 > 4
cat 3
cat 4

vi 5
awk -F':' '{print$1}' 5
awk -F':' '{print$1}' 5 > 5
for i in `cat 5` ; do useradd $i ; echo $i@123 | passwd --stdin $i; done

 scp /etc/skel/.bash* 10.128.3.90:/logs/syslog-ng/

gpasswd -a oracle dba

---------------------------------------
************* DNS Entry way ************
/var/named/chroot/var/named/
idcforward.zone
/etc/init.d/named restart
=================================
********* SFTP **********
sftp tecmint@27.48.137.6  after password  use "lpwd/pwd ! for exit"
-------------------------

syslog ng servers IP : 10.128.3.16/17/18  root @123
-----------------------
date -s "24 APR 2017 10:02:00" 
date +%T -s "10:13:13"   press enter
###########################################################

upload " Explorer " in server and MOS ( Oracle site )
OPen two terminal one for:
snoop -o snoop.out -d net3 ( It will take some time)
Second for:
ping -s 10.131.22.89
then run #explorer   press y=yes
give the SR number get from mail body: like    3-15626574301 ( It will take 20 min)
After end u logged in Oracle portal and upload "Explorer/logs"

***********************************************
Command to increase Partition size in VCS
-----------------------------------------------------------------------------

	Command	      flag    VG Name		   LV Name    Size
/opt/VRTS/bin/vxresize -F vxfs -g reics01-reics02-datadg  BECRELDATA2 +50g

******************** All Details About FILE/DIR **********
stat <filename>  press Enter

 add to your ~/.bash_profile file, enter:
echo 'export HISTTIMEFORMAT="%d/%m/%y %T "' >> ~/.bash_profile
save and run command like as   source ~/.bash_profile

=============== Kernel panic error solution =============
grub> root (hd0,0)	
grub> kernel /vmlinuz.....64 then ro root=/dev/sda2     (needs both lines are same/below)
grub> initrd /initframfs exact name needs here
grub> boot


if not available initrd image then create by below comand:
#mkinitrd
&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&
Suse Manager IP : 10.128.96.207
10.128.96.207   sidcsusevm01.idc.ril.com sidcsusevm01

10.128.96.207   sidcsusemgr.idc.ril.com         SIDCSUSEMGR   root root@123
https://10.128.96.207   idcadm user

wget --no-check-certificate https://10.128.96.207/pub/bootstrap/bootstrap.sles12-sp2-update-11oct17.sh
=======================================================================
10.128.27.159  Nagios Server
Reset NagiosAdmin pasword 
htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin
----------------------------------------------------------------
======= Mail configurations ======
Rescue mode 
linK:   http://landoflinux.com/linux_reset_root_password.html
http://thegeekdiary.com/centos-rhel-7-change-default-kernel-boot-with-old-kernel/
https://www.tejasbarot.com/2014/08/02/rhel-7-centos-7-disable-firewalld-and-use-iptables/
---------------------
https://rhn.redhat.com/rhn/channels/software/Search.do
========================= HTTP ============================

yum install httpd24 -y
/opt/rh/httpd24/root/usr/sbin/httpd -v for seprate repository
Server version: Apache/2.4.25 (Red Hat)
Server built:   Mar 30 2017 11:19:57

---------------------------
http://httpd.apache.org/docs/2.4/install.html
http://www.thatislinux.com/how-to-install-apache-webserver/#.WXsylRV97IU
http://www.itzgeek.com/how-tos/linux/centos-how-tos/install-apache-httpd-web-server-centos-6-rhel-6.html

https://stackoverflow.com/questions/20112355/apache-2-4-x-manual-install-on-rhel-6-4-no-apache-modules-will-load-on-start
Use above link to install 2 Apache server in single system.
yum install pcre-devel -y
./configure \
--with-included-apr \
--with-pcre=/usr/local/pcre/bin/pcre-config 
===================================================================
https://sso.redhat.com/auth/realms/redhat-external/login-actions/authenticate?code=8TjRVqxB-ZDKsJBbPFuInEB32nPXWhcZWv6yPa8s_oE.f2b3c174-de33-4a51-88eb-36a45663bb83
user name : reliancepetro
password :reliancepetro
for tkt log
Username: umeshbonde
password: P7xze&2$
===================================
for RSECURE portal

NGTSC_DMZ (For DMZ Servers)
NGTSC_Non_DMZ (For Non DMZ Servers

******** History Hide command **********
set +o history  for temporary based
--------------------------------------------------------------------
sticky note
------------------
sujeethttp://ibusiness.ril.com/   ;  https://getit6.ril.com ;  https://pim.ril.com/
sidc1rmail060.zmail.ril.com  73355   539723 MP Bajaj:68334172
10.128.28.202 Cent7 root@123 10.128.20.114 rserver@dss2016
IP 10.131.95.19 /20  //sidc1isln03.in.ril.com   rancid pass JV}hd6aY
(10.128.17.12)sidc1isln03.in.ril.com:/ifs/PETRO_RETAIL/PETRETPDBKP
zmail@32  rsecure idcadmin   Idc@Admin  4357 getit 44403 atul n
87517/51304 IDC1 Sysadmins 128/129/130/131/140 N/w Rg  New Test Srver 10.128.73.80(cent6.7) 76833 pant
idc@1234m   mkt4g0   solman@2016   !Octg0   TQYPo%Z2  Cc@216LIN
-----------------------------------

55967  Manoj gupta  1800 223 060  suknya 
9987762438 Sanjoy  9967643859 Atul Nir 73108
9740211158 Harsha srm@idc980  10.66.26.13
 8618354323 / 8970889999 Shiva; 8888866453 / 9082472494 Amit Singh
Sandip Kol 73107 Sonali Dive, 9967502656 Sujit... 
72266 VA/BA Scan issue , 79898 Network Team.
41369 TOP Unix   41147 Sanjoy Sar  52816  nachiketa   41134 princy P
87517 IP  |grep MH, 65752228 kids 
admin@123   51304  idc1 DNCf8;Zn    Dhr0!kEJ pas   10.128.3.18  root@123
10.128.96.162 dell.. no hardening        Sachinand Patel 74029
rancid pass  b/3~,(D\Gai4A>  Nn5S,RBFWituUB   SMTP   :CX?VNov8Ckm-q                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              ======================================================================
RPMDB open failed (Curruption error) for yum issue
cp -avr /var/lib/rpm/__db* /root/backups/
db_verify /var/lib/rpm/Packages
rpm --rebuilddb
-------------------------
yum clean dbcache
yum clean rpmdb
yum clean all
cd /var/lib/rpm/
rm -rf /var/lib/rpm/__db*
rpm --rebuilddb
yum repolist
yum update
====================
No module named yum  error solution below
Download pytho and python-devel lower version and remove newer version from server.
unset PYTHONHOME
rpm -Uvh --replacefiles --replacepkgs python-2.6.5-3.el6.x86_64.rpm
vi /usr/bin/yum
#!/usr/bin/python2.6   edit this by lower version #!/usr/bin/python2.xxx
yum clean all && yum repolist

====================
Errno -3] Error performing checksum
solu: yum install python-hashlib  then yum clean all; yum repolist                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               ============   -----------------------------------------------   
For Ubuntu 16.04 version  https://www.digitalocean.com/community/tutorials/how-to-use-lvm-to-manage-storage-devices-on-ubuntu-16-04
--------------------
cat/more /etc/lsb-release
lsb_release -a
----------------------------    install nfs manually on ubuntu 14.04
dpkg --install libgssglue1_0.4-2ubuntu1_amd64.deb
dpkg --install libtirpc1_0.2.2-5ubuntu2_amd64.deb
dpkg --install libnfsidmap2_0.25-5_amd64.deb
dpkg --install rpcbind_0.2.1-2ubuntu2.2_amd64.deb
dpkg --install nfs-common_1.2.8-6ubuntu1_amd64.deb
dpkg --install nfs-kernel-server_1.2.8-6ubuntu1_amd64.deb
/etc/init.d/nfs-kernel-server restart
/etc/init.d/nfs-kernel-server status
dpkg -i --ignore-depends=libperl5.14 mypackage.deb
--------------------------

dpkg -i mysql-common_5.5.59-0ubuntu0.14.04.1_all.deb
dpkg -i mysql-server-5.6_5.6.33-0ubuntu0.14.04.1_amd64.deb
dpkg -i libdbi-perl_1.630-1_amd64.deb
dpkg -i libaio1_0.3.109-4_amd64.deb
dpkg -i mysql-server-core-5.6_5.6.33-0ubuntu0.14.04.1_amd64.deb
dpkg -i mysql-server-5.6_5.6.33-0ubuntu0.14.04.1_amd64.deb
dpkg -i mysql-client-5.6_5.6.33-0ubuntu0.14.04.1_amd64.deb
dpkg -i libterm-readkey-perl_2.31-1_amd64.deb
dpkg -i mysql-client-5.6_5.6.33-0ubuntu0.14.04.1_amd64.deb
dpkg -i libdbd-mysql-perl_4.025-1ubuntu0.1_amd64.deb
dpkg -i libmysqlclient18_5.5.59-0ubuntu0.14.04.1_amd64.deb
dpkg -i libdbd-mysql-perl_4.025-1ubuntu0.1_amd64.deb
dpkg -i mysql-server-5.6_5.6.33-0ubuntu0.14.04.1_amd64.deb
dpkg -i mysql-client-5.6_5.6.33-0ubuntu0.14.04.1_amd64.deb
dpkg -i mysql-client-core-5.6_5.6.33-0ubuntu0.14.04.1_amd64.deb
dpkg -i mysql-client-5.6_5.6.33-0ubuntu0.14.04.1_amd64.deb
dpkg -i mysql-server-5.6_5.6.33-0ubuntu0.14.04.1_amd64.deb
dpkg --list | grep mysql

==================================================
umount /opt
  df -kH
  fsck -t ext4 -f /dev/mapper/vg_00-lv_opt
  resize2fs -p /dev/mapper/vg_00-lv_opt 200G
  lvresize -L 200G /dev/mapper/vg_00-lv_opt
  fsck -t ext4 -f /dev/mapper/vg_00-lv_opt
  mount -a
  df -kH
  vgs
  lvextend -L +100G /dev/mapper/vg-lv_root
  resize2fs /dev/mapper/vg_00-lv_root 
-------------------------------------------------    
without using init 6
in post configuration of eth0

# udevadm control --reload-rules
# udevadm trigger --attr-match=subsystem=net
===========================                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          
A INPUT -m state --state NEW -m tcp -p tcp --dport 22 -j ACCEPT
======================================
vim /etc/security/limits.conf

oranmd  hard  nofile  65536
oranmd  soft  nproc  2047 
=============================
Hyderabad Vcenter:
10.22.98.22 : SHYDVMWVC2 

Jamnagar Vcenter
10.21.34.11 : SJDCVMWC1

==============================
troubleshooting  part for PAM issue not able to change password of any user.
useradd abcd
passwd abcd
cat /etc/redhat-release
  432  vim /etc/pam.d/passwd
  444  mv passwd- /tmp
  445  mv /etc/passwd- /tmp
  446  mv /etc/shadow- /tmp
  447  mv /etc/.pwd.lock /tmp
  448  df -khT
  449  su boeuser
  450  cat /etc/pam.d/passwd
  451  cat /etc/pam.d/passwd
  452  vi /etc/pam.d/passwd
  453  su boeuser
  454  service pam start
  455  emerge -1 cracklib shadow
  456  cat /etc/pam.d/system-auth
  457  ip r
  458  cat /etc/pam.d/system-auth
  459  vi /etc/pam.d/system-auth
  460  su boeuser

=================== Ubuntu 14/16 troubleshootings cmd ================
OPTION 2 - ROOT SHELL
Reboot your computer. Follow Step 1 in Option 1 above for a single or dual boot system.
Highlight your image and press E to edit.
Find the line starting with "linux" and append rw init=/bin/bash at the end of that line.
Press Ctrl + X to boot.
Type in passwd username.
Set your password as in OPTION 1 above and restart your PC. Your new password should work now.

java -version
mvn -version
svn --version
apt-get install maven
apache2 -v
php -v
mysql --version
====================================================
Multipath troubleshootings for Suse server
---------------------------------------------
pvdisplay |more
df -h
lsscsi
rescan-scsi-bus.sh
pvdisplay |more
cat /etc/fstab
multipath -ll
multipath -ll|more
cd /sys/block/
echo 1 > /sys/block/sdgk/device/rescan
echo 1 > /sys/block/sdet/device/rescan
echo 1 > /sys/block/sdnq/device/rescan
multipath -ll|more
multipathd -k'resize map 3600507680c80839ca0000000000000a3
multipath -ll|more
vgdisplay
pvdisplay |more
pvresize /dev/mapper/3600507680c80839ca0000000000000a3
pvdisplay |more
vgdisplay
 df -h
vgdisplay VG_HANA_BACKUP
multipath -ll|more
 df -h /HANA1_BACKUP
vgs VG_HANA_BACKUP
lvextend -r -l 100%FREE /dev/mapper/3600507680c80839ca0000000000000a3
lvextend -r -l +100%FREE /dev/mapper/3600507680c80839ca0000000000000a3
lvscan
lvextend -r -l +100%FREE /dev/VG_HANA_BACKUP/VOL_HANA_BACKUP
df -h /HANA1_BACKUP

========================================================
top -c  -p 2  for specific process utilization
du -sch * /var/log/syslog-ng | sort -n -r | head -n 15   for big files
find /var/log/syslog-ng -type f -exec du -Sh {} + | sort -rh | head -n 25
========================================================
ADU Report genrate way
--------------
Please find the below link  to download  HP SSA Cli  and  HP ADU CLI RPM file 

1)	Below link to download  HPE Smart Storage Administrator Diagnostic Utility (HPE SSADU) CLI for Linux 64-bit
(Please refer the installation instruction tab to install this utility)

https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_5530b3f5b38b4e0781e6bf9c74


2)	Below link for HPE Smart storage Administrator user guide (refer page number 58 onward for using hP SSA CLI 

http://h20565.www2.hpe.com/hpsc/doc/public/display?docId=c03909334

Steps to Capture ADU report using HP SSA Cli 

Below command to Run SSA Cli  and capture ADU report 
 
ssacli ctrl all diag file=/tmp/ADUReport.zip ris=on xml=on zip=on 
 
NOTE :-The file will  get saved in a Tmp directory wit name ADUReport.zip
==========================================================

parted /dev/sdb
lsblk
parted /dev/sdb set 1 lvm on
parted /dev/sdb print
mkfs.ext4 /dev/sdb1
pvs
vgs
pvcreate /dev/sdb1
vgcreate vg_00 /dev/sdb1
vgs
lvcreate -L +1500G -n data_appdata1 vg_00
lvcreate -L +1500G -n data_appdata2 vg_00
vgs
lvs
lvdisplay
mkfs.ext4 /dev/vg_00/data_appdata1
mkfs.ext4 /dev/vg_00/data_appdata2
mkdir -p /data/aapdata1 && mkdir -p /data/aapdata2
cp -p /etc/fstab /etc/fstab-12Apr2018
vim /etc/fstab
/dev/vg_00/data_appdata1        /data/aapdata1  ext4    defaults        0 0
/dev/vg_00/data_appdata2        /data/aapdata2  ext4    defaults        0 0

mount -a
df -kTH
 echo "/dev/vg_00/data_appdata1        /data/aapdata1  ext4    defaults        0 0
/dev/vg_00/data_appdata2        /data/aapdata2  ext4    defaults        0 0" >> /etc/fstab
================================================================

echo $http_proxy
export https_proxy=http://10.140.65.114:8080
export http_proxy=http://10.140.65.114:8080

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
veritas Lun Check
lsblk | grep -i /oracle/TIB
lsblk | grep -i /oracle/tib
df -h
df -kYH
df -kTh
vxdisk -o alldgs list
vxdisk -o size list
vxdisk -o size list |grep TIBCO 

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
echo $http_proxy
http://fpapproxy.in.ril.com:8080
echo $https_proxy
http://fpapproxy.in.ril.com:8080







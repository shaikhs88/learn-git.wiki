SA Agent

./opsware-agent-70.0.74584.0-linux-7SERVER-X86_64 -s --opsw_gw_addr_list 10.131.40.141:3001 --force_new_device
solaries 
-s --opsw_gw_addr_list 10.131.40.141:3001 --force_new_device 
-------------------------------------------------------------------------------
cd /opt/
ls
dpkg -i --ignore-depends=libgssglue1_0.4-2ubuntu1_amd64.deb
dpkg --install --ignore-depends=libgssglue1_0.4-2ubuntu1_amd64.deb
dpkg --install libgssglue1_0.4-2ubuntu1_amd64.deb
dpkg --install libnfsidmap2_0.25-5_amd64.deb
ls
dpkg --install libtirpc1_0.2.2-5ubuntu2_amd64.deb
dpkg --install nfs-common_1.2.8-6ubuntu1_amd64.deb
dpkg --install nfs-kernel-server_1.2.8-6ubuntu1_amd64.deb
dpkg --install rpcbind_0.2.1-2ubuntu2.2_amd64.deb
ls
systemctl status nfs
systemctl status nfsd
/etc/init.d/nfsd status
/etc/init.d/nfs status
service nfs status

10.131.95.76

10.131.95.20



setfacl -R -m u:Bhushit.Dave:rwx /var/log/syslog-ng


tcpdump -w IP.pcap -i eth0 &

---------------------------------------------------------
root@SIDCRFPR0DDB01:/tmp# cat /etc/apt/sources.list
#deb [arch=amd64] http://10.128.96.206/ubuntu main restricted universe
#deb [arch=amd64] http://10.128.96.206/ubuntu xenial universe
#deb [arch=amd64] http://10.128.96.206/ubuntu xenial main restricted
#deb [arch=amd64] http://10.128.96.206/ubuntu xenial-updates main restricted


deb http://10.128.96.206/ubuntu xenial universe
deb http://10.128.96.206/ubuntu xenial main restricted
deb http://10.128.96.206/ubuntu xenial-updates main restricted
root@SIDCRFPR0DDB01:/tmp#
----------------------
apt-get update
sudo apt-get dist-upgrade



tar -zcvf myfile.tgz 
-------------------------patching -------------------------

dmidecode -s system-product-name


cat /etc/redhat-release
cat /etc/grub.conf | grep -i password
sed -i "s/password/#password/" /etc/grub.conf
cat /etc/grub.conf | grep -i password
init 6



cat /etc/redhat-release
init 6


mkdir /yumfilesBKP3
mv /etc/yum.repos.d/* /yumfilesBKP3/
echo "[client]
name="Local Repository"
#baseurl=http://sidclinrepo06.ril.com/repo
#baseurl=http://10.128.96.233/RHEL7REPO/rhel-7-server-rpms/
baseurl=http://10.128.96.91/repo
gpgcheck=0
enabled=1" >> /etc/yum.repos.d/client.repo

cat /etc/yum.repos.d/client.repo
cat /etc/redhat-release
yum clean all
yum repolist
yum update -x kernel*
package-cleanup --cleandupes 



[client]
name=yum client
baseurl=http://10.128.21.250/repo/centos6.9repo
#baseurl=http://10.128.21.250/repo/centos6.9-updatesrepo
enabled=1
gpgcheck=0



https://support.oracle.com/
user name:idc.operations@ril.com
password: P7xze&2$ 


http://mirror.centos.org/centos/7/os/x86_64/Packages/
http://mirror.centos.org/centos/7/updates/x86_64/Packages/


OS          Hostname           IP ADDRESS
RHEL 5.11            SIDCRH5RP1       10.128.96.93
RHEL 5.11            SIDCRH5RP2       10.128.96.94
RHEL 5.11            SIDCRH5REPO    10.128.96.92
RHEL 6.9              SIDCRH6RP1       10.128.96.91
RHEL 6.9              SIDCRH6RP2       10.128.96.95
RHEL 6.9              SIDCRH6REPO    10.128.96.90
Cent OS 6.5         SIDCCENTOSREPO            10.128.21.250
RHEL 7.4              SIDCRHEL7REPO               10.128.96.233
RHEL 7.4              SIDCRHEL7REP2 10.131.30.141
RHEL 7.4              SIDCRHEL7REP1 10.131.30.140
SUSE 11 SP3        sidcsusemgr        10.128.96.207
Ubuntu 16.04.1  sidcubntuvm01   10.128.96.206

URLs:-
RHEL 5 repo servers;

10.128.96.92
baseurl=http://10.128.96.92/rhelupdate5

10.128.96.93
baseurl=http://10.128.96.93/rhelupdate5

10.128.96.94
baseurl=http://10.128.96.94/rhelupdate5

RHEL 6 repo servers;

10.128.96.91
baseurl=http://10.128.96.91/repo

10.128.96.95
baseurl=http://10.128.96.95/repo

10.128.96.90
baseurl=http://10.128.96.90/repo

RHEL 7 repo servers;

10.128.96.233

baseurl=http://10.128.96.233/RHEL7REPO/rhel-7-server-rpms/

10.131.30.141

baseurl=http://10.131.30.141/RHEL7REPO/rhel-7-server-rpms/

10.131.30.140
baseurl=http://10.131.30.140/RHEL7REPO/rhel-7-server-rpms/


CentOS Repo

For CentOS 5

baseurl=http://10.128.21.250/repo/centos5.11repo/

For CentOS 6

baseurl=http://10.128.21.250/repo/centos6.9-updatesrepo/
baseurl=http://10.128.21.250/repo/centos6.9repo/

For CentOS 7

baseurl=http://10.128.21.250/repo/centos7.5.1804repo
#baseurl=http://10.128.21.250/repo/centos7.5.1804-updatesrepo


SUSE Manager
https://10.128.96.207/rhn/YourRhn.do

Ubuntu Repo
cat /etc/apt/sources.list
deb [arch=amd64] http://10.128.96.206/ubuntu xenial main restricted universe multiverse
deb [arch=amd64] http://10.128.96.206/ubuntu xenial-security main restricted universe multiverse
deb [arch=amd64] http://10.128.96.206/ubuntu xenial-updates main restricted universe multiverse

Kindly do let us if any difficulty.


--------------------------------os installation-------------------------------
cp -pv /etc/ntp.conf /etc/ntp.confBKP2
echo "server idc1ntp.idc.ril.com
server idc1ntp1.idc.ril.com
server time.ril.com" >> /etc/ntp.conf
cat /etc/ntp.conf
systemctl restart ntpd
systemctl enable ntpd
/etc/init.d/ntpd restart
/etc/init.d/ntpd status
chkconfig ntpd on


date
chkconfig ntpd on
/etc/init.d/ntpd restart
ntpq –p

cp -pv /etc/resolv.conf /etc/resolv.conf.BKP
cat /etc/resolv.conf
echo "nameserver 10.66.15.201
nameserver 10.66.9.204" > /etc/resolv.conf
cat /etc/resolv.conf
-------------jamnager-------------
cp -pv /etc/resolv.conf /etc/resolv.conf.BKP2
echo "nameserver 10.4.53.31
nameserver 10.4.53.32
nameserver 10.4.53.33  " > /etc/resolv.conf
cat /etc/resolv.conf 
-----------------------------------
mkdir /yumfilesBKP3
mv /etc/yum.repos.d/* /yumfilesBKP3/
echo "[client]
name="Local Repository"
baseurl=http://10.128.21.250/repo/centos7.5.1804repo
#baseurl=http://10.128.21.250/repo/centos7.5.1804-updatesrepo
gpgcheck=0
enabled=1" >> /etc/yum.repos.d/client.repo
yum clean all
yum repolist

hostname            

/etc/init.d/NetworkManager stop
/etc/init.d/iptables stop
/etc/init.d/ip6tables stop
chkconfig iptables off
chkconfig ip6tables off
chkconfig NetworkManager off
/etc/init.d/NetworkManager status
/etc/init.d/iptables status
/etc/init.d/ip6tables status

sed -i 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/selinux/config
cat /etc/selinux/config 

date +%T -s 19:15:29



sudo timedatectl set-timezone Asia/Kolkata
hwclock --systohc


PIM_Retail Command Center
PIM_IDC - IDC1 Systems_idcadm_Unix
SSH
IDCADM
PIM_AJIO-JIOCOM-root_Unix
PIM_AJIO-MALL-root_Unix


10.131.30.199


for i in idcadm ; do usermod -ou 0 -g 0 $i; echo L3tmep@55 | passwd --stdin $i ; done
for i in rcadmin ; do useradd -ou 0 -g 0 $i; echo L3tmep@55 | passwd --stdin $i ; done
for i in egadmin ; do useradd -ou 0 -g 0 $i; echo L3tmep@55 | passwd --stdin $i ; done

usermod -o -u 0 -g 0 idcadm

for i in 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30; do ssh-copy-id root@10.131.109.$i ;done
ssh-keygen
rcadmin
P@ssw0rd 

---------------------samba----------------
yum install samba*
yum install samba* --skip-broken
systemctl start smb nmb
vi /etc/samba/smb.conf
mkdir /data
cat /etc/samba/smb.conf
ls /dat
cd /data
ls
cd projects/
ls
cd ..
smbpasswd -a Sagar
setfacl -m u:Sagar:rwX /data
getfacl /data
smbclient -L //10.131.11.25
testparm -vvv
smbclient  //10.131.11.25/myshare -U Sagar
cd /data


-----------ubantu patching:-----------------
cp -p /etc/apt/sources.list /etc/apt/sources.list.orig2
echo "deb [arch=amd64] http://10.128.96.206/ubuntu xenial main restricted universe multiverse
deb [arch=amd64] http://10.128.96.206/ubuntu xenial-security main restricted universe multiverse
deb [arch=amd64] http://10.128.96.206/ubuntu xenial-updates main restricted universe multiverse" > /etc/apt/sources.list 
sudo apt-get autoclean
sudo apt-get autoremove
sudo apt-get clean
sudo rm -vrf /var/lib/apt/lists/*
sudo mkdir -p /var/lib/apt/lists/partial
sudo apt-get dist-upgrade
sudo apt-get update

ubantu grub password:
idcadm
root

dpkg -i --ignore-depends=libgssglue1_0.4-2ubuntu1_amd64.deb
dpkg --install --ignore-depends=libgssglue1_0.4-2ubuntu1_amd64.deb
dpkg --install libgssglue1_0.4-2ubuntu1_amd64.deb
dpkg --install libnfsidmap2_0.25-5_amd64.deb
ls
dpkg --install libtirpc1_0.2.2-5ubuntu2_amd64.deb
dpkg --install nfs-common_1.2.8-6ubuntu1_amd64.deb
dpkg --install nfs-kernel-server_1.2.8-6ubuntu1_amd64.deb
dpkg --install rpcbind_0.2.1-2ubuntu2.2_amd64.deb

dpkg -l pkgname to check installed or not 
---------------------------------------------------

/usr/bin/createrepo --database /var/www/html/repo/
/usr/bin/createrepo --update /var/www/html/repo/



/var/www/html/repo/rhel-6-server-rpms/Packages


https://www.tecmint.com/setup-postfix-mail-server-smtp-using-null-client-on-centos/ 


createrepo --database /var/centos/mirror.centos.org/centos/6.9/os/x86_64/Packages/ && createrepo --database /var/centos/mirror.centos.org/centos/6.9/updates/x86_64/Packages/
createrepo --update /var/centos/mirror.centos.org/centos/6.9/os/x86_64/Packages/ && createrepo --update /var/centos/mirror.centos.org/centos/6.9/updates/x86_64/Packages/



[?17-?07-?2018 19:28] Arif Baig: 
for 10.128.116.14 smtp server = 'emailsmtp.ril.com'
for the servers mentioned in ticket smtp server will be 10.128.28.36
[?17-?07-?2018 19:32] Arif Baig: 
emailsmtp.ril.com  Server IP is 10.129.15.249



10.131.11.25


yum update -x kernel* -x redhat-release*

VA-10.131.11.25_VM


myhostname= SIDCDOCUCONT.idc.ril.com
mydomain = ril.com
myorigin = $mydomain
inet_interfaces = all 
mydestination = $myhostname, localhost.$mydomain, localhost
mynetworks =  127.0.0.0/8

relayhost = 10.129.15.248:25

10.21.74.22
SJDCDEVXPLR02.idc.ril.com

SJDCDEVXPLR01.idc.ril.com
10.21.74.21

REIMSQACONT01.idc.ril.com
10.21.59.17

REIMSQACONT02.idc.ril.com
10.21.59.18
----------------------------------------------------------------
# udevadm control --reload-rules
# udevadm trigger --attr-match=subsystem=net 

vi /etc/rc.local

/sbin/route add -net 10.128.99.0 netmask 255.255.255.224 gw 10.128.100.1
/sbin/route add -net 10.129.99.0 netmask 255.255.255.224 gw 10.131.100.1
/sbin/route add -net 10.131.99.0 netmask 255.255.255.224 gw 10.131.100.1

route add -net 10.128.99.0 netmask 255.255.255.224 gw 10.131.100.1 
route add -net 10.129.99.0 netmask 255.255.255.224 gw 10.131.100.1            
route add -net 10.131.99.0 netmask 255.255.255.224 gw 10.131.100.1

--------------------------------------------------------------------------------------

rpmdb --rebuilddb
package-cleanup --dupes
yum-complete-transaction --cleanup-only && yum-complete-transaction 
to add repo in server
/usr/bin/reposync -n -p /var/www/html/repo/ 

to check network
elink  
[?21-?07-?2018 21:11] Sumit2.Jadhav: 
to add repo in server
/usr/bin/reposync -n -p /var/www/html/repo/ 

to check network
elink  
-------------------------------------------------------------------------------------------


Script to install vm ware tool on linux servers;

mkdir /mnt
mount /dev/cdrom /mnt
tar -zxvf /mnt/*.tar.gz -C /tmp
cd /tmp/vmware-tools-distrib/
#For RHEL
printf '\n' | ./vmware-install.pl

#For Ubuntu
printf 'yes\n' | ./vmware-install.pl
-----------------------------------------------------------------------------------------
start \\sidc1isln04smb.in.ril.com\RedirectedFolders\chaitanya.miryala\Desktop\putty.exe -ssh chaitanya.miryala@psmp.ril.com  -pw 994863@CHAAA


/opt/VRTSvcs/bin/hastatus -sum

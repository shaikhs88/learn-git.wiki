DNS server
10.128.3.30	root@123
___________
10.131.11.119 test server
syslog-ng servers
10.128.3.16	TQYPo%Z2
10.128.3.17	idcadm	eYGxw7~v
10.128.3.18	root@123
___________
swapnilm@excellhost.cloud
SMTP server
10.128.3.23	J-5z)vS0ZVi~FY
___________

RANCID server
10.128.3.15	iU3JB<3[xuQMUY
___________
https://ccssupport.ril.com/common/login.php

ccs portal (ccs4):- 

First check in this for mysql issue ( refer doc name :- ccs 4 (10.124.40.204) portal not working )
10.124.40.204	c}EsItgwt18@T<

idcops123
never used it , ccs8 - 10.128.79.40	n7hOdv9U{@PD_l
___________

http://ibusiness.ril.com/topaz/login.jsp
idc.sysadmins
idc@321
___________

take RDP of webserver sidc2008sps for putty if unreachable
___________

%s/20161020/`date +"%Y%m%d"`/g


===================================================================================
Rahul pande ke server ko is address pe mail karo , ibusiness OMI portal
RRDBAITOPS <RRDBAITOPS@ril.com>; Rrbasis Support <Rrbasis.Support@ril.com>
===================================================================================
=====================
Samne wala server IIDC Whatsup gold
start \\10.66.196.147

grub reset in ghawti style 10.131.18.37
===================================================================================

For port open or not check
nc -v 10.131.71.27  443
===================================================================================
For Excel sheet comparesion
=VLOOKUP(B:B,'Vcneter RCP.xls'!$A:$C,3,0)

IRM COE <IRM.COE@ril.com>
RIL ISOC <RIL.ISOC@ril.com>
send mail to aboves ; If In case of rsecure not working , showing "NO RESULT FOUND" 
===================================================================================
rtg

cd /usr/local/rtg
./startrtg &
===================================================================================
SOLARIS partition extend
/opt/VRTS/bin/vxresize -g reics11-reics12-datadg RRLDATA4 +50g
    
/opt/VRTS/bin/vxresize -g diskgroup-name   volume-name  +size g
===================================================================================

practise windows server:
10.128.25.32
.\idcadm
ROX13r!l5

===================================================================================

smarttty
mremoteng

===================================================================================
sbi acct :- 765401890050

IT Return Your Acknowledgement no: 809006710170617

(Provided by the Income Tax Department)
http://memberclaims.epfoservices.in/index.php
	
	100608732625
	5311339092
	7208770162
nEW uan NUMBER :- 100858085665

422002
manjunaths	

my adhaar :- 765401890050

powai HDFC ifsc code :- 0000239
PF account no ;- asmespl KN/BN/1399794/471
ASESPL UAN 100858085665


ASMTEch PF account no is KN/BN/16759/3606
ASMtechUAN 100608732625

============================================
D:\putty.exe root@10.66.196.168 -pw root@123 -load "vm1-196.168"


==================================================
https://pim.ril.com/PasswordVault/


route add default gw 203.255.255.0 dev eth0
================================
SMTP SERVER IP :- 10.128.3.23
		  TQYPo%Z2

https://rsecure.ril.com/
idcadmin
Idc@Admin
================================
RTG :-
TQYPo%Z2
1) cd /usr/local/
2) check mysqld service 
3) ./startrg &

================================

ilo key :3M72Y-XCV4D-WC2NG-MNPCD-7Q6YB
port::    3389



To share IDC Directories

start \\10.66.26.250
================================

#To update Nameservers

#Check first
cp -pv /etc/resolv.conf /etc/resolv.conf.BKP
cat /etc/resolv.conf


echo "nameserver 10.66.15.201
nameserver 10.66.9.204" > /etc/resolv.conf

cat /etc/resolv.conf



================================
##FOR IDC1 Servers ONLY##

cp -pv /etc/ntp.conf /etc/ntp.conf.BKP

sed -e "s/^server/#server/g" /etc/ntp.conf > test ; cat test > /etc/ntp.conf

echo "server  idc1ntp.idc.ril.com
server  idc1ntp1.idc.ril.com" >> /etc/ntp.conf
rm -rf test
cat /etc/ntp.conf

chkconfig ntpd on
/etc/init.d/ntpd restart
ntpq -p




1,$s/^server/#server/g

================================



# To Make a yum Configuration

mkdir /yumfilesBKP
mv /etc/yum.repos.d/* /yumfilesBKP/
echo "[client]
name="Local Repository"
baseurl=http://sidclinrepo06.ril.com/repo
#baseurl=http://sidclinrepo05.ril.com/rhelupdate5
#baseurl=http://10.128.96.91/repo
gpgcheck=0
enabled=1" > /etc/yum.repos.d/client.repo

yum clean all
yum repolist
yum list

================================


Bonding 
check 10gig cards from setup menu
choos any 2 side by side like p1p1 and p1p2 OR p4p1 p4p2

http://www.golinuxhub.com/2014/01/how-to-do-ethernetnic-bondingteaming-in.html

vi /etc/sysconfig/network-scripts/ifcfg-eth0
DEVICE=eth0
TYPE=Ethernet
BOOTPROTO=none
ONBOOT=yes
USERCTL=no
MASTER=bond0
SLAVE=yes


vi /etc/sysconfig/network-scripts/ifcfg-eth1
DEVICE=eth1
TYPE=Ethernet
BOOTPROTO=none
ONBOOT=yes
USERCTL=no
MASTER=bond0
SLAVE=yes


vi /etc/sysconfig/network-scripts/ifcfg-bond0
DEVICE=bond0
TYPE=Ethernet
BOOTPROTO=none
ONBOOT=yes
USERCTL=no
IPADDR=10.131.11.31
NETMASK=255.255.255.0
GATEWAY=10.131.11.1
BONDING_OPTS="mode=4 miimon=100 xmit_hash_policy=1"  FOR RHEL 6 ---->>> xmit_hash_policy=1 this may be removed , check this
IPV6INIT=no

vi /etc/modprobe.d/bonding.conf
alias bond0 bonding
options bond0 mode=4 miimon=100


modprobe bonding

service network restart

Verify

cat /proc/net/bonding/bond0

Ethernet Channel Bonding Driver: v3.6.0 (September 26, 2009)

Bonding Mode: IEEE 802.3ad Dynamic link aggregation
Transmit Hash Policy: layer2 (0)
MII Status: up
MII Polling Interval (ms): 100
Up Delay (ms): 0
Down Delay (ms): 0

802.3ad info
LACP rate: slow
Aggregator selection policy (ad_select): stable
Active Aggregator Info:
        Aggregator ID: 4
        Number of ports: 2
        Actor Key: 33
        Partner Key: 32768
        Partner Mac Address: f4:0f:1b:6f:f4:43

Slave Interface: eth11
MII Status: up
Speed: 10000 Mbps
Duplex: full
Link Failure Count: 0
Permanent HW addr: 8c:dc:d4:b0:c8:39
Aggregator ID: 4
Slave queue ID: 0

Slave Interface: eth9
MII Status: up
Speed: 10000 Mbps
Duplex: full
Link Failure Count: 1
Permanent HW addr: 8c:dc:d4:b1:03:35
Aggregator ID: 4
Slave queue ID: 0



cat /sys/class/net/bond0/bonding/mode

cat /etc/sysconfig/network-scripts/ifcfg-bond0 |grep -i mode

ifconfig bond0
bond0     Link encap:Ethernet  HWaddr 8C:DC:D4:B0:C8:39
          inet addr:172.16.30.2  Bcast:172.16.30.255  Mask:255.255.255.0
          inet6 addr: fe80::8edc:d4ff:feb0:c839/64 Scope:Link
          UP BROADCAST RUNNING MASTER MULTICAST  MTU:1500  Metric:1
          RX packets:460 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0
          RX bytes:49650 (48.4 KiB)  TX bytes:0 (0.0 b)



To list the currently configured bonds,

cat /sys/class/net/bonding_masters 
bond0


================================================================
RANCID Remove IPs from a file
10.128.3.15
put all IPs which are to be removed from a file
vi test
for i in `cat test` ; do sed -i /"$i"/d /var/rancid/networking/router.db ; done

TO COPY WITHOUT CONFIRMATION OF OVERWRITE
yes | cp -rfvp 2 /opt/2

OR
To put just # sign at begining of line having such pattern;
for i in `cat test` ; do sed -i /$i/s/^/#/ /var/rancid/networking/router.db; done
for i in `cat test` ; do sed -i /$i/s/^/#/ /var/rancid/.cloginrc; done

To delete any line containing searched word , for mutiple words
sed '/^$/d;/^#/d' test

================================================================
mount -t nfs -o hard,bg,proto=tcp,vers=3,suid,rsize=32768,wsize=32768,intr,noac 10.129.12.30:/backup/JIOPOSPD  /backup

================================================================
SUSE YUM
---------
zypper addrepo -r <path of repo file> --refresh /mnt
zypper install mplayer
zypper remove package_name
zypper install 'firefox.x86_64' #for 64 bit packages
zypper install 'firefox>=3.5.3' # for greater version of package
zypper install 'firefox.x86_64>=3.5.3' #for both required arch and 
zypper install /tmp/install/MozillaFirefox.rpm
zypper install http://download.opensuse.org/repositories/COMPLETEPATH***/MozillaFirefox-3.5.3-1.3.x86_64.rpm
e.g. zypper install http://download.opensuse.org/repositories/mozilla/SUSE_Factory/x86_64/MozillaFirefox-3.5.3-1.3.x86_64.rpm
zypper search -t pattern
zypper -v install --from repo1 mplayer amarok

To verify whether all dependencies are still fulfilled and to repair missing dependencies, use:
zypper verify
================================================================
================================================================
https://support.oracle.com
idc.operations@ril.com
P7xze&2$
================================================================
================================================================



10.66.14.31 ----> ASR Server
10.66.10.230 ----> Jumpstart
10.131.34.11----> Enterprise mang ops center 12c
10.128.96.146----> Veritas Deploy Server
10.128.26.171----> Uom

-==================================================================
-==================================================================

SMTP Relay Server 10.128.3.23

vim  /etc/mail/access
cd /etc/mail/
./sendmailrestart

check
vim /var/log/maillog

http://clusterlabs.org/doc/Cluster_from_Scratch.pdf
-==================================================================
-==================================================================
[root@SRDCB1584OMSAP ~]# dmidecode -s system-product-name
ProLiant DL380 Gen9

-==================================================================

sed -i 's/SELINUX=enforcing/SELINUX=disabled/' /etc/sysconfig/selinux
#echo "SELINUX=disabled" > /etc/sysconfig/selinux
lokkit --disabled
for i in iptables ip6tables NetworkManager ; do chkconfig $i off ; service $i stop ; done

============================================================
Please find the command to configuration SFTP on redhat server
SFTP Configuration

groupadd sftpusers
useradd -g sftpusers -d /incoming -s /sbin/nologin akhil
passwd akhil
grep akhil /etc/passwd
vim /etc/ssh/sshd_config
Subsystem      sftp    /usr/libexec/openssh/sftp-server =>> Comment this line
And add below line
Subsystem       sftp    internal-sftp
mkdir /sftp
mkdir /sftp/akhil
mkdir /sftp/akhil/incoming
chown akhil:sftpusers /sftp/akhil/incoming
ls -ld /sftp/akhil/incoming
ls -ld /sftp/akhil
ls -ld /sftp
service sshd restart
sftp akhil@localhost(you can put domain name or IP)
sftp root@localhost(you can put domain name or IP)
============================================================
We have successfully deploy the SuSE Manager.
The Details are given as = 
Ip = 10.128.28.38
Console Login = root
Password =******
Url : http://10.128.28.38
Username = admin
Password = ******

10.128.97.207
============================================================
============================================================
mobaex
============================================================
winscp
for i in `cat test` ; do sshpass -p 'root@123' scp.exe -r -o StrictHostKeyChecking=no opsware-agent-60.0.56685.0-linux-6SERVER-X86_64 root@$i:/opt ; done
for i in 10.129.36.33 ; do sshpass -p 'Cc@33LIN' scp.exe -r -o StrictHostKeyChecking=no opsware-agent-60.0.56685.0-linux-6SERVER-X86_64 root@$i:/opt ; done
for i in 10.66.196.168 ; do sshpass -p 'x' ssh -o StrictHostKeyChecking=no  test@$i "mkdir /home/test/2; ls;" ; done

ssh to execute any command
e.g. sshpass -p 'password' ssh user@host "ls; whois google.com;"
e.g. sshpass -p 'root@123' ssh  root@10.129.80.41 "chmod 777 /opt/opsware-agent-60.0.56685.0-linux-6SERVER-X86_64;"


for i in 10.66.196.168 ; do sshpass -p 'x' ssh -o StrictHostKeyChecking=no  test@$i "mkdir /home/test/2; ls;" ; done
echo 'x' | sudo -S su -c 'mkdir /root/123'
#!/bin/bash
echo "CbEYKFKt" | sudo -S echo && sudo -s <<EOF
#put your code here
#All codes will be executed as sudo
EOF

cd /opt
clear
chmod 777 opsware-agent-70.0.74584.0-linux-6SERVER-X86_64
./opsware-agent-70.0.74584.0-linux-6SERVER-X86_64 -s --opsw_gw_addr_list 10.131.40.141:3001 --force_new_device
ip r


eg. for i in `cat test` ; do sshpass -p 'root@123' ssh  root@$i "chmod 777 /opt/opsware-agent-60.0.56685.0-linux-6SERVER-X86_64;" ; done



============================================================
============================================================

For more than 2TB partition USE 

parted /dev/sdb
(parted) print
(parted) mklabel gpt
(parted) print
parted /dev/sdb
(parted)mkpart primary 0GB 4501GB
print
(parted)q   
============================================================
============================================================
scp -r -o StrictHostKeyChecking=no 10.129.73.11:/tmp/vmware-tools-distrib /tmp
!Octg0
============================================================

FOR VM TOLL
cd /tmp/vmware-tools-distrib/
./vmware-install.pl

============================================================
============================================================

yum update --exclude=kernel* OR --exclude=ImageMagick\* --setopt=protected_multilib=false
yum update --exclude=libxml2\* --exclude=ImageMagick\* --setopt=protected_multilib=false -y
yum update --exclude=glusterfs-* --exclude=kernel* --skip-broken --setopt=protected_multilib=false -y
yum update --exclude=glusterfs-* --exclude=redhat-release-*  --skip-broken --setopt=protected_multilib=false -y


or put this line 
exclude=kernel* php*
OR exclude=*.i?86 *.i686
in yum.conf file
============================================================
============================================================
To check login id of users having UID = or more than 500

for i in `awk -F: '{if ($3 >= 500) { print $1 } }' /etc/passwd` ; do su - $i ; done

============================================================
============================================================
10.128.96.90
[root@SIDCRH6REPO ~]# crontab -l
0 5 * * * /usr/sbin/aide --check
0 5 * * * /usr/sbin/aide --check
* */2 */15 * * /usr/bin/reposync -n -p /var/www/html/repo/ &
5 23 4 */2 * /usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/rhel-6-server-rpms/Packages/* root@10.128.96.91:/var/www/html/repo/rhel-6-server-rpms/ &
5 2 4 */2 * /usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/rhel-6-server-rpms/Packages/* root@10.128.96.95:/var/www/html/repo/rhel-6-server-rpms/ &

==================================================================
Syslog Syslog-ng permission issue
chgrp -R root /var/log/syslog-ng
chmod -R g+sw /var/log/syslog-ng

If any new firewall / directory is created ; in 3.18 server
chmod -R g+sw  /var/log/syslog-ng/10.22.30.xxx/
chmod -R o+rx  /var/log/syslog-ng/new-dirxxx/


3.16 password :- TQYPo%Z2
============================================================
============================================================

============================================================
upper to lower viceversa
sed -e '/HOSTNAME/s/./\U&/g' /etc/sysconfig/network

* \L – convert all proceeding characters to lowercase
* \U – convert all proceeding characters to uppercase
* \E – leave all proceeding characters in their current case

First letter capitalized:
echo "aBcDe fGh" | sed 's/^./\U&\E/'
will print ABcDe fGh

Whole string lower case:
echo "aBcDe fGh" | sed 's/./\L&/g'
will print abcde fgh

First word capitalized:
echo "aBcDe fGh" | sed 's/^[^ ]*/\U&\E/'
will print ABCDE fGh

First Letter of a first word capitalized:
echo "asbs asdsadA" | sed 's/^./\U&\E/'

grep -i host /etc/sysconfig/network | awk '{print toupper($0)}'
grep -i host /etc/sysconfig/network | cut -f2 -d= | awk '{print toupper($0)}'

============================================================
how to delete character from : till the start , includes :
sed 's/.*://g' (can be combined with other commands)

how to delete character from : till the start , includes :
sed 's/:.*//g' (can be combined with other commands)
============================================================
Grep last field (colunm) of each line

awk -F: '{ print $NF }' /etc/passwd
============================================================
Delete n numbers of characters 
echo 'abc:fjk' | sed 's/^..//'
O/P:- c:fjk

TO APPEND CAHRACTER AT END OF ALL LINES
:%s/$.rpm/.x86_64.rpm/g
.RPM WILL GET APPENDED AT THE END OF LINES IN A FILE
============================================================
Login to host and run 
# hastatus –sum 
or 
# /opt/VRTSvcs/bin/hastatus –sum

============================================================
for i in 
iexplore.lnk http://ftp.riken.jp/Linux/cern/slc60beta/updates/x86_64/RPMS/389-ds-base-1.2.10.2-15.el6.x86_64.rpm


=========================================================
In VNC server troubleshooting
yum upgrade -y
 
[root@SIDCUATDMADB system]# rm -rf /tmp/.X0-lock
[root@SIDCUATDMADB system]# rm -rf /tmp/.X11-unix/X
X0  X5
[root@SIDCUATDMADB system]# rm -rf /tmp/.X11-unix/X5
[root@SIDCUATDMADB system]#
[root@SIDCUATDMADB system]#
[root@SIDCUATDMADB system]# systemctl restart vncserver@:5.service
=========================================================

============================================================
FOR TELNET COMMAND ISSUE
--------
Execute the below command
su – radmin 

##Once the user mode is changed use the below command to stop all the services. 

tStop all  

tStart all 

============================================================
/usr/share/cracklib/pw_dict: error reading header

Symptom :
When trying to change a password for a user on CentOS 5.5 I recieved the following error message :
"/usr/share/cracklib/pw_dict: error reading header"
Of course the password was not changed .

Solution :
Reinstall the cracklib-dicts package .
Run the command :
 rpm -e cracklib-dicts --nodeps
Then run :
 yum install cracklib-dicts

Now all is well .
============================================================
to know total CPU cores
cat /proc/cpuinfo | awk '/^processor/{print $3}'

============================================================
There is a command created specifically for that case: yes

yes | ./script
If you want to say no (n) instead of yes (y) you can do it like this:

yes n | ./script

Using printf instead of yes you have more fine grained control of input:

printf 'y\nyes\nno\nmaybe\n' | ./script
Note that in some rare cases the command does not require the user to press enter after the character. in that case leave the newlines out:

printf 'yyy' | ./script

============================================================
$ read a b c <<< 'one two three'
$ echo $a $b $c
one two three


$ FOO='one two three'
$ tr a-z A-Z <<< $FOO
ONE TWO THREE

============================================================
To find the processes that have files in this filesystem open,
fuser -c <filesustem>
 or 
lsof +L1 | grep <filesystem>

============================================================

To find the top processes that consuming more memory;
ps aux | sort -nk +4 | tail

Also check using below commands;

tailf /var/log/messages
less /var/log/messages
top -i
free -m
ip r


============================================================
Delete users having id more than 500
for i in `awk -F: '($3 > 500) { print $1 }' /etc/passwd | egrep -v 'nfsnobody|sisips|test|admin'` ; do userdel $i ; done

============================================================
Kill all process that belongs to a particular user

When you want to kill all the processes which has files opened by a specific user,
 you can use ‘-t’ option to list output only the process id of the process, 
and pass it to kill as follows

# kill -9 `lsof -t -u abc1`

============================================================
D:\putty.exe -l sharjeel.nabi -pw G***7 -load "psmp.ril.com" -m commands.txt
============================================================
To increase partition size in solaris ;
First check partition size.

df -kh
zfs list | grep -i /usr/sap
zfs set quota=50G data-pool/usrsap
============================================================
JAVA installation jdk1.7.0_121
====================================


cd /oracle/client/
ls
tar -xvf client.tar
cd /home/ftadm/
tar xzf jdk1.7.0_121.tar
cd /home/ftadm/jdk1.7.0_121
alternatives --install /usr/bin/java java /home/ftadm/jdk1.7.0_121/bin/java 2
alternatives --config java

[set requied version by pressing its number ]

alternatives --install /usr/bin/jar jar /home/ftadm/jdk1.7.0_121/bin/jar 2
alternatives --install /usr/bin/javac javac /home/ftadm/jdk1.7.0_121/bin/javac 2
alternatives --set jar /home/ftadm/jdk1.7.0_121/bin/jar
alternatives --set javac /home/ftadm/jdk1.7.0_121/bin/javac
java -version
echo -e "export JAVA_HOME=/home/ftadm/jdk1.7.0_121
export JRE_HOME=/home/ftadm/jdk1.7.0_121/jre
export PATH=$PATH:/home/ftadm/jdk1.7.0_121/bin:/home/ftadm/jdk1.7.0_121/jre/bin" >> /etc/profile
source /etc/profile

====================================
Check permission;-
====================================
ls -ld /oracle/client/
output should be -->> drwxr-xr-x. 3 ftadm dba 4096 Feb  9 06:34 /oracle/client/
OR
drwxr-xr-x. 6 ftadm ftadm 4096 Jan 17 11:34 /oracle/client/client


====================================
JBOSS installation jboss-eap-6.4.0-1
====================================
cd ..
unzip jboss-eap-6.4.0-1.zip
cd jboss-eap-6.4/bin/
./run.sh
./standalone.sh

========================================================
Command to increase Partition size in VCS
-----------------------------------------------------------------------------
/opt/VRTS/bin/vxresize -g reics11-reics12-datadg RRLDATA4 +50g
/opt/VRTS/bin/vxresize -g diskgroup-name   volume-name  +size g


Command to know process consuming maximum CPU resources
-----------------------------------------------------------------------------
ps aux | sort -nrk 3,3 | head -n 5

========================================================
To compare two columns or may two files ( didn't check )
=VLOOKUP(B:B,'Vcneter RCP.xls'!$A:$C,3,0)

========================================================
http://www.tecmint.com/sync-cluster-configuration-and-verify-failover-setup-in-nodes/

========================================================

#!/bin/bash
#

for i in `cat ip`
do
echo "server $i"
for p in `cat passwd`
do
echo "password $p"

hostname=`sshpass -p $p ssh -q -o ConnectTimeout=5 -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no root@$i "hostname"`

if [ -z $hostname ];then
echo "$i   PASSWORD NOT WORK"
else
echo "$i   PASSWORD WORK"
fi
#exit 0
done
done

========================================================
Please find the steps to remove virbr0 from Linux servers
===============================================
# virsh net-list
Sample outputs:
Name                 State      Autostart
-----------------------------------------
default              active     yes

To disable virbr0, enter:
# virsh net-destroy default
================================================
Error:-
kernel panic not syncing attempted to kill init on VM (P2V)
solution:-


1.     Boot into rescue mode

2.Create .config file under /etc/modprob.d/ and write
alias scsi_hostadapter mptbase
alias scsi_hostadapter1 mptscsih

eg- /etc/modprob.d/drive.conf

3.Recreate initrd image
4.reboot

Follow the document for detail description…
Repairing_the_system_after_deployed_to_virtual_environment

===============
RHEL7 slow ssh login
Latest response August 3 2017 at 9:51 AM
RHEL7:
Symptom: 34 seconds to prompt password ssh login
Solution (my case):
- vi /etc/ssh/sshd_config
- GSSAPIAuthentication no
- service sshd restart

Other Linux versión:
vi /etc/ssh/sshd_config
UseDNS no

vi /etc/resolv.conf
options single-request-reopen ;in the last line. No network restart required
===============
command to scan hard disk attached by VM team, if not found
echo '- - -' >/sys/class/scsi_host/host0/scan
echo '- - -' >/sys/class/scsi_host/host1/scan
echo '- - -' >/sys/class/scsi_host/host2/scan
===============
Reset RHEL 7 root password
remove ro by rw init=/sysroot/bin/sh and press F10 or ctrl-x
chroot /sysroot
passwd
reboot -f
===============
To download ubuntu packages
https://packages.ubuntu.com/trusty/amd64/rpcbind/download
===============
physical servers serial numbers;
#dmidecode -t system

AK for oracle
SG for HP
number or any character mainly for Dell
===============
Kindly check your application functionality of server 10.22.21.147 and confirm us because server is working on single HDD.

============
For compat-sap-c++
http://rpm.pbone.net/index.php3/stat/4/idpl/31176199/dir/scientific_linux_6/com/compat-sap-c++-4.8.2-16.el6.x86_64.rpm.html

--------------
Ubuntu How to remove a package without dependencies
sudo dpkg -r --force-depends "package"
OR
sudo dpkg -r --force-all libgl1-mesa-swx11
or (purge everything)
sudo dpkg -P --force-all libgl1-mesa-swx11
--------------
Ubuntu dpkg install package ignore dependencies

sudo dpkg --install --ignore-depends=your_ignored_package your_install_package

you can do more than one ignore-depends in the syntax

ex. if you have two dependencies d1 and d2, your package to be installed is p1

sudo dpkg --install --ignore-depends=d1 --ignore-depends=d2 p1.deb
===========================

Auto spell check and execut 
Set
shopt -s cdspell

Unset / Remove
shopt -u cdspell

cd /etcc
/etc

============================
finding what processess use most memory :

top -o %MEM
finding what processess ID is on higher number
top -o PID
============================
How o append in next line after a word example noarch ,next line will added as root word
sed -i '/noarch/a root' 121
============================
vi forPIMputty
100dd
i

sed -i '/10/a root' forPIMputty
sed -i "1s/^/root\n/" forPIMputty
sed -i '/10/a q1 patching' forPIMputty

sed -i "1s/^/root\n /" forexcelsheet
echo "root" >> forexcelsheet
sed -i '/10/a check os version' forPIMputty
cat forPIMputty

vi forexcelsheet
100dd
i
sed -i /"root"/d forexcelsheet
sed -i /"check os version"/d forexcelsheet
cat forexcelsheet


Newly changes only for OS version
sed -i '/10/a root' forPIMputty
#delete some lines 
vi forPIMputty
sed -i '/10/a check os version' forPIMputty


============================
insert at top of line using sed
##1 indicates line number of file , it will decend existing line to one empty and then on below line, jo line pehle se rahegi usko dusri empty line ke 
bad tisri line pe dhakel dega 
sed -e '1i'"$ipaddr  $hostname"'\' /etc/hosts
check filename sethostnameinhostfile.txt in Downs\putty\putty folder 
============================
https://access.redhat.com/solutions/158883

------------
putty disconnected no supported authentication methods available windows 7

Edit the /etc/ssh/sshd_config file.
Change PasswordAuthentication and ChallengeResponseAuthentication to yes.
Restart ssh /etc/init.d/ssh restart.

----------------


==========================


hostname 	data ip 	scan ip 	                vip 
SRDCB2159ORADB	10.131.88.102	10.131.88.103,10.131.88.104	10.131.88.106
SRDCB2160ORADB	10.131.88.108	10.131.88.105	                10.131.88.107

ALWAYS SET mode=4 IN RHEL
Dont forget to change DEVICE name bond0 to bond0:0 1 2 etc ...
scan ip 
10.131.88.103,10.131.88.104 bond0:0 & bond0:1
10.131.88.105 bond0:0

VIP

10.131.88.106 bond0:2
10.131.88.107 bond0:1

10.131.88.102   SRDCB2159ORADB
10.131.88.108   SRDCB2160ORADB


10.131.88.103	SRDCB2159ORADB-scan1
10.131.88.104   SRDCB2159ORADB-scan2
10.131.88.106	SRDCB2159ORADB-vip1


10.131.88.105	SRDCB2160ORADB-scan1
10.131.88.107	SRDCB2160ORADB-vip1



For temporary interface
========================

cd /etc/sysconfig/network-scripts/
cp ifcfg-eth0 ifcfg-eth0:0
vim ifcfg-eth0:
ifup eth0:0

ifconfig

For temporary interface
========================
ifconfig eth0:0 10.131.88.23 netmask 255.255.254.0 -gw 10.131.88.1

==========================
groupisntall not working
To install packages using 
yum groupinfo -v "Server with GUI" > filename
for i in `awk -F'-' '{print$1}' filename | sort -u` ; do yum install $i-* -y ; done

==========================
Multipathing
----

There is no /etc/multipath.conf until you initialize it with mpathconf.
mpathconf --enable --with_multipathd y


service iscsi restart
service multipathd restart

echo "- - -" > /sys/class/scsi_host/host$i/scan
The three values stand for channel, SCSI target ID, and LUN. 
The dashes act as wildcards meaning "rescan everything"
echo "1" > /sys/class/fc_host/host$i/issue_lip
his operation performs a Loop Initialization Protocol (LIP) 
and then scans the interconnect and causes the SCSI layer to be 
updated to reflect the devices currently on the bus. 
A LIP is, essentially, a bus reset,  and will cause device addition and removal.
 This procedure is necessary to configure a new SCSI target on a 
Fibre Channel interconnect. Bear in mind that issue_lip is an asynchronous 
operation.

    The command may complete before the entire scan has completed. 
You must monitor /var/log/messages to determine when it is done. 
The lpfc and qla2xxx drivers support issue_lip

Use before and after LUN assigning and compare
fdisk -l 2>/dev/null | egrep '^Disk' | egrep -v 'dm-|type|identifier'

-l     show the current multipath topology from information fetched in sysfs and the device mapper
-ll    show the current multipath topology from all available information (sysfs, the device mapper, path checkers ...)
-F flush all unused multipaths device maps

--------
multipath -ll
------
3600507680c80839ca0000000000000b5 dm-53 IBM     ,2145
size=500G features='1 queue_if_no_path' hwhandler='0' wp=rw
`-+- policy='round-robin 0' prio=1 status=active
  |- 1:0:0:63 sdbm 68:0    active ready running
  |- 1:0:1:63 sdgq 132:96  active ready running
  |- 2:0:0:63 sdez 129:176 active ready running
  |- 2:0:1:63 sdky 67:352  active ready running
  |- 3:0:0:63 sdiz 8:304   active ready running
  |- 3:0:1:63 sdnu 128:256 active ready running
  |- 4:0:0:63 sdmz 70:432  active ready running
  `- 4:0:1:63 sdpo 130:480 active ready running
3600507680c80839ca00000000000008c dm-10 IBM     ,2145
size=500G features='1 queue_if_no_path' hwhandler='0' wp=rw
`-+- policy='round-robin 0' prio=1 status=active
  |- 1:0:0:14 sdp  8:240   active ready running
  |- 1:0:1:14 sdcu 70:32   active ready running
  |- 2:0:0:14 sdbs 68:96   active ready running
  |- 2:0:1:14 sdgy 132:224 active ready running
  |- 3:0:0:14 sdfh 130:48  active ready running
  |- 3:0:1:14 sdkw 67:320  active ready running
  |- 4:0:0:14 sdjl 8:496   active ready running
  `- 4:0:1:14 sdod 128:400 active ready running


------
multipath -l
------
3600507680c80839ca0000000000000b5 dm-53 IBM     ,2145
size=500G features='1 queue_if_no_path' hwhandler='0' wp=rw
`-+- policy='round-robin 0' prio=0 status=active
  |- 1:0:0:63 sdbm 68:0    active undef running
  |- 1:0:1:63 sdgq 132:96  active undef running
  |- 2:0:0:63 sdez 129:176 active undef running
  |- 2:0:1:63 sdky 67:352  active undef running
  |- 3:0:0:63 sdiz 8:304   active undef running
  |- 3:0:1:63 sdnu 128:256 active undef running
  |- 4:0:0:63 sdmz 70:432  active undef running
  `- 4:0:1:63 sdpo 130:480 active undef running
3600507680c80839ca00000000000008c dm-10 IBM     ,2145
size=500G features='1 queue_if_no_path' hwhandler='0' wp=rw
`-+- policy='round-robin 0' prio=0 status=active
  |- 1:0:0:14 sdp  8:240   active undef running
  |- 1:0:1:14 sdcu 70:32   active undef running
  |- 2:0:0:14 sdbs 68:96   active undef running
  |- 2:0:1:14 sdgy 132:224 active undef running
  |- 3:0:0:14 sdfh 130:48  active undef running
  |- 3:0:1:14 sdkw 67:320  active undef running
  |- 4:0:0:14 sdjl 8:496   active undef running
  `- 4:0:1:14 sdod 128:400 active undef running
-------
To determine vendor and model (product) strings for a specific 
SCSI disk device (replace sda with the device in question):

# cat /sys/block/sda/device/vendor
DGC

# cat /sys/block/sda/device/model
RAID 5
----
[root@server2 ~]# grep user_friendly_names /etc/multipath.conf
user_friendly_names yes

restart iscsi and multipath service 

You can list the multipath connections and devices with multipath -ll.
[root@server2 ~]# multipath -ll
mpathj (1IET 00010001) dm-4 Reddy,VBOX HARDDISK
size=1.0G features='0' hwhandler='0' wp=rw
|-+- policy='round-robin 0' prio=1 status=active
| `- 13:0:0:1 sdh 8:112 active ready running
|-+- policy='round-robin 0' prio=1 status=enabled
| `- 12:0:0:1 sdi 8:128 active ready running
`-+- policy='round-robin 0' prio=1 status=enabled
`- 14:0:0:1 sdm 8:192 active ready running
mpathi (1IET 00010003) dm-3 Reddy,VBOX HARDDISK
size=1.0G features='0' hwhandler='0' wp=rw
|-+- policy='round-robin 0' prio=1 status=active
| `- 13:0:0:3 sdk 8:160 active ready running
|-+- policy='round-robin 0' prio=1 status=enabled
| `- 12:0:0:3 sdn 8:208 active ready running
`-+- policy='round-robin 0' prio=1 status=enabled
`- 14:0:0:3 sdp 8:240 active ready running
mpathh (1IET 00010002) dm-2 Reddy,VBOX HARDDISK
size=1.0G features='0' hwhandler='0' wp=rw
|-+- policy='round-robin 0' prio=1 status=active
| `- 12:0:0:2 sdl 8:176 active ready running
|-+- policy='round-robin 0' prio=1 status=enabled
| `- 13:0:0:2 sdj 8:144 active ready running
`-+- policy='round-robin 0' prio=1 status=enabled
`- 14:0:0:2 sdo 8:224 active ready running
[root@server2 ~]#
The IET (iSCSI Enterprise Target) ID should match the ones you see on the Target server.
[root@server1 ~]# tgt-admin -s | grep -e LUN -e IET -e dev
LUN information:
LUN: 0
SCSI ID: IET 00010000
LUN: 1
SCSI ID: IET 00010001
Backing store path: /dev/sdb
LUN: 2
SCSI ID: IET 00010002
Backing store path: /dev/sdc
LUN: 3
SCSI ID: IET 00010003
Backing store path: /dev/sdd

The rest is standard mkfs, mkdir, mount
mkfs.ext4 /dev/mapper/mpathi
mount /dev/mapper/mpathi /srv/multipath/


yum install iscsi-initiator-utils

[root@server2 ~]# iscsiadm -m discovery -t sendtargets -p 192.168.1.95:3260
Starting iscsid: [ OK ]
192.168.1.95:3260,1 iqn.2014-04.be.linux-training:centos65.target1

iscsiadm -m node --targetname iqn.2014-04.be.linux-training:centos65.target1 --portal "192.168.1.95:3260" --op=update --name node.session.auth.username --value=paul

fdisk -l | grep Disk
service iscsi status


------
putty disconnected no supported authentication methods available
Edit the /etc/ssh/sshd_config file.
Change PasswordAuthentication and ChallengeResponseAuthentication to yes.
Restart ssh /etc/init.d/ssh restart.
----
Limit 		     		ext3      ext4 	   XFS
max file size        		2 TiB     16 TiB   8 EiB
max file system size 		16 TiB    16 TiB   16 EiB

max extent size      		4 kiB     128 MiB  8 GiB
max extended attribute size     4 kiB     4 kiB    64 kiB
max inode number                232       232      264


============
extend SAN storage vxresize veritas
e.g. 1) /opt/VRTS/bin/vxresize -F vxfs -g reics09-reics10-datadg MFSDATA5 +100g

e.g. 2) /opt/VRTS/bin/vxresize -F vxfs -g reics09-reics10-datadg HMDDATA +30g

=============
mobaex
#collect passwords from PIM then provide on each prompt
for i in `cat ip`; do scp.exe opsware-agent-70.0.74584.0-linux-6SERVER-X86_64 agent.srv root@$i:/opt;done
#To install SA agent ( all Passwords are stored in mobaex once it executes ssh successfully)
for i in `cat ip`; do ssh root@$i 'cd /opt && ./opsware-agent-70.0.74584.0-linux-6SERVER-X86_64 -s --opsw_gw_addr_list 10.131.40.141:3001 --force_new_device' ;done

eg. for i in `cat test` ; do sshpass -p 'root@123' ssh  root@$i "chmod 777 /opt/opsware-agent-60.0.56685.0-linux-6SERVER-X86_64;" ; done

#To uninstall
for i in `cat ip`; do ssh root@$i 'cd /opt/opsware/agent/bin/ && printf 'yyy' | ./agent_uninstall.sh' ;done


==============

cp -p /etc/passwd /etc/passwd.BKP44
sed -e 's/^$idcadm:/#idcadm:/g' /etc/passwd > test44 ; cat test44 > /etc/passwd
sed -e 's/^rcadmin:/#rcadmin:/g' /etc/passwd > test44 ; cat test44 > /etc/passwd
sed -e 's/^egadmin:/#egadmin:/g' /etc/passwd > test44 ; cat test44 > /etc/passwd

echo "idcadm:x:0:0:Super-User:/root:/usr/bin/bash
rcadmin:x:0:0:Super-User:/root:/usr/bin/bash
egadmin:x:0:0:Super-User:/root:/usr/bin/bash" >> /etc/passwd
pwconv


passwd idcadm
L3tmep@55
==============

test solaris : - 10.131.32.102

=========
zaheer mulla user created with sudo access removed 0 uid
userdel -r dmadmin
cd /home; rm -rf dmadmin

userdel -r oracle;
cd /home; rm -rf oracle

useradd dmadmin ; echo dmadmin@123 | passwd --stdin dmadmin ;echo "dmadmin    ALL=(ALL)       ALL" >> /etc/sudoers

sed -i.bkp 's/dmadmin:x:0:0::/dmadmin:x:1105:1005::/g' /etc/passwd
userdel -r dmadmin;useradd -m -d /home/dmadmin dmadmin ; echo dmadmin@123 | passwd --stdin dmadmin ;echo "dmadmin    ALL=(ALL)       ALL" >> /etc/sudoers

=======
checked upd port access open or not
cat /etc/redhat-release
/etc/init.d/iptables status
/etc/init.d/ip6tables status
sestatus
nc -zv -u 10.129.72.127 9997
nc -zv -u 10.129.72.128 9997
nc -zv -u 10.129.72.129 9997
nc -zv -u 10.129.72.130 9997

Connection to 10.129.72.130 9997 port [udp/palace-6] succeeded!

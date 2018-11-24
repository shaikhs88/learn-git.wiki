FYI..


Oracle RAC settings note: 
-------------------------------
yum install sg3_utils -y
--------------------------
cp -p /etc/sysctl.conf /etc/sysctl.conf-ORG
sed -i 's/kernel.shmall/#kernel.shmall/g' /etc/sysctl.conf
sed -i 's/kernel.shmmax/#kernel.shmmax/g' /etc/sysctl.conf
echo "kernel.shmall=3279547
kernel.shmmax=3700000000
kernel.sem=250 32000 100 142
fs.file-max=327679
net.ipv4.ip_local_port_range=1024 65000
net.core.rmem_default=4194304
net.core.rmem_max=4194304
net.core.wmem_default=262144
net.core.wmem_max=262144
net.ipv4.tcp_rmem=4194304 4194304 4194304
net.ipv4.tcp_wmem=262144 262144 262144 " >> /etc/sysctl.conf
cat /etc/sysctl.conf
----------------------------------------
cp -p /etc/security/limits.conf /etc/security/limits.conf-ORG
echo "oracle soft nofile 131072
oracle hard nofile 131072
oracle soft nproc 131072
oracle hard nproc 131072" >> /etc/security/limits.conf
cat /etc/security/limits.conf
sysctl -p
----------------------------------------
cp -p /etc/pam.d/login /etc/pam.d/login-ORG
echo "session   required   pam_limits.so" >> /etc/pam.d/login
cat /etc/pam.d/login
----------------------------
Hostname change manually
-----------------------------
cat /etc/group | grep dba
groupadd dba
groupadd oinstall
cat /etc/gshadow | grep dba
cat /etc/group | grep dba
useradd -g dba oracle
id oracle
passwd oracle
--------------------
do manuall entry in /etc/hosts file.
-------------------------------
chown oracle:oinstall  /u01
-------------------------
vim /etc/gdm/custom.conf

[security]
DisallowTCP=false
AllowRemoteRoot=true

[xdmcp]
Enable=true
--------- END ----------

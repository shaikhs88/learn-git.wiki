vi /etc/hosts

rpm -qa | grep packagename
yum list installed packagename
yum list packagename*
yum install {package-name}.{architecture}


Run this command
----------
yum install binutils-* -y
yum install compat-* -y
yum install elfutils-* -y
yum install gcc-* -y
yum install glibc-* -y
yum install libaio-* -y
yum install libgcc-* -y
yum install libstdc++-* -y
yum install make-* -y
yum install sysstat-* -y



yum install binutils-2.17.50.0.6
compat-libstdc++-33-3.2.3
compat-libstdc++-33-3.2.3 (32 bit)
elfutils-libelf-0.125
elfutils-libelf-devel-0.125
gcc-4.1.1
gcc-c++-4.1.1
glibc-2.5-12
glibc-2.5-12 (32 bit)
glibc-common-2.5
glibc-devel-2.5
glibc-devel-2.5-12 (32 bit)
libaio-0.3.106
libaio-0.3.106 (32 bit)
libaio-devel-0.3.106
libgcc-4.1.1
libgcc-4.1.1 (32 bit)
libstdc++-4.1.1
libstdc++-4.1.1 (32 bit)
libstdc++-devel 4.1.1
make-3.81
sysstat-7.0.0
yum update ImageMagick* libxml2* rsyslog* qemu-kvm* python* firefox* bind* nss* -y

#yum install binutils-* compat-libstdc* elfutils-libelf-* gcc-* glibc-* libaio-* libgcc-* *libstdc* *libstdc++-* make-* systat-* -y

rpm -qa | grep -i binutils
rpm -qa | grep -i compat-libstdc
rpm -qa | grep -i elfutils-libelf
rpm -qa | grep -i gcc
rpm -qa | grep -i glibc
rpm -qa | grep -i libaio
rpm -qa | grep -i libgcc
rpm -qa | grep -i libstdc
rpm -qa | grep -i libstdc
rpm -qa | grep -i make
rpm -qa | grep -i sysstat

cp -p /etc/sysctl.conf /etc/sysctl.conf.BKP3
echo -e "kernel.shmall=3279547
kernel.shmmax=3700000000
kernel.sem=250 32000 100 142
fs.file-max=327679
net.ipv4.ip_local_port_range=1024 65000
net.core.rmem_default=4194304
net.core.rmem_max=4194304
net.core.wmem_default=262144
net.core.wmem_max=262144
net.ipv4.tcp_rmem=4194304 4194304 4194304
net.ipv4.tcp_wmem=262144 262144 262144
vm.hugetlb_shm_group=501" >> /etc/sysctl.conf


cp -p /etc/security/limits.conf /etc/security/limits.conf.BKP3
echo -e "oracle soft nofile 131072
oracle hard nofile 131072
oracle soft nproc 131072
oracle hard nproc 131072" >> /etc/security/limits.conf

cp -p /etc/pam.d/login /etc/pam.d/login.BKP
echo -e "session required pam_limits.so" >> /etc/pam.d/login

useradd -g dba oracle
useradd nobody ; echo nobody | passwd --stdin nobody

groupadd -g 504 oinstall
groupadd -g 505 dba
useradd -g  dba oracle

If already created , then check from cat /etc/group
OR
usermod -G dba oracle




chown oracle:oinstall /u01

==============


sed -e '/HOSTNAME/s/./\U&/g' /etc/sysconfig/network



#xmanager configuration
yum install libgcc* libXext* libXext* libXrender* libXtst* -y
sed -i 's/id:3:initdefault:/id:5:initdefault:/g' /etc/inittab
cp -p /etc/gdm/custom.conf /etc/gdm/custom.confBKP3
echo "[daemon]

[security]
DisallowTCP=false

[xdmcp]
Enable=true

[greeter]

[chooser]

[debug]" > /etc/gdm/custom.conf

init 6

==============
#!/bin/bash
echo "############################################
##### OS Backup Script Is About To Run #####
############################################"

echo " Creating OS Backup Directory "
server=$(ifconfig  | grep 'inet addr:'| grep -v '127.0.0.1' | cut -d: -f2 | awk '{ print $1}')
mkdir osbkp-$server

cd osbkp-$server

############################################"

echo " Partitions And IP Configurations"

############################################

ifconfig >> ifconfig.txt

ip  r l >> ip.r.l.txt

df -h >> df.h.txt

fdisk -l >> fdisk-l.txt

free -m >> swap.txt

route -n >> route.txt

echo "############################################"

echo " @@@@@@Network Bonding@@@@@@@ "

echo "########ifcfg-bond0##########" >> Bonding.txt

[ -f /etc/sysconfig/network-scripts/ifcfg-bond0 ] && cat /etc/sysconfig/network-scripts/ifcfg-bond0 >> Bonding.txt || echo "bond0 File Does Not Exist"

echo "############################################"

echo "########/proc/net/bonding/bond0##########" >> Bonding.txt

[ -f /proc/net/bonding/bond0 ] && cat /proc/net/bonding/bond0 >> Bonding.txt || echo "/proc/net/bonding/bond0 File Does Not Exist"

echo "############################################"

echo "########/sys/class/net/bond0/bonding/mode##########" >> Bonding.txt

[ -f /sys/class/net/bond0/bonding/mode ] && cat /sys/class/net/bond0/bonding/mode >> Bonding.txt || echo "/sys/class/net/bond0/bonding/mode File Does Not Exist"

echo -e "##################################################" >> Interfaces.txt
echo -e "Link Status and Speed of Interfaces...!!!\n" >> Interfaces.txt

/bin/ls -l /etc/sysconfig/network-scripts/ifcfg-* | awk -F' ' '{print$9}' | cut -d- -f3 > inter
for i in `cat inter`
do
echo -e "\n" >> Interfaces.txt
echo "===============================" >> Interfaces.txt
echo "Details of Interface $i" >> Interfaces.txt
echo "===============================" >> Interfaces.txt
ethtool $i  | grep -E 'Link detected:|Speed' >> Interfaces.txt ; done
rm -rf inter

echo "####################################################"
echo " Taking Backup Of /etc/ and /boot/ Directories"
echo "###################################################"

/bin/tar -zcvf osbkp.tar.gz /etc/ /boot/

echo "##### End Of Script #####"

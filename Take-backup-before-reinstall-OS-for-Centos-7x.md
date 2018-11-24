#!/bin/bash
server=`ifconfig |grep inet |egrep -v '127|192' |cut -d: -f2 |awk '{print $2}'`

echo "##### OS-details stored in /mnt/$server #####"
echo "##### OS-details stored in /mnt/$server #####" > /mnt/$server
sleep 2
echo "######### hostname  #########"
echo "######### hostname  #########" >> /mnt/$server
hostname >> /mnt/$server
sleep 1
echo "######### partition details #########"
echo "######### partition details #########" >> /mnt/$server
df -h >> /mnt/$server
sleep 1
echo "############# IP details ############"
echo "############# IP details ############" >> /mnt/$server
ip r >> /mnt/$server
sleep 1
echo "############# rount getway ############"
echo "############# rount getway ############" >> /mnt/$server
route -n >> /mnt/$server
echo "############## ifcfg details ############"
echo "############## ifcfg details ############" >> /mnt/$server
for i in ifcfg-ens* ;do cat /etc/sysconfig/network-scripts/$i >> /mnt/$server ; done
sleep 2
echo "###### ifcfg stored in /mnt/$server ##########"
echo "###### ifcfg stored in /mnt/$server ##########" >> /mnt/$server
echo "#########server type ##########"
echo "#########server type ##########" >> /mnt/$server
dmidecode -s system-serial-number >> /mnt/$server
echo "######## Swap details #######"
echo "######## Swap details #######" >> /mnt/$server
free -g >> /mnt/$server
echo "############# /etc/fstab ############"
echo "############# /etc/fstab ############" >> /mnt/$server
cat /etc/fstab >> /mnt/$server

cd /etc/sysconfig/network-scripts/

ls

#!/bin/bash
for i in em* ; do ethtool $i | grep "Link detected: yes"
if [ $? -eq 0 ] ; then
cp -p ifcfg-$i ifcfg-$i.BKP
echo -e "DEVICE=
TYPE=Ethernet
ONBOOT=yes
BOOTPROTO=none" > ifcfg-$i
read $IPADDR -p "ENTER The IPADDR for $i:" a
echo IPADDR=$a  >> ifcfg-$i
echo -n "NETMASK=255.255.255.0"  >> ifcfg-$i
fi
done


for i in em1  em2  em3  em4 ; do ifdown $i ; done


for i in em1  em2  em3  em4 ; do ifup $i ; done
for i in  em1  em2  em3  em4 ; do ethtool $i ; done

for i in ifcfg-em1 ifcfg-em2 ifcfg-em3 ifcfg-em4 ; do sed -i 's/ONBOOT=no/ONBOOT=yes/g' $i ; sed -i 's/BOOTPROTO=dhcp/BOOTPROTO=none/g' $i; done


10.131.46.17
10.131.46.18
10.131.46.19
10.131.46.20
10.131.46.21
10.131.46.22
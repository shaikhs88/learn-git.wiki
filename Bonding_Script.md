########################################
##Created By Ajay Dalvi & Sharjeel Nabi#
########################################

#!/bin/bash

echo -e "##################################################"
echo -e "Checking Link Status and Speed of Interfaces...!!!\n"

/bin/ls -l /etc/sysconfig/network-scripts/ifcfg-* | awk -F' ' '{print$9}' | cut -d- -f3 > inter
for i in `cat inter`
do
echo -e "\n"
echo "==============================="
echo "Details of Interface $i"
echo "==============================="
ethtool $i  | grep -E 'Link detected:|Speed' ; done

read -p "Are you sure you want to Proceed Bonding...? <y/N> " prompt
if [[ $prompt == "y" || $prompt == "Y" || $prompt == "yes" || $prompt == "Yes" ]]
then
echo -e "##################################################"
echo -e "Created new Directory /opt/NWinterfaces for Backup of files of ifcfg-* interfaces\n"

mkdir /opt/NWinterfaces
mv /etc/sysconfig/network-scripts/ifcfg-eth* /opt/NWinterfaces
mv /etc/sysconfig/network-scripts/ifcfg-p* /opt/NWinterfaces

echo -e "##################################################"
echo -e "Proceed for Bonding on Desired Interfaces...!!!\n"

function press_enter
{
    echo ""
    echo -n "Press Enter to continue"
    read
    clear
}

selection=
until [ "$selection" = "0" ]; do
    echo ""
    echo "PROGRAM MENU"
    echo "1 - eth0"
    echo "2 - eth1"
    echo "3 - p1p1"
    echo "4 - p1p2"
    echo "5 - p2p1"
    echo "6 - p2p2"
    echo "7 - p3p1"
    echo "8 - p3p2"
    echo "9 - p4p1"
    echo "10 - p4p2"
    echo "11 - p5p1"
    echo "12 - p5p2"
    echo "13 - p6p1"
    echo "14 - p6p2"
	maheshdes1908@
	satguru@nirankar123
    echo "15 - p7p1"
    echo "16 - p7p2"
    echo "17 - p8p1"
    echo "18 - p8p2"
    echo "19 - p9p1"
    echo "20 - p9p2"
    echo "21 - p10p1"
    echo "22 - p10p2"
    echo "23 - bond0"
    echo ""
    echo "0 - exit program"
    echo ""
    echo -n "Enter selection: "
    read selection
    echo ""
    case $selection in
        1 ) /bin/echo "DEVICE=eth0
	BOOTPROTO=none
	ONBOOT=yes
	MASTER=bond0
	SLAVE=yes
	USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-eth0;
	press_enter ;;

	2 ) /bin/echo "DEVICE=eth1
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-eth1;
        press_enter ;;
	
	3 ) /bin/echo "DEVICE=p1p1
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p1p1;
        press_enter ;;

	4 ) /bin/echo "DEVICE=p1p2
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p1p2;
        press_enter ;;

	5 ) /bin/echo "DEVICE=p2p1
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p2p1;
        press_enter ;;

	6 ) /bin/echo "DEVICE=p2p2
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p2p2;
        press_enter ;;

	7 ) /bin/echo "DEVICE=p3p1
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p3p1;
        press_enter ;;

	8 ) /bin/echo "DEVICE=p3p2
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p3p2;
        press_enter ;;

	9 ) /bin/echo "DEVICE=p4p1
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p4p1;
        press_enter ;;


	10 ) /bin/echo "DEVICE=p4p2
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p4p2;
        press_enter ;;


	11 ) /bin/echo "DEVICE=p5p1
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p5p1;
        press_enter ;;


	12 ) /bin/echo "DEVICE=p5p2
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p5p2;
        press_enter ;;



	13 ) /bin/echo "DEVICE=p6p1
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p6p1;
        press_enter ;;


	14 ) /bin/echo "DEVICE=p6p2
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p6p2;
        press_enter ;;


	15 ) /bin/echo "DEVICE=p7p1
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p7p1;
        press_enter ;;


	16 ) /bin/echo "DEVICE=p7p2
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p7p2;
        press_enter ;;



	17 ) /bin/echo "DEVICE=p8p1
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p8p1;
        press_enter ;;


	18 ) /bin/echo "DEVICE=p8p2
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p8p2;
        press_enter ;;


	19 ) /bin/echo "DEVICE=p9p1
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p9p1;
        press_enter ;;


	20 ) /bin/echo "DEVICE=p9p2
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p9p2;
        press_enter ;;



	21 ) /bin/echo "DEVICE=p10p1
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p10p1;
        press_enter ;;


	22 ) /bin/echo "DEVICE=p10p2
        BOOTPROTO=none
        ONBOOT=yes
        MASTER=bond0
        SLAVE=yes
        USERCTL=no" > /etc/sysconfig/network-scripts/ifcfg-p10p2;
        press_enter ;;


	23 ) /bin/echo "DEVICE=bond0
	USERCTL=no
	BOOTPROTO=none
	ONBOOT=yes" > /etc/sysconfig/network-scripts/ifcfg-bond0;
	
	read -p "ENTER IPADDR:" a
	echo "IPADDR=$a"  >> /etc/sysconfig/network-scripts/ifcfg-bond0;
	read -p "ENTER GATEWAY:" a
	echo "GATEWAY=$a"  >> /etc/sysconfig/network-scripts/ifcfg-bond0;
	read -p "ENTER NETMASK:" a
	echo "NETMASK=$a"  >> /etc/sysconfig/network-scripts/ifcfg-bond0;

	read -p "ENTER MODE:" b
	echo  -e BONDING_OPTS=\"mode=$b miimon=100\"  >> /etc/sysconfig/network-scripts/ifcfg-bond0;

	
	
	/bin/echo "alias bond0 bonding 
	options bond0 mode=$b miimon=100" >> /etc/modprobe.d/bonding.conf;
 
	/sbin/modprobe bonding;

	
	/etc/init.d/network restart;
	
	sleep 15;
	/bin/cat /proc/net/bonding/bond0;


	press_enter ;;

        0 ) exit ;;
        * ) echo "Please enter 1, 2, or 0"; press_enter
case
done
fi

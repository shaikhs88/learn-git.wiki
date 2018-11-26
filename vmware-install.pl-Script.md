mkdir /mnt
mount /dev/cdrom /mnt
tar -zxvf /mnt/*.tar.gz -C /tmp
cd /tmp/vmware-tools-distrib/
#For RHEL
printf '\n' | ./vmware-install.pl

#For Ubuntu
printf 'yes\n' | ./vmware-install.pl


#Please remove cdrom urgently

#############################
vi hrd.sh
i

press escape

ZZ
sh hrd.sh

cat /etc/grub.conf

sed -i 's/password/#password/g' /boot/grub/grub.conf

cat /etc/grub.conf

reboot

cat /etc/grub.conf

sed -i 's/#password/password/g' /boot/grub/grub.conf

cat /etc/grub.conf

-------
#VA error
cp -p cat /etc/sysconfig/init cat /etc/sysconfig/init.BKP3
sed -i 's/SINGLE=/sbin/sushell/#SINGLE=/sbin/sushell/g' cat /etc/sysconfig/init
echo "SINGLE=/sbin/sulogin" >> /etc/sysconfig/init

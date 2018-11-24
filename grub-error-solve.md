grep boot=/dev /boot/grub/grub.conf

mkdir /mnt/boot
# mount /dev/sda1 /mnt/boot

cat /mnt/boot/grub/device.map
~~~~~~~~~~~~~~~~~~~~~~~~~
grub --device-map /mnt/boot/grub/device.map

grub> root (hd0,0)

grub> setup (hd0)

grub> quit
~~~~~~~~~~~~~~~~~~~~~~~~~
to solve grub error 
https://access.redhat.com/solutions/1521
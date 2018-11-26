Command to scan the luns on linux


echo "- - -" > /sys/class/scsi_host/host0/scan
echo "- - -" > /sys/class/scsi_host/host1/scan
echo "- - -" > /sys/class/scsi_host/host2/scan
echo "- - -" > /sys/class/scsi_host/host3/scan
echo "- - -" > /sys/class/scsi_host/host4/scan
echo "- - -" > /sys/class/scsi_host/host5/scan
echo "- - -" > /sys/class/scsi_host/host6/scan
mpathconf --enable --with_multipathd y
mpathconf --enable --user_friendly_names y
mpathconf –enable
service multipathd restart
cp /usr/share/doc/device-mapper-multipath-0.4.9/multipath.conf.synthetic /etc/multipath.conf



Multipath using SAN
######## Device Mapper Multipathing ######## 


Note1: internal disks (sda - sde)

Note2:
When the user_friendly_names configuration
option is set to yes, the name of the multipath device is set to mpathn.
When new devices are brought under the control of DM-Multipath, the new devices may be seen in
three different places under the /dev directory: /dev/mapper/mpathn, /dev/mpath/mpathn, and
/dev/dm-n.

• The devices in /dev/mapper are created early in the boot process. Use these devices to access
the multipathed devices, for example when creating logical volumes.

• The devices in /dev/mpath are provided as a convenience so that all multipathed devices can
be seen in one directory. These devices are created by the udev device manager and may not be
available on startup when the system needs to access them. Do not use these devices for creating
logical volumes or filesystems.

• Any devices of the form /dev/dm-n are for internal use only and should never be used.


Note3: The default value of path_grouping_policy is set to failover
Specifies the default path grouping policy to apply to unspecified
path_grouping_policy
multipaths. Possible values include:
failover = 1 path per priority group
multibus = all valid paths in 1 priority group

----------------------------------------------------------------------------------------------------------------------------------------------------


1. Install device-mapper-multipath rpm.
# rpm -ivh device-mapper-multipath-0.4.7-8.el5.i386.rpm


2. Edit the /etc/multipath.conf

-----------------------------------------------
blacklist {
devnode "^sd[a-e]"
devnode "^(ram|raw|loop|fd|md|dm-|sr|scd|st)[0-9]*"
}

defaults {
user_friendly_names yes
path_grouping_policy multibus
}
----------------------------------------------

3. Save the configuration file and exit the editor.


4. Execute the following commands:

# modprobe dm-multipath
# service multipathd start
# multipath -v2
# multipath -F ---> (flush disks blacklist)


5. Execute the following command to ensure sure that the multipath daemon starts on bootup:

# chkconfig multipathd on


6. Show Configured Multipaths.

# dmsetup ls --target=multipath
mpath0 (253, 1)
# multipath -ll


7. Format and mount Device
Note: Fdisk cannot be used with /dev/mapper/[dev_name] devices. Use fdisk on the underlying disks and execute the following command when device-mapper multipath maps the device to create a /dev/mapper/mpath[n] device for the partition.

# fdisk /dev/sdf

# kpartx -a /dev/mapper/mpath0

# ls /dev/mapper/*
mpath0 mpath0p1

# mkfs.ext3 /dev/mapper/mpath0p1

# mount /dev/mapper/mpath0p1 /mnt/san

After that /dev/mapper/mpath0p1 is the first partition on the multipathed device.

--------------------------------------------------------------------------------------------------------------------------------


######## Multipathing with mdadm ######## 

The md multipathing solution is only a failover solution what means that only one path is used at one time and no load balancing is made.
Start the MD Multipathing Service

# chkconfig mdmpd on

# /etc/init.d/mdmpd start

On the first Node (if it is a shared device)
Make Label on Disk

# fdisk /dev/sda
Disk /dev/sda: 42.9 GB, 42949672960 bytes
64 heads, 32 sectors/track, 40960 cylinders
Units = cylinders of 2048 * 512 = 1048576 bytes

Device Boot Start End Blocks Id System
/dev/sda1 1 40960 41943024 fd Linux raid autodetect


# partprobe

Bind multiple paths together

# mdadm --create /dev/md4 --level=multipath --raid-devices=2 /dev/sda1 /dev/sdb1


Get UUID

# mdadm --detail /dev/md4
UUID : b13031b5:64c5868f:1e68b273:cb36724e

Set md configuration in config file

# vim /etc/mdadm.conf

# Multiple Paths to RAC SAN
DEVICE /dev/sd[qrst]1
ARRAY /dev/md4 uuid=b13031b5:64c5868f:1e68b273:cb36724e


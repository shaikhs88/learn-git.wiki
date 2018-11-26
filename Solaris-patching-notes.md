pkg info entire
pkg publisher
mount –F nfs 10.128.7.11:/repository/s11.3.14.6 /mnt
pkg set-publisher –G ‘*’ –M ‘*’ –g file:///mnt/ solaris
pkg update --accept

~~~~~~~~~~~~~~~~~~~~~~~~~~
pkg publisher
mount -F nfs 10.128.7.11:/repository/s11.2 /mnt
pkg set-publisher -G '*' -M '*' -g file:///mnt/ solaris
echo $? if error <pkg change-facet facet.version-lock.*=false >
pkg update --accept

------------------
10.128.47.250
VA-10.128.47.250-PHY

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
28th December 2017
Created by Sujeet
***** Solaris Prerequisites Check *****
Commands for backup before patching:
1) # pkg info entire
Show all packages information, which is installed and which versions are available.
2) # df –h
Take backup including SWAP space
3) # cat /etc/vfstab
Like /etc/fstab in RHEL/CentOS, take backup for reference.
4) # cat /etc/inet/hosts
Check HOSTNAME information and take backup if required.
5) # ipadm show-addr # ipadm # ifconfig -a
To check all IP address and details.
6) # netstat –rm
To check all details about streams allocation and Routing Table
7) # pkg publisher
To check package mount point
PUBLISHER TYPE STATUS P LOCATION
solaris origin online F file:///mnt/ ( Example: from mounted system)
******* Patching Commands *******
1. # beadm list
It will show backup status taken or not
2. # beadm create Solaris-12
If taken recent backup then create backup by above command with unused name.
3. # mount –F nfs 10.128.7.11:/repository/s11.3.14.6 /mnt
Need to mount updated repository which we want to update. Server 10.128.7.11 is centralised repository server
4. # beadm destroy Solaris-12
If duplicate or need to delete, we can delete by above command.
5. # pkg set-publisher –G ‘*’ –M ‘*’ –g file:///mnt/ Solaris
Set package for patching.
6. # pkg unset-publisher opscenter/cacao/mp-re
If facing issue with packages then we can unset, when we will unset packages it will show three names like : opscenter
: Cacao
: mp-re
7. # pkg set-publisher –G ‘*’ –M ‘*’ –g file:///mnt/ Solaris
Again set package and try below command.
8. # pkg update –accept
It will show we in-progress status in (%)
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
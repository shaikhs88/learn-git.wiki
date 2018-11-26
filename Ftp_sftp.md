
anon_root=/data/directory
anonymous_enable=NO
chroot_local_user=YES
useradd -g ftp-users -d /home/ftp-docs user1
chown root:ftp-users /home/ftp-docs/*
chmod 740 /home/ftp-docs/*

in fstab file defaults,acl
remount in rw mode
setfacl -m u:pnocuser:rwx /ftp
chgrp pnocuser /ftp
restart vsftp 


~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

ftp
CIr9<5Gv

pam_service_name=vsftpd
userlist_enable=YES
tcp_wrappers=YES
anonymous_enable=NO
anon_root=/ftp
#chroot_local_user=YES

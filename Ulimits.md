sed -i 's/password/#password/g' /boot/grub/grub.conf
init 6


search if already these 2 entries existed;
[root@SIDCTIBCOBW12 ~]#cat /etc/sysctl.conf
kernel.threads-max=150000
fs.file-max = 350000

NOW ====

[root@SIDCTIBCOBW12 ~]# cat /etc/security/limits.d/90-nproc.conf
# Default limit for number of user's processes to prevent
# accidental fork bombs.
# See rhbz #432903 for reasoning.
*          soft     nproc          65000
*          hard     nproc          65000
*          soft     nofile         350000
*          hard     nofile         350000

put # on below 2 lines if exists,

#*          soft    nproc     65000
#root       soft    nproc     unlimited

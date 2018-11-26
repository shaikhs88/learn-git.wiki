  214  for i in `ls` ; do rpm -Uvh $i --nodeps ; done
  215  ls
  216  rpm -Uvh kernel-headers-2.6.32-573.12.1.el6.x86_64.rpm --nodeps
  217  rpm -Uvh kernel-2.6.32-573.12.1.el6.x86_64.rpm --nodeps
  218  yum list --showduplicates kernel
  219  cat /etc/yum.repos.d/client.repo
  220  yum clean all
  221  rm /var/lib/rpm/__db*
  222  yum repolist
  223  yum check-update | grep kernel
  224  ls
  225  mkdir localyum
  226  mv kernel-* /tmp/localyum/
  227  yum install createrepo
  228  yum clean all
  229  rm /var/lib/rpm/__db*
  230  yum clean all
  231  yum install createrepo
  232  rpm -qa | grep kernel
  233  cd /var/lib
  234  ls
  235  cd rpm/
  236  ls
  237  cd ..
  238  tar -cvf rpmdb.tar rpm
  239  find rpm/* ! -name Packages -delete
  240  rpm --rebuilddb
  241  yum clean all
  242  yum install createrepo
  243  cd /tmp/
  244  ls
  245  createrepo --database localyum
  246  cat /etc/yum.repos.d/client.repo
  247  pwd && vi /etc/yum.repos.d/client.repo
  248  yum cleana ll
  249  yum repolist
  250  yum install kernel
  251  yum check-update | grep kernel
  252  yum update kernel-2.6.32-573.12.1.el6
  253  mv dracut-kernel-004-388.el6.noarch.rpm localyum/
  254  createrepo --database localyum
  255  yum update kernel-2.6.32-573.12.1.el6
  256  yum clean all
  257  yum update kernel-2.6.32-573.12.1.el6
  258  rpm -qa | grep dracut
  259  pwd && vi /etc/yum.repos.d/client.repo
  260  ls local*
  261  yum update kernel-2.6.32-573.12.1.el6
  262  yum clean all
  263  yum update kernel-2.6.32-573.12.1.el6
  264  yum clean all
  265  createrepo --database localyum
  266  yum update kernel-2.6.32-573.12.1.el6
  267  ls
  268  uname -r
  269  vi /etc/grub.conf
  270  ip r
  271  init 6
  272  uname -r
  273  ls /tmp/
  274  cat /etc/yum.repos.d/client.repo
  275  history
[root@MRKTPSTRWMSAG ~]# cat /etc/yum.repos.d/client.repo
[client]
name="Local Repository"
baseurl=http://10.128.96.91/repo
baseurl=file:///tmp/localyum
gpgcheck=0
enabled=1

[root@MRKTPSTRWMSAG ~]# uname -r
2.6.32-573.12.1.el6.x86_64
[root@MRKTPSTRWMSAG ~]#

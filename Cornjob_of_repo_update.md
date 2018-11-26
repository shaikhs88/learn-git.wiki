cronjob settings 10.128.96.90

 971  history | grep rsync
  972  /usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/* root@10.128.96.91:/var/www/html/repo/
  973  /usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/* root@10.128.96.95:/var/www/html/repo/
  974  elinks http://www.redhat.com
  975  history | grep reposync
  976  /usr/bin/reposync -n -p /var/www/html/repo/
  977  history
  978  ip r
  979  /usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/* root@10.128.96.95:/var/www/html/repo/
  980  /usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/* root@10.128.96.91:/var/www/html/repo/
  981  /usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/* root@10.128.96.95:/var/www/html/repo/


RHEL 5 .92

reposync -n -p /var/www/html/rhelupdate5/
yum update
createrepo --database /var/www/html/rhelupdate5/
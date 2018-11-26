10.128.3.16
root root@123
/var/log/syslog-ng
ls -lrth
date should be seen there for file name


===============
insert a line below a line / pattern

sed -i '/find/a chown -R nfsnobody *' /home/logrotate

===============





#/bin/gzip -c /home/messages > /home/messages-`date +"%Y%m%d"`.gz
#>/home/messages
/etc/init.d/syslog-ng stop
#/bin/gzip -c /var/log/syslog-ng/10.67.137.250/messages > /var/log/syslog-ng/10.67.137.250/old/messages-`date +"%Y%m%d"`.gz
#> /var/log/syslog-ng/10.67.137.250/messages
############################################################
mkdir -p /rotatelog/10.66.2.60/old
cd /var/log/syslog-ng/10.66.2.60/
gzip messages
mv messages.gz /rotatelog/10.66.2.60/old/messages-`date +"%Y%m%d"`.gz
cd /rotatelog/10.66.2.60/old
find -mtime +35 -exec rm {} \;

##############################################################

mkdir -p /rotatelog/10.67.137.250/old
cd  /var/log/syslog-ng/10.67.137.250/
gzip messages
mv messages.gz /rotatelog/10.67.137.250/old/messages-`date +"%Y%m%d"`.gz
cd  /rotatelog/10.67.137.250/old
find -mtime +35 -exec rm {} \;

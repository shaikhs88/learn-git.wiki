[root@SIDCRH6REPO ~]# crontab -l
0 5 * * * /usr/sbin/aide --check
0 5 * * * /usr/sbin/aide --check
* */2 */15 * * /usr/bin/reposync -n -p /var/www/html/repo/ &
5 23 4 */2 * /usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/rhel-6-server-rpms/Packages/* root@10.128.96.91:/var/www/html/repo/rhel-6-server-rpms/ &
5 2 4 */2 * /usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/rhel-6-server-rpms/Packages/* root@10.128.96.95:/var/www/html/repo/rhel-6-server-rpms/ &


=================================
[root@SIDCRH6RP1 ~]# crontab -l
0 5 * * * /usr/sbin/aide --check
10 5 4 */2 * /usr/bin/createrepo --update /var/www/html/repo &

=================================
gaTbWg=E2,l/>@

[root@SIDCRH6REPO ~]# spacewalk-channel --list
rhel-x86_64-server-6
rhel-x86_64-server-6-rhscl-1
rhel-x86_64-server-dts-6
rhel-x86_64-server-dts2-6
rhel-x86_64-server-optional-6
rhel-x86_64-server-rh-common-6
rhel-x86_64-server-rhsclient-6
=================================
To register ;
spacewalk-channel --add -c rhel-x86_64-server-6 -c rhel-x86_64-server-rh-common-6 -c rhn-tools-rhel-x86_64-server-6  --user reliancepetro --password ril@enp@2013
-----------------------
To add channel
spacewalk-channel --add -c rhel-x86_64-server-6   --user reliancepetro --password ril@enp@2013
-----------------------
Sync 5 direcroties
-----------------------
rhel-6-server-optional-rpms
rhel-6-server-rpms
rhel-server-dts2-6-rpms
rhel-server-dts-6-rpms
rhel-server-rhscl-6-rpms

/usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/rhel-6-server-rpms/Packages/* root@10.128.96.95:/var/www/html/repo/rhel-6-server-rpms/ &
/usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/rhel-6-server-rpms/Packages/* root@10.128.96.91:/var/www/html/repo/rhel-6-server-rpms/ &

/usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/rhel-6-server-optional-rpms/Packages/*  root@10.128.96.91:/var/www/html/rhel-6-server-optional-rpms/ &
/usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/rhel-6-server-optional-rpms/Packages/*  root@10.128.96.95:/var/www/html/rhel-6-server-optional-rpms/ &

/usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/rhel-server-dts-6-rpms/Packages/*  root@10.128.96.91:/var/www/html/repo/rhel-server-dts-6-rpms/ &
/usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/rhel-server-dts-6-rpms/Packages/*  root@10.128.96.95:/var/www/html/repo/rhel-server-dts-6-rpms/ &

/usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/rhel-server-dts2-6-rpms/Packages/*  root@10.128.96.91:/var/www/html/repo/rhel-server-dts2-6-rpms/ &
/usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/rhel-server-dts2-6-rpms/Packages/*  root@10.128.96.95:/var/www/html/repo/rhel-server-dts2-6-rpms/ &
  
/usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/rhel-server-rhscl-6-rpms/Packages/*  root@10.128.96.91:/var/www/html/repo/rhel-server-rhscl-6-rpms/ &
/usr/bin/rsync -avzhe ssh --progress /var/www/html/repo/rhel-server-rhscl-6-rpms/Packages/*  root@10.128.96.95:/var/www/html/repo/rhel-server-rhscl-6-rpms/ &
 
=======================================

59 */6 * * * script.sh | mail -s "Subject of Mail" someother@address.com
MAILTO=email@example.com

collect output and send an email
/root/myscript.sh 2>&1 | tee output.txt | mail -s "Email subject" me@mymail.com

=======================================
#!/bin/bash
dir=/var/www/html/repo/rhel-6-server-rpms/Packages
rm -rf rhel-6-server-rpms-OUTPUT.txt
/usr/bin/rsync -avzhe ssh --progress $dir/* root@10.128.96.95:$dir/ >> rhel-6-server-rpms-OUTPUT.txt

if [ $? -eq 0 ]
then  
echo 'PFA for Logs of Successful CronJob' | mailx -s 'Cron Job Succeded' -a rhel-6-server-rpms-OUTPUT.log sharjeel.nabi@ril.com
else
echo 'PFA for Logs of Failed CronJob' | mailx -s 'Cron Job Failed' -a rhel-6-server-rpms-OUTPUT.log sharjeel.nabi@ril.com
fi
done
=======================================
CENTOS
wget -r --directory-prefix=/var/centos http://vault.centos.org/5.11/os/x86_64/CentOS/
export http_proxy=fpproxy.in.ril.com:8080
export https_proxy=fpproxy.in.ril.com:8080
echo $http_proxy
update-ca-trust force-enable
update-ca-trust extract
cd /etc/pki/ca-trust/source/anchors
=============

For Cent OS
--------------
/etc/profile
export http_proxy=fpproxy.in.ril.com:8080
export https_proxy=fpproxy.in.ril.com:8080

wget -c -N http://mirror.centos.org/centos/6.9/updates/x86_64/Packages/

createrepo --database /var/www/html/repo/centos7.3.1611-updatesrepo/ && createrepo --database /var/www/html/repo/centos7.3.1611repo/ && createrepo --database /var/www/html/repo/centos5.11repo/ && createrepo --database /var/www/html/repo/centos6.9repo/ && createrepo --database /var/www/html/repo/centos6.9-updatesrepo/

----------
For RHEL 7
----------
cd /var/www/html/RHEL7REPO/rhel-7-server-rpms
ls -lrt
find . -perm 750
find . -perm 750 -exec chmod 644 {} \; #change permission of newly added rpms
createrepo --database  /var/www/html/RHEL7REPO/rhel-7-server-rpms/

For 10.131.30.140 & 10.131.30.140 RHEL7 servers
/usr/bin/rsync -avzhe ssh --progress root@10.128.96.233:/var/www/html/RHEL7REPO/ /var/www/html/RHEL7REPO/
createrepo --database /var/www/html/RHEL7REPO/rhel-7-server-rpms/
#for duplicate packages
rpmdb --rebuilddb
package-cleanup --dupes
yum-complete-transaction --cleanup-only && yum-complete-transaction

---------
wget -r --directory-prefix=/test http://mirror.centos.org/centos/6.9/os/x86_64/Packages/
mkdir /test-updates6.9
http://mirror.centos.org/centos/6.9/updates/x86_64/Packages/


[root@SIDCCENTOSREPO test]# df -h
Filesystem                 Size  Used Avail Use% Mounted on
/dev/mapper/vg_00-lv_root   69G   35G   32G  53% /
tmpfs                      3.9G  232K  3.9G   1% /dev/shm
/dev/sda1                 1008M   63M  895M   7% /boot
/dev/mapper/vg_00-lv_var   414G  353G   40G  90% /var
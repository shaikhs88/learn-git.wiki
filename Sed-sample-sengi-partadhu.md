sed -e 's/e/a' test.fstab
  890  sed -e 's/e/a' 1
  891  sed -e 's/e/a/g' 1
  892  sed -e 's/e/a/' 1
  893  cat 1
  894  sed -i.bkp 's/e/a/' 1
  895  cat 1
  896  cat 1.bkp
  897  cat /etc/fstab
  898  grep root /etc/fstab
  899  grep vg /etc/fstab
  900  #sed -e 's\sap/ s/vg/vg1/g' /etc/fstab
  901  cp -p /etc/fstab /etc/fstab.org
  902  sed -e 's\sap/ s/vg/vg1/g' /etc/fstab.org
  903  sed -e 's\sap/ /vg/vg1/g' /etc/fstab.org
  904  sed -e 'sap\s/ s/vg/vg1/g' /etc/fstab.org
  905  sed -e 'sap\s/ s/vg/vg1/' /etc/fstab.org
  906  sed -e '/sap\s/ s/vg/vg1/' /etc/fstab.org
  907  grep ^# /etc/fstab
  908  grep -v ^# /etc/fstab
  909  grep -v ^#|^$ /etc/fstab
  910  grep -Ev '^#|^$' /etc/fstab
  911  for i in seq [1 to 10] ;do echo $i;done
  912  for i in {1..10};do echo $i;done
  913  for i in {1..10};do echo $i;done > 1
  914  cat 1
  915  server=`ifconfig | awk -F':' '/inet addr/&&!/127.0.0.1/{split($2,_," ");print _[1]}' | grep -v virbr`
  916  echo $server
  917  ip r
  918  ip r | grep ens
  919  ip r | grep ens | awk '{print$9}'
  920  ifconfig
  921  server=`ifconfig | awk -F':' '/inet/&&!/127.0.0.1/{split($2,_," ");print _[1]}' | grep -v virbr`
  922  echo $server
  923  cut -d: -f1 /etc/passwd
  924  id -u anu
  925  id anu
  926  id -u anu
  927  id -u john
  928  id -u ftp
  929  #awk -F: '{ print "UID 0 Accounts are Below. Please do block if its not neccessary\n" $1 }' /etc/passwd
  930  awk -F: '{print$1 }' /etc/passwd
  931  awk -F: '{print$1}' /etc/passwd
  932  awk -F: '{print "UID 0 Accounts are Below. Please do block if its not neccessary\n" $1}' /etc/passwd
  933  awk -F: '($3 == 0){print "UID 0 Accounts are Below. Please do block if its not neccessary\n" $1}' /etc/passwd
  934  awk -F: '($3 == 0){print "UID 0 Accounts are Below. Please do block if its not neccessary\n" $1}' /etc/passwd | grep -v root
  935  vi /etc/passwd
  936  awk -F: '($3 == 0){print "UID 0 Accounts are Below. Please do block if its not neccessary\n" $1}' /etc/passwd | grep -v root
  937  vi /etc/passwd
  938  cat /etc/motd
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
#!/bin/bash
OSversion=RHEL7.4
if [ "$OSversion" == "RHEL7.4" ]
then
echo "7.4"
else
echo "no issue"
fi

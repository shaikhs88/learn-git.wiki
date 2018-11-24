#!/bin/bash
echo "Please wait.....Password checking is in progess..."
for i in `cat /ips`
do
for j in `cat /pass`
do
/usr/local/bin/sshpass  -p "$j" ssh root@$i 'yum clean all ; yum repolist; yum install zsh* -y'
if [ $? -eq 0 ]
then
echo "$i correct password is $j" >> IPsWithCorrectPasswords
echo "Done... Please read IPsWithCorrectPasswords file for results having correct password"
exit
fi
done
done
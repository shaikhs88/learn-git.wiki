cp /etc/passwd /tmp/passwd.`date +%d-%m-%y-%T`
echo $?
sed -e ' s/1000/0/g' /etc/passwd


useradd -ou 0 -g 0 idcadm

grep dmadmin /etc/passwd

echo "oracle@123" | passwd --stdin oracle

 chage -M 99999 -E -1 oracle

#!/bin/bash
cat <<EOF> services.txt
network
iptables
nfs
EOF

for i in `cat services.txt`
do
chkconfig --list $i > abc.txt
awk '{print $5,$7}' abc.txt | grep "3:on 5:on" > out.txt
if [ $? -eq 0 ]; then
echo "Disable service $i from 0 to 6 " >> enable.txt
else echo "Enable $i from 0 to 6 level"  >> disable.txt
fi
done
rm -rf abc.txt out.txt services.txt

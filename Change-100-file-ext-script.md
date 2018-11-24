==> create user with password in single cmd
for i in `cat /mnt/test` ;do useradd $i ; echo "x" |passwd --stdin $i ;done	
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

==> rename 100 file extension different extension in single cmd
for i in *.mp4 ;do mv $i `basename $i .mp4`.mp3 ;done	
or
for f in `find /mnt/ -iname '*.mp3' -type f -print`;do  mv "$f" ${f%.mp3}.mp4; done
	
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

==> filter user name from passwd file
awk -F:  '{ if ($3 >= 1000) print $1}' passwd				
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

==> filter UID 0 Accounts all user from passwd file
awk -F: '{print "UID 0 Accounts are Below. Please do block if its not neccessary\n" $1}' /etc/passwd
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

==> filter UID 0 for root user from passwd file
awk -F: '($3 == 0){print "UID 0 Accounts are Below. Please do block if its not neccessary\n" $1}' /etc/passwd 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

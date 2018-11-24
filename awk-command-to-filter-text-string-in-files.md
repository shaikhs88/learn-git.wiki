(.) it matches any single character except a newline.
(*) it matches zero or more existences of the immediate character preceding it.
[ character(s) ] it matches any one of the characters specified in character(s), one can also use a hyphen (-) to mean a range of characters such as [a-f], [1-5], and so on.
^ it matches the beginning of a line in a file.
$ matches the end of line in a file.
\ it is an escape character.

[0-9] means a single number
[a-z] means match a single lower case letter
[A-Z] means match a single upper case letter
[a-zA-Z] means match a single letter
[a-zA-Z 0-9] means match a single letter or number

FILENAME : current input file name( do not change variable name)
FR : number of the current input line (that is input line 1, 2, 3… so on, do not change variable name)
NF : number of fields in current input line (do not change variable name)
OFS : output field separator
FS : input field separator
ORS : output record separator
RS : input record separator

The general syntax of awk is: awk 'script' filename / awk options 'selection _criteria {action }' input-file > output-file
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
awk '//{print}' passwd
awk '/home/{print}' passwd
awk '/h.m/{print}' passwd
awk '/h*m/{print}' passwd
awk '/[all]/{print}' passwd
awk '/^su/{print}' passwd	<start with the pattern>
awk '/in$/{print}' passwd 	<end with the pattern>
awk '/\$25.00/{print}' test 	<\ Escape Character>
awk '{print $1 $2 $3}' info.txt 
awk '{print $1, $2, $3}' info.txt
awk '{printf "%-10s %s\n", $2, $3}' my   <format output>
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
awk '/ *\$[2-9]\.[0-9] */  {print $1, $2, $3, $4, "*" ;} / *\$[0-1]\.[0-9] */ {print ;}' prices
the first: / *\$[2-9]\.[0-9][0-9] */ gets the lines that have food item price greater than $2 and
the second: /*\$[0-1]\.[0-9][0-9] */ looks for lines with food item price less than $2.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
awk '/ *\$[2-9]\.[0-9][0-9] */ { printf "%-10s %-10s %-10s %-10s\n", $1, $2, $3, $4 "*" ; } / *\$[0-1]\.[0-9][0-9] */ { printf "%-10s %-10s %-10s %-10s\n", $1, $2, $3, $4; }' prices

awk '/ *\$[2-9]\.[0-9][0-9] */ { print $0 "*" ; } / *\$[0-1]\.[0-9][0-9] */ { print ; }' price


ls -l | awk '{print $3, $4, $9;}'

cat deal |awk '$4 ~ /Tech/{print}'

awk ' { print FILENAME } ' /mnt/domain.txt

awk ' END { print "Number of records in file is: ", NR } ' /mnt/domain.txt

awk '{ print "Record:",NR,"has",NF,"fields" ; }' ~/names.txt

awk -F':' '{ print $1, $4 ;}' /etc/passwd

awk ' BEGIN {  FS=":" ; }  { print $1, $4, $6  ; } ' /etc/passwd

awk -F':' ' BEGIN { OFS="==>" ;} { print $1, $4 ;}' /etc/passwd

#####################################
#!/bin/bash
#read user input
read -p "Please enter username:" username
#search for username in /etc/passwd file and print details on the screen
cat /etc/passwd | awk "/$username/ "' { print $0 }'
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
 cat /etc/passwd | awk -v name="$username" ' $0 ~ name {print $0}'

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
#!/bin/bash
awk '{
if ( $3 <= 25 ) {
print "User",$1,$2,"is less then 25 years old." ;
}
else {
print "User",$1,$2,"is more then 25 years old" ;
}
}'  ~/users.txt
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
awk 'BEGIN{ for(counter=0;counter<=10;counter++){ print counter} }'
~~~~~~~~~~~~~~~~~~~~~~~~~~~
#!/bin/bash
awk ' BEGIN {counter=0 ;
while (counter<=10){
print counter;
counter+=1;
}
}'
~~~~~~~~~~~~~~~~~~~~~~~~~~~
#!/bin/bash
awk ' BEGIN {counter=0 ;
do{
print counter;
counter+=1;
}
while (counter<=10)
}'
~~~~~~~~~~~~~~~~~~~~~~~~~~~~
awk '{print}' emp.txt
awk '/manager/{print}' emp.txt
awk '{print $1,$4}' emp.txt
awk '{print NR,$0}' emp.txt
awk '{print NR,$1}' emp.txt
awk '{print NR,$2}' emp.txt
awk '{print NR,$0}' emp.txt
awk '{print $1,$NF}' emp.txt
awk '{print $0}' emp.txt
awk 'NR==3, NR==6 {print}' emp.txt
awk 'NR==3, NR==6 {print NR,$0}' emp.txt
awk 'NR==3, NR==6 {print NR}' emp.txt
awk 'NR==3, NR==6 {print NR,$0}' emp.txt
awk '{print NR "- " $1}' geek.txt
awk '{print NR "-" $1}' geek.txt
awk '{print NR "-  " $1}' geek.txt
awk '{print $2}' geek.txt
awk 'NF > 0' geek.txt
 awk 'END { print NR }' geek.txt
 awk ' { print NR,$0 }' geek.txt
awk 'length($0) > 10' geek.txt
awk 'BEGIN { for(i=1;i<=5;i++) print "sucess of",i,"is",i*i;}'



























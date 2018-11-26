501  cat newaa
  502  ifconfig
  503  ifconfig | awk -F':' '/inet addr/&&!/127.0.0.1/{split($2,_," ")'
  504  ifconfig | awk -F':' '/inet addr/'
  505  awk -F':'
  506  ifconfig | awk -F':' '/inet addr/&&!/127.0.0.1/{split($2,_," ");print _[1]}'
  507  ifconfig | awk -F':' '/inet/&&!/127.0.0.1/{split($2,_," ");print _[1]}'
  508  ip addr show eth0
  509  ip addr show ens*
  510  ip addr show ens192
  511  for i in 0 1 2 3 ; do ip addr show eth$i | sed -n '/inet /{s/^.*inet \([0-9.]\+\).*$/\1/;p}';done
  512  for i in 192 193 194 ; do ip addr show ens$i | sed -n '/inet /{s/^.*inet \([0-9.]\+\).*$/\1/;p}';done
  513  ip route get 8.8.8.8 | awk '{ print $NF; exit }'
  514  route -n
  515  ip route get 8.8.8.8
  516  ll
  517  ip route get 8.8.8.8
  518  ip route get 8.8.8.8 | awk '{ print $NF; exit }'
  519  rm -rf x*
  520  ls
  521  rm -rf new*
  522  ls
  523  ip r
  524  ip r  | awk '{ print $NF; exit }'
  525  man print
  526  awk -F 'FS' ll
  527  tcpdump
  528  tcpdump -c 1 -i ens192
  529  tcpdump -c 5 -i ens192
  530  tcpdump -vvv -c 1
  531  vi test
  532  sh test
  533  vi test
  534  awk -f test /etc/passwd
  535  cat /etc/passwd
  536  cat /etc/passwd | awk -F':' '{"NAME="print$1}'
  537  cat /etc/passwd | awk -F':' '{"NAME=" print$1}'
  538  cat /etc/passwd | awk -F':' '{"NAME=" print $1}'
  539  cat /etc/passwd | awk -F':' '{print $1}'
  540  cat /etc/passwd | awk -F':' '{ name=print $1}'
  541  cat /etc/passwd | awk -F':' '{ "name="print $1}'
  542  cat /etc/passwd | awk -F':' '{print $1}'
  543  cat /etc/passwd | awk -F':' '{print "NAME="$1}'
  544  cat /etc/passwd | awk -F':' '{print "NAME="$1,"UID="$3}'
  545  cat /etc/passwd | awk -F':' '{print "NAME="$1,\t"UID="$3}'
  546  cat /etc/passwd | awk -F':' '{print "NAME="$1,"\tUID="$3}'
  547  cat /etc/passwd | awk -F':' '{print "NAME="$1,"\tUID="$3,"\tHOMEDIR="$5}'
  548  cat /etc/passwd | awk -F':' '{print "NAME="$1,"\tUID="$3,"\tHOMEDIR="$6}'
  549  awk -F':' '{print "NAME="$1,"\tUID="$3,"\tHOMEDIR="$6}' /etc/passwd
  550  awk -F':' '{print "NAME="$1,"\tUID="$3,"\tHOMEDIR="$6}' /etc/passwd | grep "HOMEDIR=/"
  551  cut -d':' -f9 ll
  552  ll
  553  ll | cut -d':' -f9
  554  ll | cut -d' ' -f9
  555  ll | cut -d' ' -f10
  556  awk -F' ' '{print$9}' ll
  557  ll | awk -F' ' '{print$9}'
  558  ll | awk -F' ' '{print$9,$6}'
  559  #file xyz was modified in pqr month
  560  ll | awk -F' ' '{print$9,$6}'
  561  ll | awk -F' ' '{print"file"$9 "was modified in" $6 "month"}'
  562  ll | awk -F' ' '{print"file"$9 "was modified in" $6 " month"}'
  563  ll | awk -F' ' '{print"file"$9 "was modified in " $6 " month"}'
  564  ll | awk -F' ' '{print"file"$9 " was modified in " $6 " month"}'
  565  ll | awk -F' ' '{print"file "$9 " was modified in " $6 " month"}'
  566  awk -F':' '{print $3,$4;}' /etc/passwd
  567  awk -F':' 'BEGIN{OFS="=";} {print $3,$4;}' /etc/passwd
  568  awk -F':' 'BEGIN{OFS="+";} {print $3,$4;}' /etc/passwd
  569  awk -F':' 'BEGIN{OFS="";} {print $3,$4;}' /etc/passwd
  570  history

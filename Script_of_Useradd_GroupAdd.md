NAME="RJIL";
HNAME=`/bin/hostname`;
OS=`/bin/uname`;


########################################################
PRIV_USERS_GROUPS_FUN()
{
  case "$OS" in
  AIX)
      PRIVUSERS='^root$|^daemon$|^bin$|^sys$|^adm$|^uucp$|^nuucp$|^lpd$|^imnadm$|^ipsec$|^ldap$|^lp$|^snapp$|^invscout$|^nobody$|^notes$';
      PRIVGROUPS='^system$|^security$|^bin$|^sys$|^adm$|^uucp$|^mail$|^printq$|^cron$|^audit$|^shutdown$|^ecs$|^imnadm$|^ipsec$|^ldap$|^lp$|^haemrm$|^snapp$|^hacmp$|^notes$|^mqm$|^dba$|^sapsys$|^db2iadm1$|^db2admin$|^sudo$|^SSHD$|^sshd$';
     ;;
  Linux)
      PRIVUSERS='^root$|^daemon$|^bin$|^sys$|^nobody$|^notes$';
      PRIVGROUPS='^notes$|^mqm$|^dba$|^sapsys$|^db2iadm1$|^db2admin$|^sudo$|^wheel$|^SSHD$|^sshd$';
     ;;
  HP-UX)
      PRIVUSERS='^root$|^daemon$|^bin$|^sys$|^adm$|^uucp$|^lp$|^nuucp$|^hpdb$|^imnadm$|^nobody$|^notes$';
      PRIVGROUPS='^root$|^other$|^bin$|^sys$|^adm$|^daemon$|^mail$|^lp$|^tty$|^nuucp$|^nogroup$|^imnadm$|^mqm$|^dba$|^sapsys$|^db2iadm1$|^db2admin$|^sudo$|^notes$|^SSHD$|^sshd$';
     ;;
  SunOS)
      PRIVUSERS='^root$|^daemon$|^bin$|^sys$|^adm$|^uucp$|^nuucp$|^imnadm$|^lp$|^smmsp$|^listen$|^nobody$|^notes$|^lpd$|^ipsec$|^snapp$|^invscout$';
      PRIVGROUPS='^system$|^security$|^bin$|^sys$|^uucp$|^mail$|^imnadm$|^lp$|^root$|^other$|^adm$|^tty$|^nuucp$|^daemon$|^sysadmin$|^smmsp$|^nobody$|^notes$|^mqm$|^dba$|^sapsys$|^db2iadm1$|^db2admin$|^sudo$|^SSHD$|^sshd$|^printq$|^cron$|^audit$|^ecs$|^shutdown$|^ipsec$|^ldap$|^haemrm$|^snapp$|^hacmp$';
     ;;
  *)
      PRIVUSERS='^root$|^daemon$|^bin$|^sys$|^adm$|^uucp$|^nuucp$|^lpd$|^imnadm$|^ipsec$|^ldap$|^lp$|^snapp$|^invscout$|^nobody$|^notes$|^hpdb$|^smmsp$|^listen$';
      PRIVGROUPS='^1bmadmin$|^adm$|^audit$|^bin$|^cron$|^daemon$|^db2admin$|^db2iadm1$|^dba$|^ecs$|^hacmp$|^haemrm$|^ibmadmin$|^imnadm$|^ipsec$|^ldap$|^lp$|^mail$|^mqm$|^nobody$|^nogroup$|^notes$|^nuucp$|^other$|^printq$|^root$|^sapsys$|^security$|^shutdown$|^smmsp$|^snapp$|^suroot$|^sys$|^sysadm$|^system$|^tty$|^uucp$|^wheel$|^SSHD$|^sshd$|^sudo$|^sysad$|^sysadmin$';
     ;;
  esac
  echo "${PRIVUSERS},${PRIVGROUPS}";
}

#############################################################
IP_FUN()
{
  if [ "${OS}" = "AIX" ]
  then
     IP=`/usr/sbin/prtconf 2>/dev/null | grep 'IP Addres' | cut -d':' -f2 | sed 's/ //g'`;
  else
     IP=`/bin/hostname -i`;
  fi
  echo "${IP}";
}
#############################################################
USERID_LABLE_FUN()
{
  USERID="${1}";
  USERID_LABLE=`awk -F':' -v uname="${USERID}" '($1==uname){print $5}' $file1`;
  echo "${USERID_LABLE}";
}
#############################################################
LAST_LOGIN_FUN()
{
  USERID="${1}";
  LAST_LOGIN=`/usr/bin/last ${USERID} | awk '(NR==1 && $0!=""){print $4"-"$5"_"$6"_"$7}'`;
  echo "${LAST_LOGIN}";
}
#############################################################
GROUPIDS_FUN()
{
  USERID="${1}";
  GROUPIDS=`/usr/bin/groups ${USERID} | cut -d':' -f2 | xargs`;
  echo "${GROUPIDS}";
}
#############################################################
USERID_PRIVILEGE_FUN()
{
  USERID="${1}";
  GROUPIDS="${2}";
  VALUE=`PRIV_USERS_GROUPS_FUN`;
  PRIVUSERS=`echo ${VALUE} | cut -d',' -f1`;
  PRIVGROUPS=`echo ${VALUE} | cut -d',' -f2`;
  if [ ! -z "`echo "${USERID}" | grep -i "${PRIVGROUPS}"`" ];
   then
      PRIVILEGE='Privilege';
   else
      grep -q "^[ \t]*${USERID}" $file2;
      if [ $? -eq 0 ];
      then
         PRIVILEGE='Privilege';
      else
         flag=0
         for GROUPID in ${GROUPIDS}
         do
           grep -q "^[ \t]*${GROUPID}" $file2;
           if [ $? -eq 0 ];
           then
              PRIVILEGE='Privilege';
              flag=1;
           fi
         done
         if [ ${flag} -eq 0 ];
         then
            PRIVILEGE='NonPrivilege';
         fi
      fi
   fi
   echo "${PRIVILEGE}";
}
#############################################################
USERID_STATUS_FUN()
{
  USERID="${1}";
  if [ "${OS}" = "AIX" ]
  then
       USERID_STATUS=`/usr/sbin/lsuser -a account_locked ${USERID} | awk -F'=' '{if($2=="false")print "Enabled"; else print "Disabled";}'`;
  else
     passwd -S ${USERID} | awk '($2!="LK"){print $0}' >/dev/null 2>&1
     if [ $? -eq 0 ];
     then
        USERID_STATUS='Enabled';
     else
        ls -lhtr /home/monadm/.ssh/auth* >/dev/null 2>&1;
        if [ $? -eq 0 ];
        then
           USERID_STATUS='Enabled';
        else
           if [ -z "`grep ${USERID} $file3 | cut -d':' -f7`" ];
           then
              USERID_STATUS='Enabled';
           else
              if [ ! -z "`chage -l ${USERID} | sed -n '2p' | awk -F':' -v usr=${USERID} '{print "RHEL:"usr":"$2}' | egrep -v 'never|password'`" ];
              then
                 USERID_STATUS='Enabled';
              else
                 USERID_STATUS='Disabled';
              fi
           fi
        fi
     fi
  fi
  echo "${USERID_STATUS}";
}
#############################################################
SUDO_GRP_FUN()
{
  GROUPIDS="${1}"
  for GROUPID in ${GROUPIDS}
  do
    grep -q "^[ \t]*%[ \t]*${GROUPID}" $file2;
    if [ $? -eq 0 ];
    then
       SUDO_GRP="${SUDO_GRP},${GROUPID}";
    fi
  done
  echo "${SUDO_GRP}";
}

#############################################################
SUDO_ROOT_CMD_FUN()
{
   USERID="${1}";
   grep "^[ \t]*${USERID}" $file2 | egrep -i 'ALL=\(ALL\)|ALL=\(root\)' | grep -vq 'NOPASSWD:[ \t]*/'
   if [ $? -eq 0 ];
   then
      SUDO_ROOT=${USERID};
   else
      grep "^[ \t]*${USERID}" $file2 | grep -q 'NOPASSWD:[ \t]*/';
      if [ $? -eq 0 ];
      then
         SUDO_CMD=${USERID};
      fi
   fi
   echo "${SUDO_ROOT}|${SUDO_CMD}";
}

#############################################################

USER_PNE_FUN()
{
  USERID="${1}";
  if [ "${OS}" = "AIX" ]
  then
     if [ `/usr/sbin/lsuser -a maxage ${USERID} | cut -d'=' -f2 | xargs` -eq 0 ];
     then
        USER_PNE='YES';
     else
        USER_PNE='NO';
     fi
  else
     if [ "`chage -l ${USERID} | grep '^Password expires' | cut -d':' -f2 | xargs`" = 'never' ];
     then
        USER_PNE='YES';
     else
        USER_PNE='NO';
     fi
  fi
  echo "${USER_PNE}";
}

#############################################################
echo "Company Name|IP Address|Hostname|OS|Userid|Privilege/NonPrivilege|user id label|Enabled/Disabled|PNE|Last login|List of Group ids|sudo to group|sudo to root|sudo to commands";

file1=/tmp/passwd.$$;
file2=/tmp/sudoers.$$;
file3=/tmp/shadow.$$;

cp /etc/passwd $file1 2>/dev/null;
cp /etc/sudoers $file2 2>/dev/null;
cp /etc/shadow $file3 2>/dev/null;

#############################################################
for USERID in `awk -F':' '{print $1}' $file1`
do
    #################################################
    ###          VARIABLE INITIALISATION           ##
    #################################################
    IP=;
    USERID_LABLE=;
    LAST_LOGIN=;
    GROUPIDS=;
    PRIVILEGE=;
    USERID_STATUS=;
    SUDO_GRP=;
    SUDO_ROOT_CMD=;

    IP=`IP_FUN`;                                                       ## Function Calling ##
    USERID_LABLE=`USERID_LABLE_FUN ${USERID}`;                         ## Function Calling ##
    LAST_LOGIN=`LAST_LOGIN_FUN ${USERID}`;                             ## Function Calling ##
    GROUPIDS=`GROUPIDS_FUN ${USERID}`;                                 ## Function Calling ##
    PRIVILEGE=`USERID_PRIVILEGE_FUN "${USERID}" "${GROUPIDS}"`;        ## Function Calling ##
    USERID_STATUS=`USERID_STATUS_FUN ${USERID}`;                       ## Function Calling ##
    SUDO_GRP=`SUDO_GRP_FUN "${GROUPIDS}"`;                             ## Function Calling ##
    SUDO_ROOT_CMD=`SUDO_ROOT_CMD_FUN ${USERID}`;                       ## Function Calling ##
    USER_PNE=`USER_PNE_FUN ${USERID}`;                     	       ## Function Calling ##
    echo "${CNAME}|${IP}|${HNAME}|${OS}|${USERID}|${PRIVILEGE}|${USERID_LABLE}|${USERID_STATUS}|${USER_PNE}|${LAST_LOGIN}|"`echo ${GROUPIDS} | tr ' ' ','`"|${SUDO_GRP}|${SUDO_ROOT_CMD}";
done
rm -rf $file1 $file2 $file3;

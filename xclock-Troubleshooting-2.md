  835  /bin/systemctl status firewalld.service
  836  umount /mnt/
  837  netstat -na | grep 177
  838  ip r
  839  xwindows
  840  xclock
  841  export LC_ALL=C
  842  /home/testUser/.bash_profile
  843  locale
  844  xclock
  845  xclock
  846  telnet 10.21.57.24 177
  847  telnet 10.21.57.24 80
  848  cat /etc/redhat-release
  849  cd /etc/yum.repos.d/
  850  ls
  851  cat client.repo
  852  rm packagekit-media.repo
  853  yum clean all
  854  ls
  855  cat client.repo
  856  vi client.repo
  857  yum clean all
  858  yum repolist
  859  ls
  860  yum update -x kernel*
  861  passwd root
  862  ip r
  863  runlevel
  864  startx
  865  yum repolist
  866  cd /etc/yum.repos.d/
  867  ls
  868  systemctl get-default
  869  df -kH
  870  mount /dev/cdrom /mnt/
  871  ip r
  872  runlevel
  873  startx
  874  cat /etc/redhat-release
  875  mount /dev/cdrom /mnt/
  876  yum clean all
  877  yum repolist

root
xclock setting

yum install gdm* libgcc* libXext* libXi* libXrender* libXtst* xfont* xdm* xlsfonts* libXfont* xorg* X11* xorg-x11-apps* libXaw-* --setopt=protected_multilib=false -y
for i in iptables ip6tables ; do chkconfig $i off; service $i stop ; done
lokkit --disabled
sestatus

vim /etc/gdm/custom.conf

  890  systemctl get-default
  891  init 6
  892  runlevel
  893  xclock
  894  xclock
  895  sestatus
  896  systemctl status firewalld
  897  .
  898  runlevel
  899  history | grep -i graphical
  900  systemctl set-default graphical.target
  901  runlevel
  902  systemctl enable graphical.target --force
  903  runlevel
  904  systemctl set-default graphical.target
  905  runlevel
  906  startx
  907  xclock
  908  runlevel
  909  xclock
  910  startx &
  911  xclock
  912  xclock
  913  startx &
  914  xclock
  915  mount /dev/cdrom /mnt/
  916  yum install xfont*
  917  kill -9 10295
  918  yum install xfont*
  919  kill -9 10321
  920  yum clean all
  921  yum repolist
  922  systemctl set-default graphical.target
  923  systemctl start graphical.target
  924  systemctl get-default
  925  systemctl get-default
  926  startx &
  927  locale | grep LC_ALL
  928  export LC_ALL=C
  929  locale | grep LC_ALL
  930  yum install xlsfonts
  931  yum install xlsfonts*
  932  df -kh
  933  yum install xorg*
  934  yum install xorg-x11*
  935  runlevel
  936  yum group list
  937  yum install "GNOME Desktop"
  938  yum install "Server with GUI"
  939  yum install "Graphical Administration Tools"
  940  yum group install "Graphical Administration Tools"
  941  yum clean all; yum repolist
  942  yum groupinstall "Server with GUI"
  943   yum repolist
  944  runlevel
  945  history
  946  systemctl set-default graphical.target
  947  systemctl start graphical.target
  948  systemctl get-default
  949  runlevel
  950  ln -sf /lib/systemd/system/runlevel5.target /etc/systemd/system/default.t                                                                                        arget
  951  systemctl start graphical.target
  952  systemctl set-default graphical.target
  953  runlevel
  954  systemctl get-default
  955  locale
  956  systemctl enable gdm.service
  957  systemctl set-default graphical.target
  958  runlevel
  959  init 6
  960  xclock
  961  xclock
  962  xclock
  963  systemctl status firewalld
  964  sestatus
  965  setenforce 0
  966  runlevel
  967  systemctl get-default
  968  runlevel
  969  df -kH
  970  mount /dev/cdrom /mnt/
  971  yum install xdm*
  972  kill -9 3639
  973  yum install xdm*
  974  systemctl enable gdm.service
  975  hostname
  976  vim /etc/hostname
  977  cat /etc/resolv.conf
  978  vim /etc/hosts
  979  vim /etc/hostname
  980  vim /etc/hosts
  981  init 6
  982  xclock
  983  systemctl get-default
  984  runlevel
  985  startx && ;
  986  startx &;
  987  startx &
  988  sestatus
  989  setenforce 0
  990  xclock
  991  df -kH
  992  mount /dev/cdrom /mnt/
  993  yum groupinstall 'X Window System' 'GNOME'
  994  xclock
  995  startx &
  996  tailf /var/log/messages
  997  sestatus
  998  xclock
  999  history
[root@sjdcrlfulltxt ~]#



[root@SJDCPPBSMCON1:~] #cat /etc/gdm/custom.conf
# GDM configuration storage

[daemon]

[security]
DisallowTCP=false
AllowRemoteRoot=true

[xdmcp]
Enable=true

[greeter]

[chooser]

[debug]

[root@SJDCPPBSMCON1:~] #cat /etc/resolv.conf
nameserver 10.4.53.31
nameserver 10.4.53.32
nameserver 10.4.53.33

options attempts: 2
options timeout: 1

search ril.com
search in.ril.com

#yum install gnome
#cat /etc/inittab
id:3:initdefault:


=========
more /etc/ssh/sshd_config

#       $OpenBSD: sshd_config,v 1.80 2008/07/02 02:24:18 djm Exp $

# This is the sshd server system-wide configuration file.  See
# sshd_config(5) for more information.

# This sshd was compiled with PATH=/usr/local/bin:/bin:/usr/bin

# The strategy used for options in the default sshd_config shipped with
# OpenSSH is to specify options with their default value where
# possible, but leave them commented.  Uncommented options change a
# default value.

#Port 22
#AddressFamily any
#ListenAddress 0.0.0.0
#ListenAddress ::

# Disable legacy (protocol version 1) support in the server for new
# installations. In future the default will change to require explicit
# activation of protocol 1
Protocol 2

# HostKey for protocol version 1
#HostKey /etc/ssh/ssh_host_key
# HostKeys for protocol version 2
#HostKey /etc/ssh/ssh_host_rsa_key
#HostKey /etc/ssh/ssh_host_dsa_key

# Lifetime and size of ephemeral version 1 server key
#KeyRegenerationInterval 1h
#ServerKeyBits 1024

# Logging
# obsoletes QuietMode and FascistLogging
#SyslogFacility AUTH
SyslogFacility AUTHPRIV
LogLevel INFO

# Authentication:

#LoginGraceTime 2m
#PermitRootLogin yes
#StrictModes yes
MaxAuthTries 4
#MaxSessions 10

#RSAAuthentication yes
#PubkeyAuthentication yes
#AuthorizedKeysFile     .ssh/authorized_keys
#AuthorizedKeysCommand none
#AuthorizedKeysCommandRunAs nobody

# For this to work you will also need host keys in /etc/ssh/ssh_known_hosts
#RhostsRSAAuthentication no
# similar for protocol version 2
HostbasedAuthentication no
# Change to yes if you don't trust ~/.ssh/known_hosts for
# RhostsRSAAuthentication and HostbasedAuthentication
#IgnoreUserKnownHosts no
# Don't read the user's ~/.rhosts and ~/.shosts files
IgnoreRhosts yes

# To disable tunneled clear text passwords, change to no here!
#PasswordAuthentication yes
PermitEmptyPasswords no
PasswordAuthentication yes

# Change to no to disable s/key passwords
#ChallengeResponseAuthentication yes
ChallengeResponseAuthentication no

# Kerberos options
#KerberosAuthentication no
#KerberosOrLocalPasswd yes
#KerberosTicketCleanup yes
#KerberosGetAFSToken no
#KerberosUseKuserok yes

# GSSAPI options
GSSAPIAuthentication yes
GSSAPIAuthentication yes
##GSSAPICleanupCredentials yes
#GSSAPICleanupCredentials yes
#GSSAPIStrictAcceptorCheck yes
#GSSAPIKeyExchange no

# Set this to 'yes' to enable PAM authentication, account processing,
# and session processing. If this is enabled, PAM authentication will
# be allowed through the ChallengeResponseAuthentication and
# PasswordAuthentication.  Depending on your PAM configuration,
# PAM authentication via ChallengeResponseAuthentication may bypass
# the setting of "PermitRootLogin without-password".
# If you just want the PAM account and session checks to run without
# PAM authentication, then enable this but set PasswordAuthentication
# and ChallengeResponseAuthentication to 'no'.
#UsePAM no
UsePAM yes

# Accept locale-related environment variables
AcceptEnv LANG LC_CTYPE LC_NUMERIC LC_TIME LC_COLLATE LC_MONETARY LC_MESSAGES
AcceptEnv LC_PAPER LC_NAME LC_ADDRESS LC_TELEPHONE LC_MEASUREMENT
AcceptEnv LC_IDENTIFICATION LC_ALL LANGUAGE
AcceptEnv XMODIFIERS

#AllowAgentForwarding yes
#AllowTcpForwarding yes
#GatewayPorts no
X11Forwarding yes
X11Forwarding yes
#X11DisplayOffset 10
#X11UseLocalhost yes
#PrintMotd yes
#PrintLastLog yes
#TCPKeepAlive yes
#UseLogin no
#UsePrivilegeSeparation yes
PermitUserEnvironment no
#Compression delayed
ClientAliveInterval 600
ClientAliveCountMax 3
#ShowPatchLevel no
UseDNS no
#PidFile /var/run/sshd.pid
#MaxStartups 10
#PermitTunnel no
#ChrootDirectory none

# no default banner path
#Banner none

# override default of no subsystems
Subsystem       sftp    /usr/libexec/openssh/sftp-server

# Example of overriding settings on a per-user basis
#Match User anoncvs
#       X11Forwarding no
#       AllowTcpForwarding no
#       ForceCommand cvs server
Banner /etc/issue
#CIS 5.2.11 Ensure only approved ciphers are used
#MACs hmac-sha2-512,hmac-sha2-256
#Ciphers aes256-ctr,aes192-ctr,aes128-ctr



--------
libX11_6 libXaw7 libXft2 libXmu6 libXrender1 libXt6 libiconv2 libxkbfile1

Solaris patching document
For Solaris OS patching we will have to update server to certain levels step by step.
For example:-
OS version will reach to required version gradually from below versions;
First it will get updated to s11.2.11.5
Then perform activity of patching and reboot
Then it will get updated to s11.3.14.6
Then perform activity of patching and reboot
Then it will get updated to s11.3.19.5
Then perform activity of patching and reboot
Then it will get updated to s11.3.23.5.0.
Solaris patching server is 10.128.7.11
We can check it by login through PIM.
cd /repository/
ls
<here we see some directories of version names>
First we execute 
pkg info entire
it will show current version , note it down
then execute below commands
mount -F nfs 10.128.7.11:/repository/s11.2.11.5 /mnt 
< s11.2.11.5 is version on which we are going to updated>
pkg set-publisher -G '*' -M '*' -g file:///mnt/ solaris
pkg update --accept
reboot
Now check version using
pkg info entire
Again change version s11.2.11.5 to higher one ie
mount -F nfs 10.128.7.11:/repository/s11.3.14.6 /mnt
pkg set-publisher -G '*' -M '*' -g file:///mnt/ solaris
pkg update --accept
reboot


Now check version using
pkg info entire
Again change version s11.3.14.6 to higher one ie
mount -F nfs 10.128.7.11:/repository/s11.3.19.5 /mnt
pkg set-publisher -G '*' -M '*' -g file:///mnt/ solaris
pkg update --accept
reboot

Now check version using
pkg info entire
Again change version s11.3.19.5 to higher one ie
mount -F nfs 10.128.7.11:/repository/s11.3.23.5.0 /mnt
pkg set-publisher -G '*' -M '*' -g file:///mnt/ solaris
pkg update --accept
reboot
pkg info entire


For observing proper reboot take ilo using of Solaris server.
Try pinging while rebooting.
Prerequisite is to check whether server is capable of moutning nfs mount point. 


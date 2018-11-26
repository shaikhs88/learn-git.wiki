This is a procedure document to create/modify the file systems in EDMSCON & EDMSCON2 servers.
This document contains procdure to create new  file system  and 

For the creation New file systems.

Scenario: We have request to create 10G partition & mount point is /P05_RCRDATA2    
To create a new file system following is a command 
#vxassist -g P307X-P308X-DG01 make RCRDATA2 10g layout=striped ncol=4 stripeunit=64k
After completion of partition we have to check the partition created or not command is 
#vxprint -htg P307X-P308X-DG01 | grep RCRDATA2
As this partition is on global file system so it will reflect on the both nodes.i.e EDMSCON1 & EDMSCON2.

But to aware these changes to cluster we need to sync DGs. For this command is 
#scsetup
Select the 5 option.i.e.  Device groups and volumes
In Device groups and volumes, select  Synchronize volume information for a VxVM device group option.
In these it will show you following message.
	  		Is it okay to continue (yes/no) [yes]?  Yes
After entering in yes it will ask Device group name. Enter the following name.
		  Name of the VxVM device group you want to synchronize?  P307X-P308X-DG01
NOTE: THIS DEVICE GROUP SYNCRONIZATION  MUST BE ON BOTH THE NODES.
After synchronization create a file system. Command is as follows.
#mkfs -F vxfs -o largefiles,bsize=8192 /dev/vx/rdsk/P307X-P308X-DG01/RCPDATA2
After creation of file systems make the entries in /etc/vfsta files of both the nodes.
# vi /etc/vfstab (ON BOTH NODES)
/dev/vx/dsk/P307X-P308X-DG01/RCRDATA2    /dev/vx/rdsk/P307X-P308X-DG01/RCRDATA2   /P05_RCRDATA2    vxfs    3       yes     global
Create a mount point and command is as follows.
# mkdir /P05_RCPDATA2 (ON BOTH NODES)
Now mount the file system on single node. It automatically reflect in second node.

#mount /P05_RCPDATA2 (On single node, but should be auto mounted on both nodes, as it's a global file system)


vxassist maxgrow MFSDATA4


vxresize -F vxfs -g P307X-P308X-DG01 MFSDATA4 +200g


root@EDMSCON2 # vxassist -g P307X-P308X-DG01 maxgrow MFSDATA4
Volume MFSDATA4 can be extended by 3306487808 to: 4262789120 (2081440Mb)


vxassist -g P307X-P308X-DG01 make JECDATA 50g layout=striped ncol=4 stripeunit=64k
vxprint -htg P307X-P308X-DG01 | grep JECDATA
scconf -c -D name=P307X-P308X-DG01,sync
mkfs -F vxfs -o largefiles,bsize=8192 /dev/vx/rdsk/P307X-P308X-DG01/JECDATA

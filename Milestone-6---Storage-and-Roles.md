# Milestone 6

### Summary

In this lab, we added a new NFS datastore to our VCenter environment. We ended up deploying an OVF template onto that NFS share as well (an XUbuntu base image). This part of the lab was a little confusing at first as I was making sure I could connect to my NFS share in my environment but was having difficulties due to my xUbuntu mgmt VM being a little buggy. I was able to fix this by using CIFS utils to get around my buggy file manager and confirm I could connect to it. Also, the exporting of the xUbuntu OVF file took a long time as well which slowed down productivity for me, but it eventually finished without any errors. After that, I played around with roles in VCenter by making different Users and Groups in AD and giving them different roles for different folders that they would need access too. I also cloned and edited some of these roles so that they could fit some more of my needs (disabling power options to users with the role). The roles section was relatively smooth and a good refresher for me as I have done a bunch of this sort of stuff at the Leahy Center.

Also, I did some digging about why NFSv3 is not exactly the most secure because it cannot use Kerberos 5 for authentication to it. The best way to limit connections to it is by limiting which network can connect to it. This is why this NFS version should only be used on closed off networks where no one externally can connect to it.

### Connecting to our SMB shared folder

I connected to my SMB shared folder using CIFS to mount it onto my drive. These are the following commands I ran to get it working

```
sudo apt-get install cifs-utils
mkdir super8
sudo mount -t cifs -o user=super8,vers=1.0 //192.168.3.10/super8 super8
```

After running the last command you will be prompted for your password. Enter your password and your network drive will be successfully mounted onto your xubuntu box!

### Adding a NFS Share on VCenter

Log into VCenter using your admin account. Go to datastores, right-click, Storage, New Datastore...

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-6/Add-Datastore.JPG?raw=true)

Select NFS>NFS 3>name: synology-super8, folder: /volume1/super8, server: 192.168.3.10> hosts: super8.nadeau.local>Check summary (see below), Finish.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-6/New-NFS-Datastore-Summary.JPG?raw=true)

You should now be able to click on the new datastore and see any test files that were put in there from earlier.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-6/NFS-Datastore-Added.JPG?raw=true)

### Deploying Template to our NFS Datastore

Right Click on sys350 and select Deploy OVF template... option. Select URL and paste in the URL to the template you want to deploy from (http://192.168.3.110/ova/xubuntu.21.10.2022.base.ova in my case)>Name the VM name "xubuntu.21.10.2022.base">compute resource can be super8.cyber.local>Review Details and hit next>Select synology-super8 for storage and make sure it is thinly provisioned>Make sure destination network is 350-internal>Check Summary and hit finish.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-6/Deployment-Summary.JPG?raw=true)

This action will take a while, so take a break during this step. After it finishes, if you haven't already, let's make folders for our VMs.

### Setting up Roles for Users

To do this right-click "sys350" in VMs and Templates, New Folder,  New VM and Templates Folder. Let's make "Nested ESXi", "Production", and "rbac" folders in the root of "sys350". In the "rbac" folder that was just made, create 4 more folders as well ("alice", "bob", "charlie", and "shared-vms").

Next, make 3 domain users on your AD named "alice", "bob", and "charlie" via AD Users and Computers. Also, crete two groups called "sys350-power-user" and "sys350-restricted-user". Add Alice to the power user group and bob + charlie to the restricted user group.

If you try to log into VCenter using any of these new accounts, you will get errors saying that they do not have permissions on the VCenter server. To fix this, we must give them permissions using an admin account on VCenter

To give permissions, log in to VCenter with an admin account, right click on the VM folder you want a group to have access to (alice), specify the domain of the user/group (nadeau.local), the user/group (sys350-power-user), and role they will have in the folder (Virtual machine power user). Check Propagate to children so that any VMs/Folders/Templates made in the folder will automatically be made available to those who have access to the folder.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-6/Add-Permissions-Alice.jpg?raw=true)

You can now move a VM into the folder, logout and log back in as alice to see that you should only have access to the VMs in that folder like below.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-6/Alice-Perms.jpg?raw=true)

Next, we will give our power users power user access onto the shared-vms folder and restricted users console user access. You can use the same methods used above to add permissions to this folder. Below is what the perms should look like once added.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-6/shared-vms-perms.jpg?raw=true)

Now you should be able to log in as alice, bob, or charlie and see the "shared-vms" folder. However, there are only limited actions bob and charlie can do compared to alice as they are are only console users and not power users.

### How to Edit VCenter Roles

Logged in as an admin account on VCenter, Navigate to administration (top left three lines, "administration" in pane that pops out), navigate to Access Control>Roles, find and select Virtual Machine console user, clone and name "Virtual Machine Console User No Power" or something similar, select cloned role that was created, and edit. In the below example, we are disabling these users from using power options on VMs (power on or power off).

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-6/editing-role.jpg?raw=true)

Now click save and go back to VMs and Templates. Click on "shared-vms" folder and go to permissions tab. Select "NADEAU\sys350-restricted-user", edit the role to be the one we just created, check propogate to children, and hit ok. Now we can log out and log back in as a restricted user to see that we can no longer power on or off a VM. The screenshot below shows that we can know longer power on the VM as our other restricted user, "charlie", meaning the role edit worked!

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-6/power-option-disabled.jpg?raw=true)
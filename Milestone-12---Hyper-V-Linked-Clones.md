# Milestone 12

### Summary

### Preparing an Ubuntu Image

Download an Ubuntu Desktop iso and sysprep it. When creating the VM from the ISO make sure to give the machine 1 processor, at least 2 GB of RAM, and put it on your WAN network. Create the VM then power it on. Remote into it to finish Ubuntu Desktop installation, this will take a while. When the install is finished, download [this script](https://github.com/gmcyber/480share/blob/master/hyperv-ubuntu-sealer.sh) to update and sysprep your Ubuntu box so it can be your base Ubuntu image to link your clones too. Once the script finishes running, remove any files you added to run it and shutdown the Ubuntu instance.

Next, go back to WAC and take a check point of your powered off Ubuntu VM. Select your VM, select Manage drop down menu, select "New checkpoint".

![image](https://user-images.githubusercontent.com/54722625/162995545-7a0c13a0-ef6b-4433-ab99-488a6076fed7.png)

Name your checkpoint "base" or something similar. Next, you will want to go to your server and hunt down the .vhdx file for your base Ubuntu VM and set it to "Read-only" like below.

![image](https://user-images.githubusercontent.com/54722625/162997728-3e6a3508-d837-4169-a49e-56f5620cebff.png)

### Creating Child Disk

Next, we will use Hyper-V Manager to create a child disk off of our base Ubuntu's .vhdx file.  Under Actions select new>Hard Disk. Hit next>VHDX, next>dynamically expanding, next>name of vm sonofubuntu.vhdx, make new folder for linked clone in D:\ drive called "sonofubuntu", next>Copy the contents of the specified virtual hard disk (make sure it's the path to the base ubuntu .vhdx), hit next then view summary and finish.

![image](https://user-images.githubusercontent.com/54722625/163003627-e831c5e8-e35c-47c2-bfef-8fabfcd73569.png)

After the new vitual hard disk is created,
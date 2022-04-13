# Milestone 12

### Summary

In this milestone, we made a couple of base images for Ubuntu and an OS of our choosing (Windows 10), and eventually made linked clones from them using Hyper Visor. In this milestone, I found myself to be surprised that doing the Linked clones through the GUI was a bit more confusing for me than doing it through PowerShell. Looking forward to diving more into automation for this next week as it does not seem to be too terrible in comparison to PyVmomi that we did earlier this semester in my opinion.

### Preparing an Ubuntu Image

Download an Ubuntu Desktop iso and sysprep it. When creating the VM from the ISO make sure to give the machine 1 processor, at least 2 GB of RAM, and put it on your WAN network. Create the VM then power it on. Remote into it to finish Ubuntu Desktop installation, this will take a while. When the install is finished, download [this script](https://github.com/gmcyber/480share/blob/master/hyperv-ubuntu-sealer.sh) to update and sysprep your Ubuntu box so it can be your base Ubuntu image to link your clones too. Once the script finishes running, remove any files you added to run it and shutdown the Ubuntu instance.

Next, go back to WAC and take a check point of your powered off Ubuntu VM. Select your VM, select Manage drop down menu, select "New checkpoint".

![image](https://user-images.githubusercontent.com/54722625/162995545-7a0c13a0-ef6b-4433-ab99-488a6076fed7.png)

Name your checkpoint "base" or something similar. Next, you will want to go to your server and hunt down the .vhdx file for your base Ubuntu VM and set it to "Read-only" like below.

![image](https://user-images.githubusercontent.com/54722625/162997728-3e6a3508-d837-4169-a49e-56f5620cebff.png)

### Creating Child Disk

Next, we will use Hyper-V Manager to create a child disk off of our base Ubuntu's .vhdx file.  Under Actions select new>Hard Disk. Hit next>VHDX, next>select differencing, next>name of vm sonofubuntu.vhdx, make new folder for linked clone in D:\ drive called "sonofubuntu", next>Location of parent should be location of .vhdx file for base Ubuntu VM that we made read only. Hit next then view summary and finish.

![image](https://user-images.githubusercontent.com/54722625/163005825-16075d5b-481a-4ad5-ba62-18a446e8c54f.png)

After the new virtual hard disk is created, you should now see that your child VM is MB in size. Create a new VM like usual and use the child disk you just created as the disk for the VM.

![image](https://user-images.githubusercontent.com/54722625/163007537-4640b2ee-eb3a-4b9e-b936-58a7050af8d1.png)

![image](https://user-images.githubusercontent.com/54722625/163007693-0ca8c917-5fad-4214-b2bf-49bab09a2f8a.png)

After the VM is created, you can power it on and use it like it was the parent VM. We finished sysprepping earlier.

### HyperV Powershell Commands

**Stopping a VM**

`Stop-VM -Name <virtual machine name>` 

**Creating New Checkpoint**

`Get-VM -Name <VM Name> | Checkpoint-VM -SnapshotName <name for snapshot>`

**Starting a VM**

`Start-VM -Name <virtual machine name>`

**Changing VM's Network Adapter**

`Connect-VMNetworkAdapter -VMName <virtual machine name> -SwitchName <virtual switch name>`

**Creating a Child Disk**

`New-VHD -ParentPath <absolute parent path .vhdx file> -Path <absolute child path .vhdx file>`

**Creating a Linked Clone**

`New-VM -VHDPath <absolute child Path .vhdx file> -Name <virtual machine name> -MemoryStartupBytes <memory in bytes> -Generation <generation number> -SwitchName <virtual switch name>`
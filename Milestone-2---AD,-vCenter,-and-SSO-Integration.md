# Milestone 2

## Uploading ISOs using SSH/wget

Log into your ESXi from your management box and enable SSH in Host>Manage>Services. 

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-2/SSH-Enable.jpg?raw=true)

After doing this, from your management box you can SSH into your ESXi and navigate to your datastores using the commands below.

`ssh root@super8.cyber.local`

`cd /vmfs/volumes/datastore2-super8`

When here wget the iso files needed, and once downloaded they will be available to use in your ESXi via datastore2.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-2/Downloading-ISOs.jpg?raw=true)

After this is done, we will being setting up our AD

## AD Creation and Sysprep

When creating new VM, Name it 350ad-lastname, esxi 6.5, Guest OS family Windows, Microsoft Windows Server 2016 (64-bit)>Datastore2>2 CPUs, 4 GB of RAM, 40 GB Thin provisioned space, set it to VM Network for updates on the set up (we will switch this to 350-internal soon),  CD/DVD Drive Data ISO File pointing at Windows server datastore>Check summary then finish.

After the VM is created boot it up and wait for set up (may take a while). Go through the defaults until you get to selecting the operating system that we want. We will want the Server 2019 (Desktop Experience) for the GUI. Then go through the defaults until you get to built in Admin password part.

When at the admin password screen, hit ctrl+shift+f3 to get to sysprep mode. You can select yes to be discoverable by the network if that pops up but you should be looking at a window that looks like this if done successfully.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-2/Sysprep-box.jpg?raw=true)

Move this window to the side for now and open a PS Admin box. In PS Admin run `sconfig` and we will set up some things here. Hit 5 to change Window Updates to Manual Only then Hit 6 to download and install update until there is no more. (This may take a while and require multiple reboots and update checks) Also make sure Remote management is enabled as well as the time is set to Eastern Time.

When all the updates are finally installed and you get a message saying something along the lines of "no more applicable updates" when you check, you will the want to install VMWare tools to the server. Go to back to your vSphere ESXi environment and right click on the server VM>Guest OS> Install VMWare tools. You will then be able to install VMware tools on the server with the mounted installer via file explorer. (In the drive run the 64installers then do a complete install of it.

After it is installed, do not restart yet to finish configuration. Run [this script](https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1) in Powershell as admin. This will help you finish sysprep as well as install SSH onto your AD and create a deployer account for you. If the sysprep starts the first time, restart the Windows Server and try again.

After your server syspreps itself, it will power off. When powered off, we will disconnect the datastore iso and make sure host device is not connected at power on. Change the network to 350-internals as well. When this is done, take a base snapshot of the Windows Server VM before booting back up.

When booted up and logged in, to make sure deployer is in the local Administrators group you can run this following command:

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-2/deployer-create.jpg?raw=true)

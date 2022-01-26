# Milestone 2

## Summary

In this milestone, we installed Windows Server 2019, installed and configure AD and DNS onto that server, Installed VCenter, Assigned Licenses to vcenter and vsphere, and did SSO Integration for our VCenter with our domain! We sysprepped our windows server first and took a base snapshot so that we can clone more of them in the future. The only difficulty I had during this lab was figuring out how to get the AD server to sync with pool.ntp.org. After a little bit of digging I found the command line solution I documented below and it ended up working out for me as I was able to add my domain to the VCenter server. NOTE: Sysprepping the server the night before really saved me a lot of time during class today, recommend it for anyone taking this class in the future as the updates can take hours to install.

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

When creating new VM, Name it 350ad-lastname, esxi 6.5, Guest OS family Windows, Microsoft Windows Server 2019 (64-bit)>Datastore2>2 CPUs, 4 GB of RAM, 40 GB Thin provisioned space, set it to VM Network for updates on the set up (we will switch this to 350-internal soon),  CD/DVD Drive Data ISO File pointing at Windows server datastore>Check summary then finish.

After the VM is created boot it up and wait for set up (may take a while). Go through the defaults until you get to selecting the operating system that we want. We will want the Server 2019 (Desktop Experience) for the GUI. Then go through the defaults until you get to built in Admin password part.

When at the admin password screen, hit ctrl+shift+f3 to get to sysprep mode. You can select yes to be discoverable by the network if that pops up but you should be looking at a window that looks like this if done successfully.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-2/Sysprep-box.jpg?raw=true)

Move this window to the side for now and open a PS Admin box. In PS Admin run `sconfig` and we will set up some things here. Hit 5 to change Window Updates to Manual Only then Hit 6 to download and install update until there is no more. (This may take a while and require multiple reboots and update checks) Also make sure Remote management is enabled as well as the time is set to Eastern Time.

When all the updates are finally installed and you get a message saying something along the lines of "no more applicable updates" when you check, you will the want to install VMWare tools to the server. Go to back to your vSphere ESXi environment and right click on the server VM>Guest OS> Install VMWare tools. You will then be able to install VMware tools on the server with the mounted installer via file explorer. (In the drive run the 64installers then do a complete install of it.

After it is installed, do not restart yet to finish configuration. Run [this script](https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1) in Powershell as admin. This will help you finish sysprep as well as install SSH onto your AD and create a deployer account for you. If the sysprep starts the first time, restart the Windows Server and try again.

After your server syspreps itself, it will power off. When powered off, we will disconnect the datastore iso and make sure host device is not connected at power on. Change the network to 350-internals as well. When this is done, take a base snapshot of the Windows Server VM before booting back up.

When booted up and logged in (you can set up Administrator Password now), to make sure deployer is in the local Administrators group you can run this following command:

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-2/deployer-create.jpg?raw=true)

## AD-350 AD/DNS Install

Before we can start installing/configuring ADDS and DNS on our server via SSH PS, we need to edit the network settings. Edit our AD/DC's network settings so that 10.0.17.4 is the static IP, 255.255.255.0 is the subnet mask, and 10.0.17.2 is the gateway and DNS. Also edit the hostname to ad350-nadeau before continuing onwards. Then restart the server and we can being Installing and configuring the server via SSH PS on our xubuntu machine (that's the way I did it).

`ssh administrator@10.0.17.4`

When remoted in it should look something like this

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-2/ssh-as-admin.jpg?raw=true)

Now we will want to install ADDS, insert this command in our SSH PowerShell session to get there

`Add-WindowsFeature AD-Domain-Services -IncludeManagementTools`

Now we will want to create a new AD Forest, Install DNS, and Promote server to Domain Controller. Follow these commands and NOTE that you will want to have your hostname changed before this point:

`Install-ADDSForest -DomainName nadeau.local -InstallDns`

You will then be prompted to insert SafeAdmin Password, and then hit "A" on the next prompt to continue the operation of configuring the target server to be the DC, installing DNS, and rebooting it.

To Check to see if the AD and DNS features were installed, you can run this command.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-2/Get-WindowsFeature.jpg?raw=true)

To set up the Primary DNS Zone, use this command in Powershell:

`Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ReplicationScope "Domain"`

Then Add Entries with this command for A records with PTR included:

`Add-DNSServerResourceRecordA -CreatePtr -Name vcenter -IPv4Address 10.0.17.3 -ZoneName nadeau.local`

## Creating vCenter VM

Take a look in your xubuntu settings and mount the installer to its DVD Drive. Now navigate onto the VM, the installer should now be mounted. Open a terminal and navigate to /media/champuser/VMware VCSA/vcsa-ui-installer/lin64. Once there run the installer like this:

`./installer`

It will open a window with multiple options. Click Install>Next>Accept Terms, Next>Next>ESXi host - super8.nadeau.local (if in DNS) or super8.cyber.local (if in /etc/hosts), HTTPS port - 443, username/pass - ESXi root/pass, next, Accept certificate>VM name - vcenter, root password - strong root password, next>Deployment Size - Small, Storage Size - Default, next>select datastore2, enable thin disk mode, next> Network - 350-Internal, FQDN - vcenter.nadeau.local, IP Address - 10.0.17.3, Mask 24,  Gateway 17.2, DNS 17.4, next> Check summary

When vCenter finishes stage 1 of deployment process, hit continue to start stage 2 of it. Hit next>time sync mode - sync with NTP servers [pool.ntp.org],next>Create New SSO Domain, vsphere.local, admin/pass, next>uncheck join CEIP, next>Check final summary (Should look something like this).

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-2/Stage2-Summary.jpg?raw=true)

Hit finish to complete the install when ready. After a while, you will eventually reach the Stage 2 completion screen. You can now navigate to https://vcenter.nadeau.local to get to the "Getting Started" Page.

Next we will navigate to the vmware vcenter server management via https://vcenter.nadeau.local:5480. When logged in, go to "Update" on the left pane then click check updates > Check CD ROM + URL. After it loads, click on the most recent available update and then Stage and Install. Accept User License Agreement > uncheck join CEIP > Check that you've backed up your vCenter server then hit Finish. Staging and Installation of the Update should now begin.

After the install is finished, log back into vcenter as administrator@vsphere.local via https://vcenter.nadeau.local. We will then create a new datacenter. Right click vcenter.nadeau.local and click new datacenter... You will then name the datacenter sys350 like below:

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-2/create-datacenter.JPG?raw=true)

After this is done, we will add our super8 as a host under the sys350 datacenter. Right Click the sys350 datacenter and select Add Host.. > super8.nadeau.local for host name > root credentials > Check Host Summary (Should just describe your ESXi) > Evaluation License (We will soon be putting in an actual license) > Disable Lockdown Mode > VM Location sys350 > Check summary one more time to make sure it looks like below, then click finish.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-2/Add-Host-Summary.JPG?raw=true)

Next, click manage your licenses at the top (red bar at the top of the vcenter webpage). Next click Add, then enter your vcenter license first > then name the license "vcenter-sys350" > the click Finish. Then go to Assets and select vcenter.nadeau.local and then click assign license. A window will pop up like below, select vcenter-sys350 and then OK.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-2/assign-vcenter-license.JPG?raw=true)

Go back to licenses, click add again, enter your vsphere license > name this license "super8 license" > then click Finish. Then go to Assets and click on hosts on the top, select super8.nadeau.local and click assign license, click on "super8 license" the hit OK.

## Changing SSO

Next we will want to change SSO to be domain bound to our domain (nadeau.local). This will allow us to log in with domain accounts into our vcenter. First, we need to make sure our AD is using pool.ntp.org for its time. If it is not use this following command to fix that:

`w32tm /config /syncfromflags:manual /manualpeerlist:"pool.ntp.org"`

And check with

`w32tm /query /source`

Once that is situated we can go back to VCenter. Log in as Administrator@vsphere.local to your VCenter and go to the Administration panel. Once there go to Configuration under Single Sign On, Go to Active Directory Domain the select Join AD. Domain = nadeau.local, and enter your domain admin creds to join. NOTE: Your VCenter will need to reboot to join your domain.

Once your VCenter reboots, log back in and return to the configuration for single sign on. When there, go to identity source and Add an Identity Source. Identity Source type can be Active Directory (Integrated Windows Auth), domain should be nadeau.local, and Use machine account should be selected like below.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-2/Adding-Identity-Source.JPG?raw=true)

When this is done, select the Identity source just created and make that the default source by hitting "Set as default". Next, go to Users and Computers under single sign on, then go to groups and find the Administrator group. Select the group, you should only see Administrator@vsphere.local in this group for now but we will want to add domain admins to this group. Click Add members, change domain to nadeau.local and search for the domain admins group. Select the group then save (see below screenshot).

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-2/vcenter-group-perms.JPG?raw=true)

Now we can log out and then log back in as our domain admin account on nadeau.local and the Milestone is complete!

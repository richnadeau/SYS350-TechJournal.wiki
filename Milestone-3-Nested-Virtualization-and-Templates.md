# Milestone 3

## Summary

In this milestone, I updated DNS entries for three nested VMs that were created with ESXi and licensed. These Nested VMs were also added as hosts to vcenter. Autostart was also enabled for our firewall, mgmt1, ad, and vcenter. DHCP was configured on AD server so deployed templates that might not have been given static IPs can be given dynamic IP addresses. I also made a template for an ubuntu and centos7 server and deployed clones of them from those templates. Nothing really got me stuck on this milestone as everything went relatively smoothly besides waiting for installations to occur.

## Prerequisite things (Updating DNS, AutoStart VMs, DHCP)

First, we will want to add three DNS entries for our Nested VMs we will be creating (refer to Milestone 2 documentation on how to do that).

Then, we will want to go to our ESXi console (not vcenter) and set pf, mgmt1, ad and vcenter to autostart in that order. This will help us in case the power goes out or server is shut down for any reason.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-3/Autostart.JPG?raw=true)

We will also want to install and configure DHCP on our AD. I did this in Powershell on AD using the following commands.

`Add-WindowsFeature DHCP -IncludeManagementTools`

`Add-DhcpServerInDC -DnsName ad350-nadeau.nadeau.local -IPAddress 10.0.17.4`

`Add-DhcpServerV4Scope -Name "DHCP Scope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0`

`Set-DhcpServerV4OptionValue -DnsServer 10.0.17.4 -Router 10.0.17.2`

`Set-DhcpServerv4Scope -ScopeId 10.0.17.4 -LeaseDuration 1.00:00:00`

`Restart-service DHCPserver`

DHCP will not be working on the 350-internal network!

## Deploying OVF Template

Next we will go onto our MGMT box and navigate to vcenter. Login as your domain admin account, right-click your SYS350 folder, then deploy OVF Template.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-3/Deploy-OVF-Template.JPG?raw=true)

Put in the URL for where the OVF/OVA template file is you want to deploy>Name it "Nested 1">SuperX is compute resource>Review Template Details>Accept License All Agreements>Thin Provisioned Virtual Disk Format, Datastore2-superx>350-Internal Source Network>nested1 for hostname, 10.0.17.20 ip, 255.255.255.0 netmask, 10.0.17.2 gateway, 10.0.17.4 DNS, nadeau.local Domain, pool.ntp.org NTP, ESXI Root Pass, SSH Public Key generated and put in, Enable SSH, Automatically create local VMFS Datastore checked, Enable support of cloning Nested ESXI VM checked>Double check summary to make sure it looks like below then hit finish.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-3/nested-template1.JPG?raw=true)

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-3/nested-template2.JPG?raw=true)

We will now do this two more times with Nested2 and Nested3, only changing the IPs being used to 10.0.17.30 and 10.0.17.40 respectively.

Next, we will edit the port group settings to accept promiscuous mode and forged transmits. I went and did this by logging into my superx ESXi as root but you should be able to do this in vcenter as an administrator as well.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-3/Editing-Port-Group-Settings.JPG?raw=true)

## Adding nested1,2,3 to your sys350 datacenter

Next we will want to add and license these newly created nested VMs to our sys350 datacenter. To do this we will first power them all on. After they all load up and can be connected to, go back to vcenter and make sure you are logged in as an administrator. Right-click on sys350 datacenter and click Add Host...

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-3/Add-Host.JPG?raw=true)

From there, put nested1.nadeau.local as hostname>root creds for nested1 ESXi>Say Yes to verify cert>Check Summary really quick>Select Superx license>Disable Lockdown Mode> Sys350 VM location>check summary again then hit finish.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-3/Add-Host-Summary.JPG?raw=true)

Repeat the same for Nested2 and Nested3

## VM -> Template -> OVA

We will now create a new base VM for Ubuntu 20.04.3. Create new VM (name it ubuntu.20.04) and besides selecting Ubuntu 64-bit for guest OS, DataStore ISO file for ISO, and thin provisioned drive, the defaults will work great. We will then power on the VM and set it up for a base snapshot.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-3/ubuntu-summary.JPG?raw=true)

When Ubuntu is started up, it should get a DHCP address if DHCP is set up on your network (if it isn't just set it up now on your AD). just go through the default settings for setting up ubuntu until you get to profile setup. Here you will want deployer to be your name and username, ubuntu to be the server's name, and a strong password set for your deployer password. We want to set it up using a deployer account so it can be on all the base ubuntu images/templates.

On the next screen, select Install OpenSSH server. Then on the next screen skip over all the services and hit done. It will now take a bit to finish the installation of ubuntu 20.04. When finished, it will prompt you to reboot. During the reboot, remove the disconnect the CD Drive and set it to client device. When it turns back on log in to deployer and run these commands to finish base set up:

`sudo apt update`

`sudo apt install open-vm-tools`

`sudo apt install perl`

`history -w -c`

`shutdown`

When shutdown, ensure that the Virtual CD Drive is not connected and is set to client device, then take a base snapshot like we did in the previous lab with the other base snapshots.

Now we will turn this powered off ubuntu VM into a template. In vcenter as an administrator, right-click on the VM>click template>Convert to template.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-3/Template-Creation.JPG?raw=true)

Confirm the conversion to a template. After this is done, you will notice you can no longer manage the VMs snapshots or turn it on anymore because it is no longer a VM but now just a template. Next we will hunt down the VM Customization Specifications by clicking on the three lines in the top left of vcenter, clicking on shortcuts, then finding the VM customization button.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-3/VM-Custom-Specs.JPG?raw=true)

Here we will hit add... then begin a new VM customization specification. Name will be ubuntu.20.04, vcenter server is vcenter.nadeau.local, Linux Guest OS>Enter a name in Clone/Deploy Wizard for computer name, Domain name is nadeau.local>Area US, Location Eastern, hardware clock set to UTC>Do not use customization script>Manually select custom settings, edit NIC1 to Prompt user for an IPv4 address when specification is used and do not use IPv6>Primary DNS should be 10.0.17.4 and search path to add is nadeau.local>Check summary then finish

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-3/VM-Custom-Specs-Summary.JPG?raw=true)

Next we will clone the template we made earlier into a new ubuntu VM. To do this right-click on sys350 in vcenter and select New Virtual Machine... From there select the "Deploy from template">Click Data Center, drop down sys350 and you will find the ubuntu template, select that>Name it ubuntu-clone1, select sys350 for location>superx for compute resource>datastore2, thin provision>Select customize the operating system>select ubuntu.20.04 custom guest OS>computer name can be ubuntuclone1, IP address 10.0.17.51, subnet and gateway should be set up already correctly from before>Check Summary.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-3/template-deploy-summary.JPG?raw=true)

We will now do this same process for a CentOS machine. Once again, create a new VM (name it centos7.2009) and besides selecting centos 7 64-bit for guest OS, DataStore ISO file for ISO, and thin provisioned drive, the defaults will work great. We will then power on the VM and set it up for a base snapshot.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-3/centos7-summary.JPG?raw=true)

When CentOS is started up, you will select centos7 install, then you will need to press enter to begin installation. You should then be greeted with language page, pick English then continue. Next go to networking and connect ethernet (should get DHCP address) and set hostname to centos7.2009. Time can be Americas/New_York. Installation Destination can be automatically configured partition wise. Minimal Installation should work fine too. Begin Installation. While it installs create deployer account with strong password, make sure to select make this user administrator. Root password does not need to be set as we will not need to use the root account. When the installation is done, you will be prompted to reboot.

After the reboot, we will log in as deployer and finish up the base image before shutting back down. 

`sudo yum update`

`sudo yum install open-vm-tools`

`sudo yum install perl`

`history -w -c`

`sudo shutdown`

When shutdown, ensure that the Virtual CD Drive is not connected and is set to client device, then take a base snapshot like we did in the previous lab with the other base snapshots.

Now we will turn this powered off centos7 VM into a template. In vcenter as an administrator, right-click on the VM>click template>Convert to template.

Go back to VM customization specifications, as we will now create one for centos7.2009. Name will be centos7.2009, vcenter server is vcenter.nadeau.local, Linux Guest OS>Enter a name in Clone/Deploy Wizard for computer name, Domain name is nadeau.local>Area US, Location Eastern, hardware clock set to UTC>Do not use customization script>Manually select custom settings, edit NIC1 to Prompt user for an IPv4 address when specification is used and do not use IPv6>Primary DNS should be 10.0.17.4 and search path to add is nadeau.local>Check summary then finish.

Next we will clone the template we made earlier into a new centos7 VM. To do this right-click on sys350 in vcenter and select New Virtual Machine... From there select the "Deploy from template">Click Data Center, drop down sys350 and you will find the centos7 template, select that>Name it centos7-clone1, select sys350 for location>superx for compute resource>datastore2, thin provision>Select customize the operating system>select centos7.2009 custom guest OS>computer name can be centos7clone1, IP address 10.0.17.61, subnet and gateway should be set up already correctly from before>Check Summary.

Power on the VM and it will connect to the network using the IP you gave it during the template deployment done above.

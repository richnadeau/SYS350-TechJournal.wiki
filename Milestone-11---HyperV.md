# Milestone 11

### Summary

In this milestone, we installed Windows Datacenter 2019 onto our Super server via a flashed USB drive. After Windows Datacenter was installed, we went ahead and installed HyperV with Management tools onto the Server. After this installation, we set up virtual switches for our external (WAN) and internal (LAN) networks for our VMs. After the necessary networks were added, we then installed Windows Admin Center (WAC) and logged into it through the browser. From there that is where I created VMs, using the Virtual Machines extension. HyperV has been pretty fun to work with GUI wise as it is very GUI user friendly in my opinion, especially when compared to OpenStack. ISOs for VMs could be downloaded and stored anywhere on the Windows Server and VMs could be created and stored anywhere also making it pretty easy to comprehend. PFSense VM was created, installed, and configured so that the LAN can have connectivity to the Internet and DHCP. Importing VMs was pretty simple too as we ended up importing a Windows 11 evaluation VM and putting it on our Internal LAN network. Overall, fun milestone and I hope we get to mess with HyperV more before this class ends.

### Installing Windows Datacenter on our Super Server

This week, we are overwriting our ESXi install with a Windows Datacenter install. First, we plugged in our USB with the UEFI install of Windows Datacenter 2019 on it. Then, we will power off then power back on our Super server. I used iKVM/HTML5 to see my console. As your super server is booting up, hit F11 to open the boot menu and select "UEFI Data traveler", or which ever USB you used to have your Windows UEFI files on to boot up Windows install.

![image](https://user-images.githubusercontent.com/54722625/161769943-f97fd2a7-097b-48a3-a60a-cd949ce3021b.png)

From here, select Windows Datacenter 2019 and delete any partitions on the smaller drive so that you can install it on that. Eventually, Windows will install and you will set up your Administrator account and be able to log in.

### Setting Up or Hyper-V Server

First, we will want to enable remote desktop on the server which can be done via Server Manager>Local Server. Then, go to Add Roles & Features and install HyperV onto your server. Set defaults except for select Ethernet 8 for your Virtual Switch, Live Migrations can be checked, and set your default VM Disk and Configuration paths to be on your D Drive as it is larger. Finish the Install and select auto restart so that Hyper V can install.

![image](https://user-images.githubusercontent.com/54722625/161778312-a6545042-e8df-4854-b01b-62630b61e2ce.png)

After this install, your server will reboot, let's manage Hypervisor and create an internal, external, and nat (optional) vSwitches. When in the Hyper-V Manager, right-click "SUPER-X" then click Virtual Switch Manager... In the virtual switch manager, add a HyperV-WAN (I edited external network that already existed), LAN-Internal internal network, and nat internal network (optional). Depending on your environment, you may need to set some static IP addresses. Should look something like this when you are done.

![image](https://user-images.githubusercontent.com/54722625/161791518-236e0490-ce39-4674-886f-6a0af5939641.png)

### Installing Windows Admin Center

Next, we are going to install Windows Admin Center using these following commands.

```
Invoke-WebRequest 'https://aka.ms/WACDownload' -OutFile "$pwd\WAC.msi"
$msiArgs = @("/i", "$pwd\WAC.msi", "/qn", "/L*v", "log.txt", "SME_PORT=6516", "SSL_CERTIFICATE_OPTION=generate")
Start-Process msiexec.exe -Wait -ArgumentList $msiArgs
```

You should not be able to connect to WAC through HTTPS://<Your-IP/Hostname>:6516

When Connected, we will want to update our Extensions. In WAC, select the server you want to manage. Then go to the extension you want to update. You will be then be prompted to "update now" like below.

![image](https://user-images.githubusercontent.com/54722625/161794073-e813c120-3379-4565-8d67-31aaad85a8a9.png)

It will redirect you to the extensions page, there select the extension you want to update, then hit update!

![image](https://user-images.githubusercontent.com/54722625/161794375-88cc345d-9f2d-461d-b0ba-98b901e957db.png)

Now we can start to make VMs.

### Creating VMs

Lets first create a PFSense box with One Adapter on our WAN and the other on our LAN. First, you will need to download a PFSense ISO onto your Windows Datacenter Server. Next, through Windows Admin Center, manage you Super8 Server, go to the Virtual Machines Extension, select Add, and set the following settings:

![image](https://user-images.githubusercontent.com/54722625/161802119-9ef8ae1c-6932-4ae8-a7a5-0b95ac9a2bec.png)

![image](https://user-images.githubusercontent.com/54722625/161802196-3b899cdf-4e0f-45b3-a306-ba3f53f1316b.png)

Then select "Create". You will then want to select the newly created VM and go to "Settings" for it. Here you will change the boot order so that the CD is first, ensure secure boot is off, and Add an new virtual network adapter to the box in the network settings so it looks like below

![image](https://user-images.githubusercontent.com/54722625/161802735-9f40d9a3-9450-468d-a54e-64770a25d250.png)

You can now finally turn on your VM, connect to it, and complete the install process. I installed and configured it just like I did [here](https://github.com/richnadeau/SYS350-TechJournal/wiki/Milestone-1---ESXi-and-Basic-Networking#pfsense-config) except I just used 10.0.5.0/24 for LAN subnet instead of 10.0.17.2 and I select y to run a DHCP server for my LAN network so that machines I add to my internal LAN can get connected automatically. The WAN static IP I set as the same as my old PFSense VM as it no longer exists. Below is what the set up should look like.

![image](https://user-images.githubusercontent.com/54722625/161889736-4e81ba9b-dcd6-431e-aca9-a7ba181195eb.png)

We are now going to import a Windows 11 image VM meant for Hypervisor. Select Add and instead of "New" select "Import". Then find and select the folder on Super8 where you downloaded and extracted the image, Select the VM found in that folder, check create unique ID for the VM and put it in your default location like below, then hit "Import".

![image](https://user-images.githubusercontent.com/54722625/161885366-795444cf-6443-4cf3-b9ae-f1ef55f4e25c.png)

After a while, it will eventually show up under your list of VMs. Let's edit the VM to make sure it is on Internal LAN network and give the VM 4 GB of RAM to work with. Now let's power on our Windows 11 VM. Get into a console for this VM and you should automatically be logged in as "User". You should now be all set to test out Windows 11 in your HyperV environment!

![image](https://user-images.githubusercontent.com/54722625/161888541-bdefa497-ba02-4499-9e5a-ca8bd4a79b09.png)


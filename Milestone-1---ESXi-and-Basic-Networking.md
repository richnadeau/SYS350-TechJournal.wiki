# Milestone 1
All documentation for Milestone 1
## ESXi Configuration on SuperMicro
First we want to log in to our SuperMicro server and mount the VMWare Installer onto the server using console redirection. When logged in, go to Remote Control>Console Redirection on the top of the screen. You will click on "Launch Console" and you will download a Console Launcher. Open the console with javaws (make sure you have Java installed on your computer). From here, you can mount a virtual drive like as seen below.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-1/ConsoleRedirectSS.jpg?raw=true)

After this, we must shut down the server by going to power control on the launcher and clicking set power off. Then power back on the server by going back to power control and hitting set power on. You will start to see things popping up in the console and will hit F11 on the second screen to choose what you want to boot up to. When you get there choose the "UEFI: ATEN Virtual CDROM YSOJ" and hit enter.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-1/VirtualCDROMSelect.jpg?raw=true)

After a bit of loading, you will hit a screen that looks like this

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-1/WelcomeESXI7Install.jpg?raw=true)

Hit enter at this page, then F11 at the next page to accept User License Agreement. It will then scan for network drives and pick up two drives. We will want to install on the smaller Micron drive now so select that drive and hit enter. It will then scan the drive to see if there is an ESXi or VMFS found on it. If a VMFS is found on it you can click enter on the message saying it cannot be preserved. If an ESXi is found it will ask if you want to upgrade or Install ESXi, you will want to install it and overwrite VMFS or the previous ESXi install.

On the next screen you will want to select US Default for keyboard layout. Then you will set up the root password for the ESXi (DO NOT forget this password, it is unrecoverable) After that you will be prompted to install the ESXi so click F11 to do so.

After it finishes installing unmount the drive via Virtual Media>Virtual Storage>Clicking "Plug Out" and reboot the server. When it finishes booting it will look something like this in the Console Redirect.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-1/ESXIInstalled.jpg?raw=true)

From here you will be able to hit F2 and put in your recently made root creds to configure the ESXi. 

**NOTE:** If your root credentials are not working it is possible that you booted up into a previous ESXi install. To fix this reboot and hit f11 to get to the boot menu and make sure to select the drive that you recently installed your ESXi on 

First we will give the server its assigned static IP. To do this we will go into Configure Management Network>IPv4 Configuration. When there you will select Set Static IPv4 Address and insert your assigned ESXi IP and then hit enter. After that you will configure the DNS statically and make your hostname "superx". Double check to make sure DNS suffix is cyber.local before hitting escape and hitting yes to apply changes to network settings. Your network settings should look like this before moving forward.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-1/NetConfig.jpg?raw=true)

## ISOs and Networking

**Adding ISOs**

After Installing ESXi and configuring its network. You should be able to connect to it through the browser via its static IP. You can login using root.

We will next navigate to storage and rename the empty datastore to datastore1-superx and the the occupied datastore will be deleted. After this we will then add a new datastore by hitting the new datastore button, selecting create new VFMS datastore then next, name the datastore datastore2-superx then select Samsung SSD and hit next, select use full disk and VMFS 6 then hit next, review the summary to make sure it looks something like this and hit finish and confirm by hitting yes on prompt afterwards.

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/ISON/ISONSS1.png?raw=true)

After this, go to storage and click on the second datastore, hit datastore browse, and confirm that it is empty. If empty create a directory called "isos". After the directory is created, we will want to upload files by hitting update and navigate to  \\rackstation2\CYBER-SHARE\ISOS\S22 to upload some ISO files to our VCenter datastore. The first ISOs we will be uploading is the pfsense and xubuntu isos (pfSense-CE-2.5.2-RELEASE-amd64 and xubuntu-21.10-desktop-amd64). 

**Networking (vSwitches)**

In the VMWare navigator click on networking, and click the virtual switch tab. Next, Click add standard virtual switch, call the new switch 350-Internal, get rid of the uplink for this vSwitch, and click "add".

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-1/NewVSwitch.jpg?raw=true)

Next, go to port group tab and then add a new port group. Call this port group 350-Internal and make sure the 350-Internal vSwitch is selected before hitting "add".

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-1/NewPortGroup.jpg?raw=true)

Now we will create our firewall. Go to Virtual Machines, hit create / register VM, and follow these steps. Create new virtual machine>name it 480-fwx w/ compatibility of ESXi 6.5 (so it can run on any cluster at cyber.local), guest OS family of Linux, and Guest OS Version of Debian GNU/Linux (64-bit)>use datastore2-superx for storage>lower Memory to 1024 MB and HDD to 8 GB as the Firewall doesn't need that many resources. Also, select thin-provisioned under HDD drop down as that will make the space grow dynamically rather than take up space it isn't using. After this, add a network adapter and assign the first Network Adapter to the VM Network. Then set up the DVD drive to attach the Vyos iso in your datastore. Finally, hit next.>Review VM Settings before selecting Finish, it should look like this.

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/ISON/ISONSS2.png?raw=true)

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/ISON/ISONSS3.png?raw=true)
## vyOS Config and xUbuntu WAN VM Creation
After the VM is created, power it on using the green play button and open up the console. The Default creds for vyOS is vyos/vyos. When logged in we will now install the image by typing `install image`. Follow the prompts by saying yes to continue, hitting enter for auto partition, hitting enter for installing image on sda, type `yes` to destroying data in `/dev/sda`, hit enter for default partition size, hit enter for default name for the image, hit enter for default config file to copy. Now enter a strong password for 'vyos' user. Default to sda for which drive GRUB should modify the boot partition on. We will now power off the system to avoid first time boot issues with vyOS by typing `poweroff` and hitting `y`

While vyOS is powered off, right-click the VM, edit settings, go to DVD ROM and set it to host device and uncheck connect at power on, then save, right-click VM again and go to snapshots>take snapshot>Name it "Base". Power on the vyos again and begin to configure it after logging in. Add descriptions as well while going through these steps.

`configure`

`set interfaces ethernet eth0 address [WAN address/24]`

`set interfaces ethernet eth1 address 10.0.17.2/24`

`set protocols static route 0.0.0.0/0 next-hop 192.168.3.250`

`set system name-server 192.168.4.4`

`set system name-server 192.168.4.5`

`set service dns forwarding listen-address 10.0.17.2`

`set service dns forwarding allow-from 10.0.17.0/24`

`set service dns forwarding system`

`set nat source rule 10 source address 10.0.17.0/24`

`set nat source rule 10 outbound-interface eth0`

`set nat source rule 10 translation address masquerade`

`set system host-name 480-fwx`

`commit`

`save`

The Config should end up looking like this: 

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/VYOS/VYOSSS1.png?raw=true)

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/VYOS/VYOSSS2.png?raw=true)

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/VYOS/VYOSSS3.png?raw=true)

Next we will be creating our xubuntu VM. Back in VCenter, Creat/Register VM, create new VM>call it xubuntu-wan, 6.5 ESXi, Linux family, Ubuntu 64-bit>datastore2>2 CPU, 3GB mem, 30 GB HDD (thin provision), add another HDD default size thing provision also, put the network first on VM Network for updates, DVD ROM pick xubuntu datastore ISO file. Check summary before hitting finish: 

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/VYOS/VYOSSS4.png?raw=true)

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/VYOS/VYOSSS5.png?raw=true)
## xUbuntu WAN Config
Power on your newly created xubuntu vm. When greeted with install screen, hit install Xubuntu, confirm US keyboard layout, leave download updates while installing checked off before hitting continue again. Select a disk to format/install xubuntu on and hit continue until you get to where are you page where you will put in NY. Create a generic user that can be used in the snapshots (example Champuser). The hostname should be Ubuntu, the password doesn't have to be too complex. After this, it will begin installing. After it finishes, you will be prompted to restart xubuntu.

After the restart, you will be prompted to remove the installation medium, do so in vcenter then hit enter. You will then be greeted with a login page where you can put your recently made creds in. When logged in, if given an update regarding incomplete language support you can run the action now. After that install git:

`sudo apt install git`

Hit y for yes when installing Git. When installed we want to pull and edit a script from a repository.

`git clone https://github.com/gmcyber/480share`

`chmod +x /home/champuser/480share/ubuntu-sealer.sh`

`sudo /home/champuser/480share/ubuntu-sealer.sh`

Press 'Y' to start the script and allow it to run all the way through (may take some time). After it finishes, remove the repo and shut down the VM.

`rm -rf /home/champuser/480share`

`sudo shutdown -h now`

When powered off, make sure to change DVD drive to host drive and disconnect (make sure it doesn't reconnect at power on), change the network to 480WAN, and take a base snapshot of the VM. After the base snapshot is taken, we can then repower it on. After you power you VM back on and log back in, it is a good idea to get rid of the champuser account and create a new account. Use the User app for this. Make sure to make the user you created a part of the admin group before logging out and logging back in to delete the champuser account. When deleting champuser, make sure to delete their files as well.

Next we will need to configure the IP address now that it is on the 480-WAN network. You can do this by editing connections on the top right, IP would be 10.0.17.100, mask 24, gateway and DNS 10.0.17.2
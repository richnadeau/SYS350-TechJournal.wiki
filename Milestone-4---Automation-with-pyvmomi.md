# Milestone 4

## Summary

In this miletone, we started off by installing python3-pip along with wheel, pyvomi, and pyvim modules onto our mgmt1 box. We also installed VScode onto our mgmt1 box. After the installs, we cloned our repo in VScode so that we can begin working on our Python Scripts. Our Python Script is made to be an interactive menu in which you can login to your vcenter host and pull VMs and their info with ease. I'm used to using PowerCLI for this sort of thing and making a PowerShell script to interact with my VCenter Host, so it took a bit to get the rust off. Also, learning the pyvomi and pyvim modules and how to use them took a bit as well, but towards the end of this milestone I started getting used to how they worked.

We also had to take time to install vmware tools onto pfsense which did not take as much time as I thought it would have. After that was complete, the milestone was good to go and complete!

## pyvmomi + VSCode installation

On our mgmt1 machine, we will want to ensure everything we need is installed for pyvomi to work as well as VSCode. Follow these following commands to do so:

```
sudo apt update
sudo apt install python3-pip
pip3 install wheel
pip3 install pyvmomi
pip3 install pyvim
sudo snap install code --classic
```

## Cloning a Repo in VSCode

Open up VSCode an go to source control (ctrl+shift+G) and select clone repository. Click clone from GitHub then it should prompt for your GitHub login. Login to GitHub on the webpage and when you do allow VSCode access to the URI. Once You Have successfully logged in, you should have the option to Clone your desired Repo like below.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-4/VSCode-Config.JPG?raw=true)

Once you select your repo, you will then be prompted to where you want to put the repository. Your user's document folder is a good place to put it.

## Installing VMWare Tools on PFSense

To install vmware tools on pfsense, first navigate to 10.0.17.2 using a web browser on mgmt1 so that you can log in. Log in as your admin account. Once logged in, go to System>Package Manager>Available Packages and search up "vmware" like below.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-4/pf.JPG?raw=true)

Click on the "Install" button for that package and it will start installing the package for you. Once it is done, it will begin to register as installed soon in VCenter (no reboot required). You can make sure it's installed by using the python script we created in the below section of this Tech Journal. If it pulls an IP and that it is running that means VMWare tools is working!

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-4/pfip.JPG?raw=true)

## Python Scripting

For the first Python Script I made for this milestone, [connect.py](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Tools/Python/connect.py), I imported getpass and json. JSON was imported so that I can pull values from [vm-utils.json](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Tools/Python/vm-utils.json) and use them in my connect.py script. Getpass was imported so that I can be prompted to insert the password for my admin account to log into vcenter. The main goal of connect.py is just to create a session on my vcenter host for my admin account using my admin accounts creds.  This can be used so that I can run commands, the three commented out lines at the end of the connect.py script would show the info of my vcenter host on a successful log in.

The other python script that was created, [menu.py](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Tools/Python/menu.py), was an interactive menu that would let us do certain things with our VCenter environment like read the current session details or pull VM details. My Connect script was imported so that a session can be created if given the correct password so that the user would be able to interact with the VCenter host with this menu properly. Disconnect from pyvim was also imported so my session could be disconnected after the user is done so we do not have a bunch of open instances laying around. 

Option 1 would give the user basic Info on the logged into VCenter Host.

Option 2 would give the user the current session details like who they are logged in as, from what IP address, and what VCenter Host is being interacted with

Option 3 helps the user pull VM Info. When 3 is selected it will prompt the user to put in a VM name on the VCenter Host. If nothing is put in, it will pull all the VMs and their info. If a user enters a name of a VM, it will pull up any VM that has that name in its name and its info (e.g. if a user types in "Nested" it will pull Nested1, Nested2, and Nested 3). The info given to the user about the VM includes its Name, State (Running, Stopped, etc.), Number of CPU Processors, Memory Total, and first listed IP Address.

Option 0 will exit the program and close your session. 
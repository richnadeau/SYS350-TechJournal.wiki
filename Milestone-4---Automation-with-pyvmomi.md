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

# Milestone 11

### Summary

### Installing Windows Datacenter on our Super Server

This week, we are overwriting our ESXi install with a Windows Datacenter install. First, we plugged in our USB with the UEFI install of Windows Datacenter 2019 on it. Then, we will power off then power back on our Super server. I used iKVM/HTML5 to see my console. As your super server is booting up, hit F11 to open the boot menu and select "UEFI Data traveler", or which ever USB you used to have your Windows UEFI files on to boot up Windows install.

![image](https://user-images.githubusercontent.com/54722625/161769943-f97fd2a7-097b-48a3-a60a-cd949ce3021b.png)

From here, select Windows Datacenter 2019 and delete any partitions on the smaller drive so that you can install it on that. Eventually, Windows will install and you will set up your Administrator account and be able to log in.

### Setting Up or Hyper-V Server

First, we will want to enable remote desktop on the server which can be done via Server Manager>Local Server. Then, go to Add Roles & Features and install HyperV onto your server. Set defaults except for select Ethernet 8 for your Virtual Switch, Live Migrations can be checked, and set your default VM Disk and Configuration paths to be on your D Drive as it is larger. Finish the Install and select auto restart so that Hyper V can install.

![image](https://user-images.githubusercontent.com/54722625/161778312-a6545042-e8df-4854-b01b-62630b61e2ce.png)

### Prerequisite things (Updating DNS, AutoStart VMs, Etc.)

First, we will want to add three DNS entries for our Nested VMs we will be creating (refer to Milestone 2 documentation on how to do that).

Then, we will want to go to our ESXi console (not vcenter) and set pf, mgmt1, ad and vcenter to autostart in that order. This will help us in case the power goes out or server is shut down for any reason.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-3/Autostart.JPG?raw=true)

### Deploying OVF Template

Next we will go onto our MGMT box and navigate to vcenter. Login as your domain admin account, right-click your SYS350 folder, then deploy OVF Template.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-3/Deploy-OVF-Template.JPG?raw=true)
# Milestone 7

### Summary

Today we installed xUbuntu on bare metal and networked it on skiff's network. After doing this, we installed Chrome Remote Desktop onto the xUbuntu system so that we can stop having to use it in person and instead use it remotely. When that was done and the PC was put back in the back of the room, we remoted in using CRD and installed OpenStack. OpenStack took only about 10 minutes to install which is leagues faster that ESXi took. It will pretty easy to install as well using Ubuntu Openstack's resources and documentation. The only difficulties I ran into during this lab was getting Chrome Remote Desktop to work. Once I learned that I needed to be logged out of the machine for CRD to work, it was able to work without any issues. This issue happened because xUbuntu will not allow more than one session at a time on the system.

### Installing OpenStack

Using these following commands, I was able to install OpenStack without any issues. 

```
sudo snap install microstack --devmode --beta
sudo microstack init --auto --control
microstack launch cirros -n test
```

To get to the OpenStack Dashboard and log in, you will first want to generate a one-time password for the admin account using this command.

`sudo snap get microstack config.credentials.keystone-password`

It will then generate a long temp password to use for the credentials to access the OpenStack Dashboard. Navigate to https://10.20.20.1 to get to the log in page, then enter the admin creds with the username being "admin" and the password being the long temp password created. This is what the dashboard will look like on a successful log in.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-7/OpenStack-Dashboard.JPG?raw=true)

Feel free to change the admin password by going to the top right where it says "admin">settings and then selecting Change Password on the left pane.


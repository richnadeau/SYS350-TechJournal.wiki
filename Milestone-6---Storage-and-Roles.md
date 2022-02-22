# Milestone 6

### Summary

### Connecting to our SMB shared folder

I connected to my SMB shared folder using CIFS to mount it onto my drive. These are the following commands I ran to get it working

```
sudo apt-get install cifs-utils
mkdir super8
sudo mount -t cifs -o user=super8,vers=1.0 //192.168.3.10/super8 super8
```

After running the last command you will be prompted for your password. Enter your password and your network drive will be successfully mounted onto your xubuntu box!

### Adding a NFS Share on VCenter

Log into VCenter using your admin account. Go to datastores, right-click, Storage, New Datastore...

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-6/Add-Datastore.JPG?raw=true)

Select NFS>NFS 3>name: synology-super8, folder: /volume1/super8, server: 192.168.3.10> hosts: super8.nadeau.local>Check summary (see below), Finish.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-6/New-NFS-Datastore-Summary.JPG?raw=true)

You should now be able to click on the new datastore and see any test files that were put in there from earlier.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-6/NFS-Datastore-Added.JPG?raw=true)
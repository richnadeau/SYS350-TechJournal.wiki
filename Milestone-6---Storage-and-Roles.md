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



Select NFS>NFS 3>name: synology-super8, folder: /volume1/super8, server: 192.168.3.10> hosts: super8.nadeau.local>Check summary (see below), Finish.



You should now be able to click on the new datastore and see any test files that were put in there from earlier.


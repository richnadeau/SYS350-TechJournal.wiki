# Milestone 2

## Uploading ISOs using SSH/wget

Log into your ESXi from your management box and enable SSH in Host>Manage>Services. 

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-2/SSH-Enable.jpg?raw=true)

After doing this, from your management box you can SSH into your ESXi and navigate to your datastores using the commands below.

`ssh root@super8.cyber.local`

`cd /vmfs/volumes/datastore2-super8`

When here wget the iso files needed, and once downloaded they will be available to use in your ESXi via datastore2.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-2/Downloading-ISOs.jpg?raw=true)

After this is done, we will being setting up our AD

## AD Creation and Sysprep
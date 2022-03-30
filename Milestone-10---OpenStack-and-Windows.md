# Milestone 10

### Summary

In this lab, we created a sysprepped base image of Windows using a KVM based Virtual Machine Manager. Then we uploaded that image to our OpenStack environment and created an instance from it. At the end of the lab, I was able to run the instance, assign it a floating IP, add it to a security group so that I could RDP to it, and finally RDP'd into the Windows server 2019 instance. The main difficulty I had in this lab was towards the beginning as I thought we had to use PowerISO to help set up the Windows image, when in reality I could have done it the easier way with just adding a second CD ROM to my VM to connect the VirtIO Drivers to the instance at the same time. I feel that even though this process felt shorter than it did on VCenter, it was a bit confusing at first to get this base image up and running. The VirtIO drivers were a little inconvenient to set up as well when compared to deploying any image into VSphere. Also, VMWare tools are a lot more convenient to install on VCenter when compared to CloudInit as VCenter will tell you when they are not on an instance as well as have a button to almost automatically install them.

Also, not being able to do linked clones in OpenStack is a bit of a bummer, but I guess the images are ok to use instead.

### KVM VM Manager

We are going to install a KVM based Virtual Machine Manager using the following commands.

```
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager
sudo systemctl is-active libvirtd
```

Make sure you add your computer user to the kvm group using `sudo usermod -a -G kvm rnado` then log out and log back in. You should now be able to use your Virtual Machine Manager.

### Creating Windows Image

First, download a Windows Server 2019 ISO, VirtIO Drivers, and PowerISO application. Follow the following documentation to edit the ISO file to include the VirtIO drivers to the Windows Server 2019 ISO using PowerISO.

[PowerISO Docs](https://yooniks9.medium.com/openstack-create-windows-server-2016-2019-image-iso-29d9ec877a3b) 

I did not end up using PowerISO, I instead just added another CDROM to my instance so that both the Windows ISO and VirtIO Drivers could be connected to the instance at the same time.

[Virtual Machine Manager](https://yooniks9.medium.com/openstack-create-windows-server-2016-2019-image-vmdk-part-ii-d4f24c880632)

When going through the Virtual Machine Manager, add a pool for the directory your Windows Server ISO is, or alternatively move your Windows ISO to the pool it has access to. You may need to select the guest OS manually, which for me is Windows Server 2019>2 CPUS, 4096 mb of memory>25 GB allocated raw storage (check docs on how to do that)>Select customize config before install before selecting finish>Go to SATA Disk and change Disk bus to VirtIO as well as change the network adapter to VirtIO as well, you will also want to add another CD ROM so that you can attach the VirtIO drivers to install when booted up.

When booted up and installed (guide on how to do so is in linked above) use `sconfig` to change the time zone and set updates to manual only. You will also want to enable RDP, allow RDP through the firewall, install the virtio-win drivers, install Google Chrome, and Install CloudBase Init. Most of this is described how to do in the Virtual Machine Manager link above. Once that is complete, you will be ready to import your Windows Image to OpenStack! 


### Importing Windows Image

Use these following commands to upload your Windows 2019 Server image to the SYS350 project in your OpenStack environment.

```
sudo cp /var/lib/libvirt/images/win2019.img ~/Documents/
sudo chown rnado:rnado ~/Documents/win2019.img 
source ~/Downloads/SYS350-openrc.sh
openstack --insecure image create --disk-format raw --min-disk 0 --min-ram 0 --file ~/Documents/win2019.img --public winsrv2019
```

![image](https://user-images.githubusercontent.com/54722625/160726723-73173d05-0b92-4e02-a984-89530916a206.png)


Now, let's create a floating IP for our Windows 2019 Server to use.

`openstack --insecure floating ip create external`

Take note of the floating ip that was created

Now let's create our Windows server instance off of our instance using the following commands. Create a flavor similar to mine so that you have the space, CPUs, RAM that you want for your instance. Create the instance from that flavor and the image. Add the instance to the security group. Then finally assign the floating ip you got earlier to the Windows Server.

```
openstack --insecure flavor create --ram 4096 --disk 30 --vcpus 2 mediumbigsys350
openstack --insecure server create --flavor mediumbigsys350 --image winsrv2019 --network sys350 --key-name sys350 sys350-server19instance
openstack --insecure server add security group sys350-server19instance sys350securitygroup
openstack --insecure server add floating ip sys350-server19instance <my-floating-ip>
```

Now we will want to decrypt the administrator password using you sys350.pem key via the following command.

`nova --insecure get-password "sys350-server19instance" 2>/dev/null | base64 -d | openssl rsautl -decrypt -inkey ./sys350.pem`

Using that admin password, we can now RDP login to our Server 2019 instance using its administrator credentials. Install Remmina for RDP using the following commands.

```
sudo apt-add-repository ppa:remmina-ppa-team/remmina-next
sudo apt update
sudo apt install remmina remmina-plugin-rdp remmina-plugin-secret
```

Now open remmina, type in the floating ip that was assigned to your Windows Server instance, type in "Admin" for the admin account, type in the decrypted admin password and viola you are remoted into your instance!

![image](https://user-images.githubusercontent.com/54722625/160734630-5ac15fed-fd6f-44ab-bc58-78d22bb9ca9e.png)

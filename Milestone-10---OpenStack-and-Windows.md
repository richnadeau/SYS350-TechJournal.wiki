# Milestone 10

### Summary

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

I did not end up using PowerISO, I insteadjust added another CDROM to my instance so that both the Windows ISO and VirtIO Drivers could be connected to the instance at the same time.

[Virtual Machine Manager](https://yooniks9.medium.com/openstack-create-windows-server-2016-2019-image-vmdk-part-ii-d4f24c880632)

When going through the Virtual Machine Manager, add a pool for the directory your Windows Server ISO is, or alternatively move your Windows ISO to the pool it has access to. You may need to select the guest OS manually, which for me is Windows Server 2019>2 CPUS, 4096 mb of memory>25 GB allocated raw storage (check docs on how to do that)>Select customize config before install before selecting finish>Go to SATA Disk and change Disk bus to VirtIO. 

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

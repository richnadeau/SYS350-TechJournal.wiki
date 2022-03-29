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

After doing this, we will launch the ISO file with Virtual Machine Manager so that we can edit the image. Follow the following docs to learn how to do this.

[Virtual Machine Manager](https://yooniks9.medium.com/openstack-create-windows-server-2016-2019-image-vmdk-part-ii-d4f24c880632)

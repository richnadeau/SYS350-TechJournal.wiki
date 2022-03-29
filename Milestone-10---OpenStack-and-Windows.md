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

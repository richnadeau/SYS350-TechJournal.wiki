# Milestone 10

### Summary

### KVM VM Manager

We are going to install a KVM based Virtual Machine Manager using the following commands.

```
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager
sudo systemctl is-active libvirtd
```

Make sure you add your computer user to the kvm group using `sudo usermod -a -G kvm rnado` then log out and log back in. You should now be able to use your Virtual Machine Manager.


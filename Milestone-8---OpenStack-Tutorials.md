# Milestone 8

### Summary

### Components

**Use MicroStack snap CLI**

```
microstack.openstack server list --all-projects
```

This will show our OpenStack instance that we launched last lab.

### Teardown

To teardown your Openstack instance by running these following commands

```
sudo snap stop microstack
sudo snap remove --purge microstack
sudo snap remove --purge openstackclients
rm -rf ~/snap/microstack/
rm -rf ~/snap/openstackclients/
sudo reboot
```

NOTE: The first command will glitch out a bit and you will need to open a separate terminal to do the rest
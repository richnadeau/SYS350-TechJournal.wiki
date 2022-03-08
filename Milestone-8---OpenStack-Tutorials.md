# Milestone 8

### Summary

### Components

**Use MicroStack snap CLI**

```
microstack.openstack server list --all-projects
```

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/components-1.JPG)

This will show our OpenStack instance that we launched last lab.

**Interacting with SQL database service**

How to interact with your SQL database service. We will first get our root password for it using the first command, then log in with the second.

```
sudo snap get microstack config.credentials.mysql-root-password
sudo microstack.mysql -u root -p
show databases;
```

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/components-2.JPG)

Hit Ctrl + D or type `exit` to exit SQL service.

**Interacting with Message Queue Service**

To interact with the message queue service, use the following command.

```
sudo microstack.rabbitmqctl list_queues
```

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/components-3.JPG)

**Set up the OpenStack client**

We will now begin to set up Openstack client. In order to get admin-openrc.sh file, you must log in via the GUI like the previous milestone to download it. Use your GUI admin creds to log in after running the source command.

```
sudo snap install openstackclients
source ~/Downloads/admin-openrc.sh
openstack --insecure server list
```

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/components-4.JPG)

If you need help getting the "admin-openrc.sh" file, navigate to the GUI and log in as admin from Milestone 7. Got to prjects in the left pane>Select API Access. Then Select Download OpenStack RC File to get that bash script needed to log in.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/components-5.JPG)

### Services
**Listing Openstack Services**

The following command will list your Openstack services.

`openstack --insecure catalog list`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/services-1.JPG)

**Using Keystone Service**

Helps list users

`openstack --insecure user list`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/services-2.JPG)

**Using Glance Service**

Helps list images

`openstack --insecure image list`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/services-3.JPG)

**Using Neutron service**

Helps list networks

`openstack --insecure network list`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/services-4.JPG)

**Using Nova service**

Listing Hypervisors

`openstack --insecure hypervisor list`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/services-5.JPG)

**Using Cinder Service**

Listing Volumes

`openstack --insecure volume list`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/services-6.JPG)

NOTE: There is no volumes currently so its ok if empty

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
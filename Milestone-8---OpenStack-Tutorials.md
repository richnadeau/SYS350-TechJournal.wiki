# Milestone 8

### Summary

This week we just went over most of the [Openstack tutorials.](https://ubuntu.com/openstack/tutorials) I had no real troubles doing this milestone except when my GUI broke in the beginning of the lab. The fix for this is posted below this summary. Other than that, Openstack seems pretty straight forward to use using CLI and I feel like will be easier to script in future classes. Looking forward to dive into this more in future milestones. 

```
sudo systemctl restart snap.microstack.horizon-uwsgi 
sudo systemctl restart snap.microstack.*
```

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

### Dashboard

First, let's change the admin password if we haven't already. [Here](https://github.com/richnadeau/SYS350-TechJournal/wiki/Milestone-7---OpenStack-Deploy#installing-openstack) is a guide on how to do at the bottom of my documentation from last week. We will want to run the source command again and insert our new password so that it works again as well

`source ~/Downloads/admin-openrc.sh`

**Project Menu**

**API Access -** provides information about API endpoints of OpenStack services.

**Compute -** provides access to project compute resources, such as instances.

**Volumes -** provides access to project storage resources, such as persistent block storage volumes.

**Network -** provides access to project network resources, such as virtual networks.

**Admin Menu**

**Overview -** displays usage metrics across all projects.

**Compute -** provides access to global compute resources, such as hypervisors.

**Volume -** provides access to global storage resources, such as volume types.

**Network -** provides access to global network resources, such as RBAC policies.

**System -** provides access to global settings, such as quotas.

**Identity Menu**

**Projects -** provides access to project accounts.

**Users -** provides access to user accounts.

**Groups -** provides access to user groups.

**Roles -** provides access to user roles.

**Application -** Credentials provides access to application credentials.

### Templates

**Managing Images**

First let's download Ubuntu 20.04 LTS. After that is done, run the following command to upload the Ubuntu 20.04 LTS image to Glance.

`$ openstack --insecure image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/focal-server-cloudimg-amd64-disk-kvm.img --public 20.04`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/templates-1.JPG)

**Manage Flavors**

Now let's create a flavor. A flavor is an instance template which can be used to set the hardware settings on a new instance.

`openstack --insecure flavor create --ram 1024 --disk 10 --vcpus 1 myflavor`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/templates-2.JPG)

### Identities

**Manage Domains**

To create a new domain, run this command.

`openstack --insecure domain create --description "My domain" mydomain`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/identities-1.JPG)

To create a user on and add it to the admin role on this new domain, run these commands.

```
openstack --insecure user create --domain mydomain --password admin admin
openstack --insecure role add --domain mydomain --user-domain mydomain --user admin admin
```

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/identities-2.JPG)

Next, we will need to enable multi domain support so that we can use that newly created domain to log in. Run these commands to enable that feature.

```
sudo bash -c 'cat > /var/snap/microstack/common/etc/horizon/local_settings.d/_10_enable_multidomain_support.py' << EOF

OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True

EOF

sudo snap restart microstack.horizon-uwsgi
```

Now if you navigate to the GUI site, you should have a domain option and can log into your admin account on the domain we just created.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/identities-3.JPG)

**Manage Roles**

Create roles in OpenStack using the following command

`openstack --insecure role create _member_`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/identities-4.JPG)

**Manage Projects**

To create a project, run this following command.

`openstack --insecure project create --domain mydomain myproject`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/identities-5.JPG)

**Manage Users and Groups**

To create user, run this following command

`openstack --insecure user create --domain mydomain --password mypassword myuser`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/identities-6.JPG)

To create a group, run this command

`openstack --insecure group create --domain mydomain mygroup`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/identities-7.JPG)

**Manage Membership and Assignments**

Add User to a group using this following command

`openstack --insecure group add user --group-domain mydomain --user-domain mydomain mygroup myuser`

Assign member role to a group using this command

`openstack --insecure role add --project myproject --project-domain mydomain --group mygroup member`

Let's Finish Setting Up our Admin user by running these following commands

```
openstack --insecure role add --project myproject --project-domain mydomain --user admin --user-domain mydomain member
openstack --insecure role add --project myproject --project-domain mydomain --user admin --user-domain mydomain admin
```

Now log into Openstack using your admin account on your "mydomain". You should now be able to see the projects tab, this means the commands worked! Now go to the top right where it says "admin">select Openstack RC File to download it. 

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/identities-8.JPG)

Then run these following commands.

```
mv ~/Downloads/myproject-openrc.sh ~/Downloads/admin-openrc.sh
source ~/Downloads/admin-openrc.sh
openstack --insecure server list
```

NOTE: Use the "mydomain" admin password for the source command as this is the myproject rc.

### Multi-Tenancy

Multi-Tenancy is on by default.

**Switching to a User Account**

Log in to your created user account and download the RC File similar to how we did before. Then run the following source command.

`source ~/Downloads/myproject-openrc.sh`

You will now be interacting with OpenStack in CLI as a normal user.

**Manage Tenant Resources**

Let's create a keypair using the Openstack client.

`openstack --insecure keypair create --private-key ~/Downloads/mykeypair.pem --type ssh mykeypair`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/tenants-1.JPG)

List key pairs using this command

`openstack --insecure keypair list`

### Network

**Display Network Topology**

**Networks -** overlay networks created on top of the physical network based on the underlying SDN platform.

**Subnets -** IP addressing services inside of virtual networks, including the gateway, static routes, DHCP and DNS.

**Routers -** connect subnets, enabling inter-tenant communication and access to networks external to OpenStack, including Internet.

**Floating IPs -** enable access to instances from networks external to OpenStack through the NAT mechanism.

**Security Groups -** are an implementation of network access control lists (ACLs), which can be used to limit access from/to instances.

**Manage Networks and Subnets**

create a network with this command

`openstack --insecure network create mynetwork`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/network-1.JPG)

Create a subnet using this command

`openstack --insecure subnet create --network mynetwork --subnet-range 192.168.0.0/24 --allocation-pool start=192.168.0.101,end=192.168.0.200 --dns-nameserver 8.8.8.8 mysubnet`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/network-2.JPG)

**Manage Routers**

Run the following OpenStack command to create a virtual Router

`openstack --insecure router create myrouter`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/network-3.JPG)

Setting the external network as the gateway for the newly created virtual router using command line

`openstack --insecure router set --external-gateway external myrouter`

Now attach the router to the subnet we created using this following command

`openstack --insecure router add subnet myrouter mysubnet`

**Manage Floating IPs**

To allocate floating IP, use this command

`openstack --insecure floating ip create external`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/network-4.JPG)

**Manage Security Groups**

Creating a security group

`openstack --insecure security group create mysecuritygroup`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/network-5.JPG)

Adding a rule to the security group.

`openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress mysecuritygroup`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/network-6.JPG)

List all security groups

`openstack --insecure security group rule list mysecuritygroup`

### Instances

**Launching Instances**

To Launch an instance, use the following command

`openstack --insecure server create --flavor myflavor --image 20.04 --network mynetwork --key-name mykeypair --min 2 --max 2 myinstance`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/instance-1.JPG)

**Associate Floating IP**

```
IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')
openstack --insecure server add floating ip myinstance-1 $IP
```

**Attaching Security Group**

Set perms for key file

`chmod 0400 ~/Downloads/mykeypair.pem`

Attempt SSH

```
IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')
ssh -i ~/Downloads/mykeypair.pem -o StrictHostKeyChecking=no ubuntu@$IP
```

This will timeout, as we need to attach the appropriate security group to this instance for us to be able to SSH into it.

To attach a security group, execute the following command

`openstack --insecure server add security group myinstance-1 mysecuritygroup`

Then try commands to Attempt SSH again and you should be able to connect to your instance.

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-8/instance-2.JPG)

**Delete instances**

To delete instance, run the below command.

`openstack --insecure server delete myinstance-2`

### Teardown

To teardown your Openstack instance by running these following command.

```
sudo snap stop microstack
sudo snap remove --purge microstack
sudo snap remove --purge openstackclients
rm -rf ~/snap/microstack/
rm -rf ~/snap/openstackclients/
sudo reboot
```

NOTE: The first command will glitch out a bit and you will need to open a separate terminal to do the rest
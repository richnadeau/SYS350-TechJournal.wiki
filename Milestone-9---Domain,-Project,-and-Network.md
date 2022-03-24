# Milestone 9

### Summary

In this milestone, we first set up ip forwarding on our Microstack instance. Then we created a new Domain in our openstack, created an admin user in that domain, added a new project to that domain, added member and admin roles to that project for my domain admin user, and then created an ssh key pair for our future instances. Then in our project as our domain admin user, we got to create and configure a new network, router, and security group. Finally, we set up and start instances giving them floating IPs and adding them to security groups so that we could SSH into them. This whole process was relatively painless and was fun to do using command line. I am still not too familiar with the GUI and how that works as I am not a big fan of how it looks in comparison to VCenter/VSphere, so that is why I mostly stuck with command line in this milestone.

Although OpenStack is free, it definitely comes with some disadvantages when compared to its paid vSphere counterpart. I feel like personally, the GUI is kind of not as straight forward as vSphere/VCenter is which means a lot especially if you have people logging into your GUI environment everyday to do work in the environment they have permissions to. However, I can say that I am really liking how easy it is to use OpenStack CLI via Openstack client. The commands are pretty straight forward and I have not had any major issues running any of their commands yet. I think it will make it easier to write scripts for when compared to VCenter (pyvmomi anyways, PowerCLI scripting was not too bad).

### Enabling IP Forwarding

Use sysctl commands to enable ip forwarding on your Microstack instance

`sysctl -w net.ipv4.ip_forward=1`

Also, edit `/etc/sysctl.conf` to ensure the changes stick after a reboot. Just uncomment the line in the file that says `#sysctl -w net.ipv4.ip_forward=1` and that should fix it.

### Create New Domain with Admin User

Next we will create a new domain called "Nadeau" in our environment. The following command will help us do that

`openstack --insecure domain create --description "Nadeau's Domain" Nadeau`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-9/NewDomain.JPG?raw=true)

If you are running into 401 authentication errors, be sure to download the most up to date `admin-rc.sh` and running the `source ~/Downloads/admin-openrc.sh` command and putting in your admin credentials.

We will then want to create an admin user in this domain by running the following commands.

```
openstack --insecure user create --domain Nadeau --password <password> <admin user>
openstack --insecure role add --domain Nadeau --user-domain Nadeau --user <admin user> admin
```

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-9/NewAdminUser.JPG?raw=true)

Next, we will want to enable multi tenancy so that we can log into our newly created domain, "Nadeau". Run these following lines of commands/code to enable that.

```
sudo bash -c 'cat > /var/snap/microstack/common/etc/horizon/local_settings.d/_10_enable_multidomain_support.py' << EOF

OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True

EOF

sudo snap restart microstack.horizon-uwsgi
```

After microstack restarts, you should be able to login to the "Nadeau" domain when navigating to the login dashboard. Now we will create a new project in this domain called "SYS350". Use the following command to do so.

`openstack --insecure project create --domain Nadeau SYS350`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-9/NewProject.JPG?raw=true)

Next, we will want to give our domain admin account permissions to this project. Use the following commands to give the admin account member and admin roles to the "SYS350" project.

```
openstack --insecure role add --project SYS350 --project-domain Nadeau --user rich.nadeau-adm --user-domain Nadeau member
openstack --insecure role add --project SYS350 --project-domain Nadeau --user rich.nadeau-adm --user-domain Nadeau admin
```

### SSH Keypair

You should now be able to see your "SYS350" project when logging in as your domain admin account.

Now we will log in as our domain admin account and download a RC File for our "SYS350" project. We will use this to make changes to our project so change the source using `source ~/Downloads/SYS350-openrc.sh`.

We will now create a key pair for this project called "sys350" using the following command

`openstack --insecure keypair create --private-key ~/Downloads/sys350.pem --type ssh sys350`

![](https://github.com/richnadeau/SYS350-TechJournal/blob/main/Screenshots/Milestone-9/NewKeyPair.JPG?raw=true)

### Networking

Now we will create a new "sys350" network on openstack using the following command.

`openstack --insecure network create sys350`

![](https://user-images.githubusercontent.com/54722625/159590662-011b58c8-2614-4946-97b2-54b3adebad5b.png)

Next, we will want to assign a subnet called "sys350subnet" to this network using this following command. Subnet is 172.16.99.0/24.

`openstack --insecure subnet create --network sys350 --subnet-range 172.16.99.0/24 --allocation-pool start=172.16.99.101,end=172.16.99.200 --dns-nameserver 8.8.8.8 sys350subnet`

![](https://user-images.githubusercontent.com/54722625/159591267-2f1842f5-8da4-437d-8e5e-658e25bf3fd1.png)

Next we will need to ensure our network can get outbound traffic. Set up a router to do this with the following commands.

```
openstack --insecure router create sys350router
openstack --insecure router set --external-gateway external sys350router
openstack --insecure router add subnet sys350router sys350subnet
openstack --insecure floating ip create external
```

### Security Groups

Next, we will need to set up security groups to allow inbound SSH, ICMP, and RDP. You can set up the security group using the following commands.

```
openstack --insecure security group create sys350securitygroup
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress sys350securitygroup
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 3389:3389 --protocol tcp --ingress sys350securitygroup
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --protocol icmp --ingress sys350securitygroup
```

### Launching an Instance

Let's launch a cirros instance using the following command

`openstack --insecure server create --flavor m1.small --image cirros --network sys350 --key-name sys350 sys350-cirros`

![](https://user-images.githubusercontent.com/54722625/159803802-93802e31-21d6-4828-832b-6fca15663e01.png)


Now let's assign this instance a floating IP by issuing these commands.

```
IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')
openstack --insecure server add floating ip sys350-cirros $IP
```

Now we need to attach the security group we made to this instance. 

`openstack --insecure server add security group sys350-cirros sys350securitygroup`

Now we can connect to our instance using SSH with our "sys350" keypair.

`ssh cirros@10.20.20.170 -i ~/Downloads/sys350.pem`

![](https://user-images.githubusercontent.com/54722625/159812671-04873cfd-679f-4c30-bb58-332e2de005ad.png)

Next, let's do the same thing but with a bullseye image. First, download the image [here.](https://cloud.debian.org/images/cloud/bullseye/latest/debian-11-generic-amd64.qcow2) Then run the following command to upload this image to your "sys350" project.

`openstack --insecure image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/debian-11-generic-amd64.qcow2 --public bullseye`

![](https://user-images.githubusercontent.com/54722625/159813724-32768194-6803-48f5-9195-a23b64dd3fdf.png)

Then run the same commands we did for our cirros instance and it should be all set to go. Below is the list of commands I used to get a bullseye instance up and operational:

```
openstack --insecure server create --flavor m1.small --image bullseye --network sys350 --key-name sys350 bullseye
openstack --insecure server add floating ip bullseye $IP
openstack --insecure server add security group bullseye sys350securitygroup
```

You will now be able to SSH into the box using this command.

`ssh debian@10.20.20.170 -i ~/Downloads/sys350.pem`

If you get an error message, remove you "known hosts" file in the .ssh directory then try again. Since it shares the same floating IP as your Cirros instance, your box will think there is a MitM attack going on and reject connection.
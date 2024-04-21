## `Mgmt02-sparkle` Networking 

* Change **Network Adapter** to **LAN** 

## Set up `mgmt02-sparkle` as controller

Mgmt02-sparkle will be used as the controller in deploying ansible playbooks to the nodes. The nodes will be all systems with an exception for the Windows Workstations and the Firewall. 
 
## Create a Named sudo user

> Login to the ubuntu server as the default credentials 

```
sudo -i
adduser sparkle
usermod -aG sudo sparkle
```

## Change hostname 

* Change host name of controller to `mgmt02-sparkle` 
    * `vi /etc/hostname`
    * Preserve hostname in `vi /etc/cloud/cloud.cfg`
    * reboot

## Configure IP address via `netplan`

* `sudo vi /etc/netplan/00-installer-config.yaml`
* change the yaml config file to include 
    * change **dhcp4** status to **false** 
    * include **addresses** with IP address for the machine 
    * include **route** so the machine knows the default gateway
    * include **nameservers** so that the machine can search the domain

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/34ce3b87-7aaa-4630-a47a-64ea17dbc421)

> you will see two addresses under _nameservers_ because we have redundant ADDS, so if one DC  fails the other DC is still able to reach the machine. 

* `sudo netplan apply` 

## Check for Internet Connectivity

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/131ce4e4-87ae-40da-802c-8e88a36c5470)

## Make sure DNS is working

* `nslookup` of `mgmt02-sparkle` (host machine) to make sure the record is working 
* `nslookup` of `mgmt01-sparkle` to make sure machine can look up other hostnames

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/4c04c209-84e5-4234-9dd4-066336c53a7d)



![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/919a7785-c39d-471b-8a51-65ac28a9bf7b)



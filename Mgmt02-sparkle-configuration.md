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
    * 



* `sudo netplan apply` 
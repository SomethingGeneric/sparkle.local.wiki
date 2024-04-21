## Install Ansible 

* Install ansible on your controller (`mgmt2-sparkle` in this case) 
    * `sudo apt install ansible sshpass python3-paramiko`

## Set up Ansible Directory 

* Make directory `ansible/roles` 
    * `mkdir -p ansible/roles` 

## Create `/etc/sudoers.d/sys265` file 

Creating this file will allow the `sparkle` user on the controller to execute command without having to elevate to root user via `sudo` 

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/ae2793e2-3efd-4dc3-ab57-c150cfdd51dc)

## Create RSA Key pair on controller (mgmt2-sparkle)

* On the controller (`mgmt02-sparkle`) 
   * `ssh-keygen` 

## Copy keys to nodes 

* `ssh-copy-id sparkle-deployer@hostname` 
   * replace `hostname` with node name (you will copy them to every nodes) 
* do the command above for all the nodes 
   * `dc01-sparkle`
   * `dc02-glitter` (not working)
   * `mgmt01-sparkle` (not working)
   * `util-sparkle` 
   * `dhcp1-razzle` 
   * `dhcp2-dazzle`


## Ping Linux hosts


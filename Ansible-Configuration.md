## Install Ansible 

* Install ansible on your controller (`mgmt2-sparkle` in this case) 
    * `sudo apt install ansible sshpass python3-paramiko`

## Set up Ansible Directory 

* Make directory `ansible` 
    * `mkdir -p ansible` 

## Create host files

* Within the `ansible` directory make two hosts files, one for windows and one for linux. 
* Put all your VM's hostnames in their respective files

***

* `vi windows_hosts.txt` 
  
![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/2c9ca8ff-8afe-4099-b4c0-863765206a9f)

* `vi linux_hosts.txt` 

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/0490a54b-1794-4cdd-8955-cd6e5cfea5d8)


## Create `/etc/sudoers.d/sys265` file 

Creating this file will allow the `sparkle` user on the controller to execute command without having to elevate to root user via `sudo` 

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/ae2793e2-3efd-4dc3-ab57-c150cfdd51dc)

## Create RSA Key pair on controller (mgmt2-sparkle)

* On the controller (`mgmt02-sparkle`) 
   * `ssh-keygen` 

## Copy keys to linux nodes 

* `ssh-copy-id sparkle-deployer@hostname` 
   * replace `hostname` with node name (you will copy them to every nodes) 
* do the command above for all the nodes 
   * `util-sparkle` 
   * `dhcp1-razzle` 
   * `dhcp2-dazzle`
## Add commands for passwordless SSH login 

> Make sure you re-run these commands everytime you come back to your machine! 

````
eval $(ssh-agent)
ssh-add -t 14400
````

## Ping Linux hosts

* `ansible all -m ping -i linux_hosts.txt`

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/7d4b933b-83a5-4d10-8807-bd35add3d68e)

## Ping Windows Hosts

> OpenSSH will create SSH key on systems once it is install. This is why you don't need to copy the keys to the windows machine before you can ping them with anisble, all you have to do it have OpenSSH set up. 

* `ansible windows -i windows_hosts.txt -m win_ping -u sparkle-deployer@sparkle.local --ask-pass` 

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/3fef0bd1-76a3-421f-b44c-ab25cccae032)



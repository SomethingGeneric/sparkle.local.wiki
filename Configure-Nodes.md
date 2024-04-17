> For this part of the configuration I am going to make `deployer-sparkle` accounts on all the CentOS machines, and `deployer-sparkle` local users on all the windows machines. 

1. make a sparkle-deployer domain admin 
2. make sparkle-deployer accounts on linux machines 

***

## Linux Machines (`DHCP1`, `DHCP2`, and `Util`) 


## Windows Machines (`DC1`, `DC2` and `Mgmt01`) 

* Within Server manager, make a domain admin account `sparkle-deployer` 
   * AD Users and Computers 
   * Add to **Domain Admin** group

### Start Windows Update Service 

* Open the **Services** application as an administrator
* Go to Windows Update
* Change from **disabled** to **Automatic**




## Rename PC to `w02-sparkle`

* Control Panel 
* System and Security 
* System 
   * Change Computer name 

## Configure Static IP address

* Ethernet
  * Change ethernet options 
* Ethernet 0
  * Properties 
  * Ipv4

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/16e93492-8e37-46cf-818c-214fae360008)

## Join the `sparkle` domain

* System 
* Change Computer Name 
   * switch from `workgroup` to `domain`

### `whoami` 

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/4a11e05c-3742-437f-a3c2-8c5e58ba0ab4)


## Create local admin `sparkle-loc`

* Open `lusrmgr.msr`
   * Users 
   * New
* Add user to local administrator group 
   * User 
   * Member of 
   * Add 
   * W02-SPARKLE\ADMINISTRATORS 
* Verify with `net localgroup administrators` 


## Verify Connectivity 

### Google.com in browser

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/df7dd53a-3bbf-4536-9c4f-1fa149197966)

> (proves WAN routing)

### `ipconfig` and `tracert champlain.edu`

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/2cfc94ed-072d-4d6e-9724-4c878f408260)

> proof of static IP configuration and external connectivity
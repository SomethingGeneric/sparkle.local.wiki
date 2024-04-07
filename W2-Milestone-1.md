## Rename PC to `w02-sparkle`

* Control Panel 
* System and Security 
* System 
   * Change Computer name 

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

## Configure Static IP address

* Ethernet
  * Change ethernet options 
* Ethernet 0
  * Properties 
  * Ipv4

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/afe8abdd-b4ad-44af-bff2-4ee10fd7e949)


## Verify Connectivity 

### Google.com in browser

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/df7dd53a-3bbf-4536-9c4f-1fa149197966)

> (proves WAN routing)

### `ipconfig` and `tracert champlain.edu`

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/2cfc94ed-072d-4d6e-9724-4c878f408260)

> proof of static IP configuration and external connectivity
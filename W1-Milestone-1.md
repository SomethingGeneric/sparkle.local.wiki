## Rename PC to `w01-sparkle`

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
   * W01-SPARKLE\ADMINISTRATORS 
* Verify with `net localgroup administrators` 

## Configure Static IP address

* Ethernet
  * Change ethernet options 
* Ethernet 0
  * Properties 
  * Ipv4

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/671502e1-5339-471c-be2d-01923140988d)

## Configure PfSense

You only need to do this once on ONE workstation, when you configure your other workstation you do not need to do this step. 

* Set hostname to `fw01-sparkle` 
* set admin password 

### pfSense Web GUI in browser

![image](https://github.com/SomethingGeneric/sparkle.local/assets/12242178/b4b9f129-f1a9-402d-87bc-5cc414bc7d5a)

> (proves LAN routing)

## Verify Connectivity 

### Google.com in browser

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/a10a2f53-eff0-40bd-b998-e582816dc6a0)

> (proves WAN routing)

### `ipconfig` and `tracert champlain.edu`

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/0cf4adb8-7e08-4f12-9020-1bdfab78cfd0)

> proof of static IP configuration and external connectivity
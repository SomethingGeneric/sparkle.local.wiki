## Rename PC to `w1-sparkle`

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
   * W1-SPARKLE\ADMINISTRATORS 
* Verify with `net localgroup administrators` 

## pfSense Web GUI in browser
(proves LAN routing)
![image](https://github.com/SomethingGeneric/sparkle.local/assets/12242178/b4b9f129-f1a9-402d-87bc-5cc414bc7d5a)

## Google.com in browser
(proves WAN routing)
![image](https://github.com/SomethingGeneric/sparkle.local/assets/12242178/8fce6aba-91dc-4748-a0fe-31773193fae3)

## `ipconfig` and `tracert champlain.edu`
![image](https://github.com/SomethingGeneric/sparkle.local/assets/12242178/076c5af3-d10a-4240-bd71-fbd6f445bf31)

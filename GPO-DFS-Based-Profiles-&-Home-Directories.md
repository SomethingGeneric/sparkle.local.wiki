## Configure DFS Share Settings
* For this task, I decided to make use of Windows `Roaming User Profiles` which can enable users to keep their user profiles and home directories stored on a central server rather than creating a new local user profile every time they log into a new system on our domain.
* In order to allow users logging into either W01 and W02 to store Roaming User Profiles on the DFS share (sparkle-share), we must first create the necessary share folder locations and configure the DFS share settings to allow access to said Domain Users.

***
### This task involves:
  * Navigating to `Server Manager` > `File and Storage Services > Shares` > and `Configuring the Properties` of our new `sparkle-share`.
  * Customizing the `User Permissions` to allow `Full Control` for Domain Admins and `Modify` access for Domain Users.
  * Modifying the `DFS Share Permissions` to allow `Full Control` for the Domain Users Group.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/0152053d-f5eb-403b-a05b-edead7dd3fa3)\
![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/62fdde14-7694-448b-8132-3933a9f21e62)

### Modifying sharing permissions for our User Profile and Home Directory folders
* In order to allow our Roaming Users access to their User Profiles and Home Directories, I next navigated to the DFS File Share Location `(\\sparkle.local\sparkle-share)` and created two new folder locations `User-Profiles` and `Home-Directories` respectively.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/08890a8f-a01f-4f97-9022-45adf9e3f655)

For each folder, I modified the Advanced Security Properties to Disable Inheritance, allow `Full Control` for Domain Admins, and apply `Special` permissions for Domain Users (applies select permissions for Domain Users as shown below).

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/9a0c75fb-e042-4f6f-954f-0f8a0e28c209)\
![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/e5a68e52-38f3-47dd-a690-410b14386842)

## Configuring Roaming User Profiles and Home Directories via GPO
Next I configured a new GPO to configure users logging into

(screenshot showing me creating a new GPO and applying the GPO to Domain Users and both W01 and W02)





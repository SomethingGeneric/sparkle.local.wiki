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
Next I configured a new GPO to configure users logging into either `W01` or `W02` use `Roaming User Profiles` and to store their User Profiles and Home Directories onto the DFS share. To do this, I opened `Group Policy Management` and created a new GPO “DFS User Profiles and Shares” under the “Sparkle GPO” > “Computers” OU in Group Policy Management. After creating the new OU, I then specified the Security Filtering such that the GPO would only apply to “W1” and “W2”.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/ae43ec8d-554d-4a9a-8fd6-b101c28cb909)
> ^^ Screenshot showing me creating a new GPO and applying the GPO to Domain Users and both W01 and W02

From here, I then edited the new "DFS User Profiles and Home Directories" GPO so that the Workstations would use Roaming Profiles for users who log onto the system. These settings can be found under `Computer Configuration` > `Administrative Templates` > `System` > `User Profiles`. 

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/7d375d48-4888-4e81-972e-16b14e312d42)

* To ensure that Roaming Profiles can be loaded onto each workstation, I `disabled` the `Only allow local user profiles` setting.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/b1411128-f795-46c8-a599-317a885bd3df)

* To set the location of the Roaming User Profiles, I `enabled` the setting for `Set roaming profile path for all users logging onto this computer` and specified the Roaming Profiles to be stored at `\\sparkle.local\sparkle-share\User-Profiles\%USERNAME%` ("%USERNAME%" is used to indicate any user who logs into W01 or W02).

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/c8cd7a30-4e60-499b-af54-33041aafa17b)

* To set the location of the User Home Folder, I `enabled` the setting for `Set user home folder` and specified its location to be `\\sparkle.local\sparkle-share\Home-Directories` (mounted to the S: Drive).

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/199d89d1-1637-4240-8a40-af2b953501d2)

## Applying and Testing the New DFS User Profile GPO

After applying the new DFS User Profile GPO, I then ran a `gpupdate /force` command on both `W01` and `W02` to apply the new Group Policy and then restarted each system to ensure that the GPO is also applied to each system. 
* To verify that we are now using Roaming User profiles, I opened `Control Panel` on either Workstation machine and navigated to `System and Security` > `System` > `Advanced System Settings` > `Advanced` > Selected `Settings` under `User Profiles` > and verified that new users are now using `Roaming` User Profiles.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/847353af-f097-4e84-bc24-b2ffafd39ee2)

* To verify that the new User Home Folder has been moved/configured, I opened `File Explorer` on a Workstation machine, selected `This PC` and verified that the current user is able to access to their home folder (which should be a mounted network share mounted as the S:\ Drive)

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/9ee11c3f-2253-4885-8e6e-1ebeae1c88bb)

## DC01 Setup
On DC01 I first used `sconfig` to set the server's static IP.
* Once logged into DC01, I ran the `sconfig` command and typed "8" to configure the server's Network Settings
* I then typed "1" to select the index number of the server's only network adapter
* From here, I then proceeded to configure the necessary IP settings for DC01 and then typed "4" to exit to the main menu.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/53575bcc-d05a-47b4-8eed-ad9539a49e0f)

> ^^ Screenshot of the IP settings used for DC01-Sparkle.

Additionally, I also used `sconfig` to change the system hostname to `dc01-sparkle`.
* Within the `sconfig` menu, I typed "2" to configure the Computer Name for DC01
* After entering a new hostname for DC01, I then pressed "enter" to set the new change.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/13291b1c-97f2-4dc4-9c11-403ed13387c4)

> ^^ Screenshot of the `hostname` command being run on DC01 to show that the new hostname was successfully configured.

Following a system reboot to apply the new hostname, I also used the following commands within a PowerShell terminal to install the ADDS role onto DC01 and promote it to the domain controller of `sparkle.local`.
* `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` (Used to install the ADDS role onto DC01)
* `Install-ADDSForest -DomainName <Domain_Name_Here>` (Used to configure/promote DC01 as a domain controller following the install of the ADDS role)

## Mgmt01 Setup
In order to more easily manage DC01 and DC02, I decided to setup Mgmt01, which uses a desktop version of Windows Server 2019 (Useful as this allows me to use RSAT to manage both DC01 and DC02, which are both running Windows Core).

From here I configured IP/networking for Mgmt01 and made sure that the DNS was setup to join the domain.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/b24b9fa4-ff8e-4dc7-ba8c-17dfb8ac6dc5)

> ^^Screenshot of Mgmt01 networking, showing DNS pointing to DC01)

Additionally, I used `Server Manager` on `Mgmt01` to rename the system to `Mgmt01-sparkle`. To do this, I used the following steps:
* I opened `Server Manager` on `Mgmt01` 
* Navigated to the `local server` tab
* Selected `Computer Name`
* Selected `Change` and renamed `Mgmt01` to `mgmt01-sparkle`
* Lastly, I clicked "OK" and rebooted the system to apply the new hostname

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/0bbdfe93-29ac-436e-bd86-892b542b4a75)

> ^^ Screenshot of me using the "hostname" command on Mgmt01 to verify that the new hostname was configured.

In order to join Mgmt01 to the `sparkle.local` domain, I used Server Manager again to navigate to Mgmt01's "System Properties" which allowed me to join the system to the local domain. This task was completed using the following steps:
* I opened `Server Manager` on `Mgmt01` 
* Navigated to the `local server` tab
* Select `Domain`
* Selected `Change` and specified `Mgmt01` to be a member of the `sparkle.local` domain
* I clicked "OK" and inputted the credentials of my domain admin user to join the domain
* Lastly, I rebooted the system to finalize the domain join process

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/9f3fbaf6-e5b9-4918-b8d0-fb2c8437dd13)

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/5f14f410-57f8-427e-8287-e6ece142fbea)

> ^^ Screenshots of me successfully configuring and adding Mgmt01 to the `sparkle.local` domain.

### Installing Roles and Features:
On Mgmt01, I used Server Manager to add new roles and features to the local system to help assist with the remote management of DC01 and DC02

Roles and Features that were installed, Include:
* RSAT Tools
  * ADDS Management
  * DNS Management
* Group Policy (allows Mgmt01 to edit Group policies for the Domain)

## DC02 Setup
Similar to the setup of DC02, I used `sconfig` command to set the server's static IP.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/574076c1-0291-4a16-829d-e5243f35a90a)

> ^^ Screenshot of `sconfig` being used to set the Static IP for DC02
 
From here, I used `sconfig` to change the system hostname to `dc02-glitter`. (A reboot was needed to apply the changes.)

Following the reboot, I then configured DC02 to join the `sparkle.local` domain by using `sconfig` to change the system's Domain/Workgroup Membership. Here I was able to specify DC02 to join the `sparkle.local` domain and used the credentials of a Domain Admin account to finalize the Domain Join task (DC02 was rebooted again to apply the new changes).

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/b51061ce-20ba-46bc-97a6-32908c6b3b04)

> ^^ Screenshot of `sconfig` being used to show that DC02 was successfully joined to the `sparkle.local` domain.


Lastly on Mgmt01, I used RSAT and Server Manager to install the ADDS role onto DC02. After the install, I then proceeded to configure and promote DC02 as a new secondary domain controller on `sparkle.local`.

### DNS Setup

In order to manage the DNS servers on both DC01 and DC02 using Mgmt01, I first needed to...
On Mgmt01, opened `Server Manager` <--! make this a list -->




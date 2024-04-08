## DC01 Setup
On DC01 I first used `sconfig` to set the server's static IP. (explain steps) 

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/53575bcc-d05a-47b4-8eed-ad9539a49e0f)

Additionally, I also used `sconfig` to change the system hostname to `dc01-sparkle`. (explain again)

(Screenshot)

Following a system reboot to apply the new hostname, I also used the following commands within a PowerShell terminal to install the ADDS role onto DC01 and promote it to the domain controller of `sparkle.local`.
* `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` (Used to install the ADDS role onto DC01)
* `Install-ADDSForest -DomainName <Domain_Name_Here>` (Used to configure/promote DC01 as a domain controller following the install of the ADDS role)
(Screenshots)

## Mgmt01 Setup
In order to more easily manage DC01 and DC02, I decided to setup Mgmt01, which uses a desktop version of Windows Server 2019 (Useful as this allows me to use RSAT to manage both DC01 and DC02, which are both running Windows Core).

From here I configured networking for this system and made sure that the DNS was setup to join the domain.
(Screenshot of Mgmt01 networking, showing DNS pointing to DC01)

Additionally, I renamed the system to `Mgmt01-sparkle` (explain steps here)

(also explain process for joining a system to the domain + cool screenshots)

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/9f3fbaf6-e5b9-4918-b8d0-fb2c8437dd13)

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/5f14f410-57f8-427e-8287-e6ece142fbea)


### Installing Roles and Features:
On Mgmt01, I used Server Manager to add new roles and features to the local system to help assist with the remote management of DC01 and DC02

Roles and Features that were installed, Include:
* RSAT Tools
  * ADDS Management
  * DNS Management
* Group Policy (allows Mgmt01 to edit Group policies for the Domain)

## DC02 Setup
On DC01 I first used `sconfig` to set the server's static IP. (explain steps) 

Additionally, I also used `sconfig` to change the system hostname to `dc01-sparkle`. (explain again)

Lastly on Mgmt01, I used RSAT and Server Manager to install the ADDS role onto DC02. After the install, I then proceeded to configure and promote DC02 as a new secondary domain controller on `sparkle.local`.

### DNS Setup




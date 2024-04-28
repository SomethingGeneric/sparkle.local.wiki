## Configuring the Remote Desktop GPO for W01 and W02

> Prerequisite: Make sure that you configured the necessary OUs in ADUC so that we can apply our GPO settings to the following systems (**place all computers into the OU we want to manage, ex. W1 + W2 is placed in an OU named "Computers") 

* In order to configure Remote Desktop on W01 and W02, we will first have to go to Server Manager > Tools > and select Group Policy Management. 
* In Group Policy Management, I then created a new GPO called "WKS Remote Desktop" under the "Computers GPO", which contained the Workstation Computers I wanted the GPO to apply. 
* From here, I configured the security filtering to apply to the necessary groups, users, and computers.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/5f30e2f4-9fbc-4568-a795-68a5bd840e62)
> ^^ Screenshot of Group Policy Management being used to show the new Remote Desktop GPO created under the Computer OU

### Enabling Users to Connect Remotely Using RDP

One GPO setting that I configured in order to get RDP to work between W01 and W02 was to `Enable` the setting `Allow users to connect remotely by using Remote Desktop Services`. This enables users to remotely connect to workstations that are defined in the GPO. When editing the GPO, this setting can be found under `Computer Configuration` > `Policies` > `Administrative Templates` > `Windows Components` > `Remote Desktop Services` > `Remote Desktop Session Host` > `Connections`.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/be43cfdd-b146-4887-8d74-6c3945c1aa87)\
![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/35492307-d93d-4736-b079-028befc1d18c)
> ^^ Screenshots of me enabling "Allow users to connect remotely using Remote Desktop Services".

### Configuring Groups that can Login using RDP
Here I configured the AD groups that are allowed to login using RDP. To do this, I `Enable` the setting `Allow log on through Remote Desktop Services` and specified the sparkle.local `Domain Users` group to use RDP to log into W01 and W02. This setting can be found under `Computer Configuration` > `Policies` > `Windows Settings` > `Security Settings` > `Local Policies` > `User Rights Assignment`. 

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/04475e5f-fbfa-4876-8e1a-e39b70b19ae1)\
![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/dacdd666-dbde-498f-9605-5091f91fb969)
> ^^ Screenshots of me enabling the setting "Allow log on through Remote Desktop Services" for the Sparkle.local "Domain Users" group.

### Configuring GPO Firewall Rules to allow RDP on WKS Systems
Next, I configured and added three new inbound firewall rules for W01 and W02 via the GPO settings to allow Ping (ICMPv4) and both TCP/UDP ports 3389. Opening TCP/UDP Ports 3389 is necessary as this is the port that RDP uses to connect to each system. This setting can be found under `Computer Configuration` > `Policies` > `Windows Settings` > `Security Settings` > `Windows Defender Firewall with Advanced Security` > `Inbound Rules`.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/741df842-05c5-431f-84bb-7a6d089bc2e6)
> ^^ Screenshots of me using the GPO settings to add three new firewall rules for W01 and W02 to allow RDP connections on each system.


Additionally, I modified the properties for both the RDP (TCP + UDP) rules to `Allow the connection if it is secure`, `Only allow connections only from the W01 and W02 computers`, and lastly `Only allow connections from users in the AD Domain Users group`.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/0e77a8a1-1ad7-436e-8a69-8a601e12ccac)\
![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/7399a5c4-6b91-4b72-ace7-9f4c1711ac58)\
![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/02682f6b-b79f-432d-8211-cd15b33bdd20)
> ^^ Screenshots me configuring additional settings for each RDP firewall rules to restrict user and computer access to RDP. 

### Adding Domain Users to Local WKS Remote Desktop Users Group
Lastly, I configured the `Restricted Groups` GPO settings to add the Sparkle.local `Domain Users` Group to the local `Remote Desktop Users` Group on W01 and W02. This is especially important as this essentially configures who is allowed to RDP into each workstation system (in this case, were allowing Domain Users to use RDP to login between W01 and W02). Additionally, this settings can be found under `Computer Configuration` > `Policies` > `Windows Settings` > `Security Settings` > `Restricted Groups`.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/807725d4-0922-4a59-b33e-389538c8c26c)\
![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/f9959dde-a5bd-433c-963b-d1725bd0beb6)
> ^^ Screenshots of me using the Group Policy Management Editor on Mgmt01 to add the "Domain Users Group" to the local "Remote Desktop Users" group on W01 and W02 via GPO.

## Testing/Verifying RDP Connection Between W01 + W02
In order to test RDP between W01 and W02, I logged into W01 as the `sparkle-adm` user who is a member of the `Domain Users` group. From here, I opened 
Remote Desktop Connection and entered the information to connect to W02.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/fa74ad3e-1636-4fc1-ae99-8f04a3b8532b)
> ^^ Screenshot of me using Remote Desktop Connection to connect to W02 via RDP

After clicking on `Connect`, I was then able to successfully connect to W02 using RDP.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/d1a0e67c-a2b3-4de6-bdd2-b7beebf2374e)
> ^^ Screenshots of me successfully Remoting into W02 from W01 using RDP)




## Configuring the Remote Desktop GPO for W01 and W02

> Prerequisite: Make sure that you configured the necessary OUs in ADUC so that we can apply our GPO settings to the following systems (**place all computers into the OU we want to manage, ex. W1 + W2 is placed in an OU named "Computers") 

* In order to configure Remote Desktop on W01 and W02, we will first have to go to Server Manager > Tools > and select Group Policy Management. 
* In Group Policy Management, I then created a new GPO called "WKS Remote Desktop" under the "Computers GPO", which contained the Workstation Computers I wanted the GPO to apply. 
* From here, I configured the security filtering to apply to the necessary groups, users, and computers.

(Screenshot of Group Policy Management being used to show the new Remote Desktop GPO created under the Computer OU)


### Enabling Users to Connect Remotely Using RDP
(explain config process here)

(Screenshots)

### Configuring Groups that can Login using RDP
(explain config process here)

(Screenshots)


### Configuring GPO Firewall Rules to allow RDP on WKS Systems
(explain config process here)

(Screenshots)

### Adding Domain Users to Local WKS Remote Desktop Users Group
(explain config process here)

(Screenshots)

**This is especially important as this essentially configures who is allowed to RDP into each workstation system.

## Testing/Verifying RDP Connection Between W01 + W02
In order to test RDP between W01 and W02, I logged into W01 as the `sparkle-adm` user who is a member of the `Domain Users` group. From here, I opened 
Remote Desktop Connection and entered the information to connect to W02.

(Screenshot of me using Remote Desktop Connection to connect to W02 via RDP)


After clicking on `Connect`, I was then able to successfully connect to W02 using RDP.

(Screenshot of me successfully Remoting into W02 from W01 using RDP)

Sus



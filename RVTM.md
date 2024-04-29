
## [[Milestone 1]] ✨
| Requirement| Description | Test | 
| -------- | --------------- | ------------ | 
| Routing Works | `mgmt01-sparkle`, `fw01-sparkle`, `wk01-sparkle`, and `wk02-sparkle` are able to communicate via ICMP. `fw01-sparkle` is configured via web interface on a workstation. Workstations and `mgmt01-sparkle` are able to access WAN and LAN routing. | [1](https://drive.google.com/file/d/1X73yFXfMlDY5kVxrW-HQJQdApCPTxk9F/view?usp=sharing)
| Domain Users are Created| Domain users are created on DC machines via `mgmt01-sparkle`| [2](https://drive.google.com/file/d/1OnfSBxv5aCLbfHqjwoHPYf7aqOBLhu7x/view?usp=sharing)
| W1 and W2 are domain joined | Workstations are connected to the `sparkle.local` domain | [3](https://drive.google.com/file/d/1zwMXj11RmofoyHdSRbXQ3MILR-o8N5iE/view?usp=sharing)
| Redundant ADDS | User should be able to turn off either DC1 or DC2 and still be able to manage AD via workstations or `mgmt01-sparkle` | [4](https://drive.google.com/file/d/1OnfSBxv5aCLbfHqjwoHPYf7aqOBLhu7x/view?usp=sharing)

## [[Milestone 2]] ✨

| Requirement| Description | Test | 
| -------- | --------------- | ----- | 
| Redundant Linux DHCP works| `dhcp1-razzle` and `dhcp2-dazzle` can both provision IP addresses to client machines (workstations) even if one is down. | [1](https://drive.google.com/file/d/1M5NIp-ZImGWIOmKkqCt7QUjnKkfLQHz4/view?usp=sharing)
| Ansible Controller and nodes are configured| `mgmt02-sparkle` is configured as the Ansible Controller with the username, `sparkle-deployer`. Machines: `util-sparkle`, `dc01-sparkle`, `dc02-glitter`, `mgmt01-sparkle`, `dhcp1-razzle`, and `dhcp2-dazzle` are configured as ansible nodes with the username `sparkle-deployer`. | [2](https://drive.google.com/file/d/182qF4PI0hrwRh1okzJVBGB2yWn23amhK/view?usp=sharing) 
| Util is domain joined | `util-sparkle` is configured and is domain joined. | [3](https://drive.google.com/file/d/1kqWFp-HTDhLX4z0LLSUTrpAEHW-_L8z_/view?usp=sharing)
| MGMT02 configured | `mgmt02-sparkle` is configured with hostname, IP address, DNS records and has WAN and LAN connectivity. | [4](https://github.com/SomethingGeneric/sparkle.local/wiki/Mgmt02-sparkle-configuration)

## [[Final]] ✨

| Requirement| Description | Test | 
| -------- | --------------- | ----- | 
| Docker service | `docker` machine is configured and a service is deployed via docker. | [1](https://drive.google.com/file/d/1ueEuNU8lGkftxUQgy3PacxK2N6eZmS_8/view?usp=sharing)
| DFS based profiles | `DFS1` and `DFS2` are configured and Domain Group Policy is created that moves `w1` and `w2` user profiles and home directories to a DFS share. | [2](https://drive.google.com/file/d/1zCrpl9blXSSw_rk8m2QcRUys7PYDXDn9/view?usp=sharing)
| Ansible Services | **3.** Use Ansible to install an apt-package for `docker` <br> **4.** Use Ansible to install a yum package on `Util`. | [3](https://drive.google.com/file/d/1SNzRAVi7QtKgjlaa8lH5tHJXUX8thJgo/view?usp=sharing), [4](https://drive.google.com/file/d/1QIg6H3-nkvkDVqcHv3C3w74dMYWM2b-y/view?usp=sharing)  
| Ansible Users | **5.** Use Ansible to add a new Linux local user <br> **6.** Use Ansible to add a new Windows domain user| [5](https://drive.google.com/file/d/1BZDfKDZcXzSfZmaOId5NkbLE6WI3RsI2/view?usp=sharing), [6](https://drive.google.com/file/d/1DUuMsV8O9J8dW1PWLU-ywvZfUPlwR-oj/view?usp=sharing)
| Group Policy | **7.** AD security group is created called `linux-admins`. Members of this group should be able to sudo to root on one of the Linux systems. <br> **8.** Domain Group Policy is created that allows `w1` and `w2` to remote desktop between one another <br> **9.** Domain Group Policy that applies corporate wallpaper to `w1`, `w2` and `mgmt1`. | [7](https://drive.google.com/file/d/1sF6aI2vFjw91frFoFeCRH2s2cpUHmuOi/view?usp=sharing), [8](https://drive.google.com/file/d/1c6X92x6rVDrEg4Aoo8vAAcojjTrJv9Ru/view?usp=sharing), [9](https://drive.google.com/file/d/1lX6npJMo0ZnpIYwYwigQEGJfP06G2TAI/view?usp=sharing)




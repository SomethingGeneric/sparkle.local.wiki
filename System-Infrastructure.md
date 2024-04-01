System Description Notes
FW1 PFSense Firewall between
SYS265-WAN and
GROUP-LAN

● WAN on 10.0.17.X
● LAN on 172.16.1.2
● WAN Assignments
Docker Ubuntu ● 172.16.1.5
● Docker
● Dockerized CMS
DHCP1, DHCP2 CentOS 7 ● 172.16.1.10,11
● Redundant DHCP
● Controlled by Ansible via SSH/RSA
Keys

DC1,DC2 Server 2019 Core ● Redundant ADDS and DNS

Services
● 172.16.1.12,13
MGMT1 Server 2019 GUI ● 172.16.1.14
W1,W2 Windows 10 ● DHCP Client/Domain Joined

.100-.150

MGMT2 Ubuntu ● Ansible/Network Management
● Pick a free IP outside of the DHCP
scope

DFS1, DFS2 Server 2019 Core ● Distributed File System that Stores

Domain User Profiles & Desktop

Util CentOS 7 ● Domain Joined
● 172.16.1.15
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-c5f690b5-7fff-52d6-0c55-dd4b34d462f4"><div dir="ltr" style="margin-left:0pt;" align="left">
System | Description | Notes
-- | -- | --
FW1 | PFSense Firewall between SYS265-WAN and GROUP-LAN | WAN on 10.0.17.XLAN on 172.16.1.2WAN Assignments
Docker | Ubuntu | 172.16.1.5DockerDockerized CMS
DHCP1, DHCP2 | CentOS 7 | 172.16.1.10,11Redundant DHCPControlled by Ansible via SSH/RSA Keys
DC1,DC2 | Server 2019 Core | Redundant ADDS and DNS Services172.16.1.12,13
MGMT1 | Server 2019 GUI | 172.16.1.14
W1,W2 | Windows 10 | DHCP Client/Domain Joined .100-.150
MGMT2 | Ubuntu | Ansible/Network ManagementPick a free IP outside of the DHCP scope
DFS1, DFS2 | Server 2019 Core | Distributed File System that Stores Domain User Profiles & Desktop
Util | CentOS 7 | Domain Joined172.16.1.15

</div><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;"><span style="font-size:20pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Requirements</span></h1></b><!--EndFragment-->
</body>
</html>
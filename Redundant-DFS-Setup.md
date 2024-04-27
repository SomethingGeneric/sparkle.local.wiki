## Configuring DFS/DFS Management Roles and Features

> Prerequisite: Configure at least 2 domain joined systems with Windows Server 2019 as well as a System with Windows Server Manager to more easily setup both DFS Servers.

On Mgmt01 use Server Manager to add/install the `File Server`, `DFS Namespaces`, and `DFS Replication` roles for both DFS01 and DFS02. This can be found under `Server Roles` > `File and Storage Services` > and `File and iSCSI Services`.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/4a397aab-682b-4952-9529-ac0f72df6884)

On Mgmt01, use Server Manager again to add the following features to allow for the configuration and management of the DFS Servers:
* Open `Server Manager` > `Manage `> `Add Roles and Features` > Select `Mgmt01`
* In the `Add Roles and Features Wizard`: Go to `Features` > Select `Role Administration Tools` > Install `File Services Tools` > Under File Services Tools, install `DFS Management Tools`.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/f4f5ca25-0793-4fd1-9ab6-5876dea169d8)


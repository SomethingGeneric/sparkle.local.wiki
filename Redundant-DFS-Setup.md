## Configuring DFS/DFS Management Roles and Features

> Prerequisite: Configure at least 2 domain joined systems with Windows Server 2019 as well as a System with Windows Server Manager to more easily setup both DFS Servers.

On Mgmt01 use Server Manager to add/install the `File Server`, `DFS Namespaces`, and `DFS Replication` roles for both DFS01 and DFS02. This can be found under `Server Roles` > `File and Storage Services` > and `File and iSCSI Services`.

> Figure 1: VV\
![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/4a397aab-682b-4952-9529-ac0f72df6884)

On Mgmt01, use Server Manager again to add the following features to allow for the configuration and management of the DFS Servers:
* Open `Server Manager` > `Manage `> `Add Roles and Features` > Select `Mgmt01`
* In the `Add Roles and Features Wizard`: Go to `Features` > Select `Role Administration Tools` > Install `File Services Tools` > Under File Services Tools, install `DFS Management Tools`.

> Figure 2: VV\
![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/f4f5ca25-0793-4fd1-9ab6-5876dea169d8)


## Configuring a New Domain DFS Namespace

After installing the necessary DFS roles and features, we can now use Mgmt01 to configure a new DFS namespace for Sparkle.local. 
* To do this, open `Server Manager` > `Tools` > and select `DFS Management` to open the DFS Management menu.
* From here, we can select `Namespaces` and click-on `New Namespace...` to open the `New Namespace Wizard`

> Figure 3: VV\
![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/3799d707-ea69-4208-9305-f353a3ef31ca)


Within the New Namespace Wizard, we can now configure the necessary settings to create our new DFS share. Configure the settings as follows:
* Select a server to host the new namespace (ex. DFS01) > Enter a name for the new namespace share as shown in `Figure 4` (ex. "sparkle-share") > Edit the share settings as shown in `Figure 5` > Select `Domain-based namespace` > Lastly, click on `Create` to create the new DFS Network Share (`Figure 6` shows the new namespace share was successfully created).

> Figure 4: VV\
![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/beda82da-39ab-4eac-93b1-a2e33f82ad47)

> Figure 5: VV\
![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/0a7eb73d-fe3e-4eb3-a18a-e6ae3d6b80d5)

> Figure 6: VV\
![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/78f1f70e-2e6f-4042-81dd-7a1fb550c5a3)


## Configuring DFS Replication
After creating our root DFS network share, we can now configure the redundancy of our DFS Servers by setting up DFS Replication on both our DFS1 and DFS2 servers. To do this, go to `DFS Management` and


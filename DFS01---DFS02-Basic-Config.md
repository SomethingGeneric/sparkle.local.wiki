## DFS01 Setup

### Rename PC to `dfs01-shimmer`
* Run `sconfig` > Select `Computer Name` > Input computer name (e.g. dfs01-shimmer) > Lastly, exit to the Main Menu and Reboot.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/a85b7430-57c7-4b36-9870-54ad8118f0a5)

> ^^Screenshot of `sconfig` being used the hostname successfully configured for `dfs01-shimmer`.

### Configure Static IP
* Run `sconfig` > Select `Network Settings` > Select Network Adapter > Configure IP information > Lastly, exit to Main Menu and the new Static IP should now be set.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/e51a1f35-c63a-4ddd-aec4-fd7ce64b8fe9)


> ^^Screenshot of `sconfig` being used to show the IP settings for `dfs01-shimmer`.

### Joining `dfs01-shimmer` to the domain
* Run `sconfig` > Select `Domain/Workgroup` > Specify the domain name (e.g. `sparkle.local`) > Use a domain admin credential to join the system to the domain > Lastly, we can reboot the system to apply the new changes and join the system to the domain.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/e8474bf6-9051-4398-8b79-d85c7d9f5e93)

> ^^Screenshot of `sconfig` being used to show `dfs01-shimmer` successfully joined to the `sparkle.local` domain.

## DFS02 Setup
The setup for `DFS02` will be similar to the configuration for `DFS01`. The only differences are that `DFS02` will use a hostname of `dfs02-shine` and will also use a separate Static IP address for its network adapter.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/96748199-8fff-49de-ad45-6415d0a9d018)

> ^^Screenshot of `sconfig` being used the hostname successfully configured for `dfs02-shine`.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/75984043-f1c1-4138-8b50-cf9260af9cab)

> ^^Screenshot of `sconfig` being used to show the IP settings for `dfs02-shine`.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/030a8beb-60c3-43d4-ad1e-de3bc1852d99)

> ^^Screenshot of `sconfig` being used to show `dfs02-shine` successfully joined to the `sparkle.local` domain.

## Adding DFS01 and DFS02 to the list of managed servers on Mgmt01
* On `Mgmt01`, Open `Server Manager` > Select `Manage` > `Add Servers` > `Find Now` > Add both `DFS01` and `DFS02` to be managed by Mgmt01 > Click `OK` to apply changes.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/f8802fd3-b90c-4ac6-b6e5-8e287d871d29)

> ^^Screenshot of `Server Manager` being used to successfully add both `dfs01-shimmer` and `dfs02-shine` to `Mgmt01`'s Server Management Panel.


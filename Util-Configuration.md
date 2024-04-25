## Rename PC to `util-sparkle`
* Log into system
* Run the `nmtui` command
* Select `change hostname`
* Input new hostname and exit `nmtui` menu
  > Note: System hostname will be changed after a sign-out/login

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/e7c6a8ec-83f1-4bde-8fdb-51e017f5be77)

> ^^ Screenshot of the `nmtui` command being used to change the system hostname.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/b955e749-0b32-475b-8ead-b372b07a78bf)

> ^^ Screenshot of the system hostname successfully changed to `util-sparkle`.

## Configure Static IP Address
* Connect Util's ethernet adapter to the sparkle.local LAN (vSphere)
* On Util, Run the `nmtui` command
* "Edit a connection"
* Edit the available "ens192" network adapter
* Configure necessary IP information
* Save/Exit the `nmtui` program
> Additional Troubleshooting: Run `systemctl restart network` to restart the system's network service if necessary

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/28add99a-b506-4218-b047-822a4f94345a)

> ^^ Screenshot of the `nmtui` command being used to change the system IP configuration.

## Test/Verify Network Connectivity
To test the network connectivity of the `util-sparkle` system, I ran a ping to Fw01-sparkle, google.com, and google DNS (8.8.8.8) to verify that DNS was working as well as working connectivity to the internet. (**Note, I also added a new DNS A and PTR record for Util-sparkle on DC01 to ensure that the system's name could be resolved by other system within the domain)

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/b7bf9c16-0a6d-41bc-ba27-c228aefbe9d8)

> Successful pings from Util-sparkle to Fw01-sparkle, google.com, and google DNS (8.8.8.8).

## Creating a Priv Local Admin
Using a privileged `sudo/wheel` user (i.e "root") I used the following commands to create a new `sparkle-loc` Priv User on `util`, change their password, and add them to the `wheel` group.
* `sudo useradd <new_username_here>`
* `passwd <new_username_here>`
* `usermod -aG wheel <new_username_here>`

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/25220cff-f382-4c90-aaa4-c4c81a0b09ad)

> Screenshot of the new `sparkle-loc` user as well as the user successfully elevating to root.

## Joining the `sparkle.local` domain
For this task, I installed and used the `realmd` command to join `util-sparkle` to the `sparkle.local` domain. The following commands were used to complete this:
* `sudo yum update` (updates the system's software packages)
* `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`(installs realmd)
* `realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local` (uses realmd to join the system to the domain)

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/88867990-c0d0-4e8c-a24a-270081e5d98d)

> Screenshot of a successful login to the `sparkle.local` domain on `util-sparkle` using the `mike-adm` domain user account. 

## Deploying Forgejo via Ansible

The `util-sparkle` machine already had the `sparkle-deployer` account added, with SSH key, so Ansible playbooks run on the machine.

The playbook we've written for Forgejo which you can find [here](https://github.com/SomethingGeneric/sparkle.local/blob/main/ansible/forgejo.yml) took an awful lot of debugging, but it should:tm: now work flawlessly on any CentOS machine. (Maybe other EL* but we can't promise that.)

Forgejo web UI on port 3000:

![image](https://github.com/SomethingGeneric/sparkle.local/assets/12242178/0ac1004a-25ab-44f3-8a27-d50734155057)


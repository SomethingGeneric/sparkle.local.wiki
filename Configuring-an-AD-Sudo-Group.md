## Creating a "Linux-Admins" AD Security Group

In order to create a new AD Security group, I used `Server Manager` on `Mgmt01` to open `Active Directory Users and Computers`. From here I selected `"Users"` and created a new `Global Security Group` called `linux-admins`.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/478103ac-3acc-4aba-9bbb-37c1e2c65614)

From here I then added the `sparkle-adm` user to the `linux-admins` Security Group in order to verify the `linux-admins` group's ability to sudo in a later test.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/1ab88710-051e-44b2-a731-0f7c73e739fb)


## Modifying the Sudoers file on Util

For this task, I decided to use our `Util` system to demonstrate the ability for the `linux-admins` group to sudo into root as this system was already joined to the domain. 
> (For more information on setup, please refer to the documentation [here](https://github.com/SomethingGeneric/sparkle.local/wiki/Util-Configuration#joining-the-sparklelocal-domain))

Once logged in as a sudo user, I then proceeded to used the `visudo` command to modify the `/etc/sudoers` file in order to enable users in the `linux-admins` group to sudo into root.

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/4d6ff041-49ca-4f05-a0b9-ba1ce5c900ed)

VV Screenshot of me using the `sparkle-adm` AD user account to successfully sudo into root on `Util`

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113321364/c5f269ca-8719-4f7f-8523-367654396684)
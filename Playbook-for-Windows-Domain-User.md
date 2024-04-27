> ## Ping windows hosts 
> * Before you make your playbook, make sure you can successfully your windows hosts with win_ping. I find that before you put a lot of work into creating a playbook and running it, it's always good to make sure you can reach your hosts via ssh.
> 
> ### Troubleshooting tip for Windows SSH: 
> * If you are getting an error saying that ansible cannot create a temporary directory, then add the code below into your host file. 
> ````
> [windows:vars] 
> remote_tmp = C:\Users\ans_user\Tmp 
> become_method = runas 
> ansible_shell_type = powershell 
> shell_type = powershell
> ````
> 
> Link: https://devops.stackexchange.com/questions/16532/ansible-playbook-fails-on-windows-server

## Install `microsoft.ad` module 

* Check to see if you have the `microsoft.ad` module installed 
   * `ansible-galaxy collection list`
* If not, then install it via: 
   * `ansible-galaxy collection install microsoft.ad`

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/9b4431f1-992e-40a6-8ade-2fe84a092405) 

## Make Playbook 
````
Ur mom
````

> Link Referenced: https://docs.ansible.com/ansible/latest/collections/microsoft/ad/user_module.html#ansible-collections-microsoft-ad-user-module


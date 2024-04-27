## Run Linux passwordless SSH commands

> Make sure you re-run these commands everytime you come back to your machine! 

````
eval $(ssh-agent)
ssh-add -t 14400
````

## Make the playbook 
* make `linux_users.yml` file in the `ansible` directory

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/873d6e3d-7924-4d18-8353-ffc5a1822034)

* use your favorite text editor to make your playbook! 


![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/9bcba765-fe67-45c9-aec9-6861d0222ca2)


````
---
- name: Create a Linux Local User
  hosts: linux
  become: yes
  tasks:
  - name: Add user sparkle-gremlin
    user:
      name: sparkle-gremlin
      password: "{{ 'ChangeMe$123' | password_hash('sha512') }}"
      shell: /bin/bash
      home: /home/sparkle-gremlin

````

[Link to playbook above](https://github.com/SomethingGeneric/sparkle.local/blob/main/ansible/linux_user.yml)

## Run the playbook 

* `ansible-playbook -u sparkle-deployer -i linux_hosts.txt linux_user.yml` 
   * I am running this command form the `sparkle` user account so using the `u` command allows me to specify that I want the playbook to run with the `sparkle-deployer` account. 
   * the `-i` flag lets you tell ansible which inventory file you will be using. 

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/a15f6b1b-cd9c-4c7c-92a9-880a38c60dc0)


## SSH into new accounts on the linux machines! 

### **`docker-sparkle`**

* `ssh sparkle-gremlin@docker-sparkle` 

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/e1530788-efa8-499e-8ed0-419d54af2695)

### **`util-sparkle`**

* `ssh sparkle-gremlin@util-sparkle`
 
![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/b8230271-f73c-4af1-bded-63d98015ed3c)


### **`dhcp1-razzle`**

* `ssh sparkle-gremlin@dchp1-razzle` 

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/2d735ed8-bf86-4a86-a205-e73f3d386086)

### **`dhcp2-dazzle`**

* `ssh sparkle-gremlin@dchp2-dazzle` 

![image](https://github.com/SomethingGeneric/sparkle.local/assets/113212665/d1f10466-91a3-4cfe-b5fe-467e6e5f75f2)








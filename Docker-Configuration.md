## IP Configuration
![image](https://github.com/SomethingGeneric/sparkle.local/assets/12242178/1d952f6e-d8e3-4d7b-9e1e-241c8fb35e9d)

## Hostname Configuration
![image](https://github.com/SomethingGeneric/sparkle.local/assets/12242178/fef4b38c-8356-41c2-bcaa-1af87418884d)

## Docker Setup
I installed docker by following the documentation's guide for installing on [Ubuntu with APT repository](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)

The tl;dr is
```bash
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update

sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

And then, finally, so that the user doesn't have to `sudo docker`, you can optionally also
`sudo usermod -aG docker <your_users_login_name>`

## Wiki.js Setup
To set up Wiki.js (a wiki software with similar usage to MediaWiki, but easier to manage), I adapted a `compose.yaml` which you can find [here](https://github.com/SomethingGeneric/sparkle.local/blob/main/docker/compose.yaml) from their official example that you can find [here.](https://docs.requarks.io/install/docker#using-docker-compose)

I cloned it with `git clone`, then `cd sparkle.local/docker && docker compose up -d` 

![image](https://github.com/SomethingGeneric/sparkle.local/assets/12242178/bfae0b68-0045-4d65-90bd-eaa4e759ed05)

## Test Wiki Page
![image](https://github.com/SomethingGeneric/sparkle.local/assets/12242178/ccf64e36-a47c-4625-856b-fb1b65d67824)


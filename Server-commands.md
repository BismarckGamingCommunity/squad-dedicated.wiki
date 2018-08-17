## Helpful documentation

* [Initial Server Setup with Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04)
* [How To Install and Use Docker on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04)
* [cm2network/squad - Docker Hub](https://hub.docker.com/r/cm2network/squad/)
* [Server Configuration - Official Squad Wiki](https://squad.gamepedia.com/Server_Configuration)
* [Basic Linux Commands for Beginners](https://maker.pro/linux/tutorial/basic-linux-commands-for-beginners)
* [The Beginner’s Guide to Nano, the Linux Command-Line Text Editor](https://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/)

## Users

### Setting up a user

Create the user and them to the `sudo` group:

```
sudo adduser exampleuser
sudo usermod -aG sudo exampleuser
```

Add the user to the Docker group:

```
sudo usermod -aG docker exampleuser
```

Add their SSH public key to the `authorized_keys`:

```
mkdir ~/.ssh
nano ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
nano ~/.ssh/authorized_keys
```

Copy the `ida_rsa.pub` (public key) into the file and write out with Ctrl+X and save.

Verify the user can connect with SSH.

### Become the root user

```
su - exampleuser
```

## Docker

### Installation

Download and install Docker:

```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo apt-get install curl
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get install -y software-properties-common
sudo apt-get update
apt-cache policy docker-ce
sudo apt-get install apt-transport-https
lsb_release -a
sudo apt-get install -y docker-ce
sudo systemctl status docker
```

Add your user to the Docker group:

```
sudo usermod -aG docker ${USER}
su - ${USER}
```

Verify you're in the group by running `id -nG`.

Now start the server and verify it's running:

```
docker run -d --net=host --name=squad-dedicated cm2network/squad
docker status
```

### Restarting the server

```
docker restart squad-dedicated
```

### Accessing the Docker container

```
docker exec -u 0 -it squad-dedicated bash
```

### Squad files location

```
/home/steam/squad-dedicated/Squad/ServerConfig
```

To access this directory, first ensure you have accessed the Docker container itself, then run:

```
cd /home/steam/squad-dedicated/Squad/ServerConfig
```

You can list the files here with `ls -la`.

## Firewall

### Setup

```
sudo ufw app list
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status
```

### Squad ports

```
sudo ufw allow 7787
sudo ufw allow 7788
sudo ufw allow 27165
sudo ufw allow 27166
sudo ufw allow 27167
sudo ufw allow 21114
```

## Timezone

```
sudo timedatectl set-timezone America/Los_Angeles
date
```
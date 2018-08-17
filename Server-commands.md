```
mkdir ~/.ssh
nano ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

## Users

### Setting up a user

```
id -nG
sudo adduser tacticool
sudo usermod -aG sudo tacticool
docker ps
su - tacticool
```

## Docker

### Installation

Download Docker:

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
sudo usermod -aG docker ${USER}
su - ${USER}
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

```
cd /home/steam/squad-dedicated/Squad/ServerConfig
```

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
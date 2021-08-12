To install docker on Parrot OS:  

### Install dependencies.

```shell
sudo apt install -y curl apt-transport-https software-properties-common ca-certificates
```

### Install docker.

```shell
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -
echo "deb [arch=amd64] https://download.docker.com/linux/debian stretch stable" | sudo tee /etc/apt/sources.list.d/docker-engine.list

sudo apt-get update -y  
sudo apt-get install -y docker-ce  
```

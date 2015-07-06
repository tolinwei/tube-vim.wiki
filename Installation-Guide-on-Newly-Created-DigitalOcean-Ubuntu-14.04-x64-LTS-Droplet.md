

Step by step installation guide for **[tube-vim](https://github.com/tolinwei/tube-vim)** on newly created Ubuntu 14.04 x64 LTS Droplet provided by [DigitalOcean: Simple Cloud Infrastructure for Developers](https://www.digitalocean.com/?refcode=23762d3d102c)
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install build-essential cmake git python-dev
sudo apt-get install vim  ## Already installed
sudo apt-get install zsh
sudo apt-get install ctags
bash <(wget -O - https://raw.githubusercontent.com/tolinwei/tube-vim/master/install-linux.sh) && exit
```
At last, re-ssh to the Droplet to finalize the installation.
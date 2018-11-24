cp -p /etc/apt/sources.list /etc/apt/sources.list.orig
echo "deb [arch=amd64] http://10.128.96.206/ubuntu xenial main restricted universe multiverse
deb [arch=amd64] http://10.128.96.206/ubuntu xenial-security main restricted universe multiverse
deb [arch=amd64] http://10.128.96.206/ubuntu xenial-updates main restricted universe multiverse" > /etc/apt/sources.list 


sudo apt-get autoclean
sudo apt-get autoremove
sudo apt-get clean
sudo rm -vrf /var/lib/apt/lists/*
sudo mkdir -p /var/lib/apt/lists/partial
sudo apt-get dist-upgrade
sudo apt-get update 


cp -p /etc/apt/sources.list /etc/apt/sources.list.orig
echo "deb [arch=amd64] http://10.128.96.206/ubuntu xenial main restricted universe multiverse
deb [arch=amd64] http://10.128.96.206/ubuntu xenial-security main restricted universe multiverse
deb [arch=amd64] http://10.128.96.206/ubuntu xenial-updates main restricted universe multiverse" > /etc/apt/sources.list 


sudo apt-get autoclean
sudo apt-get autoremove
sudo apt-get clean
sudo rm -vrf /var/lib/apt/lists/*
sudo mkdir -p /var/lib/apt/lists/partial
sudo apt-get dist-upgrade
sudo apt-get update 

```objc
#!/usr/bin/env bash
sudo apt-get -y update && sudo apt-get -y upgrade
#apt-get -y install python-minimal
apt-get -y install python-dev
apt-get -y install python-virtualenv
apt-get -y install python-pip
pip install --upgrade pip

apt-get -y install build-essential python-dev libyaml-dev
apt-get -y install libssl-dev libffi-dev
apt-get -y install libmysqlclient-dev
apt-get -y  install libjpeg-dev
apt-get -y install supervisor
sudo systemctl enable supervisor
sudo systemctl start supervisor

service apparmor stop
update-rc.d -f apparmor remove
apt-get -y remove apparmor apparmor-utils
apt-get -y install libmysqlclient-dev
apt-get -y  install libjpeg-dev
apt-get -y install supervisor
sudo systemctl enable supervisor
sudo systemctl start supervisor

service apparmor stop
update-rc.d -f apparmor remove
apt-get -y remove apparmor apparmor-utils
apt-get -y install mysql-server
# user root password Dwimserver9
apt-get -y install mysql-client
apt-get -y install curl
sudo timedatectl set-timezone America/Mexico_City
```
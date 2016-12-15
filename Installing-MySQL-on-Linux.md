### Ubuntu 16.04 install:

```objc
sudo apt-get -y update && sudo apt-get -y upgrade
sudo apt-get -y install python-minimal
sudo apt-get -y install python-dev
sudo apt-get -y install python-virtualenv
sudo apt-get -y install python-pip
pip install --upgrade pip

sudo apt-get -y install build-essential python-dev libyaml-dev
sudo apt-get -y install libssl-dev libffi-dev
sudo apt-get -y install libmysqlclient-dev
sudo apt-get -y  install libjpeg-dev
sudo apt-get -y install supervisor
sudo systemctl enable supervisor
sudo systemctl start supervisor

sudo service apparmor stop
sudo update-rc.d -f apparmor remove
sudo apt-get -y remove apparmor apparmor-utils
sudo apt-get -y install mysql-server
# pick user root password
sudo apt-get -y install mysql-client
```
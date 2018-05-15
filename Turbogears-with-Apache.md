### Setup Server
Login to your AWS ubuntu user using .pem file
Update Server
```
sudo apt-get update
sudo apt-get upgrade
```
Allow to login with password:
```
sudo vim /etc/ssh/sshd_config
```
set password auth to yes
```
PasswordAuthentication yes
```
Restart service
```
sudo systemctl restart sshd
```

Create a wsgi user
```
sudo adduser wsgi
sudo usermod -aG sudo wsgi
```

Log with wsgi user

### Installing Python 3.5.2

```
sudo apt-get install xz-utils
sudo apt-get install build-essential
sudo apt-get install libssl-dev
sudo apt-get install libsqlite3-dev
mkdir ~/python_src
cd python_src
wget https://www.python.org/ftp/python/3.5.2/Python-3.5.2.tar.xz
tar xf Python-3.5.2.tar.xz 
cd Python-3.5.2
./configure --enable-shared --prefix=/home/wsgi/Python-3.5.2 --with-ensurepip=install
make
make install
```
Now Python3 files are located in ~ directory
```
wsgi@ip-172-31-22-232:~$ ls
Python-3.5.2  python_src
```
Edit ~/.bashrc and insert the following
```
sudo vim ~/.bashrc
```
Paste the following:
```
export PATH=/home/wsgi/Python-3.5.2/bin:$PATH
export LD_LIBRARY_PATH=/home/wsgi/Python-3.5.2/lib
export LD_RUN_PATH=/home/wsgi/Python-3.5.2/lib
```
Log out and login, now you should see python3 with new date
```
python3
```
You should see:
```
Python 3.5.2 (default, May 14 2018, 17:08:12) 
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> 
```
### Apache Install

```
sudo apt-get install apache2
```
In a web browser: http://<ip>/ you should see apache page

Install Python 3 mod_wsgi
```
sudo apt-get install libapache2-mod-wsgi-py3
```
Check that your module is enabled
```
apache2ctl -M |grep -i wsgi
```

### Compiling mod_wsgi last Version
Installing apache development tools
```
sudo apt install apache2-dev 
sudo apt-get install libtool    
```
Compiling mod_wsgi
```
mkdir ~/mod_wsgi_src
cd ~/mod_wsgi_src 
wget https://github.com/GrahamDumpleton/mod_wsgi/archive/4.6.4.tar.gz
tar xvzf 4.6.4.tar.gz 
cd mod_wsgi-4.6.4/
./configure --with-python=/home/wsgi/Python-3.5.2/bin/python3
make 
sudo service apache2 stop   
sudo rm /usr/lib/apache2/modules/mod_wsgi.so
cd src/server/.libs/
sudo cp mod_wsgi.so /usr/lib/apache2/modules/.
sudo chmod 644 /usr/lib/apache2/modules/mod_wsgi.so
```
Validate library
```
ldd mod_wsgi.so
```
Check the date of the new library
```
export LD_LIBRARY_PATH=""
cd /usr/lib/apache2/modules
ldd mod_wsgi.so
```
One line must say:
```
libpython3.5m.so.1.0 => /home/wsgi/Python-3.5.2/lib/libpython3.5m.so.1.0 (0x00007f4bf0403000)
```
If everything ok, logout and login then:
```
sudo service apache2 start
```
Upgrade pip and install virtualenv
```
pip3 install --upgrade pip
pip3 install virtualenv
```

Creating local directory to hold files
```
mkdir ~/public_wsgi
cd ~/public_wsgi
sudo chgrp -R www-data /home/wsgi/public_wsgi/
sudo chmod -R g+rwxs /home/wsgi/public_wsgi/
```
Install virtualenvwrapper
```
pip3 install virtualenvwrapper
```
Edit ~/.bashrc
```
export WORKON_HOME=/home/wsgi/public_wsgi/.virtualenvs
export VIRTUALENVWRAPPER_PYTHON=/home/wsgi/Python-3.5.2/bin/python3
export PROJECT_HOME=$HOME/Devel
export p3=`which python3`
source /home/wsgi/Python-3.5.2/bin/virtualenvwrapper.sh
```
Logout and login

MySQL Install
```
sudo apt-get -y install mysql-server
# pick user root password
sudo apt-get -y install mysql-client
```
Dev for MySQL
```
sudo apt-get install libmysqlclient-dev
```
mysql -u root -p
```objc
CREATE USER 'myuser'@'localhost' IDENTIFIED BY 'mypassword';
GRANT ALL PRIVILEGES ON * . * TO 'myuser'@'localhost';
```
mysql -u myuser -p
```objc
create database cygnus
```

Create virtual environment
```
mkvirtualenv --no-site-packages --python=$p3 tg2env
pip3 install tg.devtools mysqlclient
pip3 uninstall webob
pip3 install webob==1.7.4
pip3 install nose
pip3 install coverage
```

```
cd ~/public_wsgi
gearbox quickstart -s -a -m cygnus 
cd cygnus
```
Edit and change development.ini:
```
debug=false
host=0.0.0.0
sqlalchemy.url = mysql://user:password@127.0.0.1/cygnus
```
Create file app.wsgi 
```
APP_CONFIG = "/home/wsgi/public_wsgi/cygnus/development.ini"

#Setup logging
import logging.config
logging.config.fileConfig(APP_CONFIG)

#Load the application
from paste.deploy import loadapp
application = loadapp('config:%s' % APP_CONFIG)
```
Install Distribution
```
pip install -e .
```
Install Environment
```
gearbox setup-app -c development.ini
```

Edit ports
```
sudo vim /etc/apache2/ports.conf
```
Add another port
```
Listen 80
Listen 8080
Listen 8090
```
Create Virtual Host
```
sudo vim /etc/apache2/sites-available/tg2.conf
```
Insert the following
```
<VirtualHost *:8080>
 ServerName cygnus
 WSGIProcessGroup cygnus
 WSGIDaemonProcess cygnus user=wsgi group=wsgi threads=4 python-path=/home/wsgi/public_wsgi/.virtualenvs/tg2env/lib/python3.5/site-packages
 WSGIScriptAlias / /home/wsgi/public_wsgi/cygnus/app.wsgi
 #Serve static files directly without TurboGears
 Alias /images  /home/wsgi/public_wsgi/cygnus/cygnus/public/images
 Alias /css /home/wsgi/public_wsgi/cygnus/cygnus/public/css
 Alias /js /home/wsgi/public_wsgi/cygnus/cygnus/public/js
 <Directory /home/wsgi/public_wsgi/cygnus/>
     WSGIProcessGroup cygnus
     WSGIApplicationGroup %{GLOBAL}
     WSGIScriptReloading On
     Require all granted
 </Directory>
 ErrorLog ${APACHE_LOG_DIR}/error.log
 CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
WSGIPythonHome /home/wsgi/public_wsgi/.virtualenvs/tg2env
WSGIPythonPath /home/wsgi/public_wsgi/.virtualenvs/tg2env/lib/python3.5
```

Apache Disable Default site
```
sudo a2dissite 000-default
```
Enable Site
```
sudo a2ensite tg2
```
Restart Service
```
sudo service apache2 reload
```
Test Site
```
http://<ip>:8080/
```
Test for errors
```
sudo apache2ctl configtest
sudo tail -20 /var/log/apache2/error.log
```
### Add another site

## Important!!
For the second site use the same virtual environment tg2env. Don't create a new one.

Create the project with quickstart and then install distribution and environment in the directory ~/public_wsgi.

Edit /etc/apache2/sites-available/tg2.conf

```
<VirtualHost *:8080>
 ServerName sun
 WSGIPassAuthorization On
 WSGIProcessGroup sun
 WSGIDaemonProcess sun user=wsgi group=wsgi threads=4 python-path=/home/wsgi/public_wsgi/.virtualenvs/tg2env/lib/python3.5/site-packages
 WSGIScriptAlias / /home/wsgi/public_wsgi/python.sun/app.wsgi
 <Location />
 WSGIPassAuthorization On
 </Location>
 #Serve static files directly without TurboGears
 Alias /images  /home/wsgi/public_wsgi/python.sun/pythonsun/public/images
 Alias /css /home/wsgi/public_wsgi/python.sun/pythonsun/public/css
 Alias /js /home/wsgi/public_wsgi/python.sun/pythonsun/public/js
<Directory /home/wsgi/public_wsgi/python.sun/>
     WSGIProcessGroup sun
     WSGIPassAuthorization On
     WSGIApplicationGroup %{GLOBAL}
     WSGIScriptReloading On
     Require all granted
</Directory>
 ErrorLog ${APACHE_LOG_DIR}/error.log
 CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
<VirtualHost *:8082>
 ServerName earth
 WSGIProcessGroup earth
 WSGIDaemonProcess earth user=wsgi group=wsgi threads=4 python-path=/home/wsgi/.virtualenvs/public_wsgi/tg2env/lib/python3.5/site-package
 WSGIScriptAlias / /home/wsgi/public_wsgi/python.earth/app.wsgi
 <Location />
 WSGIPassAuthorization On
 </Location>
 #Serve static files directly without TurboGears
 Alias /images  /home/wsgi/public_wsgi/python.earth/pythonearth/public/images
 Alias /css /home/wsgi/public_wsgi/python.earth/pythonearth/public/css
 Alias /js /home/wsgi/public_wsgi/python.earth/pythonearth/public/js
 <Directory /home/wsgi/public_wsgi/python.earth/>
     WSGIProcessGroup earth
     WSGIApplicationGroup %{GLOBAL}
     WSGIScriptReloading On
     Require all granted
 </Directory>
 ErrorLog ${APACHE_LOG_DIR}/error.log
 CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
WSGIPythonHome /home/wsgi/public_wsgi/.virtualenvs/tg2env
WSGIPythonPath /home/wsgi/public_wsgi/.virtualenvs/tg2env/lib/python3.5
```

### Important!!

Modify config/app_cfg.py with full directory for the passwd_file 
```
base_config.sa_auth.authenticators = [('htpasswd', HTPasswdPlugin('/home/wsgi/public_wsgi/python.sun/passwd_file', plain_check))]
```




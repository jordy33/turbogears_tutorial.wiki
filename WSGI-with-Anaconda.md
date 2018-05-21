###  Create a user

Create a test user
```
sudo adduser test
sudo usermod -aG sudo wsgi
```
Log using user wsgi

### Anconda Install
```
cd /tmp
curl -O https://repo.continuum.io/archive/Anaconda3-5.0.1-Linux-x86_64.sh
bash Anaconda3-5.0.1-Linux-x86_64.sh
```

Once it’s complete you’ll receive the following output:
```
Output
...
installation finished.
Do you wish the installer to prepend the Anaconda3 install location
to PATH in your /home/sammy/.bashrc ? [yes|no]
[no] >>> 
```

Type yes so that you can use the conda command. You’ll next see the following output:
```
Output
Appending source /home/wsgi/anaconda3/bin/activate to /home/wsgi/.bashrc
A backup will be made to: /home/wsgi/.bashrc-anaconda3.bak

For this change to become active, you have to open a new terminal.

Thank you for installing Anaconda3!
wsgi@ip-172-31-25-76:/tmp$ 

```
Re log with user wsgi
```
wsgi@ip-172-31-25-76:~$ ls
anaconda3
```
List packages:
```
conda list
```
Setting up environment
```
conda search "^python$"
```
Creating environment
```
conda create --name my_env python=3.5.2
```
to Activate
```
#
# To activate this environment, use:
# > source activate my_env
#
# To deactivate an active environment, use:
# > source deactivate
#
```
Result
```
(my_env) wsgi@ip-172-31-25-76:~$ python --version
Python 3.5.2 :: Continuum Analytics, Inc.
```
### Apache Install

```
sudo apt-get update
sudo apt-get install apache2
```
In a web browser <put you ip>: http://18.219.121.203/ you should see apache page

Install Python 3 mod_wsgi
```
sudo apt-get install libapache2-mod-wsgi-py3
```
Check that your module is enabled
```
apache2ctl -M|grep -i wsgi
```
Obtain permissions in the directory public_wsgi for Apache 
```
mkdir public_wsgi
sudo usermod -a -G www-data wsgi
sudo chgrp www-data /home/wsgi/public_wsgi
chmod g+rwxs /home/wsgi/public_wsgi
sudo chgrp www-data /home/wsgi
chmod g+rwxs /home/wsgi
sudo chgrp www-data /home
sudo chmod g+rwxs /home
sudo chgrp www-data /home/wsgi/anaconda3/
chmod g+rwxs /home/wsgi/anaconda3/
```
Create test WSGI app
```
cd ~/public_wsgi
vim test.wsgi
```
Insert the following code:
```
def application(environ, start_response):
    status = '200 OK'
    output = b'Hello World!'
    response_headers = [('Content-type', 'text/plain'),('Content-Length', str(len(output)))]
    start_response(status, response_headers)
    return [output]
```
Create a virtual host 
```
sudo vim /etc/apache2/sites-available/test.conf
```
Insert the code:
```
<VirtualHost *:80>
    ServerName test
    WSGIScriptAlias / /home/wsgi/public_wsgi/test.wsgi
    <Directory /home/wsgi/public_wsgi/>
        Require all granted
    </Directory>
</VirtualHost>
```
Disable Default site
```
sudo a2dissite 000-default
```
Enable Site
```
sudo a2ensite test
```
Restart Service
```
sudo service apache2 reload
```
Test Site
```
http://18.219.121.203/
```
### Add another site
```
sudo vim /etc/apache2/ports.conf
```
Add another port
```
Listen 80
Listen 8080
Listen 8090
```
Create another app
````
vim test2.wsgi 
````
Insert the code:
```
def application(environ, start_response):
    status = '200 OK'
    output = b'Hello World port 8080!'
    response_headers = [('Content-type', 'text/plain'),('Content-Length', str(len(output)))]
    start_response(status, response_headers)
    return [output]
```
Add another virtual site
```
sudo vim /etc/apache2/sites-available/test2.conf
```
Insert the code:
```
<VirtualHost *:8080>
    ServerName test
    WSGIScriptAlias / /home/wsgi/public_wsgi/test2.wsgi
    <Directory /home/wsgi/public_wsgi/>
        Require all granted
    </Directory>
</VirtualHost>
```
Enable second site:
```
sudo a2ensite test2
sudo service apache2 reload
```
Test:
```
http://18.219.121.203
http://18.219.121.203:8080/
```
### Compiling WSGI last Version
Installing apache development tools
```
sudo apt install apache2-dev 
```
Compiling
Install Python
```
sudo apt-get install libsqlite3-dev
apt-get install libssl-dev
sudo apt-get install xz-utils
mkdir tmp
cd tmp
wget https://www.python.org/ftp/python/3.6.3/Python-3.6.3.tar.xz
./configure --enable-shared --prefix=/home/jorge/Python-3.5.2 --with-ensurepip=install
make
make test
make install
```
Edit .bashrc
```
export PATH=/home/jorge/Python-3.5.2/bin:$PATH
export LD_LIBRARY_PATH=/home/jorge/Python-3.5.2/lib
export LD_RUN_PATH=/home/jorge/Python-3.5.2/lib
```
Logout and login again

```
sudo apt-get install libtool    
cd /tmp    
wget https://github.com/GrahamDumpleton/mod_wsgi/archive/4.6.4.tar.gz
tar xvzf 4.6.4.tar.gz 
cd mod_wsgi-4.6.4/
./configure    
make    
sudo rm /usr/lib/apache2/modules/mod_wsgi.so
sudo cp /tmp/mod_wsgi-4.6.4/src/server/.libs/mod_wsgi.so /usr/lib/apache2/modules/.
sudo chmod 644 /usr/lib/apache2/modules/mod_wsgi.so
```
Check the date of the new library
```
export LD_LIBRARY_PATH=""
cd /usr/lib/apache2/modules
ldd mod_wsgi.so
```
It should say: (verify dynamic library libpython3.5m.so.1.0)
```
	linux-vdso.so.1 =>  (0x00007fffcc3d9000)
	libpython3.5m.so.1.0 => /home/jorge/Python-3.5.2/lib/libpython3.5m.so.1.0 (0x00007f679c6af000)
	libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007f679c492000)
	libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f679c0c8000)
	libdl.so.2 => /lib/x86_64-linux-gnu/libdl.so.2 (0x00007f679bec4000)
	libutil.so.1 => /lib/x86_64-linux-gnu/libutil.so.1 (0x00007f679bcc1000)
	libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007f679b9b8000)
	/lib64/ld-linux-x86-64.so.2 (0x00007f679ce04000)
```
The source must be different
```
/usr/lib/x86_64-linux-gnu/libpython3.5m.so.1.0
/home/jorge/Python-3.5.2/lib/libpython3.5m.so.1.0
```
Installing
```
pip3 install --upgrade pip
pip3 install virtualenv
```
Creating local directory to hold files
```
sudo usermod -a -G www-data jorge
mkdir ~/public_wsgi
cd ~/public_wsgi
sudo chgrp -R www-data /home/jorge/public_wsgi/
sudo chmod -R g+rwxs /home/jorge/public_wsgi/
virtualenv tg2env
./tg2env/bin/pip3 install tg.devtools
source tg2env/bin/activate
gearbox quickstart -m -n tg2
cd tg2
python setup.py develop
pip uninstall webob
pip install webob==1.7.4
```
Create app.ini inside tg2 directory and insert the following:
```
APP_CONFIG = "/home/jorge/public_wsgi/tg2/development.ini"

#Setup logging
import logging.config
logging.config.fileConfig(APP_CONFIG)

#Load the application
from paste.deploy import loadapp
application = loadapp('config:%s' % APP_CONFIG)
```
Create a new virtual site
```
sudo vim /etc/apache2/sites-enabled/tg2.conf 
```
And insert the following:
```
<VirtualHost *:8090>
 ServerName tg2
 WSGIProcessGroup tg2
 WSGIDaemonProcess tg2 user=jorge group=jorge threads=4 python-path=/home/jorge/public_wsgi/tg2env/lib/python3.5/site-package
 WSGIScriptAlias / /home/jorge/public_wsgi/tg2/app.wsgi
 #Serve static files directly without TurboGears
 Alias /images  /home/jorge/public_wsgi/tg2/tg2/public/images
 Alias /css /home/jorge/public_wsgi/tg2/tg2/public/css
 Alias /js /home/jorge/public_wsgi/tg2/tg2/public/js
 <Directory /home/jorge/public_wsgi/tg2/>
     WSGIProcessGroup tg2
     WSGIApplicationGroup %{GLOBAL}
     WSGIScriptReloading On
     Require all granted
 </Directory>
 ErrorLog ${APACHE_LOG_DIR}/error.log
 CustomLog ${APACHE_LOG_DIR}/access.log combined
 </VirtualHost>
WSGIPythonHome /home/jorge/public_wsgi/tg2env
WSGIPythonPath /home/jorge/public_wsgi/tg2env/lib/python3.5
```
Restarting Service
```
sudo service apache2 reload
sudo service apache2 restart
```

Test the service
```
http://18.219.121.203:8090/
```
Creating Turbogears project
```
conda create --name env363 python=3.6.3
source activate env363
pip install tg.devtools
cd ~/public_wsgi
gearbox quickstart -m -n cygnus
cd cygnus
pip install -e .
gearbox setup-app -c production.ini
gearbox serve -c production.ini
```
locate anaconda site packages
```
from distutils.sysconfig import get_python_lib
print(get_python_lib())
```

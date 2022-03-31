### Setup Server

Tested in ubuntu 18.04

Login to your ubuntu user using ssh crendentials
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
sudo apt-get install zlib1g-dev
sudo apt-get install libffi-dev
mkdir ~/python_src
cd python_src
wget https://www.python.org/ftp/python/3.5.2/Python-3.5.2.tar.xz
tar xf Python-3.5.2.tar.xz 
cd Python-3.5.2
./configure --enable-shared --prefix=/home/wsgi/Python-3.5.2 --with-ensurepip=install --enable-optimizations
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
vim ~/.bashrc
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
Python 3.5.2 (default, Dec 10 2019, 19:33:46) 
[GCC 7.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> 
```
### Apache Install

```
sudo apt-get install apache2
```
Edit:
```
sudo vim /etc/apache2/apache2.conf
```
and insert at the bottom:
```
ServerName localhost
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
libpython3.5m.so.1.0 => /home/wsgi/Python-3.5.2/lib/libpython3.5m.so.1.0 (0x00007ff71e885000)
```
If everything ok, logout and login then:
```
sudo service apache2 start
```
Upgrade pip and install virtualenv
```
python3 -m pip install pip==10.0.1
pip3 install virtualenv==15.2.0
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
pip3 install pbr==5.8.1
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
### Logout and login

### MySQL Install
```
sudo apt-get -y install mysql-server
sudo apt-get -y install mysql-client
sudo apt-get install libmysqlclient-dev
```

Modify root password:
Login using empty password
```
mysql -u root -p

```


Create new User:
```
CREATE USER 'gpscontrol'@'%' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON *.* TO 'gpscontrol'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
quit
```
Enable remote login:
```
sudo vim /etc/mysql/mysql.conf.d/mysqld.cnf
```
Comment the line bind-address
```
#bind-address            =  127.0.0.1
```
Restart mysql
```
sudo /etc/init.d/mysql restart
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

### Create virtual environment
```
mkvirtualenv --python=$p3 tg2env
pip3 install tg.devtools==2.3.12 
pip3 install mysqlclient==1.3.12
```

### Create Policy in AWS

* Go to AWS console log with root user
* Click in the right top and click My security credentials
* Expand access keys
* Click create New access Key and download (Open the file and get the access key and access secret
* Create a file in the location: /root/.aws/config using the following format:

```
[default]
aws_access_key_id=XXXXXXXXXXXXXXXX
aws_secret_access_key=XXXXXXXXXXX
```

* In the left pannel click and create a policy with the following:
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "route53:GetChange",
                "route53:ListHostedZones",
                "route53:ChangeResourceRecordSets"
            ],
            "Resource": "*"
        }
    ]
}
```

### Installing Certbot
```
sudo apt-get update
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install -y python3-certbot-dns-route53

sudo apt-get install certbot 
# Enter using root (for the crontab renewal)
sudo -i
# Creating certificates
certbot certonly -d *.dudewhereismy.mx --dns-route53 -m jorge@dwim.mx --agree-tos --non-interactive --server https://acme-v02.api.letsencrypt.org/directory
# Give permissions of read and execute for others in the following directories:
chmod o=rx /etc/letsencrypt
chmod o=rx /etc/letsencrypt/live
chmod o=rx /etc/letsencrypt/live/dudewhereismy.mx
chmod o=rx /etc/letsencrypt/archive
chmod o=rx /etc/letsencrypt/archive/dudewhereismy.mx
# Warning!!
# Make sure that every .pem file has at least reading permission in others
# Make sure that every directory from above has read and execute permision in others
# If the certificate is bad or is not available to read will produce blank screens... 
```

### Installing RabbitMQ 3.8.2
Install Earlang 21 from here [here](https://github.com/jordy33/turbogears_tutorial/wiki/Installing-Erlang-and-Rabbit-MQ)

Install rabbit
```
sudo apt-get -y install socat logrotate init-system-helpers adduser
mkdir /opt/tools/
cd /opt/tools/
sudo wget https://github.com/rabbitmq/rabbitmq-server/releases/download/v3.7.17/rabbitmq-server_3.7.17-1_all.deb
sudo dpkg -i rabbitmq-server_3.7.17-1_all.deb
```
Install plugins
```
sudo rabbitmqctl status | grep RabbitMQ
sudo rabbitmq-plugins enable rabbitmq_management
sudo rabbitmq-plugins enable rabbitmq_web_stomp
sudo rabbitmq-plugins enable rabbitmq_web_mqtt
sudo rabbitmqctl add_user admin pass12345
sudo rabbitmqctl set_user_tags admin administrator
sudo rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"
sudo rabbitmqctl delete_user guest
sudo service rabbitmq-server stop
sudo service rabbitmq-server start
sudo service rabbitmq-server status

```
Create User:
```
sudo rabbitmqctl add_user dwim gpscontrol1
sudo rabbitmqctl set_user_tags dwim administrator
sudo rabbitmqctl set_permissions -p / dwim ".*" ".*" ".*"
```
Check service:
```
http://<ip>:15672
```
Configure Rabbit:
```
sudo vim /etc/rabbitmq/rabbitmq.conf
```
Insert the following
```
stomp.listeners.tcp.default = 0.0.0.0:61613
web_stomp.ssl.port = 15671
web_stomp.ssl.ip = 0.0.0.0
web_stomp.ssl.backlog  = 1024
web_stomp.ssl.certfile   = /etc/letsencrypt/live/dudewhereismy.mx/cert.pem
web_stomp.ssl.keyfile    = /etc/letsencrypt/live/dudewhereismy.mx/privkey.pem
web_stomp.ssl.cacertfile = /etc/letsencrypt/live/dudewhereismy.mx/fullchain.pem
management.listener.port = 15672
management.listener.ip   = 0.0.0.0
management.listener.ssl  = true
management.listener.ssl_opts.certfile   = /etc/letsencrypt/live/dudewhereismy.mx/cert.pem
management.listener.ssl_opts.keyfile    = /etc/letsencrypt/live/dudewhereismy.mx/privkey.pem
management.listener.ssl_opts.cacertfile = /etc/letsencrypt/live/dudewhereismy.mx/fullchain.pem
```

If the above don't work, insert first config example from [here](https://github.com/rabbitmq/rabbitmq-server/blob/master/docs/rabbitmq.config.example)

ONLY if RabbitMQ version is < 3.7.5 insert the following
```
[
  {rabbitmq_stomp, [{tcp_listeners, [{"0.0.0.0", 61613},
                                     {"::1",       61613}]}]},
  {rabbitmq_web_stomp,
      [{ssl_config, [{port,       15671},
                     {backlog,    1024},
                     {ip, "0.0.0.0"},
                     {certfile,   "/home/wsgi/certs/cert.pem"},
                     {keyfile,    "/home/wsgi/certs/key.pem"},
                     {cacertfile, "/home/wsgi/certs/cacert.pem"}
                     ]}]}
].
```
Check https service:
```
https://dudewhereismy.mx:15672
```

### Installing HAproxy
```
# version 2.2
sudo apt-get install --no-install-recommends software-properties-common
sudo add-apt-repository ppa:vbernat/haproxy-2.2
sudo apt-get install haproxy=2.2.\*

sudo vim /etc/haproxy/haproxy.cfg

```
Insert the following code:
```
global
  log         127.0.0.1 syslog
  maxconn     1000
  user        haproxy
  group       haproxy
  daemon
  tune.ssl.default-dh-param 4096
  ssl-default-bind-options no-sslv3 no-tls-tickets
  ssl-default-bind-ciphers EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH


defaults
  log  global
  mode  http
  option  httplog
  option  dontlognull
  option  http-server-close
  option  forwardfor except 127.0.0.0/8
  option  redispatch
  option  contstats
  retries  3
  timeout  http-request 10s
  timeout  queue 1m
  timeout  connect 10s
  timeout  client 1m
  timeout  server 1m
  timeout  check 10s

###########################################
#
# HAProxy Stats page
#
###########################################
listen stats
  bind *:9090
  mode  http
  maxconn  10
  stats  enable
  stats  hide-version
  stats  realm Haproxy\ Statistics
  stats  uri /
  stats  auth admin:GPSc0ntr0l1

###########################################
#
# Front end for all
#
###########################################
frontend ALL
  bind   *:80
  bind   *:443 ssl crt /etc/haproxy/certs/dudewhereismy.mx.pem
  mode   http
# Add CORS headers when Origin header is present
    capture request header origin len 128
    http-response add-header Access-Control-Allow-Origin %[capture.req.hdr(0)] if { capture.req.hdr(0) -m found }
    rspadd Access-Control-Allow-Headers:\ Origin,\ X-Requested-With,\ Content-Type,\ Accept  if { capture.req.hdr(0) -m found }
  # Define path for lets encrypt
  acl is_letsencrypt path_beg -i /.well-known/acme-challenge/
  use_backend letsencrypt if is_letsencrypt

  # Define hosts
  acl host_sun hdr(host) -i sun.dudewhereismy.mx
  acl host_earth hdr(host) -i earth.dudewhereismy.mx
  acl host_pluto hdr(host) -i pluto.dudewhereismy.mx
  acl host_mercury hdr(host) -i mercury.dudewhereismy.mx
  acl host_venus hdr(host) -i venus.dudewhereismy.mx
  acl is_options method OPTIONS  
  use_backend venus_cors_headers if METH_OPTIONS host_venus
  use_backend earth_cors_headers if METH_OPTIONS host_earth
  # Direct hosts to backend
  use_backend sun if host_sun
  use_backend earth if host_earth
  use_backend pluto if host_pluto
  use_backend mercury if host_mercury
  use_backend venus if host_venus

  # Redirect port 80 to 443
  # But do not redirect letsencrypt since it checks port 80 and not 443
  redirect scheme https code 301 if !{ ssl_fc } !is_letsencrypt

###########################################
#
# Back end letsencrypt
#
###########################################
backend letsencrypt
  server letsencrypt 127.0.0.1:54321

###########################################
#
# Back end for foo
#
###########################################

backend sun
  rspadd Access-Control-Allow-Origin:\ *
  rspadd Access-Control-Max-Age:\ 31536000
  balance         roundrobin
  option          httpchk GET /check
  http-check      expect rstring ^UP$
  default-server  inter 10s fall 3 rise 2
  server          sun1 127.0.0.1:8080 check

backend earth
  rspadd Access-Control-Max-Age:\ 31536000
  rspadd Access-Control-Allow-Credentials:\ true
  rspadd Access-Control-Allow-Methods:\ GET,\ HEAD,\ OPTIONS,\ POST,\ PUT
  rspadd Access-Control-Allow-Headers:\ Origin,\ Accept,\ X-Requested-With,\ Content-Type,\ Access-Control-Request-Method,\ Access-Control-Request-Headers,\ Authorization
  balance         roundrobin
  option          httpchk GET /check
  http-check      expect rstring ^UP$
  default-server  inter 10s fall 3 rise 2
  server          earth1 127.0.0.1:8082 check

backend pluto
  rspadd Access-Control-Allow-Origin:\ *
  rspadd Access-Control-Max-Age:\ 31536000
  balance         roundrobin
  option          httpchk GET /check
  http-check      expect rstring ^UP$
  default-server  inter 10s fall 3 rise 2
  server          pluto1 127.0.0.1:8084 check

backend mercury
  balance         roundrobin
  option          httpchk GET /check
  http-check      expect rstring ^UP$
  default-server  inter 10s fall 3 rise 2
  server          mercury1 127.0.0.1:8086 check
  server          mercury2 127.0.0.1:8087 check

backend venus
  rspadd Access-Control-Max-Age:\ 31536000
  rspadd Access-Control-Allow-Credentials:\ true
  rspadd Access-Control-Allow-Methods:\ GET,\ HEAD,\ OPTIONS,\ POST,\ PUT
  rspadd Access-Control-Allow-Headers:\ Origin,\ Accept,\ X-Requested-With,\ Content-Type,\ Access-Control-Request-Method,\ Access-Control-Request-Headers,\ Authorization
  balance         roundrobin
  option          httpchk GET /check
  http-check      expect rstring ^UP$
  default-server  inter 10s fall 3 rise 2
  server          venus1 127.0.0.1:8088 check


backend venus_cors_headers
errorfile 503 /root/venus.http 

backend earth_cors_headers
errorfile 503 /root/earth.http 
```
Create venus.http and insert the following (leave the two empty rows):
```
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://mercury.dudewhereismy.mx, https://sun.dudewhereismy.mx 
Access-Control-Allow-Methods: GET,PUT,POST,DELETE,PATCH,OPTIONS
Access-Control-Allow-Headers: Origin, X-Requested-With, Content-Type, Accept, Authorization
Access-Control-Max-Age: 31536000
Access-Control-Allow-Credentials: true
Content-Length: 0
Cache-Control: private


```
Create earth.http and insert the following (leave the two empty rows):
```
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://sun.dudewhereismy.mx
Access-Control-Allow-Methods: GET,PUT,POST,DELETE,PATCH,OPTIONS
Access-Control-Allow-Headers: Origin, X-Requested-With, Content-Type, Accept, Authorization
Access-Control-Max-Age: 31536000
Access-Control-Allow-Credentials: true
Content-Length: 0
Cache-Control: private

```
HAproxy Run
```
sudo service haproxy restart
sudo service haproxy reload
```


Create Turbogears project
```
cd ~/public_wsgi
gearbox quickstart -s -a -m myproject 
cd cygnus
```
* Copy development.ini to production.ini 

Edit and change production.ini:
```
debug=false
host=0.0.0.0
sqlalchemy.url = mysql://user:password@127.0.0.1/myproject
```
Create file app.wsgi 
```
APP_CONFIG = "/home/wsgi/public_wsgi/myproject/production.ini"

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
Listen 8100
```

Create Virtual Host
```
sudo vim /etc/apache2/sites-available/myproject.conf
```
Insert the following

Note For apache 2.4 the location must say : Require all granted
```
<VirtualHost *:8100>
 ServerName myproject
WSGIProcessGroup myproject
WSGIDaemonProcess myproject user=wsgi group=wsgi threads=4 python-path=/home/wsgi/public_wsgi/.virtualenvs/tg2env/lib/python3.7/site-packages
WSGIScriptAlias / /home/wsgi/public_wsgi/myproject/app.wsgi
<Location />
WSGIPassAuthorization On
Require all granted
</Location>
#Serve static files directly without TurboGears
Alias /images  /home/wsgi/public_wsgi/myproject/myproject/public/images
Alias /css /home/wsgi/public_wsgi/myproject/myproject/public/css
Alias /js /home/wsgi/public_wsgi/myproject/myproject/public/js

Alias /javascript /home/wsgi/public_wsgi/myproject/myproject/public/javascript
Alias /fonts /home/wsgi/public_wsgi/myproject/myproject/public/fonts
<Directory /home/wsgi/public_wsgi/myproject/>
    WSGIProcessGroup myproject
    WSGIApplicationGroup %{GLOBAL}
    WSGIScriptReloading On
    Require all granted
</Directory>
LogLevel debug
ErrorLog ${APACHE_LOG_DIR}/error.log
CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
WSGIPythonHome /home/wsgi/public_wsgi/.virtualenvs/tg2env
WSGIPythonPath /home/wsgi/public_wsgi/.virtualenvs/tg2env/lib/python3.7
```

Apache Disable Default site
```
sudo a2dissite 000-default
```
Enable Site
```
sudo a2ensite myproject
```
Restart Service
```
sudo service apache2 reload
```
Test Site
```
http://<ip>:8100/
```
Test for errors
```
apachectl -t
apachectl -S 
sudo tail -20 /var/log/apache2/error.log
```
### Clear Logs
create de file trunca.sh at /var/log insert the following:
```
sudo find /var/log -type f -name "*.log" -exec truncate -s 0 {} +
rm /var/log/*.gz
rm /var/log/*.log.*
```

### Update crontab 
```
0 9 * * * /var/log/trunca.sh
```
### Important!!

Modify config/app_cfg.py with full directory for the passwd_file 
```
base_config.sa_auth.authenticators = [('htpasswd', HTPasswdPlugin('/home/wsgi/public_wsgi/python.sun/passwd_file', plain_check))]
```
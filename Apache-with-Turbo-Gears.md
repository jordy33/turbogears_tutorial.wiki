### Mercury 1.0 ###

## How to Install Apache WSGI with Turbo Gears
0. Install enchant:  
```
    sudo apt-get install libenchant1c2a
    sudo apt-get install myspell-es
    pip install pyenchant
    python
    >>> import enchant
    >>> d=enchant.Dict("es")
    >>> d.check("Hola")
    True
    >>> d.check("Hello")
    False
```
1. Install Apache2 with user jorge  
  https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-16-04
  
2. In the server install mod WSGI  

    Python 3
    ```
    sudo apt-get install libapache2-mod-wsgi-py3
    ```
    Python 2
    ```
    sudo apt-get install libapache2-mod-wsgi
    ```
    Other libraries
    ```
    sudo apt install apache2-dev 
    
    rm /usr/lib/apache2/modules/mod_wsgi.so
    ```
      
    To find new releases: https://github.com/GrahamDumpleton/mod_wsgi/releases  
    Update to the newest:

    ```
    sudo apt-get install libtool    
    cd /tmp    
    wget https://github.com/GrahamDumpleton/mod_wsgi/archive/4.5.15.tar.gz    
    tar xvzf 4.5.15.tar.gz    
    cd mod_wsgi-4.5.15/
    ./configure    
    make    
    sudo cp /tmp/mod_wsgi-4.5.15/src/server/.libs/mod_wsgi.so /usr/lib/apache2/modules/.   
    sudo chmod 644 /usr/lib/apache2/modules/mod_wsgi.so
    ``` 
3.  Create a virtualenvironment with the specific TurboGears version your application depends on installed
    ```
    virtualenv /var/tg2env
    /var/tg2env/bin/pip install  tg.devtools
    ```
4. Activate the virtualenvironment
    ```
    source /var/tg2env/bin/activate
    (tg2env)$ #virtualenv now activated
    ```
5. Install your TurboGears application.
    ```
    cd /var/www/python.mercury
    python setup.py develop
    ```
6. Within the application director, create a script named app.wsgi. Give it these contents:
    ```
    import os
    os.environ['PYTHON_EGG_CACHE'] = '/home/jorge/.python-eggs'
    APP_CONFIG = "/var/www/python.mercury/production.ini"
    import logging.config
    logging.config.fileConfig(APP_CONFIG)
    from paste.deploy import loadapp
    application = loadapp('config:%s' % APP_CONFIG)
    ```
    create user jorge
    usermod -a -G www-data jorge
    
    54ayXLZoTxHJ
    
7. Change permisions  
    ```    
    sudo chown -R www-data:www-data /var/www
    sudo chmod go-rwx /var/www
    sudo chmod go+x /var/www
    sudo chgrp -R www-data /var/www
    sudo chmod -R go-rwx /var/www
    sudo chmod -R g+rx /var/www
    sudo chmod -R g+rwx /var/www
    
    #### IMPORTANT!!
    
    sudo chgrp -R www-data /home/jorge/.python-eggs
    sudo chown www-data:www-data /home/jorge/.python-eggs

    ```

8. Edit your Apache configuration and add some stuff.
    ```
    vim /etc/hosts
    ```
    Add The following line
     165.227.3.58 mercury.dwim.mx
    ``` 
    cd /etc/apache2
    vim apache2.conf
    ```
    Add the Following line:
        ServerName mercury.dwim.mx
    ```    
    cd /etc/apache2/sites-available
    rm *    
    sudo vim mercury.dwim.mx.conf
    ```
    
    Insert the following lines:
    
        <VirtualHost *:80>
            ServerName mercury.dwim.mx
            WSGIProcessGroup mercury.dwim.mx
            WSGIDaemonProcess mercury.dwim.mx user=www-data group=www-data threads=4 python-path=/var/tg2env/lib/python2.7/site-packages
            WSGIScriptAlias / /var/www/python.mercury/app.wsgi
            #Serve static files directly without TurboGears
            Alias /images /var/www/python.mercury/pythonmercury/public/images
            Alias /css /var/www/python.mercury/pythonmercury/public/css
            Alias /js /var/www/python.mercury/pythonmercury/public/js
            ErrorLog ${APACHE_LOG_DIR}/error.log
            CustomLog ${APACHE_LOG_DIR}/access.log combined
        </VirtualHost>
        WSGIPythonHome /var/tg2env
        WSGIPythonPath /var/tg2env/lib/python2.7
    ```
9. Start the Service
    ```
    * To enable WSGI
    sudo a2enmod wsgi
    * To enable site
    sudo a2ensite mercury.dwim.mx.conf
    Enabling site Enabling site c4neza.dwim.space.
To activate the new configuration, you need to run:
  service apache2 reload
To activate the new configuration, you need to run:
  service apache2 reload
    (After this will appear in "sites-enabled")
    sudo service apache2 restart
    ```

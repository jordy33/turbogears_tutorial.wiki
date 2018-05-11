Create Virtual Environment
```
virtualenv cygnusenv
cygnusenv/bin/pip3 install tg.devtools mysqlclient
cygnusenv/bin/pip3 uninstall webob
cygnusenv/bin/pip3 install webob==1.7.4
cygnusenv/bin/pip3 install nose
cygnusenv/bin/pip3 install coverage
```
Activate Environment
```
source cygnusenv/bin/activate
```
Create Project
```
gearbox quickstart -s -a -m cygnus
cd cygnus
```
Edit and change development.ini:
```
debug=false
host=0.0.0.0
sqlalchemy.url = mysql://gpscontrol:qazwsxedc@127.0.0.1/cygnus
```
Create file app.wsgi 
```
APP_CONFIG = "/home/jorge/public_wsgi/cygnus/production.ini"

#Setup logging
import logging.config
logging.config.fileConfig(APP_CONFIG)

#Load the application
from paste.deploy import loadapp
application = loadapp('config:%s' % APP_CONFIG)
```
Install Environment
```
python setup.py develop
```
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


```
pip3 install virtualenvwrapper
export WORKON_HOME=/home/jorge/public_wsgi
export VIRTUALENVWRAPPER_PYTHON=/home/jorge/Python-3.5.2/bin/python3
export PROJECT_HOME=$HOME/Devel
export p3=`which python3`
source /home/jorge/Python-3.5.2/bin/virtualenvwrapper.sh
```
```
mkvirtualenv --no-site-packages --python=$p3 cygnusenv
pip3 install tg.devtools mysqlclient
pip3 uninstall webob
pip3 install webob==1.7.4
pip3 install nose
pip3 install coverage
```
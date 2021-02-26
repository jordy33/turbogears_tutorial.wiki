Creating a project using Turbogears:
```
cd ~  
mkvirtualenv --no-site-packages myprojectenv
```
Next you have to install Turbogears 2.3 and mysql client 
Warning!!
(don't execute the next line) because it will bring another version of turbogears
```
pip3 install tg.devtools==2.3.12 mysqlclient 
```
It wont work 'cause turbo gears currently is 2.4 and this guide is for TG 2.3
Instead you must create a newfile called requirements.txt and insert the following:
```
alembic==1.4.2
Babel==2.8.0
backlash==0.1.4
Beaker==1.11.0
crank==0.8.1
decorator==4.4.2
FormEncode==2.0.0a1
gearbox==0.1.1
Kajiki==0.8.2
Mako==1.1.2
MarkupSafe
mysqlclient==1.4.6
nine==1.1.0
PasteDeploy==1.5.2
Pygments==2.2.0
python-dateutil==2.8.1
python-editor==1.0.4
pytz==2019.3
repoze.lru==0.7
repoze.who==2.3
six==1.14.0
speaklater==1.3
sprox==0.11.1
SQLAlchemy==1.3.15
Tempita==0.5.2
tg.devtools==2.3.12
tgext.admin==0.7.4
tgext.crud==0.9.0
tgext.debugbar==0.3.0
transaction==3.0.0
TurboGears2==2.3.12
tw2.core==2.2.9
tw2.forms==2.2.6
WebHelpers2==2.0
WebOb==1.7.4
WebTest==1.4.3
zope.interface==5.0.2
zope.sqlalchemy==1.1
```
Then execute the following command:
```
pip install -r requirements.txt
```

The following command will create all the project files and structure according the parameters passed  
```
gearbox quickstart -s -a -m myprojectname  
cd myprojectname
```

### Gearbox optional arguments:
```
The quickstart command creates the Turbogears project also the command provides a bunch of options 
to choose which template engine to use, which database engine to use various other options:

optional arguments:
  -a, --auth            add authentication and authorization support
  -n, --noauth          No authorization support
  -m, --mako            default templates mako
  -j, --jinja           default templates jinja
  -k, --kajiki          default templates kajiki
  -g, --geo             add GIS support
  -p PACKAGE, --package PACKAGE
                        package name for the code
  -s, --sqlalchemy      use SQLAlchemy as ORM
  -i, --ming            use Ming as ORM
  -x, --nosa            No SQLAlchemy
  --disable-migrations  disable sqlalchemy-migrate model migrations
  --enable-tw1          use toscawidgets 1.x in place of 2.x version
  --skip-tw             Disables ToscaWidgets
  --skip-genshi         Disables Genshi default template
  --minimal-quickstart  Throw away example boilerplate from quickstart project
```

The following command will install all the modules required in the project: 
```
pip install -e .  
```
Modify the file development.ini (created within the project structure) and change:
```  
sqlalchemy.url = sqlite:///%(here)s/devdata.db
```  
with (Substitute <myuser> <mypassword> and <mydatabase> with your own parameters.  

```  
sqlalchemy.url = mysql://<myuser>:<mypassword>@127.0.0.1/<mydatabase>
```  

Example:
```
sqlalchemy.url = mysql://gpscontrol:1234@127.0.0.1/myprojectname
```

## NOTE: You must create the database with the following command inside mysql terminal client:
```
mysql -u gpscontrol -p
```
And inside:
```
create database myprojectname;
```

Optionally you can change host and port
```  
host = 0.0.0.0
port = 2000
```  

This will allow to be accessed in all networks on the port 2000

* Its necessary to have a production file just copy the development.ini (is the same format)  
```
cp development.ini production.ini  
```
Edit production.ini and change debug to false.
The gearbox setup-app command runs the websetup.setup_app function of your project to initialize the database schema and data.
By default the setup-app command is run on the development.ini file, to change this provide a different one to the --config option:


* The following command will initialize the database (Make sure MySQL server is running). 
```
gearbox setup-app -c development.ini
```

The serve command provides a bunch of options to start the serve in daemon mode, automatically restart the application whenever the code changes and many more:

```
optional arguments:
  -c CONFIG_FILE, --config CONFIG_FILE
                        application config file to read (default:
                        development.ini)
  -n NAME, --app-name NAME
                        Load the named application (default main)
  -s SERVER_TYPE, --server SERVER_TYPE
                        Use the named server.
  --server-name SECTION_NAME
                        Use the named server as defined in the configuration
                        file (default: main)
  --daemon              Run in daemon (background) mode
  --pid-file FILENAME   Save PID to file (default to gearbox.pid if running in
                        daemon mode)
  --reload              Use auto-restart file monitor
  --reload-interval RELOAD_INTERVAL
                        Seconds between checking files (low number can cause
                        significant CPU usage)
  --monitor-restart     Auto-restart server if it dies
  --status              Show the status of the (presumably daemonized) server
  --user USERNAME       Set the user (usually only possible when run as root)
  --group GROUP         Set the group (usually only possible when run as root)
  --stop-daemon         Stop a daemonized server (given a PID file, or default
                        gearbox.pid file)
```
* The following command will start the project in production mode (will run without debug)  

```
gearbox serve -c production.ini --reload  
```
or  

* The following command will start the project in development mode (will run with debug)  
```
gearbox serve -c development.ini --reload    
```
or  
    
* The following command will start the project in production mode daemon (will run in the background)      
```
gearbox serve -c production.ini --daemon
```
or  
  
* The following command will stop the project in production mode daemon        
```
gearbox serve -c production.ini --stop-daemon
```

### WSGI
![WSGI](https://github.com/jordy33/turbogears_tutorial/blob/master/images/web-browser-server-wsgi.png)
WSGI is by design a simple standard interface for running Python code. WSGI stands for (Web Server Gateway Inteface)

A WSGI container is a separate running process that runs on a different port than your web server.
Your web server is configured to pass requests to the WSGI container which runs your web application, then pass the response (in the form of HTML) back to the requester

If you're using a standard web framework such as Turbo Gears,Django, Flask, or Bottle, or almost any other current Python framework, you don't need to worry about how frameworks implement the application side of the WSGI standard. Likewise, if you're using a standard WSGI container such as Green Unicorn, uWSGI, mod_wsgi, cherrypy,gevent,twisted,werkzeug, etc... you can get them running without worrying about how they implement the WSGI standard.


### Changing HTTP Server in Turbo Gears
gearbox serve will look for the [server:main] configuration section to choose which server to run and one which port and address to listen.

Any PasteDeploy compatible server can be used, by default the egg:gearbox#wsgiref one is used, which is single threaded and based on python wsgiref implementation.

This server is idea for debugging as being single threaded removes concurrency issues and keeps around request local data, but should never be used on production.

On production system you might want to use egg:gearbox#cherrypy or egg:gearbox#gevent servers which run the application on CherryPy and Gevent, it is also possible to use other servers like Waitress (egg:waitress#main) if available.

## TGShell
The gearbox tgshell command will load a TurboGears application and start an interactive shell inside the application.

The application to load is defined by the configuration file, by default development.ini is used, to load a different application or under a different configuration provide a configuration file using the --config option:

`$ gearbox tgshell -c production.ini`
The tgshell command provides an already active fake request which makes possible to call functions that depend on tg.request, it is also provided an app object through which is possible to make requests:

```objc
$ gearbox tgshell -c production.ini
TurboGears2 Interactive Shell
Python 2.7.3 (default, Aug  1 2012, 05:14:39)
[GCC 4.6.3]

  All objects from myapp.lib.base are available
  Additional Objects:
  wsgiapp    -  This project's WSGI App instance
  app        -  WebTest.TestApp wrapped around wsgiapp

>>> import tg
>>> tg.request
<Request at 0x3c963d0 GET http://localhost/_test_vars>
>>> app.get('/data.json').body
'{"params": {}, "page": "data"}'
>>> model.DBSession.query(model.User).first()
<User: name=manager, email=manager@somedomain.com, display=Example manager>
```

[[Back](https://github.com/jordy33/turbogears_tutorial/wiki)]
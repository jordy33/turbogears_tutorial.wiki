Step 1. Install the following with ubuntu 16.04

```
sudo apt-get update
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install certbot
sudo certbot certonly --standalone -d instala.dwim.mx
cd /etc/letsencrypt/live/instala.dwim.mx
mkdir ~/certs
cd certs
mv cert.pem cert.old
 mv privkey.pem privkey.old
cp /etc/letsencrypt/live/road-dwim.dwim.mx/cert.pem .
cp /etc/letsencrypt/live/road-dwim.dwim.mx/privkey.pem .
supervisorctl restart all
```

Modify the tornado configuration:
```
from tornado.wsgi import WSGIContainer
from tornado.httpserver import HTTPServer
from tornado.ioloop import IOLoop
from manage import app
import os
basedir = os.path.abspath(os.path.dirname(__file__))

app.debug = False
#print(basedir)
http_server = HTTPServer(WSGIContainer(app))

http_server = HTTPServer(WSGIContainer(app), ssl_options={
    "certfile": os.path.join(basedir+"/cert/", "cert.pem"),
    "keyfile": os.path.join(basedir+"/cert/", "privkey.pem"),
})
#http_server.listen(80)
http_server.listen(443)
IOLoop.instance().start()
```
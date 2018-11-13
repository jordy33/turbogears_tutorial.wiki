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

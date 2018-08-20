### Stop haproxy and apache
```
sudo service apache2 stop
sudo service haproxy stop
```

### Create certs

```
sudo certbot certonly --standalone -d dudewhereismy.com.mx -d www.dudewhereismy.com.mx -d sun.dudewhereismy.com.mx -d stomp.dudewhereismy.com.mx -d pluto.dudewhereismy.com.mx -d venus.dudewhereismy.com.mx -d mercury.dudewhereismy.com.mx -d earth.dudewhereismy.com.mx -d cygnus.dudewhereismy.com.mx -d orion.dudewhereismy.com.mx -d jupiter.dudewhereismy.com.mx
```

### Update certs
```
DOMAIN='dudewhereismy.com.mx' sudo -E bash -c 'cat /etc/letsencrypt/live/$DOMAIN/fullchain.pem /etc/letsencrypt/live/$DOMAIN/privkey.pem > /etc/haproxy/certs/$DOMAIN.pem'
```

Rabbit directory

```
cd /home/wsgi/certs
cp /etc/letsencrypt/live/dudewhereismy.com.mx/cert.pem .
cp /etc/letsencrypt/live/dudewhereismy.com.mx/privkey.pem .
cp /etc/letsencrypt/live/dudewhereismy.com.mx/chain.pem ./cacert.pem
```

Restart Rabbit
```
sudo service rabbitmq-server stop
sudo service rabbitmq-server start
```

Start Services
```
sudo service apache2 start
sudo service haproxy start
```
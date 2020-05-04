### Step 1: Stop Services:
```
sudo service apache2 stop
sudo service haproxy stop
sudo service rabbitmq-server stop
```
### Step 2: Create certificates
```
sudo certbot --server https://acme-v02.api.letsencrypt.org/directory -d *.dudewhereismy.mx --manual --preferred-challenges dns-01 certonly
```
Add sunserver.site to dns solving

Command:
```
sudo certbot certonly --manual -d *.sunserver.site -d sunserver.site --agree-tos --no-bootstrap --manual-public-ip-logging-ok --preferred-challenges dns-01 --server https://acme-v02.api.letsencrypt.org/directory
```

To non-interactively renew *all* of your certificates, run
   "certbot renew"

```
Certbot can obtain and install HTTPS/TLS/SSL certificates.  By default,
it will attempt to use a webserver both for obtaining and installing the
certificate. 
certbot: error: unrecognized arguments: --manueal
root@test:~# certbot --server https://acme-v02.api.letsencrypt.org/directory -d *.dudewhereismy.mx --manual --preferred-challenges dns-01 certonly
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Plugins selected: Authenticator manual, Installer None
Starting new HTTPS connection (1): acme-v02.api.letsencrypt.org
Obtaining a new certificate
Performing the following challenges:
dns-01 challenge for dudewhereismy.mx

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
NOTE: The IP of this machine will be publicly logged as having requested this
certificate. If you're running certbot in manual mode on a machine that is not
your server, please ensure you're okay with that.

Are you OK with your IP being logged?
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
(Y)es/(N)o: Y

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Please deploy a DNS TXT record under the name
_acme-challenge.dudewhereismy.mx with the following value:

rF9Pc7WVKYxyOiNndvb9weQmvShcCFGzpZf320Utg0g

Before continuing, verify the record is deployed.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Press Enter to Continue

```
### Step 3 Go to akky and deploy the DNS record

```
Go To akky and deploy the TXT record
_acme-challenge.dudewhereismy.mx with the value rF9Pc7WVKYxyOiNndvb9weQmvShcCFGzpZf320Utg0g
```
### Step 4: Check the TXT record is alive
```
dig -t txt _acme-challenge.dudewhereismy.mx
```
### Check Response
```
;; ANSWER SECTION:
_acme-challenge.dudewhereismy.mx. 300 IN TXT	"rF9Pc7WVKYxyOiNndvb9weQmvShcCFGzpZf320Utg0g"
```

If the response is alive continue to the next step

```
Waiting for verification...
Resetting dropped connection: acme-v02.api.letsencrypt.org
Resetting dropped connection: acme-v02.api.letsencrypt.org
Cleaning up challenges
Press Enter to Continue
Waiting for verification...
Cleaning up challenges

IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/dudewhereismy.mx-0010/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/dudewhereismy.mx-0010/privkey.pem
   Your cert will expire on 2019-11-07. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot
   again. To non-interactively renew *all* of your certificates, run
   "certbot renew"
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
   Donating to EFF:                    https://eff.org/donate-le
```
### Step 4 

Copy the certificates update de DOMAIN variable with the live directory trailing (-0010). Depending where certo bot install the new certificates

```
sudo DOMAIN='dudewhereismy.mx-0010' sudo -E bash -c 'cat /etc/letsencrypt/live/$DOMAIN/fullchain.pem /etc/letsencrypt/live/$DOMAIN/privkey.pem > /etc/haproxy/certs/dudewhereismy.mx.pem'
```
### Step 5 

Update the certificates

```
sudo cp /home/wsgi/Python-3.5.2/lib/python3.5/site-packages/pip/_vendor/certifi/cacert.pem  /home/wsgi/certs/.
sudo cp /etc/letsencrypt/live/dudewhereismy.mx-0010/cert.pem /home/wsgi/certs/.
sudo cp /etc/letsencrypt/live/dudewhereismy.mx-0010/privkey.pem /home/wsgi/certs/.
sudo chmod -R go-rwx /etc/haproxy/certs
```

### Step 6

Start Services

```
sudo service apache2 start
sudo service haproxy start
sudo service rabbitmq-server start
```
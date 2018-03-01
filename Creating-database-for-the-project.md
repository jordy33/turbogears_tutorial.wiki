## Setup mysql

mysql -u root -p
```objc
CREATE USER 'myuser'@'localhost' IDENTIFIED BY 'mypassword';
GRANT ALL PRIVILEGES ON * . * TO 'myuser'@'localhost';
```
mysql -u myuser -p
```objc
create database mydatabase
```

[[Back](https://github.com/jordy33/turbogears_tutorial/wiki)]
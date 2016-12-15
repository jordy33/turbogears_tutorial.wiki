## Download and Install MySQL:

http://dev.mysql.com/downloads/mysql/

### Enable Terminal command:

echo 'export PATH=/usr/local/mysql/bin:$PATH' >> ~/.bash_profile

### Change provisional password:

mysql -u root -p  

### Type provisional password and change password with the line below:  

SET PASSWORD = PASSWORD('your_new_password');

* Setup mysql

mysql -u root -p
```objc
CREATE USER 'myuser'@'localhost' IDENTIFIED BY 'qazwsxedc';
GRANT ALL PRIVILEGES ON * . * TO 'myuser'@'localhost';
```
mysql -u myuser -p
```objc
create database mydatabase
```
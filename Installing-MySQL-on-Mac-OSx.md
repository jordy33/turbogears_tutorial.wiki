## Download and Install MySQL:
Version: MySQL Community Server 5.7.22
(look for previous versions)

http://dev.mysql.com/downloads/mysql/

### Open Terminal and paste the following:
```
echo 'export PATH=/usr/local/mysql/bin:$PATH' >> ~/.bash_profile
```
Catalina:
```
echo 'export PATH=/usr/local/mysql/bin:$PATH' >> ~/.zshrc
```

### Change provisional password:
```
mysql -u root -p  
```
### Type provisional password and change password with the line below:  
```
SET PASSWORD = PASSWORD('your_new_password');
```
[[Back](https://github.com/jordy33/turbogears_tutorial/wiki)]
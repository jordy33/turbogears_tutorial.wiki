Mac Install Python3 (version 3.5.4)

[Download here](https://www.python.org/downloads/mac-osx/)

Open Terminal
```
sudo -i
sudo pip uninstall virtualenv
sudo pip uninstall virtualenvwrapper
cd ~
curl 'https://bootstrap.pypa.io/get-pip.py' > get-pip.py
sudo python get-pip.py
vim ~/.bash_profile
```
At the end of the file insert the following:
```
export p3=`which python3`
```
Exit teminal and open new terminal
Install virtualenv
```
sudo pip install virtualenv
sudo pip install virtualenvwrapper
```

Test how to create a new virtual environment with python 3 (the new library is mysqlclient)
Check that MySQL-python now is not present. MySQL-python will only run with python 2 (with python3 is discarded)
```
mkvirtualenv --python=$p3 
pip install tg.devtools mysqlclient 
```

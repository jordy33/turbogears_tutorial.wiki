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
export p3=/Library/Frameworks/Python.framework/Versions/3.5/bin/export export p3==`which python`
```
Exit teminal and open new terminal
Create new virtual env with python 3
```
mkvirtualenv --python=$p3 
pip install tg.devtools mysqlclient 
```
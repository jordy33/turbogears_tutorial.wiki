Mac Install Python3 (version 3.5.2)

[Download here](https://www.python.org/downloads/mac-osx/)

Download six from [[here](https://test.pypi.org/project/six/#files)]
Unpack and Install with the following command:
```
python setup.py install
```


Open Terminal
```

sudo -i
sudo pip uninstall virtualenv
sudo pip uninstall virtualenvwrapper
cd ~
curl 'https://bootstrap.pypa.io/get-pip.py' > get-pip.py
sudo python get-pip.py
```

Exit terminal and open new terminal
At the end of the file insert the following:
```
nano ~/.bash_profile
export p3=`which python3`
```
Save the file with ctrl-x

Install virtualenv
```
sudo pip install virtualenv
sudo pip install virtualenvwrapper
```
Exit terminal and open a new one.

Test how to create a new virtual environment with python 3 (the new library is mysqlclient)
Check that MySQL-python is not required. MySQL-python will only run with python 2 (with python3 is discarded)
```
mkvirtualenv --no-site-packages --python=$p3 myproyenv
pip install tg.devtools mysqlclient 
pip uninstall webob
pip install webob==1.7.4
pip install nose
pip install coverage
```


Catalina
```
pip install mysql-connector-python
```


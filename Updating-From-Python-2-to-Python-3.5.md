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
You must install MySQL in order to mysqlclient to successfuly install

```
mkvirtualenv --no-site-packages --python=$p3 myproyenv
pip install tg.devtools mysqlclient 
pip uninstall webob
pip install webob==1.7.4
pip install nose
pip install coverage
```

### Installation for MAC OS High Sierra
```
cd ~
curl 'https://bootstrap.pypa.io/get-pip.py' > get-pip.py
sudo python get-pip.py
sudo pip install -U --ignore-installed six
sudo pip install virtualenv
sudo pip install virtualenvwrapper
```
### Edit bash
```
nano ~/.bash_profile
```
### Insert the following
```
export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python
export p3=`which python3`
export WORKON_HOME=$HOME/.virtualenvs
export PROJECT_HOME=$HOME/Devel
source /usr/local/bin/virtualenvwrapper.sh
```

### Restart Terminal

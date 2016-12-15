![Fish Bowl](https://github.com/jordy33/turbogears_tutorial/blob/master/images/pythonvirtualenv.png)
### What is virtualenv?
virtualenv is a tool that allows you to create isolated Python environments, which can be quite helpful when you have different projects with differing requirements. As this is the case with many Mozilla Web QA projects it can be indispensable when working on those.
### What is virtualenvwrapper?
virtualenvwrapper is just that, a wrapper utility around virtualenv that makes it even easier to work with. I admit that I have never used virtualenv without virtualenvwrapper, and I do not intend to. For that reason this post will only cover working with virtualenv via virtualenvwrapper. Note also that virtualenvwrapper is a set of shell functions that are guaranteed to work in the following shells:
### Installation
Both virtualenv and virtualenvwrapper can be installed via pip. Install virtualenv first and then virtualenvwrapper. Use the following commands to install them:

Only if you are on a Mac OSX execute the below command: (This is because OS X El Capitan/Sierra ships with six 1.4.1) 

```
sudo pip install --ignore-installed six
```
In Ubuntu or Mac OSx:
```
pip install virtualenv
pip install virtualenvwrapper
```
### Configuration
In order to use virtualenvwrapper you should add two lines to your shell startup file at ~ directory.  

(For Mac OSX edit): .bash_profile  
(For Ubuntu Debian edit):  .bashrc  

```
export WORKON_HOME=$HOME/.virtualenvs
source /usr/local/bin/virtualenvwrapper.sh
```
The first line tells virtualenvwrapper where to store the virtualenvs that will be created and used. The example above stores them in a folder called .virtualenvs inside your home folder. The first line runs the shell script to set up the virtualenvwrapper commands and should point to the location where virtualenvwrapper was installed.
There are a lot of commands available with virtualenvwrapper, all of which are well documented. In my experience, the following are the commands you will use most often:
```
mkvirtualenv - used to create a new virtual environment. When you create a new environment it automatically becomes the active environment.
rmvirtualenv - used to remove an existing virtual environment. The environment must be deactivated (see below) before it can be removed.
workon - used to activate a virtual environment. Will also list all existing virtual environments if no argument is passed.
deactivate - used to deactivate the currently active virtual environment. Note that workon will automatically deactivate the current environment before activating a new one.
```
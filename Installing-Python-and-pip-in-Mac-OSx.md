If you have Mac Os Catalina

You don't need to install python3 it comes bundle with python 3.7.3

If you have an older Mac follow the above procedure:

This tutorial will cover setting up a Python Environment from scratch on a Mac.
Install Python
Python comes installed on the latest Mac OS versions. To see if you already have Python installed, type Command+SpaceBar to bring up search, and search for “Terminal”. Locate your Python installation on the command line by typing:  

$ which python  

If a path to python shows up (likely /usr/bin/python), you have python already and do NOT need to install it. If you saw no output, you need to install python. You are welcome to use either Python 2 or Python 3, but for the sake of this tutorial we are using Python 2.7. Download Python 2.7 for Mac from the official Python website here. Once the download is done, click on the package and follow along with the install wizard.  

Install Pip  
Pip is a package manager. A package manager is a tool that is used to keep your third-party libraries managed in a simple and orderly way on your machine.  
Go [here](https://github.com/jordy33/turbogears_tutorial/blob/master/misc/get-pip.py) to download the script get-pip.py or clone/Download this repository to your computer. The get-pip.py is located in the misc subdirectory. Save it to your Downloads directory.  
On the command line, navigate to your Downloads directory and use python to run the get-pip.py script.  

$ cd ~/Downloads  
$ sudo python get-pip.py  
After the installation has finished, run  

$ pip freeze  

If you see a list of contents, or nothing at all, that’s good! That means that you successfully ran the pip command. If you see a bunch of errors, that’s bad.  
FYI: The command we just ran, pip freeze is how you ask pip to show you all of the packages that you have installed. That’s why it’s ok if you saw nothing when you ran the command. That just means you haven’t installed any packages yet.  
Congrats! We now have the ability to easily install third-party packages.  

[[Back](https://github.com/jordy33/turbogears_tutorial/wiki)]
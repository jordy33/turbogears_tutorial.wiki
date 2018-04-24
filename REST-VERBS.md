### Rest Verbs

Download SOAP UI from [here](https://www.soapui.org/downloads/soapui.html) and install
It will be used for testing the verbs PUT,POST,DELETE

In Controllers folder add pets.py then add the following:
```
# -*- coding: utf-8 -*-
"""The base Controller API."""

from tg import RestController
from tg import expose

__all__ = ['PetsController']


class PetsController(RestController):

    @expose('json')
    def get_all(self):
        return dict(name='Boony',breed='Dog')

    @expose('json')
    def post(self, name,breed):
        print("POST Name: {} Breed: {}".format(name,breed))
        return dict(name=name,breed=breed)

    @expose('json')
    def put(self, name,breed):
        print("PUT Name: {} Breed: {}".format(name,breed))
        return dict(name=name,breed=breed)
    
    @expose('json')
    def post_delete(self, name,breed):
        print("DELETE Name: {} Breed: {}".format(name,breed))
        return dict(name=name,breed=breed)
```
At top of root.py add the following:
```
from myprojectname.controllers.pets import PetsController
```
In the Root Controller class add:
```
pets = PetsController()
```
Test the code:
```
http://localhost:8080/pets
```
Will Reply
```
{"breed": "Dog", "name": "Boony"}
```
For the other verbs use soap UI

Create new project:

![](https://github.com/jordy33/turbogears_tutorial/blob/master/images/newproject.png?raw=true)

Do a Post:

![](https://github.com/jordy33/turbogears_tutorial/blob/master/images/postexample.png?raw=true)

Check output:

![](https://github.com/jordy33/turbogears_tutorial/blob/master/images/postoutput.png?raw=true)
# Export data to a coma separated values
In controllers update secure.py with the following code:
```
# -*- coding: utf-8 -*-
"""Sample controller with all its actions protected."""
from tg import expose, flash
from tg.i18n import ugettext as _, lazy_ugettext as l_
from tg.predicates import has_permission

from myprojectname.lib.base import BaseController
##
from myprojectname.model.auth import User
from myprojectname.lib.utils import ExportCVS
from myprojectname.model import DBSession
from tg import predicates,url
##
__all__ = ['SecureController']

class SecureController(BaseController):
    """Sample controller-wide authorization"""

    # The predicate that must be met for all the actions in this controller:
    allow_only = predicates.not_anonymous()

    @expose('myprojectname.templates.index')
    def index(self):
        """Let the user know that's visiting a protected controller."""
        flash(_("Secure Controller here"))
        return dict(page='index')

    @expose('myprojectname.templates.index')
    def some_where(self):
        """Let the user know that this action is protected too."""
        return dict(page='some_where')

    @expose('myprojectname.templates.csv')
    def csv(self):
        list=[]
        allrecords = DBSession.query(User).all()
        for item in allrecords:
            list.append(str(item.user_id)+","+item.user_name+","+item.email_address+","+item.display_name+'\n')
        file_name=ExportCVS.create(list,"users","/secc/csv")
        print("file_name:{}".format(file_name))
        return dict(file_name=file_name)
```
```
```

```
```

```
```

```
```


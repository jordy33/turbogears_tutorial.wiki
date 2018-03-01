Create the file tables.py in the model folder. Then add the following class:

```
from sqlalchemy import Column, Integer, Unicode
from myprojectname.model import DeclarativeBase

class Tracker(DeclarativeBase):
    __tablename__ = 'tracker'
    id = Column(Integer, primary_key=True)
    imei = Column(Unicode(16))
    ticket = Column(Integer)
    name = Column(Unicode(50))
```

Edit the file \_\_init\_\_.py under model folder and add the following line at the bottom:

```
from myprojectname.model.tables import Tracker
```
Then create the table:
```
gearbox setup-app -c development.ini
```

Enter in TG Shell:  
  
gearbox tgshell -c production.ini  

Add a Record:  
```
from myprojectname.model.tables import Tracker
from myprojectname.model import DBSession
import transaction

newitem=Tracker()  
newitem.imei=u"0011223344556677"  
newitem.ticket=57   
newitem.name=u"Diego"  
DBSession.add(newitem)  
DBSession.flush() 
transaction.commit()
```

Display all Records:  
```
allrecords=DBSession.query(Tracker).all()
for item in allrecords:
    print(item.id)
    print(item.imei)
    print(item.ticket)
    print(item.name)
```

Add another Record:  
```
newitem=Tracker()  
newitem.imei=u"9988776655443322"  
newitem.ticket=22 
newitem.name=u"Maria"  
DBSession.add(newitem)  
DBSession.flush() 
transaction.commit()
```
Display again using the above code.

Query specifics:
```
query=DBSession.query(Tracker).filter_by(imei=u"0011223344556677").first()
if query is not None:
    print(query.id)
    print(query.imei)
    print(query.ticket)
    print(query.name)
```
Query specifics:
```
query=DBSession.query(Tracker).filter_by(imei=u"0011223344556677").all()
for item in query:
    print(item.id)
    print(item.imei)
    print(item.ticket)
    print(item.name)
```
Query specifics AND:
```
query=DBSession.query(Tracker).filter_by(imei=u"0011223344556677",id=0).all()
for item in query:
    print(item.id)
    print(item.imei)
    print(item.ticket)
    print(item.name)
```
Query specifics OR:
```
from sqlalchemy import or_
query=DBSession.query(Tracker).filter(or_(Tracker.imei==u"0011223344556677",Tracker.imei==u"9988776655443322"))
for item in query:
    print(item.id)
    print(item.imei)
    print(item.ticket)
    print(item.name)
```

Query specifics AND OR:
```
from sqlalchemy import or_
query=DBSession.query(Tracker).filter_by(ticket=57).filter(or_(Tracker.imei==u"0011223344556677",Tracker.imei==u"9988776655443322"))
for item in query:
    print(item.id)
    print(item.imei)
    print(item.ticket)
    print(item.name)
```
Delete one Record:
```
item=DBSession.query(Tracker).filter_by(imei=u"0011223344556677").first()
if item is not None:
    DBSession.delete(item)
    DBSession.flush()
    transaction.commit()
    print("Deleted")
```
Update Records:
```
item=DBSession.query(Tracker).filter_by(imei=u"9988776655443322").first()
item.name=u"Pedro"
DBSession.flush()
transaction.commit()
```
Delete all Records:
```
item=DBSession.query(Tracker).delete()
DBSession.flush()
transaction.commit()
```

[[Back](https://github.com/jordy33/turbogears_tutorial/wiki)]
Create the file tables.py in the model folder. Then add the following class:

```
from sqlalchemy import Column, Integer, Unicode
from myprojectname.model import DeclarativeBase

class PruebaDiego(DeclarativeBase):
    __tablename__ = 'diegoprueba'
    id = Column(Integer, primary_key=True)
    imei = Column(Unicode(16))
    ticket = Column(Integer)
    nombre = Column(Unicode(50))
```

Edit model.__init__.py
add the following line:
```
from myprojectname.model.tables import PruebaDiego
```
Then create the table:
```
gearbox setup-app -c development.ini
```

Enter in TG Shell:  
  
gearbox tgshell -c production.ini  

Add a Record:  
```
from myprojectname.model.tables import PruebaDiego
from myprojectname.model import DBSession
import transaction

newitem=PruebaDiego()  
newitem.imei=u"0011223344556677"  
newitem.ticket=57   
newitem.nombre=u"Diego"  
DBSession.add(newitem)  
DBSession.flush() 
transaction.commit()
```

Display all Records:  
```
allrecords=DBSession.query(PruebaDiego).all()
for item in allrecords:
    print(item.id)
    print(item.imei)
    print(item.ticket)
    print(item.nombre)
```

Add another Record:  
```
newitem=PruebaDiego()  
newitem.imei=u"9988776655443322"  
newitem.ticket=22 
newitem.nombre=u"Maria"  
DBSession.add(newitem)  
DBSession.flush() 
transaction.commit()
```
Display again using the above code.

Query specifics:
```
query=DBSession.query(PruebaDiego).filter_by(imei=u"0011223344556677").first()
if query is not None:
    print(query.id)
    print(query.imei)
    print(query.ticket)
    print(query.nombre)
```
Query specifics:
```
query=DBSession.query(PruebaDiego).filter_by(imei=u"0011223344556677").all()
for item in query:
    print(item.id)
    print(item.imei)
    print(item.ticket)
    print(item.nombre)
```
Query specifics AND:
```
query=DBSession.query(PruebaDiego).filter_by(imei=u"0011223344556677",id>0).all()
for item in query:
    print(item.id)
    print(item.imei)
    print(item.ticket)
    print(item.nombre)
```
Query specifics OR:
```
from sqlalchemy import or_
query=DBSession.query(PruebaDiego).filter(or_(PruebaDiego.imei==u"0011223344556677",PruebaDiego.imei==u"9988776655443322"))
for item in query:
    print(item.id)
    print(item.imei)
    print(item.ticket)
    print(item.nombre)
```

Query specifics AND OR:
```
from sqlalchemy import or_
query=DBSession.query(PruebaDiego).filter_by(ticket=57).filter(or_(PruebaDiego.imei==u"0011223344556677",PruebaDiego.imei==u"9988776655443322"))
for item in query:
    print(item.id)
    print(item.imei)
    print(item.ticket)
    print(item.nombre)
```
Delete one Record:
```
item=DBSession.query(PruebaDiego).filter_by(imei=u"0011223344556677").first()
if item is not None:
    DBSession.delete(item)
    DBSession.flush()
    transaction.commit()
    print("Deleted")
```
Update Records:
```
item=DBSession.query(PruebaDiego).filter_by(imei=u"9988776655443322").first()
item.nombre=u"Pedro"
DBSession.flush()
transaction.commit()
```
Delete all Records:
```
item=DBSession.query(PruebaDiego).delete()
DBSession.flush()
transaction.commit()
```
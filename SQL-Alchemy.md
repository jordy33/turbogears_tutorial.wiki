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

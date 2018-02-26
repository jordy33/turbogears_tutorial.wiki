Suppose the following class:

```
class PruebaDiego(DeclarativeBase):
    __tablename__ = 'diegoprueba'
    id = Column(Integer, primary_key=True)
    imei = Column(Unicode(16))
    ticket = Column(Integer)
    nombre = Column(Unicode(50))
```

```
>>> newitem=model.PruebaDiego()  
>>> newitem.imei=u"0011223344556677"  
>>> newitem.ticket=57   
>>> newitem.nombre=u"Diego"  
>>> model.DBSession.add(newitem)  
>>> model.DBSession.flush() 
```
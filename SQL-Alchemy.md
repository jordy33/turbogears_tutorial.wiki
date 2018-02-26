```
>>> newitem=model.PruebaDiego()  
>>> newitem.imei=u"0011223344556677"  
>>> newitem.ticket=57   
>>> newitem.nombre=u"Diego"  
>>> model.DBSession.add(newitem)  
>>> model.DBSession.flush() 
```
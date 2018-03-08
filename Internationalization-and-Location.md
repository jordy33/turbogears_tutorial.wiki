### Commands

To fresh start a translation, you could use the following command to handle your locales:  

### init_catalog
Extract all the translatable strings from your project’s files by using the following command:  
(only one)
```
python setup.py extract_messages
```

You can extract all messages from the project with the following command:
```
python setup.py init_catalog -l [country code]
```
The country code could be es(Spanish), fr(France), zh_tw(Taiwan), jp(JAPAN), ru(Russian), or any other country code.  


### Compile Catalog
You can extract all messages from the project with the following command:
```
python setup.py compile_catalog
```
### Update Catalog
You can update the catalog with the following command:
```
python setup.py update_catalog
```
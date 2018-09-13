Install software server
Install Xvfd:
```
$ sudo apt-get install xvfb
```
Install Fonts:
```
$ sudo apt-get install xfonts-100dpi xfonts-75dpi xfonts-scalable xfonts-cyrillic
```
Install wkhtmltopdf:
```
$ sudo apt-get install wkhtmltopdf
````
Install flashplugin:
```
$ sudo apt-get install flashplugin-nonfree
```
Modify setup.py
**Add to install requires**
```
"pdfkit"
```
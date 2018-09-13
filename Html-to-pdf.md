### Install software for ubuntu 16.04

Install Xvfd:
```
$ sudo apt-get install xvfb
```
Install Fonts:
```
$ sudo apt-get install xfonts-100dpi xfonts-75dpi xfonts-scalable xfonts-cyrillic
```
Install flashplugin:
```
$ sudo apt-get install flashplugin-nonfree
```

Install wkhtmltopdf:
```
cd /tmp
wget https://downloads.wkhtmltopdf.org/0.12/0.12.5/wkhtmltox_0.12.5-1.xenial_amd64.deb
dpkg -i wkhtmltox_0.12.5-1.xenial_amd64.deb
````

Modify setup.py in Turbogears

**Add to install requires**
```
"pdfkit"
```

STEP 1

**Create utility.py in lib directory**
```
import regex
from pythonmercuryms.lib.helpers import whoami
import os,sys
from tg import abort
from pathlib import Path
import pdfkit
from tg import render_template

class URLunicode():
    def __init___(self):
        pass

    def decode(self,payload):
        self.ec = {"%u00b4":"´","%u00c0": "À", "%u00c1": "Á", "%u00c2": "Â", "%u00c3": "Ã", "%u00c4": "Ä", "%u00c5": "Å",
                   "%u00c6": "Æ", "%u00c7": "Ç", "%u00c8": "È", "%u00c9": "É", "%u00ca": "Ê", "%u00cb": "Ë",
                   "%u00cc": "Ì", "%u00cd": "Í", "%u00ce": "Î", "%u00cf": "Ï", "%u00d1": "Ñ", "%u00d2": "Ò",
                   "%u00d3": "Ó", "%u00d4": "Ô", "%u00d5": "Õ", "%u00d6": "Ö", "%u00d8": "Ø", "%u00d9": "Ù",
                   "%u00da": "Ú", "%u00db": "Û", "%u00dc": "Ü", "%u00dd": "Ý", "%u00df": "ß", "%u00e0": "à",
                   "%u00e1": "á", "%u00e2": "â", "%u00e3": "ã", "%u00e4": "ä", "%u00e5": "å", "%u00e6": "æ",
                   "%u00e7": "ç", "%u00e8": "è", "%u00e9": "é", "%u00ea": "ê", "%u00eb": "ë", "%u00ec": "ì",
                   "%u00ed": "í", "%u00ee": "î", "%u00ef": "ï", "%u00f0": "ð", "%u00f1": "ñ", "%u00f2": "ò",
                   "%u00f3": "ó", "%u00f4": "ô", "%u00f5": "õ", "%u00f6": "ö", "%u00f8": "ø", "%u00f9": "ù",
                   "%u00fa": "ú", "%u00fb": "û", "%u00fc": "ü", "%u00fd": "ý", "%u00ff": "ÿ"}
        nv=payload
        keyword_number = regex.search("%u00", payload)
        if keyword_number is not None:
            keywords_found = regex.finditer("%u00", payload)
            for element in keywords_found:
                ini = element.start()
                key=payload[ini:ini+6]
                if key in self.ec:
                    value=self.ec[key]
                else:
                    value=""
                nv=nv.replace(key,value)
        return nv

class ExportCVS():
    """
     Export CVS
    """
    @classmethod
    def create(cls, list,name,url):
        app_dir = os.getenv('MERCURY_DIR')
        cwd=os.getenv('MERCURY_DIR')
        np=cwd.rfind("/")+1
        who=whoami()
        if who=="":
            error="CSV Failure"
            reason="User not logged"
            message = "The following {} occured, this is due to {}, please DEBUG the url : {}".format(error, reason,url)
            abort(status_code=500, detail=message)
        file_name=cwd+"/"+cwd[np:].replace(".","")+"/public/"+who+"_"+name+".csv"

        my_file = Path(file_name)
        if my_file.is_file():
            os.remove(file_name)
        outfile = open(file_name, 'w')
        for item in list:
            outfile.write(item)
        outfile.close()
        return "/"+who+"_"+name+".csv"

class ExportPDF():
    """
     Export PDF
    """
    @classmethod
    def create(cls, list,name,url):
        cwd=os.getenv('MERCURY_DIR')
        np=cwd.rfind("/")+1
        who=whoami()
        if who=="":
            error="PDF Failure"
            reason="User not logged"
            message = "The following {} occured, this is due to {}, please DEBUG the url : {}".format(error, reason,url)
            abort(status_code=500, detail=message)
        file_name=cwd+"/"+cwd[np:].replace(".","")+"/public/"+who+"_"+name+".pdf"

        my_file = Path(file_name)
        if my_file.is_file():
            os.remove(file_name)


        ## PDF Generation ##

        options = {
            'page-width': '11.0in',
            'page-height': '8.5in',
            'margin-top': '0.1in',
            'margin-right': '0.1in',
            'margin-bottom': '0.1in',
            'margin-left': '0.1in',
            'encoding': "UTF-8",
            'quiet': '',
        }
        body = render_template({"list": list}, "mako", url)
        pdfkit.from_string(body, file_name, options=options)

        return "/"+who+"_"+name+".pdf"
```

STEP 2

**Add the following to test controller**

At top:
```
from tg import expose, render_template
from pythonmercuryms.lib.utililty import ExportCVS, ExportPDF
```
At bottom:
```
    @expose('pythonmercuryms.templates.test.pdf')
    def pdf(self):
        list=[]
        file_name=ExportPDF.create(list,"pdftest","pythonmercuryms.templates.test.pdfexample")
        return dict(file_name=file_name)
```

STEP 3

**Create pdf.mak in templates tests**

```
<style type="text/css">
</style>
<script type="text/javascript">
</script>

<div class="row">
  <div class="col-md-12">
    <div class="page-header">
      <h2>PDF Example</h2>
    </div>
  <div class="container" align="left">
      <a href='${h.url()}/${file_name}' download>
    <img border="0" src="${tg.url('/img/download.png')}" alt="Press here to Download" width="104" height="142">
    </a>
  </form>
  </div>
  </div>
</div>
```

STEP 4

**Create pdfExample.mak in templates tests with the following**

```
<p>Hello</p>
<p>World</p>
```


STEP 5:

** Add to master.mak the following**
```
<button onclick="openTab('${_('pdf')}','${h.url()}/test/pdf/')" title="PDF">${_('pdf')}</button>
```
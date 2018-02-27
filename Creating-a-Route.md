# State of Mexico's weather

Paste the following code into the python console:

```
import requests
url="http://api.openweathermap.org/data/2.5/weather?id=3523272&appid=d0aa2d3106f2aa9e95523348582e2d6c&units=metric&lang=es"
r=requests.get(url)
print(r.status_code)
print(r.json())
json=r.json()
temperature=json['main']['temp']
pressure=json['main']['pressure']
humidity=json['main']['humidity']
```

Add the following to root.py:  

```
    @expose('myprojectname.templates.weather')
    def weather(self):
        url = "http://api.openweathermap.org/data/2.5/weather?id=3523272&appid=d0aa2d3106f2aa9e95523348582e2d6c&units=metric&lang=es"
        r = requests.get(url)
        json = r.json()
        temperature = json['main']['temp']
        pressure = json['main']['pressure']
        humidity = json['main']['humidity']
        return dict(temperature=temperature,pressure=pressure,humidity=humidity)
```

Add weather.mak to templates folder:

```
<HTML>
    <HEAD>
    <TITLE>Weather</TITLE>
    </HEAD>
    <BODY BGCOLOR="FFFFFF">
        <CENTER><IMG SRC="https://goldentroutwilderness.files.wordpress.com/2012/01/various-weather.jpg" height="220" width="220" ALIGN="BOTTOM"> </CENTER>
        <HR>
        <H1>State of Mexico's Weather</H1>
        <p>Temperature: ${temperature} Celcius</p>
        <p>Pressure: ${pressure} Mb </p>
        <p>Humisity: ${humidity} %</p>
    </BODY>
</HTML>
```

Add the following to root.py
```
    @expose('json')
    def jsonweather(self):
        """Handle the 'about' page."""
        url = "http://api.openweathermap.org/data/2.5/weather?id=3523272&appid=d0aa2d3106f2aa9e95523348582e2d6c&units=metric&lang=es"
        r = requests.get(url)
        json = r.json()
        temperature = json['main']['temp']
        pressure = json['main']['pressure']
        humidity = json['main']['humidity']
        return dict(temperature=temperature,pressure=pressure,humidity=humidity)
```
To view:
```
http://localhost:8080/weather
http://localhost:8080/jsonweather
```
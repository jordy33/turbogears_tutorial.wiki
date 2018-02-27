# State of Mexico's weather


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

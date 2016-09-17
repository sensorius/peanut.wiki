Welcome to the peanut wiki!

The peanut repository on GitHub is used to publish _TheSquirrelCafe's_ source code. 
Source code is written in Python which will run on a Raspberry Pi, in a 'C' like language using the Arduino IDE in conjunction with a ESP8266 micro controller and in MatLab's language to take advantage of ThingSpeak to store, visualize and analyze data.

The Raspberry Pi is responsible to monitore the squirrel feeder's lid and to capture an image whenever a squirrel grabbed a nut. After a image has been taken it is posted on Twitter.

The ESP8266 continuously reads temperature and humidity using a DHT22 sensor. The data is published every 5 minutes on [ThingSpeak](https://thingspeak.com/channels/145242).



Cheers,
Carsten

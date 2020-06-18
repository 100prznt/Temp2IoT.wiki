To program the WeMos D1 mini with the Arduino IDE, the following settings must be made once.

1. Download der Arduino IDE
2. Install the ESP8266 Board Manager
3. Install the ESP8266 Library

## 1. Install the Arduino IDE
[https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software) 

## 2. Install the ESP8266 Board Manager
In the Arduino IDE, go to File > Preferences. Add the following URL to the filed **Additional Boards Manager URLs**.

![Arduino IDE preferences dialog](https://raw.githubusercontent.com/100prznt/Temp2IoT/master/docu/ide_preferences.png)

`http://arduino.esp8266.com/stable/package_esp8266com_index.json`

## 3. Install the ESP8266 Library
Go to Sketch > Include Library > Manage Libraries, then in the search box enter **microgear**.

![Arduino IDE preferences dialog](https://raw.githubusercontent.com/100prznt/Temp2IoT/master/docu/ide_microgear_lib.png)

Install the **ESP8266 Microgear** library.

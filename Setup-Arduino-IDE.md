To program the WeMos D1 mini with the Arduino IDE, the following settings must be made once.

1. Download der Arduino IDE
2. Install the ESP8266 board manager
3. Install the ESP8266 library
4. Install the board

## 1. Install the Arduino IDE
[https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software) 

## 2. Install the ESP8266 Board Manager
In the Arduino IDE, go to File > Preferences. Add the following URL to the filed **Additional Boards Manager URLs**.

![Arduino IDE preferences dialog](https://raw.githubusercontent.com/100prznt/Temp2IoT/master/docu/ide_preferences.png)

`http://arduino.esp8266.com/stable/package_esp8266com_index.json`

## 3. Install the ESP8266 Library
Go to Sketch > Include Library > Manage Libraries, then in the search box enter **microgear**.

![Arduino IDE library manager](https://raw.githubusercontent.com/100prznt/Temp2IoT/master/docu/ide_microgear_lib.png)

Install the latest version of **ESP8266 Microgear** library.

## 4. Install the Board
Go to Tools > Board > Boards Manager, then search for **esp8266**.

![Arduino IDE board manager](https://raw.githubusercontent.com/100prznt/Temp2IoT/master/docu/ide_boards.png)

Install the latest version of **esp8266** package from __ESP8266 Community__.


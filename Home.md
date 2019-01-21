Welcome to the ESPHomeController wiki!

Please read usefull information about usage..

**Installation on the ESP**
1. Download a sketch from the HomeController folder
2. There are two option how to compile:
    * Using [Arduino IDE](https://www.arduino.cc/en/main/software)
    * Using [MS Visual Studio plugin - Visual micro](https://marketplace.visualstudio.com/items?itemName=VisualMicro.ArduinoIDEforVisualStudio)

Expanation how to compile and upload at this moment out of scope. "Google" can help to find that.
Sketch is contains #if defined section for both board ESP8266/ESP32 and will be compiled without error by both option above

3. Upload a scketch into your chip
4. Upload an initial data into SPIFS. That can be done by both tools mentioned above. Hovewer most importnat is to upload filebrowse.html. After that you can upload and change/delete any file on your SPIF file system
5. Power and start your ESP chip. Initialyy captive portal will appear and what you need, just to setup a connection to your home WIFI. As well you can define other option:
     * Esphosthostname is quite important becasue than is a subject for any further configuration. If you are not define that , default will be HomeController
     * MQTT parameter: host, port, user, pwd. Can be defined at this step or later by advanced user by editing config.json file within filebrowse.html
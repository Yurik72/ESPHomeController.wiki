**ESP configuration**

After sketch is running you can add edit following files to the SPIFF root

1. _config.json_   keeps information host name and mqtt connection.
      
`{
     "localhost":"HomeCtl",
      "mqtt_host":"mqtt",
      "mqtt_port":"1883",
      "mqtt_user":"usr",
      "mqtt_pass":"pwd"
}`
seems names are clear and nothing to explain
2. services.json  keeps inforamtion about services runned on the ESP
  That is json array which contains list object, each service has general properties
         "service": -> name of the service( C++ class name). At this moment availbale:
                       _RelayController _  :controlling Relay state
                       _RGBStripController _  :controlling RGB strip (WS2811/2812 ) 
                       _LDRController _  :controlling measuring of LDR or any 
                       _TimeController _  :controlling measuring of time, can be used for automation together with triggers
                
          "name": -> Name of the service, will be used for home automation and Web methods. This is important to 
                    distinguish physical devices with the same type. For instance if you wired two Relays to ESP, both of 
                    them will have service=_RelayController , but you can provide different names like Realy1 and Relay2 
                     to control them separatelly. ! Name must be unique in all scope of the service
           "enabled": -> true or false, giving a false you can temporary disable a service
           "interval":- > number of millisec on the loop. For instance to measure LDR value is not required every ESP loop. 1 sec is more than enought and this brings better total perfomance

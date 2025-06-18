# Not unlike GlobalPlatformPro

```
% java -jar jcardsim-25.06.07-SNAPSHOT.jar --help
Non-option arguments:                              
[File] -- path to .cap or .jar or classes directory

Option                       Description                         
------                       -----------                         
--aid <String>               Applet AID                          
--applet <String>            Applet to install                   
--atr <String>               ATR to use (hex)                    
-h, --help                   Show this help                      
--jcsdk                      Run a JCSDK server                  
--jcsdk-host <String>        host to listen on (default: 0.0.0.0)
--jcsdk-port <Integer>       port to listen on (default: 9025)   
--params <String>            Installation parameters             
--vsmartcard                 Run a VSmartCard client             
--vsmartcard-host <String>   VSmartCard host (default: 127.0.0.1)
--vsmartcard-port <Integer>  VSmartCard port (default: 35963)    
```

### Run the single applet from applet.cap with installation parameters

`java -jar jcardsim.jar --vsmartcard build/applet.cap --params 01020304`

### Run the single applet from applet.cap with specific AID and installation parameters

`java -jar jcardsim.jar --vsmartcard build/applet.cap --aid 010203040506 --params 01020304`

### Run the single applet from applet.cap, connecting to vsmartcard on another host

`java -jar jcardsim.jar --vsmartcard-host 192.168.100.47 build/applet.cap --aid 010203040506 --params 01020304`

### Run a specific applet after loading classes to classpath

`java -jar jcardsim.jar simulator/target/classes --applet com.example.samples.SampleApplet --aid 010203040506 --params 01020304`




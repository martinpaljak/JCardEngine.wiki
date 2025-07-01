# Not unlike GlobalPlatformPro

```
% java -jar jcard.jar --help
Non-option arguments:                              
[File] -- path to .cap or .jar or classes directory

Option                          Description                                     
------                          -----------                                     
-V, --version                   Show version                                    
--aid <String>                  Applet AID                                      
--applet <String>               Applet to install                               
--atr <String>                  ATR to use (hex) (default:                      
                                  3B9F968131FE454F52434C2D4A43332E324750322E3323)
-h, --help                      Show this help                                  
--jcsdk                         Run a JCSDK server                              
--jcsdk-atr <String>            ATR to report                                   
--jcsdk-host <String>           host to listen on (default: 0.0.0.0)            
--jcsdk-port <Integer>          port to listen on (default: 9025)               
--jcsdk-protocol <String>       Protocol to use towards simulator (default: *)  
--params <String>               Installation parameters                         
--vsmartcard                    Run a VSmartCard client                         
--vsmartcard-atr <String>       VSmartCard ATR                                  
--vsmartcard-host <String>      VSmartCard host (default: 127.0.0.1)            
--vsmartcard-port <Integer>     VSmartCard port (default: 35963)                
--vsmartcard-protocol <String>  VSmartCard protocol (default: *)                
```

# Supported PC/SC adapters (clients)

|  Adapter     | Windows | macOS | Linux |
|:-------------|:--------|:------|:------|
| `vsmartcard` | yes     | yes   | yes   |
| Oracle JavaCard SDK | N/A | N/A | yes  |


## Setting up `vsmartcard` on Linux
- as per original instructions

## Setting up `vsmartcard` on macOS
```
brew install autoconf automake libtool help2man
git clone --recursive git@github.com:frankmorgner/vsmartcard
autoreconf -ivf
./configure --enable-plist
# Install the resulting .pkg
# edit Info.plist, add hub VID/PID, re-plug normal reader
```

## Setting up `vsmartcard` on Windows
As per original instructions:
- run `certlm.msc`, select `Trusted Root Certification Authorities`, `Certificates`, right click, select `All Tasks`, `Import...`. Browse to the `.cer` in vsmartcard distribution .zip
- run the installer
- validate that there is just ONE BiXVReader with `mmc devmgmt.msc` under Smart Card Readers. If you tried installing before having the certificate in place, there would be non-functional items there. Remove all and install again (assuming you have installed the certificate)

## Setting up Oracle JavaCard SDK PC/SC driver on Linux

https://docs.oracle.com/en/java/javacard/3.2/jcdksu/install-and-setup-pcsc-lite-and-ifd-handler.html

# Examples

- Run the single applet from applet.cap with installation parameters
  - `java -jar jcard.jar --vsmartcard build/applet.cap --params 01020304`
- Run the single applet from applet.cap with specific AID and installation parameters
  - `java -jar jcard.jar --vsmartcard build/applet.cap --aid 010203040506 --params 01020304`
- Run the single applet from applet.cap, connecting to vsmartcard on another host
  - `java -jar jcard.jar --vsmartcard-host 192.168.100.47 build/applet.cap --aid 010203040506 --params 01020304`
- Run a specific applet after loading classes to classpath
  - `java -jar jcard.jar simulator/target/classes --applet com.example.samples.SampleApplet --aid 010203040506 --params 01020304`

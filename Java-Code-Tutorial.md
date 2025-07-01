> [!IMPORTANT]
> This is not a drop-in replacement for legacy jcardsim, learn about the major differences (improvements) here: [[migration from legacy jcardsim]]

## Maven coordinates
```xml
<repositories>
    <repository>
        <id>javacard-pro</id>
        <url>https://mvn.javacard.pro/maven/</url>
    </repository>
    <!-- for SNAPSHOT version -->
     <repository>
         <id>javacard-pro-snapshots</id>
         <url>https://mvn.javacard.pro/maven/SNAPSHOTS/</url>  
     </repository>
</repositories>

<dependency>
    <groupId>com.github.martinpaljak</groupId>
    <artifactId>jcardengine</artifactId>
    <version>25.06.30-SNAPSHOT</version>
</dependency>
```
## Basic usage

```java
JavaCardEngine sim = new Simulator();

AID aid = AIDUtil.create("010203040506");
sim.installApplet(aid, YourApplet.class);

try (EngineSession session = sim.connect("T=1")) {
    ResponseAPDU response = session.transmit(new CommandAPDU(...))
}
```

`JavaCardEngine` provides the features a Card Manager in a traditional JavaCard/GlobalPlatform device would provide: installing and deleting applets.

```java
JavaCardEngine sim = new Simulator();

AID aid = AIDUtil.create("010203040506");
byte[] install_parameters = Hex.decode("01020304")
// Create applet instance
sim.installApplet(aid, YourApplet.class, install_parameters);

// Delete applet instance
sim.deleteApplet(aid);
```

### Exposing applets
By default applet classes are isolated from the rest of the system. If you'd like to access either static fields or instance fields from your test code, install the applet in "exposed" mode

```java

static class YourApplet extends Applet {
     public static boolean registered = false;

     public static void install(byte[] bArray, short bOffset, byte bLength) throws ISOException {
         new YourApplet().register();
         registered = true;
     }

     public void process(APDU apdu) {
         // other code
     }
}

sim.installExposedApplet(aid, YourApplet.class, install_parameters);

System.out.println("Applet got registered: " + YourApplet.registered);
```


## Sending APDU-s

```java
try (EngineSession conn = sim.connect("T=CL")) {
    ResponseAPDU response = conn.transmit(new CommandAPDU(...));
}
```

### Using `javax.smartcardio`

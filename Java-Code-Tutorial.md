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
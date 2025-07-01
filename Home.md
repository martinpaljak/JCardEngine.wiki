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

## Usage patterns
> [!IMPORTANT]
> This is not a drop-in replacement for legacy jcardsim, learn about the major differences (improvements) here: [[migration from legacy jcardsim]]

JCardEngine is designed as a testing utility for JavaCard applets, providing lightweight "ephemeral" JavaCard environment to run applet code on a traditional JVM. It does this by simulating the JavaCard system classes (`JCSystem`, `GPSystem`) and taking care of applet initialization via your `Applet.install()` method. Cryptography is provided via Bouncy Castle.

It also comes with a command line utility `jcard` to fire up existing applet .cap files (that include Java .class files) and expose them via a PC/SC adapter to existing applications.

## JVM lifetime
Both Oracle's simulator and standard JCardEngine assume that "card lifetime" is "process lifetime" - if the process dies, the card state is destroyed and a new simulator process (or simulator instance, in case of JCardEngine) starts with a fresh and clean card.

## Areas of focus for JCardEngine
Issues with jcardsim and focus of the fork is split as follows:
- "core" and platform correctness
  - JC API revision conformance (transient keys, OneShot etc)
  - internal structures and interfaces (not visible to users)
  - build scaffolding (Maven, ASM, GHA, repo etc)
  - threading assumptions
- algorithm completeness and correction
  - PACE_GM, bugs etc
- interfacing and DX
  - virtual readers (javax.smartcardio, VSmartCard, BixVReader, Oracle PC/SC)
  - explicit composition of card (applets) vs indirect properties + instantiation
  - command line tool (not unlike GlobalPlatformPro)
  - interfacing to Oracle Simulator from same framework

# Oracle vs JCardEngine
| | JCardEngine | Oracle |
|:------|:-----|:-----|
| GlobalPlatform support | yes* | yes (2.3) |
| JavaCard API | 3.0.5 (sort of) | 3.2 |
| code coverage for applets | yes, jacoco | no |
| PC/SC interface | yes* | yes, on Linux |
| javax.smartcardio | yes | yes |
| open source | yes | no |
| architecture | any* | x86 |

Refs:
- https://forums.oracle.com/ords/apexds/post/jcdk24-1-amservice-generating-applet-code-coverage-using-c-9778



 


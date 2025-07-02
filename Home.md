
`JCardEngine` is designed as a testing utility for JavaCard applets, providing lightweight ephemeral JavaCard environment to run applet code on a traditional JVM and exchange APDU-s with it. It does this by simulating the JavaCard system classes (`JCSystem`, `GPSystem`) and taking care of applet initialization via your `Applet.install()` method. Cryptography is provided via Bouncy Castle. See [[Java Code Tutorial, Beginner]].

It also comes as a command line utility `jcard` to quickly fire up existing applet .cap files (that include Java .class files) and expose them via PC/SC adapter(s) to existing applications. See [[Command Line Tutorial]].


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



 


# Getting the source and building
- LTS JDK 11, 17 or 21
  - NOTE: minimal JDK MAY be changed to 17 in future, to be in sync with https://github.com/martinpaljak/ant-javacard/wiki/JavaCard-SDK-and-JDK-version-compatibility
- `git clone --recursive https://github.com/martinpaljak/jcardengine`
- `cd jcardengine && ./mvnw initialize && ./mvnw verify`

> [!NOTE]
> the main branch (for now) is `next`, from what snapshots are built and PR-s should be made against.

# Modus Operandi
JCardEngine relies on [ASM bytecode manipulation library](https://asm.ow2.io) to inject proxy classes (that resemble JavaCard SDK API by shape) into the vanilla Java Card SDK API classes during compile time (Maven's [`process-classes`](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html#Lifecycle_Reference) lifecycle), based on a manual mapping as defined by the [processing tool](https://github.com/martinpaljak/jcardsim/blob/fork/src/main/java/com/licel/jcardsim/utils/JavaCardApiProcessor.java#L41).

This assures that the interface fields (constants etc) are copied verbatim, but still requires substantial mirroring of the source and manual coupling on code level.

The proxy classes do the minimal scaffolding necessary (with many crypto objects it is neatly just returning the necessary implementations from `getInstance(...)` that return actual implementation classes. Actual crypto (that normally is selectively implemented by JavaCard platform) is implemented with the help of BouncyCastle Java provider.


## Threading and thread-safety
Instances of Simulator are NOT thread-safe, and should only be handled from a single controlling thread. Connections to a simulator are thread-safe.

## Composition over inheritance
Most internal classes shall be final and promote composition instead. That mostly includes the core Simulator class and the now removed SimulatorRuntime.

## Static fields in applets
Care should be taken. JVM and class lifecycle matters, if you want to run a Simulator against a non-isolated class (accessing the shared class static fields during/after simulator run) use `Simulator.installExposedApplet()`
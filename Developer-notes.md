## Threading and thread-safety
Instances of Simulator are NOT thread-safe, and should only be handled from a single controlling thread. Connections to a simulator are thread-safe.

## Composition over inheritance
Most internal classes shall be final and promote composition instead. That mostly includes the core Simulator class and the now removed SimulatorRuntime.

## Static fields in applets
Care should be taken. JVM and class lifecycle matters, if you want to run a Simulator against a non-isolated class (accessing the shared class static fields during/after simulator run) use `Simulator.installExposedApplet()`
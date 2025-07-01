> [!IMPORTANT]
> This is not a drop-in replacement for legacy jcardsim, learn about the major differences (improvements) here: [[migration from legacy jcardsim]]

```java
JavaCardEngine sim = new Simulator();

AID aid = AIDUtil.create("010203040506");
sim.installApplet(aid, YourApplet.class);

try (EngineSession session = sim.connect("T=1")) {
    ResponseAPDU response = session.transmit(new CommandAPDU(...))
}
```
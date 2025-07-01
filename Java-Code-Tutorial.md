```java
JavaCardEngine sim = new Simulator();

AID aid = AIDUtil.create("010203040506");
sim.installApplet(aid, YourApplet.class);

try (EngineSession session = sim.connect("T=1")) {
    ResponseAPDU response = session.transmit(new CommandAPDU(...))
}
```
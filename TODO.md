Other noteworthy forks:
- https://github.com/ph4r05/jcardsim
- https://github.com/koh-osug/jcardsim
- https://github.com/Jakuje/jcardsim (OpenSC)
- https://github.com/arekinath/jcardsim (PivApplet)
- https://github.com/linaro-swg/jcardsim (multiselect / select next)
- https://github.com/robertbachmann/jcardsim (fw and many things)

### Things to fix:
- [x] update Bouncy plus any tests to latest
- [ ] fix issues with compatibility and crypto (RSA NOPAD, ECDSA precomputed hash etc)
  - https://github.com/mrautio/jcardsim/commit/9f8d6ff85d4e528db7245cfb45bde8f93168d1b2
- [ ] bring in memory type flexibility from latest runtime specs (transient keys, curve templates)
  - https://github.com/simonratner/jcardsim/commit/4aedea69de9355e20313c72abf6bb0fdf754628a
- [x] clearly separate the "interfacing" parts (virtual readers, javax.smartcardio)
  - add documentation for remote socket-based jcardsim usage allowing multiple simulated cards on a single virtual machine

## Internals
> [!TIP]
> It shall be a compile-time toolkit, think of it like "not spring, but micronaut"

- [x] clarify static/instance fields, threading and object isolation (threadlocals is not what is needed, a Simulator should be self-contained (but threadsafe))
- [x] get rid of RMI parts
- [x] get rid of Properties
- [x] get rid of "apdu script player" and CLI parts
  - "you don't test website front page functionality by replaying pcap-s"
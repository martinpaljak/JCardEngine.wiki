# Unit tests for applet
- Java -> jcardsim

# Unit tests that run against a card and simulator
- Java -> javax.smartcardio -> jcardsim
- Java -> javax.smartcardio -> PC/SC

# Exposing applet to PC/SC applications.

## Oracle
- pcscd -> Oracle PC/SC adapter -> jcardsim

## vsmartcard

- pcscd -> vsmartcard vpcd -> jcardsim

## Windows via VMWare Workstation on Linux
- Either Oracle or vsmartcard on host Linux, "Shared PC/SC reader" on Windows guest
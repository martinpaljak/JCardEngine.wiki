# Connecting Oracle Java Card Simulator to VSmartCard
Oracle Java Card Simulator runs only on Linux (x86) and Windows, and the PC/SC adapter is only available on Linux (x86).

If you have configured VSmartCard on your host, you can use `jcard` to connect to Oracle's Simulator from any platform.

    java -jar jcard.jar --passthrough-host 192.168.100.23
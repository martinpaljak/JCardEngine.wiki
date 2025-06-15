# Major differences
This fork is not a drop-in replacement for https://github.com/licel/jcardsim. A bunch of things have been removed to keep it simple and easy to maintain, and a few things have been re-designed to be more explicit and direct, to support the use cases not possible with Oracle simulator. Migration should be simple and straightforward (but no effort shall be made to try to imitate old behaviours).

### No class loading
Unlike original jcardsim, this version intends to be a compile-time toolkit. Any class loading should be done by the caller (as is done by jcardsim tool) and the API only takes classes as input. Simulator core does not deal with class loading based on name or jar file.

### No (system) properties
Old: config file with properties defining class names or setting system properties with applet class names and AID-s

New: N/A, set up the simulator programmatically, or with `InstallSpec` or via `jcardsim` command line utility.

### No pseud-apdus for applet creation
The old process of setting applet AID-s and class names via properties/config file and then calling a "create applet" APDU as the first command are gone. Simulator applets must be set up programmatically. `jcardsim` command line utility does that.

### No more RMI
No RMI on the host side nor on the JavaCard framework side. If you actually need it (read: are using it on a real card), let me know.

### Unified command line tool
Instead of calling random classes in the classpath, there is a unified command line tool for starting remote reader processes (and do any necessary class loading)

Old: `java -cp jcardsim.jar com.licel.jcardsim.remote.VSmartCard foo.conf`

New: `java -jar jcardsim-25.06.08.jar --vsmartcard applet.cap`
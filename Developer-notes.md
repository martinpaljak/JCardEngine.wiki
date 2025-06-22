# Threading and thread-safety
Instances of Simulator are NOT thread-safe, and should only be handled from a single controlling thread. Connections to a simulator are thread-safe.
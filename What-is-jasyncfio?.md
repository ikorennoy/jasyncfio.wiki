Jasyncfio is a JVM library whose main idea was to provide a convenient interface for using io_uring for asynchronous high-performance file I/O. 

**Note**: the goal of jasyncfio from the beginning was to cover file I/O only. Network I/O and other io_uring features have never been the goal and are very unlikely to be.

The library does not provide a raw interface to io_uring, but replaces everything with understandable abstractions for JVM developers. At the same time, it was a very important task not to hide the possibility of fine-tuning io_uring behind the abstractions, so the user of the library can choose the parameters needed for his workload.
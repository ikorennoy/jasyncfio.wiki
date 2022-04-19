Jasyncfio is a high-performance JVM library for file I/O. The library based on new Linux API - io_uring.

The main goal of the library design was to provide a minimalistic asynchronous API for file I/O. The library is not dependent on liburing.

Jasyncfio similar to Java NIO API, but comes in two kinds:

1. BufferedFile - similar to Java NIO API, but asynchronous. Regular file backed by operation system page cache
2. DmaFile - O_DIRECT file asynchronous API


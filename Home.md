Jasyncfio is a high-performance JVM library for file I/O. The library based on new Linux API - io_uring.

The main goal of the library design was to provide a minimalistic asynchronous API for file I/O. The library is not dependent on liburing.

Jasyncfio similar to Java NIO API, but comes in two kinds:

1. BufferedFile - similar to Java NIO API, but asynchronous. Regular file backed by operation system page cache
2. DmaFile - O_DIRECT file asynchronous API

## A brief look at io_uring
This is a relatively new family of Linux Kernel system calls that allows other system calls to be executed asynchronously and with minimal syscall overhead. The API was mainly developed by Jens Axboe of Meta.

io_uring is based on a circular buffer that is divided into a submission queue (SQ) and a completion queue (CQ), which are used to send queries to the kernel and receive results accordingly.

[[ https://raw.githubusercontent.com/ikorennoy/jasyncfio/docs/wiki/deep/io_uring.png ]]

This design allows you to minimize the number of syscalls, and in certain configurations to make system calls _without a single syscall_. This became especially relevant after the discovery of the Spectre and Meltdown vulnerabilities.
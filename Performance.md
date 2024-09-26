Since io_uring was originally designed as a high-performance API, one of the most important tasks of jasyncfio was not to lose that performance. 

This section will show the general approaches that have been used to ensure that the jasyncfio library produces the performance closest to raw io_uring.

# Design

## Memory

One of the basic rules of performance is to use as little memory as possible. Less memory per operation, higher performance, especially for managed runtime like JVM.

To follow this rule, jasyncfio allocates as few objects per hot path as possible. For all operations the return object is `CompletableFuture<Integer>`.  These are essentially the only allocations in the hot path.

All jasyncfio operations are thread safe, and no explicit synchronization is used.

Internally, there is an event loop that reads user operations from the MPSC queue ([JCTools](https://github.com/JCTools/JCTools) shadowed to library jar). The [IntObjectHashMap](https://netty.io/4.1/api/io/netty/util/collection/IntObjectHashMap.html) from the netty project is used to store `CompletableFuture` while request in progress, which does not make unnecessary allocations unlike the standard `HashMap`.

## Native code

To work with io_uring and with file I/O you need a lot of constants which are available in C libraries. 

Since the JVM does not directly support native calls, you must use JNI to handle io_uring and file I/O constants in general. As we know, JNI calls are much slower than regular java calls, so widespread use of JNI can seriously degrade performance. 

To reduce the overhead of working with native constants through JNI, jasyncfio creates a private static field for each constant, so calling native constants is no different from regular constants in java code.

Also, to work with completion and submission queues io_uring needs to be able to work with native memory.

One approach would be to move the event loop into native code, work with memory from native code, and only return results to java code. But, this approach would have a significant impact on performance. So in jasyncfio the event loop is in the java code and the memory handling is done through `Unsafe` methods, which significantly increases performance because these methods are essentially intrinsic to the JVM and work fast enough.

# Benchmarks

The jasyncfio library was originally created as a high-performance library to utilize io_uring capabilities. Also, the library supports various io_uring configurations, such as I/O polling, submission queue polling, buffer and file registration ([WIP](https://github.com/ikorennoy/jasyncfio/issues/32)). 

Making correct benchmarks is quite a challenge. All benchmarks, which will be described below, aim to get the maximum number of operations per second, and the benchmark is aio/t/one-core-peak.sh. This test allows us to show the overhead of the library and how close it is to what you can get using the bare io_uring interface.

`desktop and server benchmarks, tables, bar charts with comparison for different ring sizes and enabled modes`

`different io depth and batch size with simple config (tables and bars)`

`comparison between same io depth and size but for different options`

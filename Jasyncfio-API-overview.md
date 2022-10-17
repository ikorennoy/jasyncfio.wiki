Jasyncfio is a JVM library whose main idea was to provide a convenient interface for using io_uring for asynchronous high-performance file I/O. 

**Note**: the goal of jasyncfio from the beginning was to cover file I/O only. Network I/O and other io_uring features have never been the goal and are very unlikely to be.

The library does not provide a raw interface to io_uring, but replaces everything with understandable abstractions for JVM developers. At the same time, it was a very important task not to hide the possibility of fine-tuning io_uring behind the abstractions, so the user of the library can choose the parameters needed for his workload.


## EventExecutor
EventExecutor is the entry point to jasyncfio. The class encapsulates all work with io_uring configuration. The configuration is done using the builder pattern. The class is thread safe.

For some workloads you can simply use the default configuration.

```java
EventExecutor eventExecutor = EventExecutor.initDefault();
```
For an overview of the default configuration, see the source code [EventExecutor.Builder](https://github.com/ikorennoy/jasyncfio/blob/master/src/main/java/one/jasyncfio/EventExecutor.java#L21).

For more complex configurations, use the builder.

```java
EventExecutor eventExecutor = EventExecutor.builder()
         .entries(128)
         .ioRingSetupSqPoll(1000)
         .ioRingSetupCqSize(256)
         .build();
```
You can read more about configuration options on the io_uring_setup [man pages](https://manpages.debian.org/unstable/liburing-dev/io_uring_setup.2.en.html) or in the java doc for the builder.

Once you have the EventExecutor instance it means that jasyncfio is fully operational and you can open files.

```java
CompletableFuture<AsyncFile> asyncFileCompletableFuture
                = AsyncFile.open(Paths.get("path/to/file"), eventExecutor, OpenOption.READ_WRITE);
```
Once you have finished working with jasyncfio simply call close(), the io_uring file descriptor will be closed and all memory allocated for submission and completion queues will be freed. EventExecutor implements AutoCloseable interface.

```java
eventExecutorGroup.close();
```

## AsyncFile
AsyncFile is the main abstraction over files. AsyncFile is a file that runs through the page cache of the operating system o operate directly on the device depending on OpenOption.

Once you have the AsyncFile instance through the EventExecutor you can read or write data.

```java
ByteBuffer buffer = ByteBuffer.allocateDirect(1024);
CompletableFuture<Integer> writeCompletableFuture = asyncFile.write(buffer, 0);
Integer writtenBytes = writeCompletableFuture.get();
```
**Note** that the library does not know how to work with HeapBuffer, so it is very important to use DirectBuffer, otherwise you will get an exception. There is a rationality under this limitation, the standard NIO API, although it knows how to work with HeapBuffer inside itself, allocates DirectBuffer, does a read into it and then makes a copy into a user HeapBuffer. In my opinion this is not very correct, because at first glance it is not obvious that an extra copy is taking place, and this can be extremely expensive from a performance point of view.

### Track position

Sometimes the data is too big to read or write in one query, then it would be nice to have an offset stored in the internal representation of the file. Jasyncfio allows you to work with files in this way. All you have to do is pass -1 to the position parameter, then the file system will take care of the offset.

```java
// note that we set position to -1
// it means that we start write from 0 and the position will be adjusted to written bytes
Integer written = asyncFile.write(-1, buffer).get();
// now we start write from 'written' position and again position will be adjusted
Integer written2 = asyncFile.write(-1, buffer).get();
```
**Note**: that since this is a rather non-trivial functionality which requires proper synchronization and in order not to incur unnecessary overhead, it has been left to your file system. In other words, it will only work if your filesystem supports seekable files.

### Vectored operations
The API is similar to Java NIO.

```java
ByteBuffer[] buffers = new ByteBuffer[vectorArraySize];
for (int i = 0; i < vectorArraySize; i++) {
    buffers[i] = ByteBuffer.allocateDirect(1024);
}
Integer writtenBytes = asyncFile.write(buffers, 0).get();
```

### Pre-registered buffers

Jasyncfio does not support classic pre-registered buffers. Instead, the library supports the new RingBuffer, which has been available since Linux kernel version 5.19.

To use BufRing when creating an EventExecutor, you need to specify how many buffers you want and what size:
```java
EventExecutor executor = EventExecutor.builder()
        .entries(512)
        .addBufRing(512, 8192, (short) 0)
        .addBufRing(512, 4096, (short) 1)
        .build();
```

Please note that since the library uses two io_uring instances inside for polled I/O and for normal the number of registered RingBuf will also be two, therefore twice as much memory is used.

Then, when the RingBuf is registered, you need to open the file with the same EventExecutor instance with which you registered the RingBuf in order to use the feature:

```java
AsyncFile asyncFile = AsyncFile.open(path, executor, OpenOption.READ_WRITE).get();
```

You can now read using RingBuf:

```java
// read into BufRing with id=0
try (BufRingResult bufRingResult = asyncFile.readFixedBuffer(-1, (short) 0).get()) {
    bufRingResult.getBuffer().flip();
    // your code
            
} catch (Exception ex) {
    ex.printStackTrace();
}
```
As soon as you read into one of the registered buffers you get a BufRingResult object.

It encapsulates the buffer and the result of the read.

**Important, after you have finished working with the BufRingResult you have to close it, otherwise the Linux kernel will not be able to read into this buffer anymore**.

In case RingBuf runs out of buffers, you will get the following error when you try to read:

```
Exception in thread "main" java.util.concurrent.ExecutionException: java.io.IOException: Error code: 105; message: No buffer space available
	at java.util.concurrent.CompletableFuture.reportGet(CompletableFuture.java:357)
	at java.util.concurrent.CompletableFuture.get(CompletableFuture.java:1908)
	at one.jasyncfio.test.Main.main(Main.java:26)
Caused by: java.io.IOException: Error code: 105; message: No buffer space available
```


### Pre-registered files

tbd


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
CompletableFuture<BufferedFile> bufferedFileCompletableFuture
                = BufferedFile.open(Paths.get("path/to/file"), eventExecutor, OpenOption.READ_WRITE);
```
Once you have finished working with jasyncfio simply call close(), the io_uring file descriptor will be closed and all memory allocated for submission and completion queues will be freed. EventExecutor implements AutoCloseable interface.

```java
eventExecutorGroup.close();
```

## BufferedFile
BufferedFile is one of two abstractions over files. A BufferedFile is a file which runs through the page cache of the operating system. This is usually what most users need to work with files, as the operating system encapsulates all the complexity of the raw device.

Once you have the BufferedFile instance through the EventExecutor you can read or write data.

```java
ByteBuffer buffer = ByteBuffer.allocateDirect(1024);
CompletableFuture<Integer> writeCompletableFuture = bufferedFile.write(buffer, 0);
Integer writtenBytes = writeCompletableFuture.get();
```
**Note** that the library does not know how to work with HeapBuffer, so it is very important to use DirectBuffer, otherwise you will get an exception. There is a rationality under this limitation, the standard NIO API, although it knows how to work with HeapBuffer inside itself, allocates DirectBuffer, does a read into it and then makes a copy into a user HeapBuffer. In my opinion this is not very correct, because at first glance it is not obvious that an extra copy is taking place, and this can be extremely expensive from a performance point of view.

### Track position

Sometimes the data is too big to read or write in one query, then it would be nice to have an offset stored in the internal representation of the file. Jasyncfio allows you to work with files in this way. All you have to do is pass -1 to the position parameter, then the file system will take care of the offset.

```java
// note that we set position to -1
// it means that we start write from 0 and the position will be adjusted to written bytes
Integer written = bufferedFile.write(-1, buffer).get();
// now we start write from 'written' position and again position will be adjusted
Integer written2 = bufferedFile.write(-1, buffer).get();
```
**Note**: that since this is a rather non-trivial functionality which requires proper synchronization and in order not to incur unnecessary overhead, it has been left to your file system. In other words, it will only work if your filesystem supports seekable files.

### Vectored operations
The API is similar to Java NIO.

```java
ByteBuffer[] buffers = new ByteBuffer[vectorArraySize];
for (int i = 0; i < vectorArraySize; i++) {
    buffers[i] = ByteBuffer.allocateDirect(1024);
}
Integer writtenBytes = bufferedFile.write(buffers, 0).get();
```

### Pre-registered buffers

tbd

### Pre-registered files

tbd

## DmaFile

DmaFile are the files that were opened with the **O_DIRECT** parameter. This means that the page cache of file system will not be involved in the I/O and you will work directly with the raw device. 

This way of working imposes some limitations. The application has to manage the caches itself. Reads and writes are done by memory blocks and there are also alignment restrictions on the memory.

Jasyncfio provides an API that allows you to allocate aligned memory and work with DmaFile.

Read more about [DIRECT I/O](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/5/html/global_file_system/s1-manage-direct-io)

DmaFile essentially supports all the same operations as BufferedFile, with the difference that you need to take aligned buffers and you can read/write only blocks of memory.

```java
// allocate aligned buffer
ByteBuffer alignedByteBuffer = MemoryUtils.allocateAlignedByteBuffer(pageSize, pageSize);
Integer written = dmaFile.write(alignedByteBuffer, 0, pageSize).get();
```

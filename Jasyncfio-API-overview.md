Jasyncfio is a JVM library whose main idea was to provide a convenient interface for using io_uring for asynchronous high-performance file I/O. 

**Note**: the goal of jasyncfio from the beginning was to cover file I/O only. Network I/O and other io_uring features have never been the goal and are very unlikely to be.

The library does not provide a raw interface to io_uring, but replaces everything with understandable abstractions for JVM developers. At the same time, it was a very important task not to hide the possibility of fine-tuning io_uring behind the abstractions, so the user of the library can choose the parameters needed for his workload.


## EventExecutorGroup
EventExecutorGroup is the entry point to jasyncfio. The class encapsulates all work with io_uring configuration. The configuration is done using the builder pattern. In addition to configuration, this class serves to open files. The class is thread safe.

For some workloads you can simply use the default configuration.

```java
EventExecutorGroup eventExecutorGroup = EventExecutorGroup.initDefault();
```
For an overview of the default configuration, see the source code [EventExecutorGroup.Builder](https://github.com/ikorennoy/jasyncfio/blob/master/src/main/java/one/jasyncfio/EventExecutorGroup.java#L164).

For more complex configurations, use the builder.

```java
EventExecutorGroup eventExecutorGroup = EventExecutorGroup.builder()
        .numberOfRings(1)
        .entries(256)
        .ioRingSetupIoPoll()
        .ioRingSetupSqPoll(2000)
        .build();
```
You can read more about configuration options on the io_uring_setup [man pages](https://manpages.debian.org/unstable/liburing-dev/io_uring_setup.2.en.html) or in the java doc for the builder.

Once you have the EventExecutorGroup instance it means that jasyncfio is fully operational and you can open files.

```java
CompletableFuture<BufferedFile> bufferedFileCompletableFuture = eventExecutorGroup
        .openBufferedFile(filePath, OpenOption.CREATE, OpenOption.WRITE_ONLY);
CompletableFuture<DmaFile> dmaFileCompletableFuture = eventExecutorGroup
        .openDmaFile(filePath, OpenOption.READ_WRITE);
```
Once you have finished working with jasyncfio simply call stop, the io_uring file descriptor will be closed and all memory allocated for submission and completion queues will be freed.

```java
eventExecutorGroup.stop();
```

## BufferedFile
BufferedFile is one of two abstractions over files. A BufferedFile is a file which runs through the page cache of the operating system. This is usually what most users need to work with files, as the operating system encapsulates all the complexity of the raw device.

Once you have the BufferedFile instance through the EventExecutorGroup you can read or write data.

```java
ByteBuffer buffer = ByteBuffer.allocateDirect(1024);
CompletableFuture<Integer> writeCompletableFuture = bufferedFile.write(0, buffer);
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
Integer writtenBytes = bufferedFile.write(0, buffers).get();
```

### Pre-registered buffers

io_uring allows you to pre-register buffers in the kernel in order to reduce the overhead per operation. A detailed description can be found on the io_uring_register [man pages](https://manpages.debian.org/unstable/liburing-dev/io_uring_register.2.en.html).

```java
ByteBuffer[] buffers = new ByteBuffer[vectorArraySize];
for (int i = 0; i < vectorArraySize; i++) {
    buffers[i] = ByteBuffer.allocateDirect(1024);
}
// register buffers returns iovecArray, so we need to use this iovec array in write/read fixed calls
IovecArray iovecArray = eventExecutorGroup.registerBuffers(buffers).get();
Integer writtenBytes = bufferedFile.writeFixed(0, 0, iovecArray).get();
```
**Important**: This is preview API and has a limitation. You can only use it for an EventExecutorGroup with a single io_uring instance.

### Pre-registered files

Also io_uring allows you to pre-register files. API in development

## DmaFile

DmaFile are the files that were opened with the **O_DIRECT** parameter. This means that the page cache of file system will not be involved in the I/O and you will work directly with the raw device. 

This way of working imposes some limitations. The application has to manage the caches itself. Reads and writes are done by memory blocks and there are also alignment restrictions on the memory.

Jasyncfio provides an API that allows you to allocate aligned memory and work with DmaFile.

Read more about [DIRECT I/O](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/5/html/global_file_system/s1-manage-direct-io)

DmaFile essentially supports all the same operations as BufferedFile, with the difference that you need to take aligned buffers and you can read/write only blocks of memory.

```java
// allocate aligned buffer
ByteBuffer alignedByteBuffer = MemoryUtils.allocateAlignedByteBuffer(512, DmaFile.DEFAULT_ALIGNMENT);
Integer written = dmaFile.write(0, 512, alignedByteBuffer).get();
```

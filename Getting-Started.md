Let's look at a simple example of jasyncfio. All classes will be explained in more detail in the [Deep Down](https://github.com/ikorennoy/jasyncfio/wiki/Deep-Down) section.

```java
// create an EventExecutorGroup instance. It encapsulates most of the io_uring configurations
EventExecutorGroup eventExecutorGroup = EventExecutorGroup.initDefault();
// open the file, note that all I/O operations are asynchronous
CompletableFuture<BufferedFile> file = eventExecutorGroup.openBufferedFile("some/path");
BufferedFile openedFile = file.get();
ByteBuffer byteBuffer = ByteBuffer.allocateDirect(1024);
// read from position 0 to allocated buffer
CompletableFuture<Integer> readResult = file.read(0, byteBuffer);
// wait for the completion
Integer readBytes = readResult.get();
// get the number of bytes read in readBytes, the buffer limit will also be set to the number of bytes read
```
As you can see the interface is extremely simple, now let's look at how it works inside.
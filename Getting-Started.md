Let's look at a simple example of jasyncfio. All classes will be explained in more detail in the [Deep Down](https://github.com/ikorennoy/jasyncfio/wiki/Deep-Down) section.

```java
// create an EventExecutorGroup instance. It encapsulates most of the io_uring configurations
EventExecutor eventExecutor = EventExecutor.initDefault();
// open the file, note that all I/O operations are asynchronous
CompletableFuture<BufferedFile> bufferedFileCompletableFuture = BufferedFile.open(Paths.get("path/to/file"), eventExecutor);
BufferedFile file = bufferedFileCompletableFuture.get();
ByteBuffer byteBuffer = ByteBuffer.allocateDirect(1024);
// read from position 0 to allocated buffer
CompletableFuture<Integer> readCompletableFuture = file.read(byteBuffer);
// wait for the completion
Integer readBytes = readCompletableFuture.get();
// get the number of bytes read in readBytes, the buffer limit will also be set to the number of bytes read
```
As you can see the interface is extremely simple, now let's look at how it works inside.
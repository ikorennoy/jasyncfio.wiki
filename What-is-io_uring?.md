This is a relatively new family of Linux Kernel system calls that allows other system calls to be executed asynchronously and with minimal syscall overhead. The API was mainly developed by Jens Axboe of Meta.

io_uring is based on a circular buffer that is divided into a submission queue (SQ) and a completion queue (CQ), which are used to send queries to the kernel and receive results accordingly.

[[ https://raw.githubusercontent.com/ikorennoy/jasyncfio/docs/wiki/deep/io_uring.png ]]

This design allows you to minimize the number of syscalls, and in certain configurations to make system calls _without a single syscall_. This became especially relevant after the discovery of the Spectre and Meltdown vulnerabilities.
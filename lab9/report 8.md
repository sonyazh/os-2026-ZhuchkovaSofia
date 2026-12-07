# LAB 9 – Report

Zhuchkova Sofia FAF-241

## Purpose of the work

To watch the system calls that programs make with `strace`: first the calls of a real command (`ls -l`), then the calls of my own program (`syscalls.c`) that uses `open`, `write` and `read` directly, and finally to count one kind of call with `strace -c`.

## Part 1. See the calls of a real command

```
$ strace -f -e trace=openat,read,write,close ls -l
openat(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3
close(3)                                = 0
openat(AT_FDCWD, "/usr/lib/x86_64-linux-gnu/libc.so.6", O_RDONLY|O_CLOEXEC) = 3
read(3, "\177ELF\2\1\1\3\0\0\0\0\0\0\0\0\3\0>\0\1\0\0\0 \250\2\0\0\0\0\0"..., 832) = 832
close(3)                                = 0
...
openat(AT_FDCWD, ".", O_RDONLY|O_NONBLOCK|O_CLOEXEC|O_DIRECTORY) = 3
close(3)                                = 0
write(1, "total 0\n", 8)                = 8
+++ exited with 0 +++
```

(The listing was `total 0` because the folder was empty. In the real output the `write` line is mixed with the text printed on the screen, because `strace` and `ls` write to the same terminal.)

To count the calls I used `strace -c ls -l`, whose last line is:

```
100.00    0.001164           8       137        10 total
```

So one simple `ls -l` makes about **137 system calls** (10 of them returned an error, for example a file that was not found).

### Observe

**Which system call does `ls` use to print to the screen? To which descriptor does it write?**

It uses `write`. The last call is `write(1, "total 0\n", 8)`: it writes 8 bytes to descriptor **1**, which is standard output (the screen). The `openat`/`read`/`close` calls before it are `ls` loading its libraries and reading the directory.

## Part 2. A program that calls the kernel directly

I typed `syscalls.c` as given in the lab and compiled it without warnings:

```
$ gcc -Wall -Wextra -o syscalls syscalls.c
$ ./syscalls
open returned descriptor 3
write sent 14 bytes
read got 14 bytes: hello, kernel
```

Then I watched it with `strace`:

```
$ strace -e trace=openat,write,read,close ./syscalls
...
openat(AT_FDCWD, "note.txt", O_WRONLY|O_CREAT|O_TRUNC, 0644) = 3
write(1, "open returned descriptor 3\n", 27open returned descriptor 3
) = 27
write(3, "hello, kernel\n", 14)         = 14
write(1, "write sent 14 bytes\n", 20write sent 14 bytes
)   = 20
close(3)                                = 0
openat(AT_FDCWD, "note.txt", O_RDONLY)  = 3
read(3, "hello, kernel\n", 63)          = 14
write(1, "read got 14 bytes: hello, kernel"..., 33read got 14 bytes: hello, kernel
) = 33
close(3)                                = 0
+++ exited with 0 +++
```

My three C calls became real system calls: `open` became `openat(... "note.txt" ...) = 3`, `write(fd, ...)` became `write(3, "hello, kernel\n", 14) = 14`, and `read` became `read(3, ..., 63) = 14`. The `printf` lines also show up as `write(1, ...)`, because `printf` itself ends in the `write` system call.

### Observe

**The descriptor returned by the first `openat` is 3, not 0, 1 or 2. Why are those three already taken?**

Every program starts with three descriptors that are already open: 0 is standard input (keyboard), 1 is standard output (screen) and 2 is standard error (screen). The shell opens them before it starts the program, and the program inherits them. `open` always returns the smallest free descriptor number, so the first file my program opens gets 3. The `strace` output confirms it: the `printf` text goes out with `write(1, ...)`, so descriptor 1 is in use.

## Part 3. Count one kind of call

```
$ strace -c cat syscalls.c > /dev/null
% time     seconds  usecs/call     calls    errors syscall
...
  2.74    0.000111           7        14           read
...
100.00    0.004050          29       135         7 total
```

### Observe

**From the summary, how many `read` calls did `cat` make? Explain in one sentence why reading a file needs more than one `read`.**

`cat` made **14 `read` calls** (in a total of 135 system calls). This number includes also the reads that `cat` does at start-up to load its libraries, not only the reads of `syscalls.c`.

Reading needs more than one `read` because each call returns at most as many bytes as the buffer holds, so a file is read piece by piece, and one more `read` that returns 0 is needed to learn that the file has ended. My own `ls` trace shows it: `/proc/self/maps` was read with `read(3, ..., 1024)` four times with 1024 bytes and a fifth time with 645 bytes, and `/proc/filesystems` was read once (369 bytes) and then once more, which returned 0.

## Conclusions

With `strace` I watched the door between a program and the kernel. A simple `ls -l` makes about 137 system calls: most of them load libraries, and the output is a `write` to descriptor 1. My own program showed that `open`, `write` and `read` are real system calls, that every program starts with descriptors 0, 1 and 2 already open (so the first file gets 3), and that even `printf` ends in a `write`. With `strace -c` I counted the calls of `cat` and saw that reading a file takes several `read` calls, because each one returns only a limited number of bytes and the last one returns 0 at the end of the file.

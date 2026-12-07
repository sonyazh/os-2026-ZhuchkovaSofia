# LAB 10 – Report

Zhuchkova Sofia FAF-241

## Purpose of the work

To add a new system call called `trace` to xv6. The system call allows a process to print information about the system calls it makes, including their names and return values. I followed the system call from the user program through the kernel and implemented a mask that determines which calls should be printed.

## Part 1. The number and the user side

First, I added the new system call number 23 to `kernel/syscall.h`:

```c
#define SYS_trace 23
```

Then I declared the function in `user/user.h` and added its entry to `user/usys.pl`:

```c
int trace(int);
```

```perl
entry("trace");
```

I created `user/trace.c`, which accepts a mask and a command as arguments. It enables tracing and then executes the requested command using `exec()`.

Finally, I added `$U/_trace\` to the `UPROGS` list in the Makefile so that the program is included in the xv6 filesystem.

After compiling and starting xv6, I tested the command:

```
$ trace 32 grep hello README
3 trace: unknown sys call 23
trace: failed
```

This was the expected result at this stage. The kernel received system call number 23, but its functionality had not yet been implemented.

### Check 1

The message `unknown sys call 23` confirmed that the user program successfully sent the new system call number to the kernel.

## Part 2. The kernel side

First, I modified `kernel/proc.h` and added a `trace_mask` field to the process structure:

```c
int trace_mask;
```

This field stores which system calls should be printed for each process.

Then I added the system call handler to `kernel/sysproc.c`:

```c
uint64
sys_trace(void)
{
    int mask;
    argint(0, &mask);
    myproc()->trace_mask = mask;
    return 0;
}
```

The handler reads the mask passed by the user program and saves it in the current process.

Next, I registered the new system call in `kernel/syscall.c`:

```c
extern uint64 sys_trace(void);
```

And added it to the system call table:

```c
[SYS_trace] = sys_trace,
```

I also added a table containing the names of the system calls:

```c
static char *syscallnames[] = {
    [SYS_fork] "fork",   [SYS_exit] "exit",     [SYS_wait] "wait",
    [SYS_pipe] "pipe",   [SYS_read] "read",     [SYS_kill] "kill",
    [SYS_exec] "exec",   [SYS_fstat] "fstat",   [SYS_chdir] "chdir",
    [SYS_dup] "dup",     [SYS_getpid] "getpid", [SYS_sbrk] "sbrk",
    [SYS_pause] "pause", [SYS_uptime] "uptime", [SYS_open] "open",
    [SYS_write] "write", [SYS_mknod] "mknod",   [SYS_unlink] "unlink",
    [SYS_link] "link",   [SYS_mkdir] "mkdir",   [SYS_close] "close",
    [SYS_sync] "sync",   [SYS_trace] "trace",
};
```

Inside the `syscall()` function, immediately after executing a system call, I added:

```c
if ((p->trace_mask >> num) & 1)
    printk("%d: syscall %s -> %ld\n",
           p->pid, syscallnames[num], p->trapframe->a0);
```

This checks whether the corresponding bit is enabled in the process's mask. If it is, the kernel prints the process ID, system call name and return value.

Finally, in `kernel/proc.c`, inside `fork()`, I added:

```c
np->trace_mask = p->trace_mask;
```

This makes child processes inherit the tracing mask from their parents.

### Check 2. Trace works

After compiling and starting xv6 again, I executed:

```
$ trace 32 grep hello README
3: syscall read -> 1023
3: syscall read -> 965
3: syscall read -> 453
3: syscall read -> 0
```

The output matched the expected result.

The first three calls returned 1023, 965 and 453 bytes. Together they make 2441 bytes, which is the size of README. The final `read` returned 0, indicating the end of the file.

This confirmed that the new system call was working correctly.

## Part 3. Play with the mask

The mask determines which system calls are printed. Each bit corresponds to a system call number. If bit N is enabled, system call N is traced.

### 3.1. All system calls

First, I enabled all bits using the mask `2147483647`:

```
$ trace 2147483647 grep hello README
4: syscall trace -> 0
4: syscall exec -> 3
4: syscall open -> 3
4: syscall read -> 1023
4: syscall read -> 965
4: syscall read -> 453
4: syscall read -> 0
4: syscall close -> 0
```

This allowed me to see all the system calls made by the process, including `trace`, `exec`, `open`, `read` and `close`.

### 3.2. Only fork

Next, I used mask `2`, which enables only system call number 1 (`fork`):

```
$ trace 2 usertests forkforkfork
usertests starting
test forkforkfork: 5: syscall fork -> 6
6: syscall fork -> 7
7: syscall fork -> 8
8: syscall fork -> 9
7: syscall fork -> 10
8: syscall fork -> 11
...
7: syscall fork -> 66
7: syscall fork -> -1
OK
ALL TESTS PASSED
```

The test created multiple processes, and their different PIDs appeared in the output. The final `fork` returned -1 because the process table was full and another process could not be created.

The test finished successfully with `ALL TESTS PASSED`.

This also confirmed that child processes inherited the tracing mask correctly.

### 3.3. Only write

Finally, I used mask `65536`, which enables system call number 16 (`write`):

```
$ trace 65536 echo hi
hi67: syscall write -> 2

67: syscall write -> 1
```

The output shows two `write` calls. The first returned 2 because it printed `hi`, and the second returned 1 because it printed the newline character.

The tracing message appears between `hi` and the newline because the kernel prints it immediately after each system call finishes.

### Observe

**1. In `trace 32 grep hello README`, why do you see only read, and not open or close?**

Mask `32` enables only system call number 5 (`read`), because 32 = 2^5. The `open` and `close` calls have different numbers, so they are not selected by this mask.

**2. In `forkforkfork`, three different PIDs print lines. Which line of code from Part 2 makes that possible?**

The following line in `kernel/proc.c`:

```c
np->trace_mask = p->trace_mask;
```

It copies the parent's tracing mask to the child process when `fork()` creates it.

**3. In `trace 65536 echo hi`, the trace line is printed between "hi" and the new line. Why? How many times does echo call write?**

Because `echo` makes two separate `write` system calls: one to print `hi` and another to print the newline character. The kernel prints the tracing message immediately after each system call finishes, which is why the trace message appears between them.

**4. Which mask traces both open (15) and close (21), and nothing else?**

The mask must enable bits 15 and 21:

- open (15) = 2^15 = 32768
- close (21) = 2^21 = 2097152

Adding them together:

32768 + 2097152 = **2129920**

Therefore, the required mask is **2129920**.

## Conclusions

With this lab, I learned how a system call works inside an operating system by implementing my own system call in xv6. I followed the process from assigning it a number and creating the user-side interface to implementing its handler inside the kernel.

I also learned how a process can store a tracing mask to select which system calls should be printed, and how child processes inherit this mask when created with `fork()`.

By testing different masks, I observed how `read`, `fork` and `write` behave, including their return values and process IDs. The final tests passed successfully, confirming that my implementation of `trace` works correctly.

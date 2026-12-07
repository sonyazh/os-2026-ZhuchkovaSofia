# LAB 8 – Report

Zhuchkova Sofia FAF-241

## Purpose of the work

To run the same process calls as in Lab 7 (`fork`, `exec`, `wait`) inside xv6, my own small OS, and to make two processes talk to each other through two pipes (`pingpong`).

## Part 1. run, inside xv6

I wrote `user/run.c` as given in the lab (the same three steps as on Linux, with the child becoming `echo`) and added `$U/_run\` to `UPROGS` in the Makefile.

```
$ run
parent: my pid is 3
child: my pid is 4
hello from the child
parent: child 4 ended with status 0
```

With the child becoming `ls` (`char *args[] = { "ls", 0 }; exec("ls", args);`):

```
$ run
parent: my pid is 3
child: my pid is 4
.              1 1 1024
..             1 1 1024
README         2 2 2441
...
find           2 26 42568
run            2 27 35920
console        3 28 0
parent: child 4 ended with status 0
```

With a program that does not exist (`exec("nosuchprog", args);`):

```
$ run
parent: my pid is 3
child: my pid is 4
exec failed
parent: child 4 ended with status 1
```

After the experiments I put the original `echo` version back.

### Observe

**1. Write the three calls that `run.c` uses in xv6 and the three calls that `run.c` used on Linux in Lab 7. What is the same?**

| Step | xv6 | Linux |
|---|---|---|
| copy the process | `fork()` | `fork()` |
| become another program | `exec("echo", args)` | `execlp("ls", "ls", "-l", NULL)` |
| wait for the child | `wait(&status)` | `waitpid(pid, &status, 0)` |

The ideas are exactly the same: `fork` returns 0 in the child and the child's PID in the parent, `exec` replaces the child with a new program and only returns if it fails, and the parent waits for the child to end and gets its exit status. Only the details of the calls differ: on Linux `execlp` searches the `PATH` and takes the arguments as a list, while xv6's `exec` takes the file name and an array of arguments ending with 0.

**2. Who prints "hello from the child": the code of `run`, or `echo`?**

`echo` does. The code of `run` never contains a `printf` with that text: it only passes the words `hello`, `from`, `the`, `child` as arguments to `exec`. After `exec("echo", args)` the child is no longer the `run` program, it is `echo`, and `echo` prints its arguments.

**3. Why is the status 1 here and 127 on Linux?**

The status is just the number that the child passes to `exit`. When `exec` fails, the line after it runs: in the xv6 program it is `exit(1)`, so the parent sees 1. In the Linux program it was `exit(127)`, so the parent saw 127 (127 is the number the shell uses for "command not found", the Lab 7 program copies that convention).

## Part 2. pingpong

I wrote `user/pingpong.c` and added `$U/_pingpong\` to `UPROGS`. The program makes two pipes, `p2c` (parent to child) and `c2p` (child to parent), and then forks:

- The parent writes one byte into `p2c[1]` and then waits in `read(c2p[0], &b, 1)`.
- The child reads the byte from `p2c[0]`, prints `received ping`, writes the byte into `c2p[1]` and exits.
- The parent's `read` returns, it prints `received pong` and collects the child with `wait(0)`.

Each process closes the pipe ends it does not use. The TODO lines are:

```c
read(p2c[0], &b, 1);     // child: read the byte from the parent
write(c2p[1], &b, 1);    // child: send the byte back
write(p2c[1], &b, 1);    // parent: send one byte (after b = 'x';)
read(c2p[0], &b, 1);     // parent: read the answer
```

```
$ pingpong
4: received ping
3: received pong
```

### Observe

**1. Why do you need TWO pipes, and not one for both directions?**

A pipe works in one direction only: what is written at one end can be read at the other end. With a single pipe, both processes would write into and read from the same stream, and a process could read back its own byte instead of the other one's: for example, the parent could write the byte and read it again before the child gets to it, so `ping` and `pong` would get mixed up. With two pipes, each direction has its own channel: `p2c` carries the byte only from the parent to the child, and `c2p` carries it only back.

**2. Nothing in your code says "wait until the child has replied". Which call makes the parent wait?**

The `read(c2p[0], &b, 1)` call in the parent. `read` on a pipe that is empty blocks (the process sleeps) until someone writes into it, so the parent stays there until the child sends the byte back. That's what guarantees the order `ping` first, `pong` second. (The final `wait(0)` only makes the parent wait for the child to end, after the exchange is done.)

## Conclusions

In this lab I saw that the calls from Lab 7 work the same way inside xv6: `fork` copies the process, `exec` replaces the child with another program (`echo` or `ls`) and only returns if it fails, and `wait` collects the exit status. The status of the failed `exec` was 1 in xv6 and 127 on Linux only because of the number that each program passes to `exit`. With `pingpong` I made two processes talk through two pipes, one for each direction. The blocking `read` made the parent wait for the answer, so `ping` always came before `pong`. 

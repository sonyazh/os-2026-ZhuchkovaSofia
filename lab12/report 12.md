# LAB 12 – Report

Zhuchkova Sofia FAF-241

## Purpose of the work

To use semaphores, mutexes and condition variables together on the classic problems: producer and consumer, readers and writers, and to see a deadlock appear and then remove it.

## Part 1. Producer and consumer

`prodcons.c` has a producer and a slow consumer around a buffer of 4 slots. The semaphore `empty` counts the free slots (starts at 4), the semaphore `full` counts the filled slots (starts at 0), and the mutex `lock` protects the buffer itself.

```
$ gcc -Wall -pthread -o prodcons prodcons.c
$ ./prodcons
put 1    (in buffer: 1)
put 2    (in buffer: 2)
put 3    (in buffer: 3)
put 4    (in buffer: 4)
            take 1   (in buffer: 3)
put 5    (in buffer: 4)
            take 2   (in buffer: 3)
put 6    (in buffer: 4)
            take 3   (in buffer: 3)
put 7    (in buffer: 4)
            take 4   (in buffer: 3)
put 8    (in buffer: 4)
            take 5   (in buffer: 3)
            take 6   (in buffer: 2)
            take 7   (in buffer: 1)
            take 8   (in buffer: 0)
```

### Observe

**1. The producer is fast, yet "in buffer" never goes above 4. Which call stops it?**

`sem_wait(&empty)` in the producer. The semaphore `empty` starts at 4 and each `put` takes one unit, so after 4 items it is 0. At 0, `sem_wait(&empty)` blocks the producer until the consumer takes an item and calls `sem_post(&empty)`. This is why every `put` after the fourth comes right after a `take`.

**2. Who waits at the start: the consumer or the producer? Which call makes it wait?**

The consumer waits (it is started first, but the buffer is empty). It stops at `sem_wait(&full)`, because `full` starts at 0, and it continues only after the producer calls `sem_post(&full)` for the first item. The producer does not have to wait at the start, since `empty` is 4.

**3. In `producer()`, swap the first two lines: lock the mutex BEFORE `sem_wait(&empty)`. What happens when the buffer is full, and why?**

The program hangs after `put 4` and prints nothing more (I stopped it with `Ctrl-C`):

```
put 1    (in buffer: 1)
put 2    (in buffer: 2)
put 3    (in buffer: 3)
put 4    (in buffer: 4)
^C
```

It is a deadlock. When the buffer is full, the producer already holds the mutex and then waits in `sem_wait(&empty)` for a free slot. But the only way to get a free slot is that the consumer takes an item, and the consumer needs the same mutex to do that, which the producer holds. Each one waits for the other forever. I put the lines back in the original order, and the program ran normally again.

## Part 2. The condition variable

`condvar.c` solves the problem of `order.c` with a mutex and a condition variable. The variable `ready` (protected by the mutex) is the condition. The reader checks it in a loop and, if it is 0, sleeps in `pthread_cond_wait`, which unlocks the mutex, sleeps, and locks the mutex again before it returns. The writer sets `ready = 1` and calls `pthread_cond_signal`.

```
$ gcc -Wall -pthread -o condvar condvar.c
$ ./condvar
B: not ready, I sleep
A: message written
B: I read "hello"
```

With `if (!ready)` instead of `while (!ready)`, the output was exactly the same:

```
B: not ready, I sleep
A: message written
B: I read "hello"
```

I put `while` back afterwards.

### Observe

**1. In `order.c` (Lab 11) the semaphore itself remembered that the message was ready. Here, which variable remembers it?**

The normal variable `ready`. The condition variable remembers nothing: it is only the place where B sleeps. If A signals when nobody is waiting, the signal is lost, so the state ("the message is ready") must be stored in `ready`, which is protected by the mutex.

**2. Replace `while (!ready)` with `if (!ready)`, compile, run. Does it still work here?**

Yes, it still worked, and the output was the same. In this small program there is only one reader and one writer, and the writer sets `ready = 1` before it signals, so when B wakes up, `ready` is always 1.

**3. Then why do we write `while`? Give one reason why a thread can wake up and still find `ready == 0`.**

With `if`, the thread checks the condition only once and, after waking, continues without checking it again. But waking up does not guarantee that the condition is true:
- A thread can wake up **without** anyone signaling it (a spurious wakeup), and then `ready` is still 0.
- With several waiting threads, another thread can wake first and take the thing away (change the condition) before this one gets the mutex back.

With `while`, the thread checks `ready` again after every wakeup, and goes back to sleep if it is still 0, so it is correct in all cases.

## Part 3. Readers and writers

`readers.c` uses two semaphores: `room` (1 = the room is free for a writer) and `rlock` (a lock around the counter `readers`). The first reader that comes in locks the room, and the last reader that leaves unlocks it.

```
$ gcc -Wall -pthread -o readers readers.c
$ ./readers
reader 1 reads 0     (readers inside: 1)
reader 2 reads 0     (readers inside: 2)
reader 3 reads 0     (readers inside: 3)
writer 1 writes 10 (alone)
writer 2 writes 20 (alone)
$ ./readers
reader 3 reads 0     (readers inside: 1)
reader 1 reads 0     (readers inside: 3)
reader 2 reads 0     (readers inside: 2)
writer 2 writes 10 (alone)
writer 1 writes 20 (alone)
```

In my runs the readers came in before the writers, so they all read 0. The order of the threads changes from run to run (it is decided by the system), but the writers were always alone, and all three readers were inside at the same time. (The "readers inside" numbers are printed out of order in the second run because the `printf` comes after the thread has released `rlock`, which is harmless.)

### Observe

**1. Three readers are inside at the same time, but a writer is always alone. Which two lines of `reader()` make that possible?**

```c
if (++readers == 1)    /* the first reader in locks out the writers */
    sem_wait(&room);
```
and
```c
if (--readers == 0)    /* the last reader out lets the writers in */
    sem_post(&room);
```
Only the first reader waits for `room` (and takes it), so the other readers enter without any waiting and all of them can read together. A writer needs the same `room`, so it must wait until the last reader has left and called `sem_post(&room)`. A writer also takes `room` for itself, so while it writes, nobody else (reader or writer) can be inside.

**2. Why does the counter `readers` need its own lock (`rlock`)? What could go wrong without it?**

`++readers` and `--readers` are the same kind of three-step operation (load, add, store) as `counter++` in Lab 11, so two readers arriving at the same time can lose an update. Then the counter would be wrong: for example, two readers might both see the value 0 and both think they are the first, or the count could drop to 0 while a reader is still inside, so the "last" reader would call `sem_post(&room)` too early and let a writer in while another reader is still reading. `rlock` makes the check and the change of the counter one protected step.

**3. Imagine readers that keep arriving without a pause. What happens to writer 2?**

Writer 2 would wait forever. The room is released only when `readers` falls to 0, but if new readers keep arriving before the last one leaves, the counter never reaches 0, so nobody calls `sem_post(&room)`. This problem is called starvation: the writer is not blocked by a deadlock, it just never gets its turn.

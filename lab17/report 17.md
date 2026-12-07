# LAB 17 – Report

Zhuchkova Sofia FAF-241

## Purpose of the work

To see that the threads of one process share the same memory, and to see what happens when they change one variable at the same time without a lock: a race condition.

## Part 1. Two threads, one counter

`fire.c` starts two threads. Each of them adds 1 to the same global variable `counter` a million times, with no lock. The expected result is 2 000 000.

```
$ gcc -Wall -Wextra -pthread -o fire fire.c
$ ./fire
thread 1 sees counter = 0
thread 2 sees counter = 530304
expected: 2000000
counter: 1575053    (lost updates: the race)
$ ./fire
thread 1 sees counter = 0
thread 2 sees counter = 0
expected: 2000000
counter: 1603606    (lost updates: the race)
$ ./fire
thread 2 sees counter = 0
thread 1 sees counter = 121088
expected: 2000000
counter: 1674040    (lost updates: the race)
```

It compiled without warnings.

### Observe

**1. Thread 2 prints a non-zero counter at the start, although it has not added anything yet. What does this tell you?**

In the first run thread 2 printed `counter = 530304`, and in the third run thread 1 printed `121088`. The thread that printed had not added anything itself, so the number can only come from the other thread. Both threads therefore read and change one and the same variable in the same memory. Threads of one process share their address space (global variables and the heap), and only their stacks are private. (In the second run both printed 0, because both started before either one had added anything. The start order of threads is not fixed.)

**2. The final counter is less than 2 000 000 and different in every run. Why?**

The three results were 1575053, 1603606 and 1674040. The line `counter++` looks like one step, but it is three: load the value into a register, add 1, store the value back. If both threads load the same value before either of them stores, both store value+1, and one of the two increments is lost. How often this happens depends on how the OS schedules the threads at that moment, and that is different in every run, so the loss is different too.

## Part 2. Four threads

`fire4.c` is the same program, but with four threads (`a`, `b`, `c`, `d`), each adding a million times, so the expected result is 4 000 000.

```
$ gcc -Wall -Wextra -pthread -o fire4 fire4.c
$ ./fire4
thread 1 sees counter = 0
thread 2 sees counter = 99912
thread 4 sees counter = 124062
thread 3 sees counter = 127308
expected: 4000000
counter: 1496337    (lost updates: the race)
$ ./fire4
thread 4 sees counter = 0
thread 3 sees counter = 0
thread 2 sees counter = 0
thread 1 sees counter = 30958
expected: 4000000
counter: 1204492    (lost updates: the race)
$ ./fire4
thread 1 sees counter = 0
thread 2 sees counter = 15722
thread 3 sees counter = 0
thread 4 sees counter = 0
expected: 4000000
counter: 1906315    (lost updates: the race)
```

| Run | Threads | Expected | Got | Lost | Lost % |
|---|---|---|---|---|---|
| 1 | 2 | 2 000 000 | 1 575 053 | 424 947 | 21% |
| 2 | 2 | 2 000 000 | 1 603 606 | 396 394 | 20% |
| 3 | 2 | 2 000 000 | 1 674 040 | 325 960 | 16% |
| 1 | 4 | 4 000 000 | 1 496 337 | 2 503 663 | 63% |
| 2 | 4 | 4 000 000 | 1 204 492 | 2 795 508 | 70% |
| 3 | 4 | 4 000 000 | 1 906 315 | 2 093 685 | 52% |

### Observe

**1. Is the loss bigger or smaller with four threads than with two?**

It is much bigger. With two threads I lost about 16–21% of the increments, with four threads about 52–70%. In the second run the program got only 1 204 492 out of 4 000 000. The result with four threads is even in the same range as with two (1.2–1.9 million), although the program does twice as much work. So most of the extra work was simply lost.

**2. Why does adding threads make it worse?**

With more threads, more of them are inside the three steps of `counter++` (load, add, store) at the same time. A thread that stores an old value + 1 also overwrites everything the other threads added since it loaded the value. With four threads there are more such overlaps, so more updates are overwritten. The result is also different in every run, because it depends on the scheduling.

**3. One sentence: what would fix it?**

Make `counter++` one indivisible step, so that only one thread can do the load, add and store at a time: protect it with a mutex (`pthread_mutex_lock` / `pthread_mutex_unlock` around `counter++`, as in `mutex.c` from Lab 11) or use an atomic increment.

## Conclusions

- The threads of one process share their memory: a global variable is one variable for all of them (thread 2 saw the changes of thread 1).
- `counter++` is not atomic. It is three steps (load, add, store), and when threads overlap in them, updates are lost. This is a race condition.
- The wrong result is different in every run, because it depends on how the OS schedules the threads. This is why races are hard to find by testing.
- More threads on the same unprotected variable means more lost updates: 16–21% with two threads, 52–70% with four.
- The fix is to let only one thread at a time change the shared variable, with a mutex or an atomic operation.

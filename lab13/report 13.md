# LAB 13 – Report

Zhuchkova Sofia FAF-241

## Purpose of the work

To build semaphores inside the xv6 kernel as three new system calls (`sem_init`, `sem_down`, `sem_up`, numbers 24, 25 and 26), and to see that a semaphore is a number, a spinlock that protects it, and the kernel's `sleep` and `wakeup`.

## Part 1. The numbers and the user side

I added the numbers to `kernel/syscall.h` (after `SYS_trace 23` from Lab 10), the declarations to `user/user.h`, the stubs to `user/usys.pl`, wrote the test programs `user/semtest.c` and `user/mix.c`, and added `$U/_semtest\` and `$U/_mix\` to `UPROGS`.

```c
#define SYS_sem_init 24
#define SYS_sem_down 25
#define SYS_sem_up   26
```

**Check 1.** The calls reach the kernel, which does not know them yet. The child ran before the parent:

```
$ semtest
3 semtest: unknown sys call 24
4 semtest: unknown sys call 25
child: I ran after the parent
parent: done, I let the child go
...
```

## Part 2. The kernel side

I created `kernel/sem.c` with a table of 8 semaphores; each one is a spinlock and an `int value`. The heart is `sys_sem_down`:

```c
acquire(&s->lock);
while (s->value == 0) {
  sleep_prepare(s);         // I will sleep on the address of s
  release(&s->lock);        // never sleep holding a spinlock
  sleep();                  // returns at once if sem_up came in between
  acquire(&s->lock);
  if (killed(myproc())) { release(&s->lock); return -1; }
}
s->value--;
release(&s->lock);
```

and `sys_sem_up` adds 1 and wakes the sleepers:

```c
acquire(&s->lock);
s->value++;
wakeup(s);
release(&s->lock);
```

I added `$K/sem.o \` to `OBJS` in the Makefile and the three `extern` lines and table entries in `kernel/syscall.c`.

**Check 2.** The child waited for the parent, and ping and pong alternate:

```
$ semtest
parent: done, I let the child go
child: I ran after the parent
ping 1
  pong 1
ping 2
  pong 2
ping 3
  pong 3
semtest: OK
```

## Part 3. A semaphore as a lock: mix

Without the lock, the letters of the two processes mix; with `mix lock` (semaphore 3, start value 1) every line stays whole:

```
$ mix
AAAAbbbbbbbbAbbAAbbAbAAAbbbbbbbbbbbbbAbAbAAAAAAAAAAAAAAAAA
AAAAAAAAAAAAbb
bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbA
...
$ mix lock
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
(five lines of A)
bbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
(five lines of b)
```

The four Observe answers are in `notes.txt`.

## Conclusions

In this lab I built semaphores inside the kernel as three system calls. A semaphore is only a number protected by a spinlock: `sem_down` sleeps while the number is 0 (releasing the spinlock before it sleeps, and testing again with `while` after it wakes up), and `sem_up` adds 1 and wakes the sleepers. `semtest` showed that the child really waits for the parent (it was asleep and used no CPU) and that ping and pong take turns. With `mix` I saw that without a lock two processes mix the letters of their lines, because one line costs 31 `write()` calls, and that a semaphore started at 1 works as a lock that keeps each line whole.

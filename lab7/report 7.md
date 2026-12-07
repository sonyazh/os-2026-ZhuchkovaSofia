# LAB 7 – Report

Zhuchkova Sofia FAF-241

## Purpose of the work

To run, on Linux, the three things the shell does for every command: creating a process (`fork`, `exec`, `wait`), redirecting output (`ls -l > out.txt`) and connecting two programs with a pipe (`ls /etc | wc -l`), using short C programs, and to watch a zombie process appear.

## Part 1. fork + exec + wait

I wrote `run.c` as given in the lab: the parent prints its PID and calls `fork()`, the child prints its PID and its parent's PID and calls `execlp("ls", "ls", "-l", NULL)`, and the parent waits with `waitpid` and prints the child's exit status.

```
$ gcc -Wall -Wextra -o run run.c && ./run
parent: my PID is 6986
child: my PID is 6987, my parent is 6986
total 24
-rwxrwxr-x 1 vboxuser vboxuser 16392 Dec  7 12:34 run
-rw-rw-r-- 1 vboxuser vboxuser   875 Dec  7 12:34 run.c
parent: child 6987 ended with status 0
```

Then I changed the `execlp` line in a copy (`test.c`).

With `date`:
```
parent: my PID is 7609
child: my PID is 7610, my parent is 7609
Mon Dec  7 12:41:38 PM UTC 2026
parent: child 7610 ended with status 0
```

With a program that does not exist (`nosuchprog`):
```
parent: my PID is 7692
child: my PID is 7693, my parent is 7692
exec: No such file or directory
parent: child 7693 ended with status 127
```

### Observe

**1. The line `perror("exec")` is in the child, right after `execlp`. Why is it printed only with `nosuchprog`?**

When `execlp` succeeds, it replaces the whole child process with the new program (`ls` or `date`), so the old code, including the lines after `execlp`, is gone and never runs. `execlp` returns only when it fails, because the program was not found. So `perror("exec")` runs only with `nosuchprog`, and it printed `No such file or directory`.

**2. Which number does the child print as "my parent", and whose PID is it?**

In the first run the child printed `my parent is 6986`. That is the PID of the parent process, the `./run` program itself, which printed `parent: my PID is 6986` on its first line. The child is a copy created by `fork()` in that process.

**3. What status does the parent see with `ls`, and what status with `nosuchprog`?**

With `ls` (and also with `date`) the parent sees status 0, which means success. With `nosuchprog` it sees status 127. The exec failed, so the child continued to the line `exit(127)`, and 127 is the code the shell also uses for "command not found".

## Part 2. A zombie, on purpose

I copied the original `run.c` (the `ls` version) to `zombie.c` and added `sleep(20);` just before `waitpid`:

```c
    int status;
    sleep(20);                           /* the new line */
    waitpid(pid, &status, 0);            /* step 3: wait for the child */
```

While the parent was sleeping:

```
$ ./zombie > /dev/null &
[1] 7866
$ sleep 2; ps -o pid,ppid,stat,cmd
    PID    PPID STAT CMD
   6894    6854 Ss   /usr/bin/bash
   7866    6894 S    ./zombie
   7868    7866 Z    [ls] <defunct>
   7878    6894 R+   ps -o pid,ppid,stat,cmd
```

After the 20 seconds:

```
$ ps -o pid,ppid,stat,cmd
    PID    PPID STAT CMD
   6894    6854 Ss   /usr/bin/bash
   7899    6894 R+   ps -o pid,ppid,stat,cmd
[1]+  Done                       ./zombie > /dev/null
```

### Observe

**1. Which letter does `ls` have in the STAT column, and what does it mean?**

`ls` has the letter `Z` (shown as `[ls] <defunct>`). It means a zombie: the process has already ended, but its entry stays in the process table because its parent (PID 7866, the `./zombie` program, see the PPID column) has not yet called `wait` to collect its exit status. A zombie uses no CPU and no memory, only a slot in the process table.

**2. After 20 seconds, is the `[ls] <defunct>` line still there? Which line of `zombie.c` made it disappear?**

No, the second `ps` shows no `ls` and no `./zombie` any more. The line `waitpid(pid, &status, 0);` made it disappear: after the `sleep(20)` ended, the parent called `waitpid`, which collected the child's exit status, and then the kernel removed the finished child from the process table. The parent then ended too (the shell printed `Done`).

## Part 3. Redirection: ls -l > out.txt

I wrote `redirect.c` as given in the lab. In the child it closes descriptor 1, opens `out.txt`, and then runs `ls -l`.

```
$ gcc -Wall -Wextra -o redirect redirect.c && ./redirect
open gave descriptor 1
done: the listing is in out.txt
$ head -3 out.txt
total 92
-rw-r--r-- 1 vboxuser vboxuser     0 Dec  7 12:49 out.txt
-rwxrwxr-x 1 vboxuser vboxuser 16336 Dec  7 12:49 redirect
```

### Observe

**1. Which number did `open` give, and why exactly that one?**

`open` gave descriptor 1. `open` always returns the smallest free descriptor number. The child had 0 (input), 1 (output) and 2 (errors) open, and `close(1)` freed number 1, so the smallest free number was 1, and the new file `out.txt` took its place.

**2. `ls` was not changed at all. Why does its listing not appear on the screen?**

`ls` always writes its output to descriptor 1 and doesn't know where that points. After `close(1)` and `open`, descriptor 1 in the child points to `out.txt` and not to the terminal, and `exec` keeps the open descriptors. So `ls` wrote the listing into the file, and the screen only shows the two messages printed by the program itself (`open gave descriptor 1` goes to stderr, and `done: ...` is printed by the parent, whose descriptor 1 is unchanged). This is how the shell implements `>`.

**3. To redirect the errors instead (like `2> err.txt`), which descriptor would you close before `open`?**

Descriptor 2, because standard error is number 2. After `close(2)`, `open` would give 2 to the file, and everything `ls` writes as an error would go there.

## Part 4. A pipe: ls /etc | wc -l

I wrote `pipeline.c` as given in the lab: one `pipe`, two `fork`s. In the first child (`ls`), descriptor 1 is replaced by the write end `p[1]` of the pipe. In the second child (`wc`), descriptor 0 is replaced by the read end `p[0]`. Every process closes the pipe ends it doesn't use.

```
$ gcc -Wall -Wextra -o pipeline pipeline.c && ./pipeline
236
$ ls /etc | wc -l
236
```

### Observe

**1. Did `./pipeline` and `ls /etc | wc -l` give the same number?**

Yes, both printed 236. My program builds the same pipeline that the shell builds for `ls /etc | wc -l`.

**4.3 Break it on purpose.** In a copy (`broken.c`) I turned the parent's `close(p[1]);` into a comment. The program did not end. I ran it in the background and looked at the processes:

```
$ ./broken &
[1] 8438
$ sleep 2; ps -o pid,ppid,stat,cmd
    PID    PPID STAT CMD
   6894    6854 Ss   /usr/bin/bash
   8438    6894 S    ./broken
   8441    8438 S    wc -l
   8447    6894 R+   ps -o pid,ppid,stat,cmd
```

**2. After the change, which of the two children never ends, `ls` or `wc`?**

`wc` never ends. In the `ps` output `ls` is gone (it finished and was collected), but `wc -l` is still there, sleeping (`S`). The parent waits for it with its second `wait(NULL)`, so it does not end either.

**3. Why, in one sentence: what is `wc` waiting for?**

`wc` is waiting for the end of its input: a pipe reports "end of file" only when every copy of the write end `p[1]` is closed, and the parent still holds one open, so `wc` keeps waiting for more data that will never come.

After `kill %1` the parent was terminated, `wc` ended with it and `ps` showed no leftover processes:

```
$ kill %1
[1]+  Terminated                 ./broken
$ ps -o pid,ppid,stat,cmd
    PID    PPID STAT CMD
   6894    6854 Ss   /usr/bin/bash
   8489    6894 R+   ps -o pid,ppid,stat,cmd
```

## Conclusions

In this lab I ran the three things a shell does for every command. With `fork`, `exec` and `wait` I saw how a process is born: the child is a copy of the parent, `exec` replaces it with another program (and only returns if it fails, which gave exit status 127 for a program that doesn't exist), and the parent collects the exit status with `wait`. When the parent sleeps before `wait`, the finished child stays in the process table as a zombie (`Z`) until it is collected. With `redirect.c` I saw that `>` is just `close(1)` followed by `open`, because `open` gives the smallest free descriptor, so the program (`ls`) writes to the file without knowing it. With `pipeline.c` I built `ls /etc | wc -l` from one `pipe` and two children, using `dup` in the same way, and got the same number as the shell (236). When the parent kept the write end of the pipe open, `wc` never got the end of its input and the program hung, which shows why every process must close the pipe ends it doesn't use.

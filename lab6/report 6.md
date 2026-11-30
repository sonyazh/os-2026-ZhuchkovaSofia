# LAB 6 – Report

Zhuchkova Sofia FAF-241

## Purpose of the work

To look inside the xv6 file system: to read inode numbers, types and sizes, to write my own `stat`-like program (`mystat`), to measure the limits defined in `kernel/fs.h`, and to write `find`, which walks the directory tree recursively.

## Part 1. Read what xv6 shows you

```
$ ls
.              1 1 1024
..             1 1 1024
README         2 2 2441
cat            2 3 36760
...
console        3 25 0
$ mkdir a
$ ls a
.              1 26 32
..             1 1 1024
```

Each line is: name, type, inode number, size in bytes.

### Observe

**1. What do types 1, 2 and 3 mean?**

From `kernel/stat.h`: `T_DIR` = 1 is a directory, `T_FILE` = 2 is a regular file, `T_DEVICE` = 3 is a device (for example `console`).

**2. Which inode number does the root directory have, and why are `.` and `..` the same there?**

The root directory has inode 1. In the root, `.` (the directory itself) and `..` (its parent) are the same, because the root has no parent above it and its `..` points to itself. That's why both lines show inode 1 and the same size, 1024 bytes.

**3. An empty directory `a` has size 32. How big is one entry, and which two entries does `a` contain?**

A directory is a table of fixed-size entries. `struct dirent` in `kernel/fs.h` has a 2-byte inode number (`ushort inum`) and a name of `DIRSIZ` = 14 bytes, so one entry is 2 + 14 = 16 bytes. 32 / 16 = 2 entries: `.` (inode 26, the directory `a` itself) and `..` (inode 1, its parent, the root).

## Part 2. Write mystat

I completed `user/mystat.c` (the `typename` function and the loop that calls `stat()` and prints the result) and added `$U/_mystat\` to `UPROGS` in the Makefile.

```
$ mystat README . console
README: file, inode 2, links 1, size 2441 bytes
.: directory, inode 1, links 1, size 1024 bytes
console: device, inode 26, links 1, size 0 bytes
$ ln README r2
$ mystat README r2
README: file, inode 2, links 2, size 2441 bytes
r2: file, inode 2, links 2, size 2441 bytes
$ rm README
$ mystat r2
r2: file, inode 2, links 1, size 2441 bytes
$ cat r2 | wc
48 336 2441 
```

### Observe

**1. Paste the outputs after `ln` and after `rm`. What changed and what did not?**

After `ln`: `README` and `r2` both show inode 2, links 2, size 2441. After `rm README`: `r2` shows inode 2, links 1, size 2441.

What changed is only the link count: 1 after the file was created, 2 after `ln`, and 1 again after `rm`. What did not change: the inode number (2), the size (2441 bytes) and the content. `cat r2 | wc` still reads 48 lines, 336 words and 2441 bytes, so no data was lost. `ln` doesn't copy the file, it adds a second name for the same inode, and `rm` removes only one name.

**2. Find the line in `sys_unlink` that decrements the link count. When are the data blocks freed?**

The line is `ip->nlink--;` (line 244 of `kernel/sysfile.c`, inside `sys_unlink`). It lowers the link count of the inode by one, after the directory entry has been erased (the `writei` call just before it). The data blocks are not freed by `unlink` itself: they are freed only when the link count has reached 0 and no process has the file open any more. As long as a name is left, like `r2` in my test, the data stays.

(The other `nlink--` at line 178 is in `sys_link`, where it undoes the `nlink++` if the link could not be created. The one at line 239 lowers the parent's count when a subdirectory is removed, because its `..` entry disappears.)

**3. xv6 has no symbolic links and no permissions. Look at `struct dinode`: which fields does an xv6 inode have?**

`struct dinode` in `kernel/fs.h` has exactly six fields:

| Field | Meaning |
|---|---|
| `short type` | file type (directory, file or device) |
| `short major` | major device number (only for devices) |
| `short minor` | minor device number (only for devices) |
| `short nlink` | number of links (names) to the inode |
| `uint size` | size of the file in bytes |
| `uint addrs[NDIRECT + 1]` | addresses of the data blocks |

There is no field for an owner, for permission bits (`rwx`) or for timestamps, which explains why xv6 has no permissions. The type field only knows directory, file and device, and the inode has no place to store a target path, so there are no symbolic links either. This is much simpler than the Linux inodes you saw in Lab 5 (`stat` showed owner, mode and times).

## Part 3. Measure the limits

```
$ grep -n "define BSIZE\|define NDIRECT\|define NINDIRECT\|define DIRSIZ" kernel/fs.h
5:#define BSIZE   1024 // block size
26:#define NDIRECT   12
27:#define NINDIRECT (BSIZE / sizeof(uint))
54:#define DIRSIZ 14
$ make clean ; make fs.img 2>&1 | grep nmeta
nmeta 47 (boot, super, log blocks 31, inode blocks 13, bitmap blocks 1) blocks 1953 total 2000
```

```
$ mkdir averyveryverylongname
$ ls
...
mystat         2 25 36352
console        3 26 0
averyveryveryl 1 27 32
```

### Observe

**1. What does `ls` show for `averyveryverylongname`, and which constant explains it?**

`ls` shows `averyveryveryl`, only the first 14 characters of the name. The constant `DIRSIZ` = 14 in `kernel/fs.h` explains it: the name field of a directory entry (`struct dirent`) has room for only 14 characters, so the longer name was cut when the entry was stored. The directory itself was created normally (type 1, inode 27, size 32), but its name is limited to 14 characters.

**2. Compute the largest file xv6 can hold.**

- Block size: `BSIZE` = 1024 bytes.
- Direct blocks: `NDIRECT` = 12.
- One indirect block holds block numbers of 4 bytes each: `NINDIRECT` = 1024 / 4 = 256 block numbers.
- Maximum number of blocks per file: 12 + 256 = 268.
- Maximum size: 268 × 1024 = **274,432 bytes** (268 KB).

**3. From the `nmeta` line: how many blocks does the whole disk have, and how many are for the log, the inodes, and the data?**

The whole disk has 2000 blocks (about 2 MB with 1024-byte blocks). From the `nmeta` line:

| Part | Blocks |
|---|---|
| boot block | 1 |
| superblock | 1 |
| log | 31 |
| inodes | 13 |
| free-block bitmap | 1 |
| data | 1953 |

The first five add up to 47 blocks (`nmeta`) and 47 + 1953 = 2000 blocks. So 31 blocks are for the log, 13 for the inodes and 1953 for the data.

## Part 4. Write find

I wrote `user/find.c` (starting from `user/ls.c`) and added `$U/_find\` to `UPROGS`. `find <dir> <name>` prints every path under `<dir>` whose last component is `<name>`. It works like this:

1. It opens the path and calls `fstat` on it. If the last part of the path equals `<name>`, it prints the path.
2. If the path is a directory, it reads its entries one by one (`struct dirent`, 16 bytes each) and skips the free slots (`inum == 0`) and the entries `.` and `..` (otherwise it would loop forever).
3. For every other entry it builds the full path `dir/name` in a buffer and calls `find` again on it (recursion), which handles files and sub-directories in the same way.
4. It closes every directory it opened.

Test on a fresh disk (`make clean ; make qemu`):

```
$ mkdir a
$ mkdir a/b
$ echo x > a/b/r2
$ echo y > a/r2
$ ln cat r2
$ find . r2
./a/b/r2
./a/r2
./r2
$ find a b
a/b
```

`find . r2` finds the three files called `r2` in three different directories, and `find a b` finds the directory `a/b`, because directories are checked by name too.

## Conclusions

In this lab I looked at how the xv6 file system works from the inside. From `ls` I read the type, inode number and size of each entry, and I found that a directory is a table of 16-byte entries (a 2-byte inode number and a 14-character name), so an empty directory with `.` and `..` is 32 bytes. With my `mystat` program I saw that a hard link is a second name for the same inode: `ln` raised the link count to 2, and `rm` lowered it to 1 without losing any data, and in the source (`sys_unlink`) the data is freed only when the count reaches 0. An xv6 inode has only a type, device numbers, a link count, a size and block addresses, so there are no permissions and no symbolic links. I measured the limits: names have at most 14 characters (`DIRSIZ`), a file can have at most 12 + 256 blocks = 274,432 bytes, and the disk has 2000 blocks, 47 of them for metadata. Finally, I wrote `find` by reusing the directory-reading code from `ls.c` and adding a recursive call.

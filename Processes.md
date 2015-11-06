Processes are instances of executing [[programs | Programs]]. The kernel allocates resources (like user-space memory) to them, and takes care of running them.

## Processes Have IDs

Processes need some way to be uniquely identified on a Linux system (so we can kill them, stop them, start them back up, etc). What do we turn to when we need unique identifiers? IDs. PIDs to be precise in this situation; on Linux, the data type is called `pid_t`, and it's usually an `int`. 

The system call `getpid()` will always return the PID of the caller.

```c
#include <unistd.h>
#include <stdio.h>

int main() {
  printf("%d", getpid());
  return 0;
}
```

## Processes Have Parents (Well, Parent)

The process that creates a process is its parent. Well, at least originally, but we'll get to that later.

A process's parent process ID is the process ID of its parent, duh. Similar to `getpid()`, there's a `getppid()` system call to get the process ID of a parent process.

> The `fork()` system call creates a new process that executes the same program starting at the point `fork()` was called. It returns zero for a child process and a positive integer for the parent process. This is how we can distinguish between code in each process.

```c
#include <unistd.h>
#include <stdio.h>

void println(void) {
  printf("\n");
}

void child_process(void) {
  printf("child's pid %d ppid %d", getpid(), getppid());
  println();
}

void parent_process(void) {
  printf("parent's pid %d ppid %d", getpid(), getppid());
  println();
  sleep(1);
  printf("PARENT EXITING");
}

int main(void) {
  pid_t pid;

  pid = fork();

  if (pid == 0) {
    printf("CHILD");
    println();
    child_process();
  } else {
    printf("PARENT");
    println();
    parent_process();
    println();
  }

  return 0;
}
```

This program should yield output that looks something like:

```
PARENT
parent's pid 24960 ppid 24864
CHILD
child's pid 24961 ppid 24960
PARENT EXITING
```

What you'll notice is that the child process's `ppid` is the `pid` of the parent process.

## I Abandoned My Child!

Yes, processes can abandon their children as well. So what happens to the child then? Does its `ppid` refer to a non-existent process? Switch up the program above to remove the `sleep()` call in the parent process, and the parent will tend to exit before the child process runs (since it will take some time to allocate the child process and switch over to running it). What will the output be now?

```
PARENT
parent's pid 25087 ppid 24864

CHILD
child's pid 25088 ppid 1
```

Huh? The `ppid` of the child is now 1. On Linux systems, this process is called `init`; on Unix it's called `launchd`. This "grandparent of all processes" does what any normal grandparent does when their child does--it adopts the grandchild.
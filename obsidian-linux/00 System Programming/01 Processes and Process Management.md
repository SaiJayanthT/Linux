
Now we'll understand what Linux actually does when you execute that program.

**The central concept of this topic: A process is a program in execution.**

We'll learn this using Linux commands first, then write C programs to observe process behavior.

### **Learning objectives**

By the end of this topic, you'll understand:

- What a process is
    
- Program vs. process
    
- Process ID (PID) and Parent Process ID (PPID)
    
- How Linux tracks processes
    
- Foreground and background processes
    
- Process states
    
- How to inspect and terminate processes
    
- How a process is created using `fork()`
    
- How a process executes another program using `exec()`
    
- How a parent process waits for a child using `wait()`
    
- What zombie and orphan processes are
    

## **Step 1 — Program vs. process**

Consider the C program you created in Topic 1:

```
#include <stdio.h>

int main(void)
{
    printf("Hello from Linux System Programming!\n");
    return 0;
}
```

You compiled it:

```
gcc hello.c -o hello
```

The file `hello` is a **program**. It is stored on your filesystem.

When you execute:

```
./hello
```

Linux creates a **process** to execute that program.

**Program**

hello

Stored executable

**Process**

Running instance

Execution state

One executable can be run multiple times, creating multiple processes.

For example, if you execute the same program three times, Linux can create three separate processes.

Each process has its own process identity and execution state.

## **Step 2 — Understand PID and PPID**

Every process has a unique **Process ID (PID)** while it exists.

A process also has a **Parent Process ID (PPID)**, identifying the process that created it.

Let's inspect your current shell.

Run:

```
echo $$
```

This prints the PID of your current Bash shell.

Now run:

```
ps -p $$ -o pid,ppid,comm
```

Example output:

```
    PID    PPID COMMAND
   2450    2400 bash
```

Interpretation:

- `PID`: Bash process ID
    
- `PPID`: Parent process ID
    
- `COMMAND`: Process name
    

The parent process might be the WSL terminal's shell launcher or another process in the startup chain.

### **Important terminology**

|Term|Meaning|
|---|---|
|PID|Process ID|
|PPID|Parent Process ID|
|UID|User ID|
|GID|Group ID|

These identifiers are important when working with process permissions, signals, and debugging.

## **Step 3 — Observe processes using Linux commands**

Linux provides several commands to inspect running processes.

### **3.1** `ps` **— Process status**

Run:

```
ps
```

This usually shows processes associated with your current terminal.

To see all processes:

```
ps -e
```

To see detailed information:

```
ps -ef
```

To see a process tree:

```
ps -ef --forest
```

Common output columns

|Column|Meaning|
|---|---|
|UID|User owning the process|
|PID|Process ID|
|PPID|Parent Process ID|
|C|CPU utilization indicator|
|STIME|Start time|
|TTY|Terminal associated with process|
|TIME|CPU time consumed|
|CMD|Command used to start it|

### **3.2** `top` **— Live process monitoring**

Run:

```
top
```

This displays a continuously updated view of running processes.

You can observe:

- CPU usage
    
- Memory usage
    
- Process IDs
    
- Process states
    
- System load
    

Press `q` to exit.

### **3.3** `pstree` **— Process hierarchy**

Check whether it is installed:

```
pstree
```

If unavailable:

```
sudo apt install psmisc
```

Then run:

```
pstree -p
```

The `-p` option displays process IDs.

This is useful because Linux processes form a hierarchy: processes can create child processes, which can create their own children.

## **Step 4 — Create your first long-running process**

Let's create a simple program that runs continuously.

Open:

```
nano process_demo.c
```

Write:

```
#include <stdio.h>
#include <unistd.h>

int main(void)
{
    while (1)
    {
        printf("Process is running. PID = %d\n", getpid());
        sleep(2);
    }

    return 0;
}
```

Compile:

```
gcc -Wall -Wextra process_demo.c -o process_demo
```

Execute:

```
./process_demo
```

Example:

```
Process is running. PID = 3100
Process is running. PID = 3100
Process is running. PID = 3100
```

Here, `getpid()` is a Linux system call interface that returns the current process ID.

We'll study system calls in detail in Topic 3.

For now, observe that the process remains alive until you stop it.

Press:

```
Ctrl + C
```

This sends an interrupt signal to the foreground process, normally causing it to terminate.

## **Step 5 — Foreground and background processes**

A foreground process occupies your terminal while it runs.

A background process runs without blocking your shell's command prompt.

Execute:

```
./process_demo &
```

The `&` starts the command in the background.

You'll see output similar to:

```
[1] 3100
```

Here:

- `1` is the shell's job number.
    
- `3100` is the process ID.
    

Now you can execute other commands:

```
ps -ef | grep process_demo
```

### **Shell job commands**

|Command|Purpose|
|---|---|
|`jobs`|List background jobs|
|`fg`|Bring a job to foreground|
|`bg`|Resume a stopped job in background|
|`Ctrl + Z`|Suspend foreground process|
|`Ctrl + C`|Interrupt foreground process|

Try:

```
jobs
```

Bring the process to the foreground:

```
fg
```

Stop it using `Ctrl + C`.

## **Step 6 — Terminate a process using its PID**

Sometimes a process does not stop normally, or it is running in another terminal.

First, find its PID:

```
pgrep process_demo
```

Then terminate it:

```
kill <PID>
```

Replace `<PID>` with the actual process ID.

For example:

```
kill 3100
```

By default, `kill` sends `SIGTERM`, which requests the process to terminate gracefully.

If a process refuses to terminate, you can use:

```
kill -9 <PID>
```

This sends `SIGKILL`.

**Important:** Use `kill -9` only when necessary. It does not allow the process to perform normal cleanup.

## **Step 7 — Explore the** `/proc` **filesystem**

This is particularly important for your future Linux driver development.

Linux exposes process and kernel information through the virtual filesystem `/proc`.

Run:

```
ls /proc
```

You'll see many numbered directories.

Each number generally represents a process ID.

For example, if your process PID is `3100`:

```
ls /proc/3100
```

Inspect its status:

```
cat /proc/3100/status
```

Look for:

```
Name:
State:
Pid:
PPid:
Uid:
Gid:
```

You can also inspect the command line:

```
cat /proc/3100/cmdline
```

And its memory mappings:

```
cat /proc/3100/maps
```

We'll explore `/proc` more deeply when we study memory management and Linux internals.

## **Step 8 — Understand process states**

A process is not always actively executing on the CPU.

Linux processes can be in different states.

|State|Meaning|
|---|---|
|`R`|Running or ready to run|
|`S`|Interruptible sleep|
|`D`|Uninterruptible sleep|
|`T`|Stopped|
|`Z`|Zombie|

You can observe process states using:

```
ps -eo pid,ppid,state,comm
```

For example, a program that calls:

```
sleep(10);
```

will typically enter the sleeping state while waiting.

A process in the `R` state is either executing or waiting in the run queue for CPU time.

## **Step 9 — Parent and child processes**

Now we reach the most important programming concept in this topic.

Linux supports creating a new process using:

```
fork()
```

The process that calls `fork()` is called the **parent process**.

The newly created process is called the **child process**.

**Parent Process**

PID = 1000

fork()

**Parent continues**

PID = 1000

**Child created**

PID = 1001

After `fork()`, both processes continue executing from the instruction immediately following the call.

We'll write a complete `fork()` program in the next lesson of this topic.

The three essential functions are:

|Function|Purpose|
|---|---|
|`fork()`|Create a child process|
|`exec()` family|Replace the current process's program|
|`wait()` / `waitpid()`|Wait for a child process|

These are fundamental to understanding how Linux launches applications and manages processes.
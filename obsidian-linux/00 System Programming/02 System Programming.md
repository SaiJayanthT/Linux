We'll start Topic 3 from the beginning and follow the same concise, structured format suitable for your Obsidian `.md` notes.

## **Learning roadmap**

| Lesson | Subject                               |
| ------ | ------------------------------------- |
| 3.1    | What are System Calls?                |
| 3.2    | User Mode vs. Kernel Mode             |
| 3.3    | How System Calls Work Internally      |
| 3.4    | System Calls vs. Library Functions    |
| 3.5    | File Descriptors                      |
| 3.6    | `write()` System Call                 |
| 3.7    | `read()` System Call                  |
| 3.8    | `open()` and `close()`                |
| 3.9    | Error Handling — `errno`              |
| 3.10   | Observing System Calls Using `strace` |

# **Lesson 3.1 — What are System Calls?**

## **1. Understanding the concept**

Imagine you're developing a C application that needs to:

- Read a file from storage.
    
- Write data to a file.
    
- Create a new process.
    
- Allocate memory.
    
- Communicate with a hardware device.
    

Can your application directly perform all these operations?

No. Many operating-system services are managed by the Linux kernel.

Your application requests these services through **System Calls**.

A system call is a mechanism through which a user-space application requests a service from the Linux kernel.

## **2. System call architecture**

The following diagram shows the general execution flow.


```mermaid
flowchart TD
    A["User Application"] --> B["C Library - glibc"]
    B --> C["System Call Interface"]
    C --> D["Linux Kernel"]
    D --> E["Perform Requested Operation"]
    E --> F["Return Result"]
    F --> G["User Application"]
```

### **Component responsibilities**

|Component|Responsibility|
|---|---|
|User Application|Requests an operation|
|glibc|Provides library functions and system call wrappers|
|System Call Interface|Provides controlled entry into the kernel|
|Linux Kernel|Performs the requested operation|
|Return Result|Returns the result to the application|

## **3. Examples of Linux system calls**

|System call|Purpose|
|---|---|
|`read()`|Read data|
|`write()`|Write data|
|`open()`|Open a file|
|`close()`|Close a file descriptor|
|`fork()`|Create a child process|
|`execve()`|Execute another program|
|`wait4()`|Wait for a child process|
|`mmap()`|Map memory|
|`ioctl()`|Device-specific control operations|
|`socket()`|Create a communication endpoint|

These system calls will be important when we move towards Linux device driver development.

## **4. Practical example — Using write()**

Let's write a simple C program using the `write()` system call interface.

Create a file:

```
cd ~/linux_learning/system_programming
mkdir -p topic03
cd topic03
nano lesson1.c
```

Enter this program:

```
#include <unistd.h>

int main(void)
{
    const char message[] = "Hello from Linux!\n";

    write(1, message, sizeof(message) - 1);

    return 0;
}
```

Compile:

```
gcc -Wall -Wextra lesson1.c -o lesson1
```

Execute:

```
./lesson1
```

Expected output:

```
Hello from Linux!
```

### **Understanding the code**

```
write(1, message, sizeof(message) - 1);
```

|Argument|Meaning|
|---|---|
|`1`|Standard output file descriptor|
|`message`|Address of the data|
|`sizeof(message) - 1`|Number of bytes to write, excluding the null terminator|

The `write()` interface requests the kernel to write the supplied data to the specified file descriptor.

## **5. System call vs. library function**

An important distinction:

|Function|Category|
|---|---|
|`printf()`|C library function|
|`scanf()`|C library function|
|`malloc()`|C library function|
|`read()`|System call interface|
|`write()`|System call interface|
|`open()`|System call interface|

A library function does not necessarily invoke the kernel. Some library functions use system calls internally.

For example:

```
printf("Hello Linux\n");
```

`printf()` is a C library function.

```
write(1, "Hello Linux\n", 12);
```

`write()` is a Linux system call interface.

> [!IMPORTANT]  
> System calls provide the controlled interface between user-space applications and the Linux kernel.


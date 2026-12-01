
## **Step 1 — Understand your Linux environment**

Open your Ubuntu terminal in WSL2.

Run:

```
uname -a
```

This displays information about your Linux kernel.

Now run:

```
cat /etc/os-release
```

This displays your Ubuntu distribution information.

Next:

```
whoami
```

This displays your current Linux username.

And:

```
pwd
```

This means **Print Working Directory**. It tells you where you currently are in the filesystem.

Example:

```
/home/jayanth
```

Your Linux home directory is usually:

```
/home/<username>
```

You can navigate to it using:

```
cd ~
```

Check your current directory again:

```
pwd
```

## **Step 2 — Linux filesystem structure**

Linux organizes files differently from Windows.

In Windows, you might have:

```
C:\
D:\
```

In Linux, everything starts from a single root directory:

```
/
```

![[00 System Programming/Attachments/Pasted image 20261128201955.png]]

Some important directories:

|Directory|Purpose|
|---|---|
|`/`|Root of the filesystem|
|`/home`|Users' home directories|
|`/root`|Root user's home directory|
|`/etc`|System configuration files|
|`/bin`|Essential user commands|
|`/usr`|Applications, libraries, and development files|
|`/var`|Logs and variable data|
|`/tmp`|Temporary files|
|`/dev`|Device files|
|`/proc`|Kernel and process information|
|`/sys`|Kernel device and hardware information|

For Linux system programming, pay special attention to:

- `/proc` — process and kernel information
    
- `/dev` — device interfaces
    
- `/sys` — device and driver information
    
- `/usr/include` — C header files
    
- `/usr/lib` — libraries
    

We'll explore `/proc`, `/dev`, and `/sys` in more detail when we reach system calls and device drivers.



## **Step 3 — Understand Linux permissions**

Linux assigns permissions to files and directories.

Run:

```
ls -l
```

Example output:

```
-rw-r--r-- 1 user user 0 Nov 28 20:00 practice.c
```

Let's understand the permission field:

```
-rw-r--r--
```

Permission breakdown

`-`

File type: regular file

`rw-`

Owner permissions

`r--`

Group permissions

`r--`

Others' permissions

The three basic permissions are:

|Permission|Meaning|Numeric value|
|---|---|---|
|`r`|Read|4|
|`w`|Write|2|
|`x`|Execute|1|

For example:

```
chmod 755 script.sh
```

This means:

- Owner: read, write, execute
    
- Group: read, execute
    
- Others: read, execute
    

For a C source file, executable permission is not normally required. The compiled binary needs execute permission.



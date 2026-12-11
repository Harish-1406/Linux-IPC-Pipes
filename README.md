# Linux-IPC--Pipes
Linux-IPC-Pipes


# Ex03-Linux IPC - Pipes

# AIM:
To write a C program that illustrate communication between two process using unnamed and named pipes

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux Process API - pipe(), fifo()

### Step 3:

Testing the C Program for the desired output. 

# PROGRAM:

## C Program that illustrate communication between two process using unnamed pipes using Linux API system calls


```c
#include <stdio.h>
#include <unistd.h>
#include <string.h>
#include <sys/wait.h>

int main()
{
    int fd[2];
    char buffer[100];

    pipe(fd);

    if (fork() == 0)
    {
        close(fd[1]);
        read(fd[0], buffer, sizeof(buffer));
        printf("Child Process Received: %s\n", buffer);
        close(fd[0]);
    }
    else
    {
        close(fd[0]);
        write(fd[1], "Hello from Parent", 18);
        close(fd[1]);
        wait(NULL);
        printf("Parent Process Completed\n");
    }

    return 0;
}
```


## OUTPUT

<img width="802" height="117" alt="image" src="https://github.com/user-attachments/assets/750f8d4a-782f-4aea-9b04-34a54a12efc2" />


## C Program that illustrate communication between two process using named pipes using Linux API system calls

```c
#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <sys/wait.h>

int main()
{
    int fd;
    char buffer[100];

    mkfifo("myfifo", 0666);

    if (fork() == 0)
    {
        fd = open("myfifo", O_RDONLY);
        read(fd, buffer, sizeof(buffer));
        printf("Child Process Received: %s\n", buffer);
        close(fd);
    }
    else
    {
        fd = open("myfifo", O_WRONLY);
        write(fd, "Hello through Named Pipe", 26);
        close(fd);
        wait(NULL);
        printf("Parent Process Completed\n");
        unlink("myfifo");
    }

    return 0;
}
```



## OUTPUT

<img width="595" height="190" alt="image" src="https://github.com/user-attachments/assets/a7fcc2b4-29bb-4f04-8098-fb0deed0c6f8" />


# RESULT:
The program is executed successfully.

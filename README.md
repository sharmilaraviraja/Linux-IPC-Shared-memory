# Linux-IPC-Shared-memory
Ex06-Linux IPC-Shared-memory

# AIM:
To Write a C program that illustrates two processes communicating using shared memory.

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux Process API - Shared Memory

### Step 3:

Execute the C Program for the desired output. 

# PROGRAM:

## Write a C program that illustrates two processes communicating using shared memory.

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <sys/wait.h>

int main()
{
    int shmid;
    char *shared_memory;

    shmid = shmget(1234, 1024, 0666 | IPC_CREAT);

    shared_memory = (char *)shmat(shmid, NULL, 0);

    pid_t pid = fork();

    if (pid == 0)
    {
        printf("Child process reading message: %s\n", shared_memory);

        shmdt(shared_memory);
        exit(0);
    }
    else
    {
        sprintf(shared_memory, "Hello from Parent Process");

        printf("Parent process wrote message\n");

        wait(NULL);

        shmdt(shared_memory);

        shmctl(shmid, IPC_RMID, NULL);
    }

    return 0;
}



## OUTPUT
<img width="666" height="132" alt="image" src="https://github.com/user-attachments/assets/42e499f9-ad7f-4ddf-9b9a-26d4ff59af11" />


# RESULT:
The program is executed successfully.

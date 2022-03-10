
## Set up 
If you do not already have the project cloned you can do so by running;

```
git clone https://github.com/tmella/cs310_eduOS.git
```
Then navigate to the projects root directory: 
```bash 
cd cs310_eduOS
```

### Running on DCS
DCS systems will already have all the necessary dependencies to run the project. To set up all the required ENV variables, and helper tools (oshelper), go ahead and run the following:

```bash
chmod +x config.sh && source ./config.sh
```

### Running locally (Linux and OSX only)
If you are running locally its likely you won't have the required dependencies (unless you are into OS development). The script dependency-installer.sh will take care of downloading, and building the required software, which will be added to build-tools/bin. (This allows for a non-intrusive installation, just delete the directory and consider it gone). Run as follows:

```bash
chmod +x dependency-installer.sh && ./dependency-installer.sh 
```
This will install the required compiler, assembler, and GNU tools required.

***The emulator however cannot be built from source*** (unless you have specific a linux system, 35min and patience), therefore it will have to be installed traditionally with a package manager. The guide for which can be found at the [OS README](https://github.com/tmella/cs310_eduOS/blob/main/README.md)

Once completed the above. You can set up your environment to run the OS with:

``` bash
source ./config.sh
```
> In case of ``Permission denied`` make sure the executable has the correct permissions by running ``chmod +x ./config.sh``


***


Finally, use the ``oshelper`` to load the lab: 

```bash 
oshelper load lab3
```

>Make sure you have committed all the unsaved changes on your current branch. The helper will not override them however they will be [stashed away](https://www.atlassian.com/git/tutorials/saving-changes/git-stash). You will be prompted before stashing


## User programs (an overview)
In the previous lab we saw that each process is allocated a virtual address space which allows us to provide an application with the illusion that it is working in a contiguous memory block when in reality its memory is potentially spread across the whole RAM (fix). This allows us to not only divide our memory as we see fit (avoid fragmentation independent of a processes memory layout) but also provide memory protection between different processes. To give a real example, it essentially stops your text editor from messing with the weather app. 


With this idea of protection and isolation in mind most common operating systems (included ours) enforce _protection rings_. This hardware specific (x86) concept essentially grants different permissions to processes depending on what ring they are in. Typically, there are 4 levels of protection (kernel, drivers, drivers (more restrictive), user). However our system will only have 2: kernel mode and user mode. We grant drivers full access to the drivers as they are not external (written by us). 

When in user mode the instructions that we can execute are limited, the instructions the CPU can execute are categorised into restricted and non-restricted. Naturally, we can only run the later. Applications, which run in user mode, are not only restricted by what they can execute if not they are also restricted by what memory they are allowed to access. 

In the last lab we already saw that the Kernel is mapped from address ``0x000000`` to ``0x300000``, however if you check out a page table entry, see ``struct page_t`` in ``kernel/memory/paging.h``  you will see that we are expected to provide a ***us*** flag, which if set will allow instructions executing in user mode to access it. You may also have noticed that the whole kernel is mapped to our virtual space however it is set to kernel mode. So __How do we access Kernel functions? Printing? Manipulating files/memory?__

This is simple, it is done via _syscalls_. Syscalls, or system calls, act as the gateway between user mode and kernel mode. Therefore if our application requires any action to be carried out which it does not have access to then it will request for it to be done by the Kernel. The kernel will then provide the application what it requires (if the kernel sees fit). The syscalls for our system can be found at ``stlib/syscall.c``. 

Finally, if you are familiar with C you will have noticed that the examples provided of restricted operations are usually operations provided by the C standard library. This is because GNU provides a stdlib which encapsulates common operations which included system calls, this allows for a smoother coding experience as well as an abstraction on top of this lower level concept. 

Our OS comes with its own ``stdlib`` including some basic syscalls, in this lab you will be learning about user programs, sycalls and you will implement your own stdlib functions. 


## Task 1: Write a custom user program
We will ease into the world of user processes by creating our first user program in this OS. You can do so by creating a new C file in the ``user/`` directory. Much like any runnable file in C it should have a main method. You can use this as a template: 

```C 

#include "stdlib.h"
#include "memory.h"

int main(int argc, const char *argv[]) {
   printf("This is a user program");
}

```
Feel free to add any message you want. Once completed you can go ahead and test out your simple program. 

Build and start the OS by running:

```bash
oshelper run 
```
You should be presented with a shell script like the one below:

<img width="777" alt="Screenshot 2022-03-10 at 00 41 27" src="https://user-images.githubusercontent.com/44194617/157564366-7a92d53c-1d54-4599-b920-7c82dcd91fd3.png">



#### Kernel vs User mode
In lab 1 we saw how to set up and run a kernel process. As a reminder navigate to the ``create_process()`` method in the ``kernel/process/process_scheduler.c``. A relevant snippet can be found below:

```C
process_control_block *create_kernel_process(void (*text)()) {
    ...
    unsigned int *esp = alloc_frame_addr() + FRAME_SIZE;
    push_to_stack(esp, (unsigned int) text);
    push_to_stack(esp, (unsigned int) start_up_process);
    for(int i = 0; i < 4; i++)
        push_to_stack(esp, 0);
    ...
}
```



TODO perhaps consider talking about the crt0 file (appendix?)

## Task 2: Pass arguments to user programs
## Task 3: Implement syscalls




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

When in _bash_ (unix shell) you navigate your machine by executing different commands such as (``ls``,``clear``, ``cd``), each of these commands are originally user applications written in some higher level language which are then compiled and placed onto the PATH. This OS has been designed in a similar manner, except there is no ``PATH`` all the shell commands are hard coded (for now). The commands available at the moment are: ``ls`` and ``clear``

Go ahead and find and run your new user program. You can run it by executing the following:

```bash
shell> <program_name>
```

***Your program should then execute and return you back to the shell when completed***


#### Theory: Kernel vs User mode

_What is the difference between this and processes in Lab 1?_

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
The take away from this code snipped is how we are setting up the stack to execute the process. We start by adding the register values that the ``context_switch.asm`` routine expects, then we add an intermediary helper method ``start_up_process``, and finally we point to the program text. 

In order to switch the user mode the stack setup varies very slightly, we leverage the set up function, now called ``user_startup`` in order to perform the jump into _user mode_. This can be seen below:

```C
process_control_block *create_process_u(char *name) {
    ...
    push_to_stack(esp, PROCESS_START);
    push_to_stack(esp, 0);
    push_to_stack(esp, (unsigned int) user_start_up);
    for(int i = 0; i < 4; i++)
        push_to_stack(esp, 0);
    ....
}

void user_start_up(uint32_t text) {
    unlock_scheduler();
    jump_usermode(text);
}
```
``jump_usermode`` is an assembly routine defined in ``kernel/process/user_switch.asm`` which among other things changes the data and code segments that we defined in our [GDT](todoAddLink) during the boot process. Essentially, this sets the required flags to tell the CPU that we are in user mode and that only certain operations are now permitted.

***

If you want to test this out for yourself. You can go ahead and try to run a malicious instruction to see that indeed you cannot. For instance, try adding the following into your new program:

```C
asm volatile("hlt");
``` 
> This instruction puts the CPU to sleep. Its what we use for the idle function. It would be very dangerous if my Java program could take down my whole machine

You should be presented with the following error. The app will be terminated and the shell process will return:
<img width="719" alt="Screenshot 2022-03-10 at 09 57 15" src="https://user-images.githubusercontent.com/44194617/157637545-7833c846-98d3-4f6e-9557-63e43e9305de.png">


## Task 2: Pass arguments to user programs (echo)
As we saw before CLI commands we use in a Linux bash shell are simply programs executed and added to the ``PATH``. These commands allow for arguments to be passed to them, for instance  the command ``ls -a /`` takes 2 arguments as input and then ``ls`` is run with those arguments. 

You may have noticed that in our OS we are still not able to pass arguments to our programs. The reason for this is because of the missing implementation to the following method from ``kernel/process/process_scheduler.c``:

```C
void pass_args(unsigned int * esp, int argc, char **argv) {
    // TODO: implement in Lab 2 task 2
}
```

This method essentially adds the arguments to the program stack. Most C programs start with a main method with the following signature ``int main(int argc, const char *argv[])``, this signature expects to find the arguments on the stack, therefore when creating the user process we must set up the stack to match the expected signature. 

> Normally, the compiler would take care of such things, however at this low level it is down to us to implement this

*** 
***Your task is to implement the CLI command ``echo``*** 

By the end of the lab you should be able to run the following:

```bash 
shell> echo "Wow I created my own echo"
```

Required steps:
* Create a program named echo 
* Set up the process stack to pass the arguments 
* Modify ctr0 file to hand args over to user program


### Create echo program
There should already be a file called ``echo.c`` in the ``user/`` directory. This file is empty and is up to you to implement. The implementation should be rather straight forward in that it should simply print the arguments it receives. 

**Reminder of C entry point:** The main method in C which has the signature ``int main(int argc, const char *argv[])`` is the main entry point to our program. As you can see the method expects two arguments to be passed by the caller (OS) ``argc`` and ``argv``. The former provides us with the number of arguments passed to the program and ``argv`` is an array of char pointers, here we store all the arguments that have been passed to the program. 

With the above in mind to implement echo you should have to create a loop which iterates ``argc`` times and prints to the screen using the ``stdlib/`` method ``void printf(const char *format, ...)`` to print to the screen. 

### Set up the stack
Now that we have a simple echo program written it is time to add the arguments to the programs stack. 

When we call a method in any program under the hood what happens is that the arguments to this method are previously placed onto the stack and therefore the method knows exactly where to find them. Usually, the compiler of a program takes care of placing values onto the stack and the callee method just expects to find them there. You will see more of this in detail if you take _Compiler Design_. However, in our case when we are creating a process we create the stack manually as you should be able to appreciate from the following method:

``` C
unsigned int *set_user_stack(unsigned int stack_btm, int argc, char **argv) {
    // Stack grows down so add Frame
    unsigned int *esp = stack_btm + FRAME_SIZE;

    /* Set the arguments Main will expect */
    pass_args(esp, argc, argv);

    push_to_stack(esp, PROCESS_START);
    push_to_stack(esp, 0);
    push_to_stack(esp, (unsigned int) user_start_up);
    for(int i = 0; i < 4; i++)
        push_to_stack(esp, 0);

    return esp;
}
```
Remember the stack grows upwards therefore when we context switch to this process the stack will be read from bottom up, therefore the arguments to be passed to our program should be placed above ``PROCESS_START`` (entry point for the program). This logic, which you will need to complete can be found at:

``` C

void pass_args(unsigned int *esp, int argc, char **argv) {
    // add argvs to the stack 
    // finally add the argc 
}
```
You should add methods to the stack by using the provided macros: 
```C
#define push_to_stack(esp, elem) (*(--esp) = elem)
```

Once done, if ordered correctly these elements will be placed onto the stack. 

### Passing args to the program
You may remember from the last lab that all user programs are linked with a file ``ctr0.c`` placed at the very beginning. This file acts as the entry point for any user program. Essentially, the idea is that we use this file to do any required set up before execution the file, so this could include memory management, and other ``stdlib`` functionality that needs to be pre-created. 
This file is also in charge of exiting the program and returning control back to the OS once the method has finished. This can be found in this line:

```C
exit(main(0, 0));
```
Here your task is to very simply pass the parameters received in the ``_start`` method to the main method of the user program. Eventually, it should look like:

```C
exit(main(argc, argv));
```

This simple task is a quick reminder that the user program does not just start executing immediately if not there are intermediary steps taken by the OS to ensure correct execution. 


***

If all has gone well you should have a working implementation of ``echo``. Go ahead and test it out by running:

```bash 
oshelper run 
```
And then in the OS call:

```bash 
echo This is my working echo
```

## Task 3: Implement syscalls



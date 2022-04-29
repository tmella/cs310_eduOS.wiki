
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
If you are running locally its likely you won't have the required dependencies (unless you are into OS development). The script ``dependency-installer.sh`` will take care of downloading, and building the required software, which will be added to build-tools/bin. (This allows for a non-intrusive installation, just delete the directory and consider it gone). Run as follows:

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
In the previous lab we saw that each process is allocated a virtual address space which allows us to provide an application with the illusion that it is working in a contiguous memory block when in reality its memory is potentially spread across the whole of RAM. This allows us to not only divide our memory as we see fit (avoid fragmentation independent of a processes memory layout) but also provide memory protection between different processes. To give a real example, it essentially stops your text editor from messing with the weather app. 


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

You may have noticed that in our OS we are still not able to pass arguments to our programs. The reason for this is because of the incomplete implementation to the method ``int parse_args(char *cmd, char **cmds)`` in ``kernel/shell.c``. Currently, the shell takes the first word from the input and drops the rest. 

Your first task is to convert the string ``cmd`` into a series of substrings and save it to a ``char**``, an array of strings. 

For this you will have to implement the function ``char *next_word(char *str1)``, which initially takes as input a sentence and it will return a pointer to the first word. This method should store a static variable to the previously parameter ``str1`` so that to fetch the next word of the same sentence you only have to call ``next_word(null_ptr)``. You should add your implementation to the following method:
File located at ``stdlib/string.c``
``` C
char *next_word(char *str1) {
    static char* remainder;
    
    /* Technically unreachable if string formatted correctly */
    return null_ptr;
}
```

This method is a simplified version of the standard string method provided by GNU ``char *strtok(char *str, const char *delim)``, which divides a sentence based on a specified delimiter. In our case we assume delim will always be whitespace. 

An overview of the required steps is:
* Ignore initial whitespace
* Iterate over first word until end of string ``\0`` or a space ``' '``
* Add a string end to the first word (``'\0'``)
* Set the sentence pointer to the next char after the first word (for the next call)
* Use this method in ``parse_args`` in ``kernel/shell``


*** 

Now that we are able to parse our shell input into commands we now need to propagate these commands from the OS shell down to the user application. 

The first step we will need to take is provide two arguments to the ``create_user_process`` method. This method will expect you to pass the command name (already provided), ``int argc`` a count of the number of params, and finally ``char ** argv`` an array of strings of the actual commands. 

You may recognise these parameter names from most C applications main method. Main, the entry point to C programs, has the signature: ``int main(int args, char *argv[])``. These arguments that the method expects are exactly the parameters we are currently trying to pass. When we call any method in C they way the parameters are passed to the method is through the stack. Whoever calls this method must be sure to place all arguments in a specified order before calling, because if not this method will not find the arguments and will read whatever value it finds on the stack. Therefore our current task is to correctly place these values on the stack. 

The stack setup is taken care of in ``kernel/process/process_scheduler.c``, specifically in the method ``set_user_stack``, which then calls ``pass_args``. Here is where we need to inject our newly parsed parameters. Currently, the stack sets both ``args`` and ``argv`` to 0. You task is to modify these values and use the parameters passed in from the shell. You should modify this method, specifically calls to ``push_to_stack()``:

``` C
unsigned int * pass_args(page_directory_t *dir, unsigned int * esp, int argc, char **argv) {
    // TODO: implement in Lab 2 task 2

    if(argc > 0) {
        // Copying string to shared met location

        /* Here we push a pointer to this shared memory */
        push_to_stack(esp, 0);
    }

    /* Push the final number of arguments*/
    push_to_stack(esp, 0);
    return esp;
}
```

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

If all has gone well you should be able to pass arguments to a program. The way we can test this is by implementing a very basic CLI command ``echo``. 

### Create echo program
There should already be a file called ``echo.c`` in the ``user/`` directory. This file is empty and is up to you to implement. The implementation should be rather straight forward in that it should simply print the arguments it receives. 

**Reminder of C entry point:** The main method in C which has the signature ``int main(int argc, const char *argv[])`` is the main entry point to our program. As you can see the method expects two arguments to be passed by the caller (OS) ``argc`` and ``argv``. The former provides us with the number of arguments passed to the program and ``argv`` is an array of char pointers, here we store all the arguments that have been passed to the program. 

With the above in mind to implement echo you should have to create a loop which iterates ``argc`` times and prints to the screen using the ``stdlib/`` method ``void printf(const char *format, ...)`` to print to the screen. 


Once you are done with your print look, you can test your work by running:

```bash 
oshelper run 
```
And then in the OS call:

```bash 
echo This is my working echo
```


***



## Task 3: Implement syscalls
Now that we are familiar with the concept of Kernel and User space, its time to dive into how exactly user programs can run privileged operations within this limited mode. 

The truth is they cannot, at least not on their own. User applications must request any privileged operations be carried our by the operating system. You can recall from the last lab that when we mapped the Kernel to each process, yet we cannot actually access that code or text(data). So they was we get around this is request from the OS that certain operations be carried out for us. This type of API published by the Operating System is referred to as system calls. 

System calls, usually wrapped in ``stdlib`` helper functions, are not functions as we know then in C. In ``x86`` they are actually interrupts. This means that we essentially forcing the CPU to halt execution to deal with our request. This type of interrupt cannot be triggered via a regular C method. These types of instructions can only be done in ``assembly``, however we are able to introduce _inline assembly_ into C. An example of this is for example:

```C
void set_page_dir(page_directory_t *dir) {
    asm volatile ("mov %0, %%eax;"
                  "mov %%eax, %%cr3"
    : : "r" (dir)
    : "eax"
    );
}
```
This type of command tells the C compiler to inject the assembly in between the instructions generated by C. 

*** 

At the moment user applications can only print in black and white, however we would like them to be able to print in colour. The screen driver which is part of the Kernel space has two methods ``print_string`` and ``print_string_colour``, however at the moment we are unable to call this from the user space. Therefore, the only way is to leverage syscalls. 

In order to fully connect user applications and the driver you will have to do the following:
* Create a new syscall in the ``OS``
* Create a new syscall call in ``stdlib``

### Syscall in the OS
Here what we are doing is expanding the API methods we are exposing to the user world. To do so you will have to navigate to ``kernel/sycalls.c``. This file handles and dispatches the syscall interrupts to the appropriate methods in the OS. 

A syscall in an OS is trigger by calling the following instruction ``int 0x80``. This instruction interrupts the CPU, which is then caught by the operating systems interrupt handler found at ``kernel/interrupts/idt.c``. When triggering an interrupt the values currently in registers at time of interrupt are saved and passed to these handling methods. This allows us to distinguish the types of syscalls, we use the value currently stored in ``eax``. At the moment we have defined the following values:

``` C
#define SYSCALL_PROCESS_EXIT 0
#define SYSCALL_PROCESS_SLEEP 1
#define SYSCALL_PRINT 2
```

Here you should go ahead and create a fourth type ``SYSCALL_PRINT_C`` and add it to the switch case in the ``handle_syscall`` method. 

You should be able to appreciate how we pass chars in syscall by observing the already implemented ``SYSCALL_PRINT`` method. However, we still need to dedicate a CPU register to store the colour code we wish to print. In this case we will use the ``esi`` register. 

> ``esi`` is a basic register typically used for memory and strings

The switch statement for the ``SYSCALL_PRINT_C`` var should contain a call to the OS screen driver function extracting the ``char *`` from the ``edi`` register and the colour code from the ``esi`` register. 

Something like the below would work:

```C 
print_string_colour((char *) regs->edi, regs->esi);
```

Now we have exposed a new OS method we need to create the caller in the ``stdlib``. 

### Syscall in the stdlib
The ``stdlib`` is created with the aim of reducing the amount of basic code programmers need to write but also is often used to encapsulate the system calls made to the operating system. For instance when printing to the screen, when reading from the file system, etc. 
Here what we want to do is the latter, we will create a method named ``print_colour(char *ch)`` which will trigger an interrupt and hopefully print to the screen. 

In order to do this you should navigate to ``stdlib/syscall.c`` and add implement the method ``void print_c_syscall(char *text, unsigned int colour)``. This method will be written in inline assembly and will need to do the following:

* Move the text to ``edi``
* Move the colour to ``esi`` 
* Move the syscall code to ``eax`` (the same value as defined in the OS)

Your implementation should resemble that of ``void print_syscall(char *text, unsigned int colour)`` but with an extra register and value. As seen below:

```C
void print_syscall(char *text) {
    asm("mov %0, %%edi;"
        "mov %1, %%eax;"
        "int $0x80;"
    : : "r" (text), "r" (SYSCALL_PRINT)
    : "eax", "edi", "esi"
    );
}
```

#### Color codes
The color of text and the background is defined as a char value. This value normally defined as a 2 digit hexadecimal value as ``0x<text\><background\>``. You can use the following table with its color codes 
to form the correct color attribute ([source](https://en.wikipedia.org/wiki/BIOS_color_attributes)):

| Dec  | Hex | Colour |
| --- | --- | --- |
| 0  | 0x0  | Black | 
| 1  | 0x1  | Blue | 
| 2  | 0x2  | Green | 
| 3  | 0x3  | Cyan | 
| 4  | 0x4  | Red | 
| 5  | 0x5  | Magenta | 
| 6  | 0x6  | Brown | 
| 7  | 0x7  | Light Grey | 
| 8  | 0x8  | Dark Grey | 
| 9  | 0x9  | Light Blue | 
| 10 | 0xA  | Light Green | 
| 11 | 0xB  | Light Cyan | 
| 12 | 0xC  | Light Red | 
| 13 | 0xD  | Light Magenta | 
| 14 | 0xE  | Yellow | 
| 15 | 0xF  | White | 


***

If all has gone well you will successfully created an OS syscall. You can test it out by directly calling your method ``print_c_syscall`` from one of your user applications. 

Run the OS with:

```bash 
oshelper run 
```

Add the code to a user program and run it with:

```bash 
shell> <program_name> 
```
You should see something like:

<img width="710" alt="Screenshot 2022-03-11 at 17 33 58" src="https://user-images.githubusercontent.com/44194617/157918922-9858c61c-6499-46fb-a20f-8fadee4799cd.png">



#### What have I learnt here?
Printing in colour probably doesn't seem like the most impressive high level achievement as in most languages it is a simple one liner. However, in this task we have not only dived into how it is done, if not we implement the method ourselves. You learned how programs interact with the OS via interrupts called syscall, and you saw how ``stdlib`` is slightly more that just boilerplate code. 
Finally, we saw some basic inline assembly notation. C is a low level language by nature, but we have taken that one step further by forcing the compiler to include assembly instructions directly rather than relying on ``gcc`` to do it for us. 


## Saving changes to a forked repository
> Forking guide below, skip if you are comfortable with git
 
If you would like to save the changes you have made to your own git repository then this can be achieved by forking. Essentially, what forking does is make a clone of this project and saves it to your github account. This way you can modify it in any way you like without affecting the root project.

Initially, you cloned the original project and, if you saved your project in between tasks, then you committed locally to a repository which points to the _remote origin_  of the original project. To redirect the changes to your account you must do the following:
1. Log into Github.com and fork the original project (top right hand side of the page)
2. Redirect the origin to point to your new cloned remote repository. This can be done with the following command:
```
git remote set-url origin <FORKED_URL> 
git push -u origin lab3_work
```




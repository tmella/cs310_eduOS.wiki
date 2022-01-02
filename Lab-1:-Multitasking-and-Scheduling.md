
### Set up
TODO: need to describe how to use the set up script 

## Processes (a quick overview)
Processes, as you will have seen in CS241, processes in an OS are simply programs in execution. Most operations and applications running on your machine at the moment are different running processes all working together to keep the machine running. Therefore one of the main roles of an OS is processes management, this includes creation, destruction, scheduling and resource management. In our educational operating system this is all handled in the _scheduler.c_ (add relative link) file. 

Processes are represented by _process control blocks_ PCBs, these store all the information necessary to manage a process. The definition for this OS can be found in _process.h_ and is structured in the following manner:

```
typedef struct {
    uint8_t state;
    unsigned int esp; // Stack pointer
    page_directory_t *cr3; // Page table (directory) ptr
} process_control_block;
// TODO: add the latest version later
```

This structure will most likely different from the theory you will have seen in lectures. Such as missing ..... The reason for this is that at this stage of the OS development we will be focussing solely on Kernel processes rather a user process. We will dive into processes and rights in lab2/3. The difference essentially lies in:
* We do not load an executable file known as a process text and store it in memory. Instead we store a pointer to a kernel function which will be executed by placing it on the process stack
* Each process does not have its own heap (dynamic memory region) as if necessary they will use ``k_malloc(uint_32)``


# Task 1: Welcome process
***Define a process that will be run once the OS setup is finished running***

### Starting the OS
In order to start the OS go ahead and run the following:
```
./oshelper run
```
If all has worked then you should be presented with the following screen:


***If not then please call a helper over***

_What is happening here?_ When the OS boots it goes through a few operations before it can be considered function. Namely, bootloading, initialising each component of the OS (processes, memory, timer, interrupts, etc). (TODO add a link to this)


### Writing my first process
Now that we can run the actual OS, I encourage you to open the project in your favourite OS, unless you would like to tackle it in _Vim_. As a shortcut to open the project in _Atom_ go ahead and run the following: ``./oshelper atom`` or ``atom <proj_dir>``






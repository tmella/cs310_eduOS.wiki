
### Set up
TODO: need to describe how to use the set up script 

## Processes (a quick overview)
Processes, as you will have seen in CS241, processes in an OS are simply programs in execution. Most operations and applications running on your machine at the moment are different running processes all working together to keep the machine running. Therefore one of the main roles of an OS is processes management, this includes creation, destruction, scheduling and resource management. In our educational operating system this is all handled in the _scheduler.c_ (add relative link) file. 

Processes are represented by _process control blocks_ PCBs, these store all the information necessary to manage a process. The definition for this OS can be found in _process.h_ and is structured in the following manner:

``` C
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

***


### Starting the OS
In order to start the OS go ahead and run the following:
```bash
oshelper run
```
If all has worked then you should be presented with the following screen:


***If not then please call a helper over***

Once all the set up is done, you will be presented with a screen which will wait for you to press _y_ to continue to the next screen. _Before_ pressing _y_ you are encouraged to have a look at what is going on. 

_What is happening here?_ When the OS boots it goes through a few operations before it can be considered function. Namely, bootloading, initialising each component of the OS (processes, memory, timer, interrupts, etc). (TODO add a link to this)


### Writing my first process
Now that we can run the actual OS, I encourage you to open the project in your favourite IDEA. As a shortcut to open the project in _Atom_ go ahead and run the following: ``oshelper atom`` or ``atom <proj_dir>``

Navigate to the file ``/kernel/process/tasks/task1.c``. And you should the following method:

```C
void welcome_process() {
    // TODO: create a basic method perhaps with a welcome method
    exit(0);
}

```

- [ ] Create a welcome process

You should complete the above message to create a process which will greet you once set up is complete. 

> stdlib: If you are familiar with C you will know that many of the methods you regularly use (printf, malloc, strcpy) are provided by a standard library usually included as part of the OS that you are using. Therefore, this OS has an stdlib of its own, which can be found at ``stdlib/`` TODO: improve sounds a bit blunt. 

You are encouraged to use one of the bellow methods to get started:
```C
int printf(const char *format, ...);

// Here c_attribute is a COLOR attribute (add link to bellow on how to use them)
int printf_c(char c_attribute, const char *format, ...) 
```

Test your output by running:
```bash
oshelper task1
```
You can "kill" the OS by using ``ctrl^C`` in same terminal window you are running the script on or (find out what happens on the DCS machines). Be careful that _Qemu_ (the emulator) will often grab your mouse and you may struggle to get it back, for this I encourage you to use keyboard shortcuts to return back to the terminal window. 


### What have I achieved so far?
As said before an OS manages hundreds of processes simultaneously, however for now we have started by creating and running just one. Once you have finished defining the welcome method, the method is loaded into a process by using the following method, which can be found on _line 33_(fix) in ``kernel/kernel.c``:

```C
void main() {
    /* OS initialisation Code ... */

    /* Create and store the process  */
    create_process(welcome_process);

    /* Start the process scheduler, which will run your code */
    start_scheduler();
}
```

***Save you current progress by running***
```
   TODO: come up with some sort of method for saving this

 Presumably, the students should have to fork this repo and save their progress in a new branch

```








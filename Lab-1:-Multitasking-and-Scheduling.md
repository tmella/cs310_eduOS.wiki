
### Set up
First of all you should clone the OS:
```
git clone https://github.com/tmella/cs310_eduOS
cd cs310_eduOS
```

#### Running on DCS
DCS systems will already have all the necessary dependencies to run the project. To set up all the required ENV variables, and helper tools (``oshelper``), go ahead and run the following:
```bash
chmod +x config.sh # Make executable
source ./config.sh 
```


#### Running locally _( Linux and OSX only )_
If you are running locally its likely you won't have the required dependencies (unless you are into OS development). The script ``dependency-installer.sh`` will take care of all downloading, and building the required software, which will be added to ``build-tools/bin``. (This allows for a non-intrusive installation, just delete the directory and consider it gone). Run as follows:
```bash
chmod +x dependency-installer.sh
./dependency-installer.sh
```
This will install the required compiler, assembler, and GNU tools required. 

***The emulator however cannot be built from source*** (unless you have specific linux system, 35min and patience), therefore it will have to be installed traditionally with a package manager. The guide for which can be found at the [OS README](https://github.com/tmella/cs310_eduOS/blob/main/README.md)

One completed the above. You can set up your environment to run the OS with:
```bash
chmod +x config.sh # Make executable
source ./config.sh 
```

***

Finally, you can load lab1 with the ``oshelper`` CLI:
```bash
oshelper load lab1
```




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
> This requires you to have git set up on your machine
```
   TODO: come up with some sort of method for saving this

 Presumably, the students should have to fork this repo and save their progress in a new branch

```

# Task 2: Multitasking (context switching)

Multitasking is a crucial concept in all operating systems, essentially it provides the user with the impression that the machine is running multiple operations. In reality, we know that this is simply not true as the CPU can only process 1 thing(fix) at a time. To provide this "illusion" the OS switches between multiple tasks incredibly quickly, which is achieved by _context switching_. 

As we saw before, when we create a process it is stored in a _PCB_ in the OSs heap, which contains all the information we need to be able to run this task. For example, in order to switch from process1 to process2 we follow the following procedure:

* Store the current registers into process1's PCB 
* Set the registers to the values stored in process2's PCB
* Run process2

Most of this procedure is written in pure assembly, which can be found here ``kernel/process/context_switch.asm``.
> Given that at this stage we are manually manipulating the CPUs registers, we use raw assembly rather than inline C as it could be exposed to wrapper code added by the compiler. This way we avoid our implementation being compiler dependent

Now that we understand what context switching is, your next task is:

- [ ] Create two tasks which switch between themselves

What you should be able to achieve from this task is to have two tasks which switch between each other directly by calling ``context_switch``. Each task should carry on from where it left off and continue to run. 

Therefore, you could write a loop in each task which prints out a ``char`` or ``int``, modifies the value and then switches to the other task. Perhaps you could print in different colours to achieve a visual difference between both tasks, and we use a value that updates with each switch to ensure that are variables are restored on each switch. 

> Ordinarily, a process would not call the ``context_switch`` method directly, however this will suffice for this task. 

The methods for each process that you need to complete can be found at ``kernel/process/tasks/task2.c``, the templates for which are:

```C

void process_one_text() {
    // TODO: add a loop, which modifies and prints a var then switch to process_two
    // Terminates the process
    exit(0);
}

void process_two_text() {
    // TODO: add a loop, which modifies and prints a var then switch to process_one
    // Terminates the process
    exit(0);
}

```

In order to carry out the above you will need to use the following methods:
```C
// Pointer to a PCB
process_control_block *process; 

// Switch to process
context_switch(process);

// Printing methods
printf("Int: %d, Char: %c, Hex: %x, Str: %s",4, 'A', 0x10, "example");
printf_c(COLOR_CODE, "This will be red: %d", 7);

```

### What have I leant here?
Essentially, once having completed this task you should be able to run a task, switch to another task, and then return back to were you were in the previous state without loosing you location in the program. 

### Context switching is wasted time
One of the principal aims of context switching is to make the most of the CPU, in some systems we only have 1 so we cannot allow a single process to hog it, therefore context switching allows us to switch to another task while one is waiting for I/O, sleeping, etc. However, it is worth noting that while we manually change register values, the CPU is doing ***nothing***



***
## Advanced task: Context Switching implementation
_This task is to be completed after you have completed all other tasks_

In the previous task two processes were created which switch between themselves, however the logic for context switching already provided. The reason for this is that the implementation is written in pure assembly (NASM x86 assembler), and is considered outside of the scope of a second year student taking an OS module. However, if you would like to take a peek into the lower level world that is assembly then I encourage you to try the following. 

You can load a version of the OS with your current changes by running the following:
```
 TODO: need to decide on a branching strategy. Do we want to just checkout the current file, or perhaps retrench for the student? 
```

What this has done is practically remove the ``context_switch`` implementation found at ``kernel/process/context_switch.asm``. The makefile configuration, and the "body" of the routine should still be in place in the very basic form as below. If you try to run this then you will most certainly get a very ugly OS glitch, the behaviour for which will be unpredictable, either a stream of exceptions thrown as interrupts, a constantly flashing screen as the IR now points at a random location in memory, or simply it won't boot. 

```nasm
context_switch:

    ret
```

Your task should be to:

- [ ] Implement the process switching logic in assembly

For which you are going to have to be aware of the following assembly instructions:

```nasm 

  push ;
  pop ; 
  mov ;
  cmp ;

  jmp ;

```

***


# Task 3: Scheduling

A scheduler in an operating system is the component in charge of determining what tasks should be run and when. As you may have seen there are many types of scheduling algorithms: FCFS, SJF, Priority Scheduling, Round Robin Scheduling (RR), etc. Each with their pros/cons, and complexities. 

The simplest version there is is the First Come First Serve scheduler, which runs process as they are added to the scheduling queue. For now the scheduler that this OS runs is a FCFS scheduler. Your task is:

- [ ] Convert the scheduler into Round Robin scheduler. 


### Required background knowledge

#### PIT Timer
As you may have noticed from the initialisation output, the OS comes with a timer, which can be found in ``kernel/interrupt/timer.h``. The task of the timer is to COMPLETE LATER ...

The timer works by leveraging the PIT chip in the machine which will send an interrupt every so often, the frequency for such is set by the OS designer, generally _20 Hz_, and on every interrupt it updates an internal counter to be able to keep track of time passing. 

You will have to leverage the timer to create a periodic function to interrupt the currently running process and reschedule with the method ``reschedule()`` every _n_ ms. 

#### Structure of PCB
Currently, the PCB only stores the necessary information it needs to run a FCFS scheduler, however you may need to add to this struct in order to enrich the PCB with the information you will require. (Actually, I'm not sure this is the case anymore I think I added it TODO 

#### Implement the preempt process logic
We've just seen that the timer will send a pulse every 1/20th of a second, and consequentially will call the scheduler function _scheduler_timer_handler()_. This method determines what the scheduler will do on every clock pulse (?). Currently, it just does the following:

* Update the counter on each waiting task (sleeping task), and reschedule any which are ready

```C
void scheduler_timer_handler() {
    lock_scheduler();
    process_waiting();
    preempt_processes(); //TODO: method to be implemented for RR scheduling
    unlock_scheduler();
}
```
***Your task is to implement the ``preempt_processes()`` method***. Remember this method will be called every 1/20th of a second, therefore this method should take care of the following:

* Keep a counter to check if _n_ ms have elapsed 
* If so, then call reschedule
* Else, increment the counter


#### Race conditions
You may have noticed from the original scheduler, that _lock_scheduler()_ and _unlock_scheduler()_ are called before and after, _reschedule()_, respectively. These methods disable and enable interrupts (add a footnote), essentially this means that the code that is about to be executed is critical and nothing else can interrupt it (keyboard, timer, etc). Once a process is assigned and has correctly been loaded into the registers via ``context_switch``, then ``sti`` is called to re-enable interrupts. 

Therefore, when implementing the RR scheduler you will also have to make calls to ``reschedule()``, and you should therefore make sure that race conditions cannot occur. Realistically, it is very unlikely for this to happen, but its always safer to make your code as safe as possible. Debugging race conditions is practically impossible!!!





TODO: remember to discuss race conditions, sleep and interrupts as an extra


# Technical concepts

In this section you will find all the necessary technical information about the systems we are discussing here but that are perhaps slightly too verbose for the lab sheet. 








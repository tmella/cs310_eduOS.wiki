 
### Set up
Start by cloning the OS repository: 
```
git clone https://github.com/tmella/cs310_eduOS.git
cd cs310_eduOS
```

#### Running on DCS
DCS systems will already have all the necessary dependencies to run the project. To set up all the required ENV variables, and helper tools (``oshelper``), go ahead and run the following:
```bash
chmod +x config.sh  && source ./config.sh 
```


#### Running locally _( Linux and OSX only )_
If you are running locally its likely you won't have the required dependencies (unless you are into OS development). The script ``dependency-installer.sh`` will take care of downloading, and building the required software, which will be added to ``build-tools/bin``. (This allows for a non-intrusive installation, just delete the directory and consider it gone). Run as follows:
```bash
chmod +x dependency-installer.sh && ./dependency-installer.sh
```
This will install the required compiler, assembler, and GNU tools required. 

***The emulator however cannot be built from source*** (unless you have specific a linux system, 35min and patience), therefore it will have to be installed traditionally with a package manager. The guide for which can be found at the [OS README](https://github.com/tmella/cs310_eduOS/blob/main/README.md)

One completed the above. You can set up your environment to run the OS with:
```bash
chmod +x config.sh # Make executable
source ./config.sh 
```

***

Finally, you can load lab 1 with the ``oshelper`` CLI:
```bash
oshelper load lab1
```
> The script, in this case, just checkouts the branch for this lab and insures that you have no unsaved 
> changes 



## Processes (a quick overview)
Processes, as you will have seen in CS241, are simply programs in execution. Most operations and applications running on your machine at the moment are different running processes all sharing CPU time to run. 
Therefore, one of the main roles of an OS is processes management, this includes creation, destruction, scheduling and resource management. In our educational operating system this is all handled in the _scheduler.c_ file. 

Processes are represented by _process control blocks_ PCBs, these store all the information necessary to manage a process. The definition for this OS can be found in _process.h_ and is structured in the following manner:

``` C
typedef struct {
  unsigned int esp;
  page_directory_t *cr3;
  uint8_t state;
  uint32_t process_id;
  uint64_t waiting_ticks;
  uint64_t cpu_ticks;
} process_control_block;
```

> Are you familiar with uint32_t data types? These data types represent and are able to 
> hold the same amount of data as we would with any std type definded by C (char, int, long ...), 
> however these types are not guaranteed to allocate the required amount of bits for the specified data type.
> Say we define an int, then 32 bytes is the max however, the compiler will allocate up to this amount. On the other hand, 
> these data types defined by _<stdint.h>_ allocated the full required data, and when working at such a low level where 
> memory alignment is crucial it's preferable to use it. 

This structure will most likely differ from the theory you will have seen in lectures. The reason for this is that at this stage of the OS development we will be focussing solely on Kernel processes rather a user process. We will dive into processes and rights in lab2/3. The difference essentially lies in:
* We do not load an executable file known as a process text and store it in memory. Instead we store a pointer to a kernel function which will be executed by placing it on the process stack
* Each process does not have its own heap (dynamic memory region) as if necessary they will use ``k_malloc(uint_32)`` (it does have its own stack)


# Task 1: Welcome process
***Define a process that will be run once the OS setup is finished running***

***


### Starting the OS
In order to start the OS go ahead and run the following:
```bash
oshelper run
```
>You can "kill" the OS by using ``ctrl^C`` in same terminal window you are running the script on or (find out what
> happens on the DCS machines). Be careful that _Qemu_ (the emulator) will often grab your mouse and you may struggle
> to get it back, for this I encourage you to use keyboard shortcuts to return back to the terminal window.

The welcome screen should look like:

![](https://github.com/tmella/cs310_eduOS/wiki/images/initial_screen.png)

***If the compilation or emulation fails (no OS) then please call a helper over***

Once all the set up is done, you will be presented with a screen which will wait for you to press _y_ to continue to the next screen. _Before_ pressing _y_ you are encouraged to have a look at what is going on. 

_What is happening here?_ When the OS boots it goes through a few operations before it can be considered function. Namely, bootloading, initialising each component of the OS (processes, memory, timer, interrupts, etc).


### Writing my first process
Now that we can run the actual OS, I encourage you to open the project in your favourite IDEA. As a shortcut to open the project in _Atom_ go ahead and run the following: ``oshelper atom`` or ``atom <proj_dir>``

Navigate to the file ``/kernel/process/tasks/task1.c``. And you should find the following method:

```C
#define RED_ON_BLACK 0x04

void welcome_process() {
    // TODO: create a basic method perhaps with a welcome method
    printf_c(RED_ON_BLACK, "\nWelcome to the Educational Operating System\n");

    exit(0);
}
```

- [ ] Create a welcome process

You should complete the above message to create a process which will greet you once set up is complete. 

> stdlib: If you are familiar with C you will know that many of the methods you regularly use (printf, malloc, strcpy) are provided by a standard library usually included as part of the OS that you are using. Therefore, this OS has an stdlib of its own, which can be found at ``stdlib/``

You are encouraged to use one of the bellow methods to get started:
```C
int printf(const char *format, ...);

// Here c_attribute is a COLOR attribute (add link to bellow on how to use them)
int printf_c(char c_attribute, const char *format, ...) 
```

Test your output by running:
```bash
oshelper run
```
>Remember: You can "kill" the OS by using ``ctrl^C`` in same terminal window you are running the script on. 
> Be careful as _Qemu_ (the emulator) will often grab your mouse, and you may struggle 
> to get it back, therefore I encourage you to use keyboard shortcuts to return to the terminal window. ``ctrl^Tab`` 


### What have I achieved so far?
As said before an OS manages hundreds of processes simultaneously, however for now we have started by creating and running just one. Here the main take away should be how is the process represented in the OS. This you should be able to find by looking at the ``kernel/process/process.h`` file in conjunction with the ``create_process()`` method in ``kernel/process/process-scheduler.c`` Once you have finished defining the welcome method, the method is turned into a process by using the following method, which can be found on _line `135`_ in ``kernel/kernel.c``:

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
```bash
oshelper save "Custom commit msg"
```

# Task 2: Multitasking (context switching)
***Context switch between two tasks, and carry on where we left off***

***



Multitasking is a crucial concept in all operating systems, essentially it provides the user with the impression that 
the machine is running multiple operations simultaneously. In reality, we know that this is simply not true as the CPU can only process 1 process at a time. To provide this "illusion" the OS switches between multiple tasks incredibly quickly, which is achieved by _context switching_. 

As we saw before while creating the welcome message, at creation time processes are stored in a _PCB_ in the OSs heap, which contains all the information we need to be able to run this task. For example, in order to switch from process1 to process2 we follow the following procedure:

* Store the current registers into process1's PCB 
* Set the registers to the values stored in process2's PCB
* Run process2

Most of this procedure is written in pure assembly, which can be found here ``kernel/process/context_switch.asm``.
> Given that at this stage we are manually manipulating the CPUs registers, we use raw assembly rather than inline C as it could be exposed to wrapper code added by the compiler. This way we avoid our implementation being compiler dependent

Now that we understand what context switching is, your next task is:

- [ ] Create two tasks which switch between themselves

What you should be able to achieve from this task is to have two tasks which switch between each other directly by 
calling ``context_switch`` (not using the scheduler yet). Each task should carry on from where it left off and continue to run.

> Ordinarily, a process would not call the ``context_switch`` method directly, however for now without the help of the
> scheduler this is the best we can achieve.

Realistically, any method which calls context switch will suffice. However, to appreciate the context switch in action 
it is preferable that you add a loop to the method that perhaps breaks out after _n_ iterations, and context switching at each iteration. 
And for a more visible solution, you could have each method print out a ``char`` or ``int``, which increments every so often.
And finally, for a very visual solution each method could print a different color. 

> The implementation decisions are completely up to you, please choose whichever you feels most 
> benefits you to understand context switching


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

Both methods are already created when setting up the kernel, the initialisation can be found at ``kernel/kernel.can``, 
which also returns a pointer to the process so that we can manipulate them directly (you will need them to call ``context_switch``). 
```C
process_one = create_process(process_one_text);
process_two = create_process(process_two_text);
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

> The declaration for the assembly method, and the pointers for the processes are already 
> available for you in ``kernel/process/task2.c``

### What have I leant here?
Once having completed this task you should be able to run a task, switch to another task, and then return back to were 
you were in the previous state without loosing you location in the program. This process we just saw is exactly how 
operating systems run multiple processes seamlessly simultaneously. However, normally it is not up to a task 
when another task is allocated CPU time, this is handled by the _scheduler_, which you will modify soon. 

### Context switching is wasted time
One of the principal aims of context switching is to make the most of the CPU, some systems we only have 1 so we cannot 
allow a single process to hog it (while waiting), therefore context switching allows us to switch to another task while 
one is waiting for I/O, sleeping, etc. However, it is worth noting that while we manually change register values, 
the CPU is doing ***nothing***. However, for now this is the best way to make the most of CPU resources, despite this relatively small 
but frequent (dead time).

Here its very important to note that if we context switch too frequently, as we will see in a moment, can lead to _thrashing_ (is this just mem)
and we end up wasting time despite the attempt to save time. 

### Saving current progress
In order to save the progress made in this task go ahead and run the following:
```bash
oshelper save "Custom message"
```

***
## Advanced task: Context Switching implementation
_This task is to be completed after you have completed all other tasks_

***Implement context switching logic in Assembly, manually manipulating registers***

***

In the previous task two processes were created which switch between themselves, however the logic for context switching already provided. The reason for this is that the implementation is written in pure assembly (NASM x86 assembler), and is considered outside of the scope of a second year student taking an OS module. However, if you would like to take a peek into the lower level world that is assembly then I encourage you to try the following. 

You can load a version of the OS with your current changes by running the following:
```bash
  git checkout remotes/origin/empty-context kernel/process/context_switch.asm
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

***Convert the basic First Come First Server scheduler into a Round Robin Scheduler***

***

### Scheduler overview
A scheduler in an operating system is the component in charge of determining what tasks should be run and when. As you may have seen there are many types of scheduling algorithms: First Come First Serve (FCFS), SJF, Priority Scheduling, Round Robin Scheduling (RR), etc. Each with their pros/cons, and complexities. 

The simplest version there is is the First Come First Serve scheduler, a non-preemptive scheduler which runs processes as they are added to the scheduling queue. For now the scheduler that this OS runs is a FCFS scheduler. Your task is:

- [ ] Convert the scheduler into Round Robin scheduler. 

Essentially, this means that instead of using an non-preemptive algorithm which just allows a process 
to run until it is complete or put to sleep before another task gets any CPU. It allocates a certain _time quantum_ to each process 
meaning that they will each get an equal amount of time to run (scheduler has control rather than the process). 
This is achieved by interrupting a process every _n_ ms and context switching to another task, this continues until all tasks are complete (or sleeping).

You may have seen in the code or the PCB, that all processes at any one point have the following state:

* READY: ready to run, just waiting for CPU availability
* RUNNING: the processes in being run, usually unique (with single CPUs)
* WAITING: waiting for I/O, then will be placed back on the ready queue
* TERMINATED: process has been killed and is awaiting clean up (usually kept for accounting, just free unneeded memory)

These states are stored in the PCB, and each PCB is held in a certain queue, used by the scheduler to determine 
what to run next (except for the current process as there is only ever one). When all queues 
are empty, what does the OS do? 

Well, when there is nothing to be done then the OS simply does nothing, it essentially 
tells the CPU to halt (to not waste resources) until an interrupt occurs breaking it out of "hibernation". This is achieved 
via the ***idle process***. In this OS a small green square in the top right corner of the screen represents that the _idle process_ is 
indeed running. It should look like:

![](https://github.com/tmella/cs310_eduOS/wiki/images/idle_process.png)

### Defining processes: FCFS vs RR
Here you will have to replace the processes you defined in task 2, with some new functions that will allows us to 
clearly appreciate the benefits of the RR scheduler. One of its main benefits is that processes with a short execution time 
do not have to wait as long for other processes. In order to demonstrate this clearly we will define two processes, the first 
of which will take approximately 15s and the second a mere 3s. 

```C
// Long process
void process_one_text() {
    int i  = 0 ;
    while(1) {
        i++;
        if(i == 2147483647)
            break;
    }
    exit(0);
}

// Short process
void process_two_text() {
    int i  = 0 ;
    while(1) {
        i++;
        if(i == 1147483647)
            break;
    }
    exit(0);
}

```

Once all processes have successfully completed, the OS will print out all the CPU usage and waiting time 
for each process. You can use this function as some sort of benchmark to compare the waiting time improvement. 

Initially, the results should look something like:

![](https://github.com/tmella/cs310_eduOS/wiki/images/idle_process.png)

You should, by the end of this task, reduce the waiting time of Process 2. 

> If the benchmark is 0s it is likely because of loss of precision in the OS 


### Required background knowledge

#### PIT Timer: in order to periodically execute code
As you may have noticed from the initialisation output, the OS comes with a timer, which can be found in ``kernel/interrupt/timer.h``. 

The timer works by leveraging the PIT chip in the machine which will send an interrupt every so often, the frequency for such is set by the OS designer, generally _20 Hz_, and on every interrupt it updates an internal counter to be able to keep track of time passing. 

You will have to leverage the timer to create a periodic function to interrupt the currently running process and reschedule with the method ``reschedule()`` every _n_ ms. 

### Overview of required steps

* Define how often we would like to switch task (maybe start with 1000ms)
* Work on a period task that will execute every 1/20th of a second to determine when to switch 
* Modify queue logic to place each process in its required queue


### Implement the preempt process logic
_Most of the work will be carried out in ``kernel/process/scheduler.c``_

We've just seen that the timer will send a pulse every 1/20th of a second, and consequentially will call the scheduler function _scheduler_timer_handler()_. This method determines what the scheduler will do on every clock pulse (?). Currently, it just does the following:

* Update the counter on each waiting task (sleeping task), and reschedule any which are ready

```C
void scheduler_timer_handler() {
    if (scheduler_started) {
        lock_scheduler();
        process_waiting();
        preempt_processes();
        unlock_scheduler();
    }
}
```
***Your task is to implement the ``preempt_processes()`` method***.  

This method will be called everytime the timer sends a "pulse", therefore we can use this pulse as a way of determining how much time is passing.
The pulse is not every second unfortunately, weve seen its governed by a preset frequency set to 20Hz. Therefore, you can use the following 
macros? in order to perform conversions (ticks <-> seconds). 
```C
#define MILLIS_TO_TICKS(ms)(ms/ 1000 * TIMER_FREQUENCY)

#define TICKS_TO_SECONDS(ticks) (ticks/TIMER*FREQUENCY)

# Feel free to define any you will find helpful
```
Now you can go ahead and define a constant value ``TIME_QUANTUM``, which will be the amount of the time a process will be allocated.
```C
#define TIME_QUANTUM 999999 # Just an example, 
# Preferably defined in Ticks not seconds, if not youll have to do a conversion each time
```

Now that we have defined the amount of time we should wait before interrupting a processes, we can start working on 
the ``preempt_processes()`` method. The first responsibility of the task is to keep a counter 
each time it is called, and check if it has reached the ``TIME_QUANTUM`` value we previously defined, if not then we simply increment it.

At this stage we should know when we want to reschedule, therefore the next step is to define the rescheduling logic. 


***
#### Race conditions
You may have noticed from the original scheduler, that _lock_scheduler()_ and _unlock_scheduler()_ are called before and after, _reschedule()_, respectively. These methods disable and enable interrupts (add a footnote), essentially this means that the code that is about to be executed is critical and nothing else can interrupt it (keyboard, timer, etc). Once a process is assigned and has correctly been loaded into the registers via ``context_switch``, then ``sti`` is called to re-enable interrupts. 

Therefore, when implementing the RR scheduler you will also have to make calls to ``reschedule()``, and you should therefore make sure that race conditions cannot occur. Realistically, it is very unlikely for this to happen, but its always safer to make your code as safe as possible. Debugging race conditions is something nobody wants to go through !!!
***

With this in mind, go ahead and safely call reschedule once we have reached the allocated time. 

At this stage we have achieved enough to warrant a test run. Go ahead and test your solution by running:
```bash
oshelper run
```

You should be able to appreciate that so far our solution has not worked, it probably switched to task 2, but thats it. 
This is because there are still other things we need to take into account. 

Firstly, when time has come to interrupt the currently running process we have simply switched out the process without re-allocating the running process to a scheduler queue (``ready_queue``, ``waiting_list``). Therefore, just before rescheduling you should make sure you re-queue the current process to the appropriate data structure

Be careful not to queue the idle process, as the scheduler expects to never encounter this process, therefore a small check in the form of an ``if`` statement will make sure the current ``reschedule()`` implementation continues working. 
> There is no need to save the process state as this is done by the ``context-switch`` routine. 

Finally, before this implementation is fully functional, there is one last task to complete. When the periodic method ``scheduler_timer_handler`` is called, it is called and triggered by an interrupt, in this case from the Timer. 
Therefore, given the way interrupts work before we can accept any further interrupts we must acknowledge receipt of the  interrupt. This is done with the following method:

```C
void ack_interrupt_pic();
```

It is important to note that this ***must*** be called before ``reschedule``, as this method will run the process before returning 
back to the caller EIP and acknowledge the interrupt. If we call it after we wont be able to receive interrupts and consequentially 
we wont be able to halt any process. If its infinite then the OS will loose control. 

### What have I learnt in this section?
If all has gone well, your OS should now be a preemptive Round Robin scheduler. By using final benchmarks provided, you should be able to appreciate that in the FCFS algorithm, process 1 took all its required CPU straight away while forcing process 2 to wait for it, despite its short execution time. However now, task 2 is able to complete its work in far less time that before. 
Also, by leveraging the PIC timer in the OS you have started to work with CPU interrupts. Here, the timer halts the current execution of the processor to notify it of time passing. This concept will become very relevant in future labs when we start to work with user processes (everyday applications with no Kernel permissions). 


## Feedback
Feedback on this lab would be greatly appreciated as it will have a direct affect on this and future labs. To leave feedback on the lab please complete the following form: [Google Forms](https://forms.gle/aSj2SAJBEhPY988T8)

## Saving changes to a forked repository
> Forking guide below, skip if you are comfortable with git
 
If you would like to save the changes you have made to your own git repository then this can be achieved by forking. Essentially, what forking does is make a clone of this project and saves it to your github account. This way you can modify it in any way you like without affecting the root project.

Initially, you cloned the original project and, if you saved your project in between tasks, then you committed locally to a repository which points to the _remote origin_  of the original project. To redirect the changes to your account you must do the following:
1. Log into Github.com and fork the original project (top right hand side of the page)
2. Redirect the origin to point to your new cloned remote repository. This can be done with the following command:
```
git remote set-url origin <FORKED_URL> 
git push -u origin lab1_work
```

# Technical concepts

In this section you will find all the necessary technical information about the systems we are discussing here but that are perhaps slightly too verbose for the lab sheet.

***

### Printing to the screen
The _stdlib_ provided by this OS is very similar to the standard GNU library, so you should be familiar with how 
most of the methods work, however some have a certain level of customization. We are writing our own OS after all, so 
why not change (improve methods). Therefore, the following method has been added to be able to print with color to the screen:

```C
int printf_c(char c_attribute, const char *format, ...) 
```
I'm sure you are familiar with how the printf formatting works (if not check out this [link](https://documentation.help/C-Cpp-Reference/printf.html) ). However, in this version of 
printf you must first specify the color attribute. Naturally, you could use any 8 byte value to define this value, but its 
normally defined as a 2 digit hexadecimal value defined as ``0x<text\><background\>``. You can use the following table with its color codes 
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

### Queue Data Structure
The queue is a linear data structure which follows a sequential ordering, specifically First In First Out. Elements are placed at the back of the queue and fetched from the front. The interface for the queue provided by the OS's standard library is given by:

```C
int8_t is_empty(Queue *queue);
void enqueue(Queue *queue, void *add);
void *dequeue(Queue *queue);
```




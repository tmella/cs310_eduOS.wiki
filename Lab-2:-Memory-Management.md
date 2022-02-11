### Set up
If you do not already have the repository cloned, go ahead and run the following:
```
git clone https://github.com/tmella/cs310_eduOS.git
cd cs310_eduOS
```
#### Running on DCS
If you are running this project on DCS then all the configurations and helpers can be set up by running:
```
source ./config.sh  # Add necessary binaries to PATH
```
Once completed, the ``oshelper`` will help set up this lab:
```
oshelper load lab2
```
> Remember to previously save your work from lab1 by running ``git add .`` followed by ``git commit -m "Progress lab_1"``

# Memory management
One of the most important tasks of an operating system is to determine how to make use of a machines memory. TODO improve this

HERE WE WANT TO TALK ABOUT HOW MEMORY IS DIVIDED INTO FRAMES


## Task 1: Implement a Virtual Address space for processes
You will have learnt about paging in your CS241 lectures, in a nutshell it allows us to map virtual addresses to physical ones, to give the illusion that the memory we are using in a process is both continuous and larger than we actually have. 

If you navigate to ``kernel/memory/paging.c`` you will be able to see that at the moment the kernel currently implements identity paging which maps the whole of main memory to all process. This strategy, the most basic of them all (fix), simply sets ``p_address = v_address``. 
Clearly, this is the a less than optimal strategy for the following reasons: 
* There is no concept of memory isolation, any process can simply access any physical address 
* The memory will not be continuous and the addresses for each process will not be deterministic (constant stack address for all processes)      
* Paging might as well not be enabled as far a the OS is concerned

Therefore, given the number of disadvantages that this strategy poses we will dedicate the next few tasks to optimising the OS' trading strategy and provide each process with a valid address space. 

TODO: here we could add a visual mapping

Therefore, rather than a 1-1 mapping we want our processes virtual space to resemble the following:

```
_____________________
|                   |
|      Kernel       |
|                   |
--------------------- 0x30000000
|      Stack        |
---------------------
|    Program Text   |          
--------------------| 
TODO: just example create proper diagram later
```
This way we can use any arbitrary location in main memory to store different components of a process and yet the process will believe that it is accessing memory from a completely different location in memory and even in a contiguous manner. 

#### Lower half kernel
Given that every process will have its own address space, we will also have to include the kernel as part of this address space. Therefore, we create what is called a lower half kernel where 0-<kernel_size> is reserved at the beginning of memory exclusively for the kernel. 

TODO: add pros and cons

Therefore, given that we will need to map the kernel into every process we will create a routine which will create a page table and map in the necessary kernel code. You will have to navigate to ``kernel/process/paging.c`` and complete the function


TODO walk through code

Here not only have we managed to isolate each process but we have also provided a practically identical address space for every process, despite the fact that in reality all this data is spread out in different frames in main memory. 

TODO add section in rings and kernel protection 

Essentially, the last part of the task is to adjust the entries in the page table so that a user program cannot attack kernel code. 
TODO add a user program task that will maliciously delete kernel data. 

# Task 2: 



# Task 3: Implement Heap 
Currently, there is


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
Clearly, this is the a horrendous strategy for the following reasons: 
* There is no concept of memory isolation, any process can simply access any physical address 
* The memory will not be continuous and the addresses for each process will not be deterministic (constant stack address for all processes)      

# Task 2: 



# Task 3: Implement Heap 
Currently, there is


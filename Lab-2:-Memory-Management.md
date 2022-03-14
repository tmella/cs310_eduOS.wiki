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
oshelper load lab2
```

>Make sure you have committed all the unsaved changes on your current branch. The helper will not override them however they will be [stashed away](https://www.atlassian.com/git/tutorials/saving-changes/git-stash). You will be prompted before stashing

# Memory management (overview)
One of the most important tasks of an operating system is to determine how to make use of a machines memory. The goal is provide processes (kernel and user) a virtual address space in which they can comfortably operate. Essentially, what a virtual address space provides is an abstraction of the actual physical memory layout of our system. 

Most of the memory that our computer have in RAM is divided by the operating system into frames. Frames are portions of memory of size 4096 bytes. Other than the memory dedicated to the Kernel and its heap, all other memory is equally divided into these frames. 

The reason for dividing physical memory into equal size frames is so that we can successfully map each frame to a section of virtual memory. This is done through paging. Paging allows us to set up a virtual address space for a process by mapping physical frames to virtual addresses via a page table. 

A page table, the code definition for which you can find in ``kernel/memory/paging.h``, defines the address mapping, along with a series of properties and permissions for each section of memory. A page is defined as follows:

``` C
typedef struct {
  unsigned int present: 1; // Set if page is present in physical mem
  unsigned int wr: 1; // If set can be written to
  unsigned int us: 1; // If set can be accessed by user
  unsigned int pwt: 1; // If enabled then write through caching is enabled
  unsigned int pcd: 1; // If set then page not cached
  unsigned int accessed: 1; // Set if it was has been read during an address translation
  unsigned int dirty: 1; // Set if page has been written to
  unsigned int page_size: 1; // Must be set to 0, if set then maps to page 4MB
  unsigned int available: 4; //
  unsigned int physical_addr: 20;
} page_t;
```

There are many types of paging strategies, the simplest of which is called identity paging in which ``physical address = virtual address``, essentially this means that if we place data at address ``x`` then its virtual address will also be ``x``. Its worth remembering that once a page table is passed to the CPU via register ``cr3`` (see ``set_page_dir(page_directory_t *dir)``) then the concept of physical addresses only exits to the CPU, programs only understand virtual addresses. 

Identity paging however, comes with little to no benefits as it really removes a lot of the potential away from from paging. A better strategy which allows for more memory independence is to map a physical address to some fixed virtual address. 

TODO add image



## Task 1: Implement a Virtual Address space for processes
If you navigate to ``kernel/memory/paging.c`` you will be able to see that at the moment the kernel currently implements identity paging which maps the whole of main memory to all process. This strategy, the most basic of them all, simply sets ``p_address = v_address``. 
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
Given that every process will have its own address space, we will also have to include the kernel as part of this address space as if not it will loose the ability to access kernel code (if its not in the table its non existent). Therefore, we create what is called a lower half kernel where 0-<kernel_size> is reserved at the beginning of memory exclusively for the kernel. 

This strategy is rarely adopted by production level OSs because usually we want user program addresses to start a 0 just to make it easier for the code, however our user programs will start at some arbitrary address ``PROCESS_START``, to which all programs will be compiled and statically linked to. The main take away from this is that programs can be placed anywhere, 0 is just a convention. 

***

You should be able to see from the function ``create_user_process`` on line 199 of ``kernel/process/process-scheduler`` that it calls the function ``create_kmapped_table()`` which creates a new table for us and automatically adds in the Kernel. The remaining work you need to do to create your own virtual address space is:

* Memory map the program text to ``PROCESS_START`` instead of identity mapping
* Memory map the program stack to point to ``PROCESS_STACK``

In order to complete each of these tasks you will need to familiarise yourself with the method ``void map_page(...)`` located in ``kernel/memory/paging.c`` as it is crucial to adding frames to the page table, and once you have successfully mapped all required addresses you will have to change the register values for the process. For instance, remember that when we identity mapped we set the ``esp`` (stack) register to the physical value because we had no concept of virtual address, however once mapped this value won't actually make sense to the process so we must provide the virtual address. 

All logic to be changed will be included in this method:

```C
process_control_block *create_user_process(char *name, int argc, char **argv) {
    ....

    page_directory_t *dir = create_kmapped_table();

    uint32_t *program_txt = alloc_frame_addr();
    memcpy(file->data, program_txt, file->size);
    for(int i = 0; i < required_pages(file->size); i++) {
        map_page(dir, (unsigned int *) (program_txt + i * FRAME_SIZE), program_txt, 1, 1, 1);
    }

    /* Create stack */
    uint32_t stack_btm = (uint32_t) alloc_frame_addr();
    unsigned int *esp = set_user_stack(dir, stack_btm, argc-1, argv, program_txt);

    /* Map the stack to pre-defined stack address */
    map_page(dir, esp, esp, 1, 1, 1);

    // TODO: physical -> virtual address
    pcb->esp = esp;
    pcb->cr3 = dir;
    pcb->cpu_ticks = 0;
    pcb->waiting_ticks = get_current_count();
    pcb->process_id = process_id++;
    
    ....
}
```

Here not only have we managed to isolate each process but we have also provided a practically identical address space for every process, despite the fact that in reality all this data is spread out in different frames in main memory. 

Essentially, the last part of the task is to adjust the entries in the page table so that a user program cannot attack kernel code. 
If you try to run the following code, you will encounter a page fault error:

``` C
int *unaccessible = 0x10000; 
* unaccessible = 77; 
```

### What have I learnt here
If done correctly, all your processes should now have the exact same virtual address space meaning that if they each try to access some address ``x`` say ``0x4000000`` then they can without conflict because in reality they are all pointing to different physical locations in memory. This will be very useful for your next task k in which you will have to implement the method ``malloc()`` as you will also need to add a section of memory for a processes heap, the location for which must be fixed as expected in ``crt0`` (our program set up file). 



# Task 2: Implement Heap 
Currently, there is


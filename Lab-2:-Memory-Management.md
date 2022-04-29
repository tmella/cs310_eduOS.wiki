## Set up 
If you do not already have the project cloned you can do so by running:

```
git clone https://github.com/tmella/cs310_eduOS.git
```
Then navigate to the project's root directory: 
```bash 
cd cs310_eduOS
```

### Running on DCS
DCS systems will already have all the necessary dependencies to run the project. To set up all the required ENV variables, and helper tools (oshelper), go ahead and run the following:

```bash
chmod +x config.sh && source ./config.sh
```

### Running locally (Linux and OSX only)
If you are running locally it's likely you won't have the required dependencies (unless you are into OS development). The script dependency-installer.sh will take care of downloading, and building the required software, which will be added to build-tools/bin. (This allows for a non-intrusive installation, just delete the directory and consider it gone). Run as follows:

```bash
chmod +x dependency-installer.sh && ./dependency-installer.sh 
```
This will install the required compiler, assembler, and GNU tools required.

***The emulator however cannot be built from source*** (unless you have specific a Linux system, 35min and patience), therefore it will have to be installed traditionally with a package manager. The guide for which can be found at the [OS README](https://github.com/tmella/cs310_eduOS/blob/main/README.md)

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

Most of the memory that our computer has in RAM is divided by the operating system into frames. Frames are portions of memory of size 4096 bytes. Other than the memory dedicated to the Kernel and its heap, all other memory is equally divided into these frames. 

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



## Task 1: Implement a Virtual Address space for processes
If you navigate to ``kernel/memory/paging.c`` you will be able to see that, at the moment, the kernel currently implements identity paging which maps the whole of main memory to all process. This strategy, the most basic of them all, simply sets ``p_address = v_address``. 
Clearly, this is a less than optimal strategy for the following reasons: 
* There is no concept of memory isolation, any process can simply access any physical address 
* The memory will not be continuous and the addresses for each process will not be deterministic (constant stack address for all processes)      
* Paging might as well not be enabled as far a the OS is concerned

Therefore, given the number of disadvantages that this strategy poses we will dedicate the next few tasks to optimising the OS' paging strategy and provide each process with a valid address space. 


Therefore, rather than a 1-1 mapping we want our processes virtual space to resemble the following:

```
_____________________ 0x0
|                   |
|      Kernel       |
|                   |
--------------------- 
|       Text        |
---------------------
|       Heap        |          
---------------------
|                   |          
|                   |
|                   |          
---------------------
|       Stack       |          
---------------------   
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
Now that we have a virtual address space we can now add some dedicated memory for the heap. This fixed virtual memory address will then be used to initialise a processes heap with the ``init_heap`` method from the ``stdlib/memory/``, and used in the ``crt0.c`` file which is called just before a process begins execution. 

To do so navigate back to ``kernel/process/process_scheduler.c`` specifically to ``create_heap()``. In this method, you should allocate a physical frame by calling:

```C
uint32_t * heap = alloc_frame_addr();
```
And finally you will need to map this physical address to a fixed predefined address called ``PROCESS_HEAP`` defined in ``kernel/memory/mem_common.h``. You can do this by calling:

```C
void map_page(page_directory_t *dir, uint32_t *v_address, uint32_t *p_address, uint32_t p, uint32_t wr, uint32_t us);
```

Once this is done you can call ``init_heap`` in ``stdlib/crt0.c`` to initialise the heap. 


### Implementing malloc
Now that our process has memory dedicated to the heap, we can go ahead and implement ``malloc``. The region we just allocated essentially just reserves 4096 bytes for us to do whatever we like with. In this case we use it as a heap. The way the heap functions at a very simple level is a double linked list. 

Each element in the list is defined as:

``` C
typedef struct heap_segment {
  struct heap_segment *next;
  struct heap_segment *previous;

  unsigned int size;
  unsigned char is_allocated;
} heap_segment_t; 
```

Initially, the whole 4096 bytes (minus head_segment_t size) is a single element in our list, and every time a call to ``malloc`` is made we add an element to the end of the list with the remaining available space. 

Therefore, your next task is to implement malloc. At a high level your code should do the following:

* Iterate over all heap_segments and find the most appropriately sized non allocated section of memory
* Once, found create a new element and update the pointer to the list and resize it. 

Its worth remembering that the ``heap_segment_t`` also takes up memory so if a user requests 16 bytes and the header costs 4 then you must find a section of size 20, and similarly the remaining space also needs to take into account the header cost. 

Here I should add a more visual representation of a linked list

You can see the size taken up by any element in C by calling:

```C
sizeof(heap_segment_t)
```

Once, you have completed your implementation or would like to test it out you can do so by calling ``malloc``:

```C
#include "memory."

int main(int argc, const char *argv[]) {

  int *ptr=malloc(10*sizeof(int));  

  for(int i = 0; i<10; i++) {
     *ptr = i; 
     ptr++; 
  }

  for(int i = 10; i>0; i++) {
     printf("My val is %d", *ptr);
     ptr--; 
  }

}
```

> Remember we run the OS by calling: ``oshelper run``

***

Now that we can allocate memory we should be able to free it. You should create a method called ``free(void *ptr)`` which will give back the memory to be used by another call to ``malloc``. This method will practically be the reverse of the memory allocation method. Essentially, at a high level you should:

* Check that the mem is indeed allocated 
* Set is as free 
* Merge left and right with any immediately free neighbours to avoid fragmentation 

> Its worth remembering that if we merge 3 heap segments then we gain an extra ``2*sizeof(heap_segment_t)`` bites. 


### What have I learn here ?
Here you have managed to create your own implementation of ``malloc`` and ``free`` a crucial tool for any coder of C, or C++ to have. Naturally, the algorithm used by GNU's version will have more sophisticated search algorithms than O(n^2) however the basic principle remains the same. 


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



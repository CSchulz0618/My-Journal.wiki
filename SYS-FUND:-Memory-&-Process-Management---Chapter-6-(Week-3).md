Volatile Memory - Memory that is wiped when electric power turns off
# Memory Management
## Basic Memory Management:

Partitioning - Diving memory into various sections. The sections are called partitions. Allows for multiprogramming and multitasking.
* Fixed Partitioning - Physical memory is split into partitions into equal or different sizes
* Variable Partitioning - Allows partition size to be changed after creation.

Virtual Memory - Gives an application the impression it has a working memory while it may be fragmented. The OS and CPU share virtual memory management. How is it "not real" and virtual??? 

### Paging
Physical memory is divided into equal size page frames and the program is divided into equal-sized pages. The size of the page frame and the page is the same so a page can fit in a page frame exactly

## Memory Management Requirements:

* Relocation - programs that may reside in various areas. Not loaded into a fixed point.

* Protection - each process should be protected against unwanted interference by other processes either accidentally or intentionally.

* Sharing - Protection should allow a number of processes to access the same area of memory

* Contiguous Organization - Programs are organized into modules some modifiable and some non-modifiable

* Non-Contiguous Organization - Computer Memory organized into varying locations based on need vs. available space.

## Segmentation

* Most Common way to achieve memory protection
* A segment has a set of permissions and a length associated with it. If the currently running process is allowed by the permissions to make the type of reference to memory that it is attempting to make, and the offset within the segment is within the range specified by the length of the segment, the reference is permitted; otherwise, a hardware exception is raised. ???
* Code, Data, and Stack segments are the most common segments created for any program executing on 80186 and above microprocessors. ???

# Process Management
* The operating system works as the computer system software that assists hardware in performing process management functions.

For an OS, the process management functions include: 
* Process creation
* Termination of the process
* Controlling the progress of the process
* Process Scheduling 
* Dispatching
* Interrupt handling / Exceptional handling
* Switching between the processes
* Process synchronization
* Interprocess communication support
* Management of Process Control Blocks

### Process States
During the lifespan of a process, its execution status may be in one of five states: (associated with each state is usually a queue on which the process resides).
* Executing - the process is currently running and has control of a CPU
* Waiting - the process is currently able to run but must wait until a CPU becomes available
* Blocked - the process is currently waiting on I/O, either for input to arrive or output to be sent
* Suspended - the process is currently able to run, but for some reason, the OS has not placed the process on the ready queue
* Ready - the process is in memory, will execute given CPU time.

### Implementation of Processes

Process table or Process Control Block (PCB)
Information stored in PCB:
* Process state, which may be new, ready, running, waiting, or halted
* Process number, each process is identified by its process number, called process ID
* Program counter, which indicates the address of the next instruction to be executed for this process
* CPU registers, which vary in number and type, depending on the concrete microprocessor architecture
* Memory management information, which includes base and bounds registers or page table
* I/O status information, composed I/O requests, I/O devices allocated to this process, a list of open files, and so on
* Processor scheduling information, which includes process priority, pointers to scheduling queues, and any other scheduling parameters
* List of open files

### Threads
Threads - independently scheduled parts of a single program.
Multithreaded - composed of several independent sub-processes ???

* Threads allow a programmer to switch between lightweight processes when it is best for the program. (The programmer has control).  
* A process that uses threads does not get more CPU time than an ordinary process –but the CPU time it gets is used to do work on the threads. It is possible to write a more efficient program by making use of threads.  
* Inside a heavyweight process, threads are scheduled on an FCFS basis, unless the program decides to force certain threads to wait for other threads. If there is only one CPU, then only one thread can be running at a time.  
* Thread context switches without any need to involve the kernel-the switching is performed by a user-level library, so time is saved because the kernel doesn’t need to know about the threads.  

## Process Scheduling
Scheduling - refers to a set of policies and mechanisms supported by the operating system that controls the order in which they work to be done is completed.
Throughput - the amount of work accomplished in a given time interval.

### Scheduling Objectives 
The primary objective of scheduling is to improve system performance. Various objectives of the scheduling are as follows: 
* Maximize throughput 
> scheduling should attempt to service the largest possible number of processes per unit time. Maximize the number of interactive usersreceiving acceptable response times.
* Be predictable
> A given job should utilize the same amount of time and should cost the same regardless of the load on the system. 
* Minimize overhead
> Scheduling should minimize the wasted resources overhead.
* Balance resource use
> The scheduling mechanisms should keep the resources of the system busy. Processes that will use underutilized resources should be favored. 
* Achieve a balance between response and utilization
> The best way to guarantee good response times is to have sufficient resources available whenever they are needed. In a real-time system fast responses are essential, and resource utilization is less important. 
* Avoid indefinite postponement
> It would be fair if all processes are treated the same, and no process can suffer indefinite postponement. 
* Enforce Priorities
> In environments in which processes are given priorities, the scheduling mechanism should favor the higher-priority processes.
* Give preference to processes holding key resources
> Even though a low priority process may be holding a key resource, the process may be in demand by high priority processes. If the resource is not perceptible, then the scheduling mechanism should give the process better treatment than it would ordinarily receive so that the process will release the key resource sooner. 
* Degrade gracefully under heavy loads
> A scheduling mechanism should not collapse under heavy system load. Either it should prevent excessive loading by not allowing new processes to be created when the load is heavy or it should provide service to the heavier load by providing a moderately reduced level of service to all processes. 

# Chapter 6

RAM:
* DRAM - less expensive but slower, 1s and 0s are periodically rewritten. Charge in the DRAM that represents information, leaks out.
* SRAM - also known as cache memory - holds the most frequently used data so the CPU does not turn to retrieve the data from the DRAM
![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780134393193/files/graphics/06fig02.jpg)
![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780134393193/files/graphics/06fig07.jpg)

# Guiding Questions
1. Have you ever had issues with a program using excessive amounts of memory or disk space and slowing down your computer? If so, how did you identify and solve the problem?

Yes and the way I check is I go to task manager and see what is using the most and if it is a browser then I close some tabs and conserve space.

2. Talk about your experience with using flash memory (for example, USB flash drives) in the past. Do you think making hard drives out of flash memory rather than spinning disks would be a good decision? (We'll be discussing drives like this in more detail in a couple of weeks!)

I have use USB Flash Drives all the time to store things for certain subjects like I have a specific USB for Engineering files and I have another one with an install of windows to use it as a boot drive to a new PC. I think it would be better because they are faster unfortunately they don't store as much kinda like Solid State Drives.
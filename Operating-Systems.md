

Memory:


Memory Organization: 
* The Operation System is responsible for:
> * Tracking used & free memory
> * Providing memory for new processes

* Memory Management Goals:
> * Relocation: Programs can live anywhere in memory
> * Protection: Programs should not interfere with each other
> * Sharing: Programs can share with each other if needed
> * Organization: Programs are mapped based on available space.

* So how does an OS do all this stuff?
> * Partitioning
> * Virtual Memory
> * Segmentation

Memory Management:
> * The OS partitions its memory so that multiple programs can use it
> > * Could be fixed or variable
> > * Unchanged after creation

* Virtual Memory
> * Technique that gives programs the impression of contiguous physical memory

* Memory Management
> * Paging
> > * The Operating System maintains a page table to keep track of which virtual pages map to which physical ones.

* Memory Segmentation
> * When a program makes a request, it includes:
> > * What it wants to do
> > * The segment to operate on
> > * An offset ...


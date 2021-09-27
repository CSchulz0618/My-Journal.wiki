# Storage Methods

## Contiguous Allocation

This is the method that the basic file system uses to place logical file blocks on the physical medium.
### Pros: Most Basic because it is fixed.
### Cons: Requires that a file’s maximum(ever) size be determined when the file is created, and that the file cannot grow beyond this limit. (It's fixed)

## Linked-List Allocation
Each file block on disk is associated with a pointer to the next block. 
### Pros: An advantage to this is the files can grow dynamically with the incremental allocation of blocks. 
### Cons: It can be unreliable since it may not be contiguous and a missing pointer can lead to loss of the remaining files.

## Segment-Based Allocation
### Pros: Uses a segment table to allocate multiple regions of contiguous blocks. This allows the flexibility to break the allocation into a number of contiguous disk regions, while it still permits contiguous allocation to reduce disk seek time.
### Cons: As the disk becomes increasingly fragmented, in the extreme case, segment-based allocation needs a bigger and bigger table to locate piece-wise contiguous blocks. As an extreme case, segment-based allocation can potentially need one table entry per disk block.

## Indexed Allocation
Uses an index to directly track the file block locations.
### Pros: A user declares the maximum file size
### Cons: Although indexed allocation provides fast disk location lookups for random accesses, file blocks may be scattered all over the disk.    A  file system needs to provide additional mechanisms to ensure that disk blocks are grouped together for good performance (e.g., disk defragmenter). 

## Multilevel Indexed Allocation
Index entries point to index blocks as opposed to data blocks.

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
Index entries point to index blocks as opposed to data blocks. holds  15  index pointers.    The first  12  pointers point to data blocks. The  13th pointer points to a single indirect block, which contains 1,024 additional pointers to data blocks.  The 14th pointer in the file header points to a double indirect block, which contains 1,024 pointers to single indirect blocks. The 15thpointer points to a triple indirect block, which contains 1,024 pointers to double indirect blocks.
### Pros: Optimized for both small and large files.
### Cons: Accessing a data block under the triple indirect block involves multiple disk accesses—one disk access for the triple indirect block, another for the double indirect block, and yet another for the single indirect block before accessing the actual data block.
![image](https://user-images.githubusercontent.com/90477092/134984214-868b6465-f8e0-421f-805d-e9aa14ea3725.png)

## Inverted Allocation
Allocates a disk block by hashing the file block content to a disk block location.
![image](https://user-images.githubusercontent.com/90477092/134985518-d33bf155-9608-44f1-af03-1af94cd92643.png)

# Secondary Storage
### Introduction
* Main memory is usually too small to store all needed programs and data permanently.
* Main memory is a volatile storage device that loses its contents when power is turned off or lost. 
The main requirement of secondary storage is thus to be able to hold a very large amount of data permanently.

### Disk Structure
* Each platter is divided into several tracks.
* Each track has several sectors. 
* Each platter has two surfaces. 
* A cylinder is the set of tracks, which are at the same track position on all disk surfaces. 
* The numbers of bytes/sector,  tracks/platter, and sectors/track vary among disk types.
* To access a  sector one must know the drive number,  track/cylinder,  surface, and sector.
* A sector is the smallest data section that can be read/written to on a block device.
* A cluster is a group of sectors within a disk and is the grouping by which disk files are organized.
### Disk Performance Parameters
The operating system is responsible for using hardware efficiently
Disk Bandwidth - the total number of bytes transferred, divided by the total time between the first request for service and the completion of the last transfer.
The read/write heads are moved to the correct track (seek time).
* They are electronically switched to the correct surface. 
* They wait for the correct sector to rotate beneath the heads (latency time). 
* No seek time is required when accessing tracks in the same cylinder.
* Cache helps to speed up data-writing processes by virtually fooling the rest of the computer. A hard drive will take data into its cache and begin writing it. Instead of waiting to write all the data onto the platters, the HDD signals the computer that it did.
### Calculating Access Time
* Seek Time - Time taken to move the read/write head to the required track/cylinder (includes start-up and settle-down times). Average seek times are 5-10ms.
* Latency time - The time taken for the disk to spin around so that the required sector is under the head. Hard disks range in rotation speeds from 5,400 –10,000+rpm (10,000 rpm => one rev. per 6ms). So their average latency time is 3ms. Floppy disks range from 300 – 600 rpm and their average latency time is in the range of 100 – 200 ms.
* Transfer time - Time taken to perform the data transfer between disk and main memory.

### Disk Space Management
- Allocating disk space by the block will always result in some internal fragmentation.
* Efficient utilization of disk space.
* Speed of access to files. 

### Free Space List
The disk manager must keep track of this free space list. There are three ways in which this free space list can be implemented: 

### Bit Map or Bit Vector
Each disk block is represented by one bit. 1 indicates ‘occupied’, 0 indicates ‘free’. So if only blocks 2, 3, 4, & 5 were free, the bit vector would be 11000011111

### Linked List
???

### Free Sequence List
???
## Disk Space Allocation Methods
???
### Contiguous Allocation
???
### Chained (Linked) Allocation
???
### Indexed Allocation
???
### Disk Scheduling
* First Come First Serve (FCFS) - The I/O requests are served in the order in which they reach.
* Shortest-Seek-Time-First (SSTF) - Selects the request with the minimum seek time from the current head position.
* SCAN  Scheduling - The disk arm starts at one end of the disk, and moves toward the other end, servicing requests until it gets to the other end of the disk, where the head movement is reversed and servicing continues.
* Circular-Scan (C-Scan) - The head moves from one end of the disk to the other, servicing requests as it goes. When it reaches the other end, however,  it immediately returns to the beginning of the disk, without servicing any requests on the return trip.
* Circular-Look (C-Look) - Arm only goes as far as the last request in each direction, then reverses direction immediately, without first going all the way to the end of the disk. 

# Chapter 7 Readings

### Cloud Storage - A ton of hard drives, servers, and other devices in a remote location somewhere.
### Hard Drive - Hard drives store more data than flash drives and move data faster than tape drives.

## Magnetic Hard Drive Geometry
* Each platter typically holds data on both sides and has two read/write heads, one for the top and one for the bottom. The read/write heads float on a cushion of air without touching the platter surface. Data is written by using electromagnetism. 
![image](https://user-images.githubusercontent.com/90477092/135000087-ac43655f-5dba-440a-a9d6-3373d096db52.png)
* Magnetic hard drives typically have two motors—one to turn the platters and one to move the read/write heads.
* A hard drive spins at different rotational rates called revolutions per minute (RPMs). Common speeds are 5400, 7200, 10,000, and 15,000 RPM. The faster the RPM the faster the transfer rate.  
* If a read/write head touches the platter, a head crash occurs. This is sometimes called HDI (head-to-disk interference), and it can damage the platters or the read/write head, causing corrupt data.
* Another important concept is mean time between failures (MTBF)—the average number of hours before a drive is likely to fail. Mechanical hard drives do fail and that is why it is so important to back up data.
* Tracks are numbered starting with the outermost track, which is called track 0. One corresponding track on all surfaces of a hard drive is a cylinder. For example, cylinder 0 consists of all track 0s; all of the track 1s comprise cylinder 1, and so on. A track is a single circle on one platter. A cylinder is the same track on all platters. 

## Solid State Drives

* SSDs are storage devices that use DRAM (older ones) or nonvolatile flash memory (newer ones) technologies instead of hard drive technologies. SSDs eliminate the number one cause of hard drive failure: moving parts. SSDs typically use flash memory and can therefore be low heat-producing, reliable, quiet, secure, long-lasting, and fast. SSDs are installed in laptops and desktop models as internal and external units. SSDs are common in tablets and some mobile devices. They are also used in environments such as temperature extremes or where the drive might be jolted. SSDs can be used in conjunction with mechanical hard drive storage. 
* PATA is the older IDE/EIDE type, which uses a 40-pin cable that connects the hard drive to an adapter or the motherboard and transfers 16 bits of data at a time. 
* SATAs usually come with 1.5Gb/s, 3Gb/s, 6Gb/s.
Partitioning - allows a drive letter to be assigned to one or more parts of the hard drive.
![image](https://user-images.githubusercontent.com/90477092/135001996-3c08edb4-6322-4b97-9d06-d2b7894fcfd8.png)
### How to convert partitions
Use the convert program in Windows to convert a FAT16, FAT32, or exFAT partition to NTFS without loss of data. Access a command prompt window. Type the following command: convert x: /fs:ntfs where x is the drive letter of the partition being converted to NTFS.
Press Image, and then press Image and press Image. You can add a /V switch to the end of the command for a more verbose operation mode.
* A Windows system partition is the partition on the hard drive that holds the hardware-specific files needed to load the operating system. A Windows boot partition is the partition on the hard drive that contains the operating system. 
* Hibernation affects disk space - Whenever you put your computer in hibernate mode, information in RAM is stored temporarily on the hard drive. This requires free hard drive space.

![image](https://user-images.githubusercontent.com/90477092/135002382-801166da-70cf-4d6f-820f-57f8431b720e.png)

## Guiding Questions

* Have you used cloud storage in the past? Do you prefer local or cloud storage of your data? Explain your answer.
> I have used cloud storage and I like it a lot because it is convenient however I don't trust them that much but I do use google drive sometimes for documents. I have local storage as well, on external hard drives and prefer using local storage and usually avoid using cloud unless I have to or want to transfer a file quickly.

* Do you think adding more platters to a hard drive increases or decreases its mean time between failures (MBTF)?
> I think more platters would increase its MBTF because there would be more platters to fail, unless it could transfer the data between platters when one of them fails then I think it would decrease its MBTF.
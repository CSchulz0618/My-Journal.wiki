# Difference between Serial and Parallel Transmission

Serial Transmission - data-bit flows from one computer to another computer in bi-direction. In this transmission, one bit flows at one clock pulse. In Serial Transmission, 8 bits are transferred at a time having a start and stop bit. 

Parallel Transmission - many bits are flowing together simultaneously from one computer to another computer. Parallel Transmission is faster than serial transmission to transmit the bits. Parallel transmission is used for short distances.
![image](https://user-images.githubusercontent.com/90477092/138505874-a04ed692-db4e-466f-9ed4-a5d682a21342.png)

# Data Transmission
Data transmission refers to the process of transferring data between two or more digital devices. Basically, data transmission enables devices or components within devices to speak to each other. Data is transferred in the form of bits between two or more digital devices. There are two methods used to transmit data between digital devices: serial transmission and parallel transmission, both are described above.

## Asynchronous Serial Transmission
Data bits can be sent at any point in time. Stop bits and start bits are used between data bytes to synchronize the transmitter and receiver and to ensure that the data is transmitted correctly. The time between sending and receiving data bits is not constant, so gaps are used to provide time between transmissions.

The advantage of using the asynchronous method is that no synchronization is required between the transmitter and receiver devices. It is also a more cost effective method. A disadvantage is that data transmission can be slower, but this is not always the case.

## Synchronous Serial Transmission
Data bits are transmitted as a continuous stream in time with a master clock. The data transmitter and receiver both operate using a synchronized clock frequency; therefore, start bits, stop bits, and gaps are not used. This means that data moves faster and timing errors are less frequent because the transmitter and receiver time is synced. However, data accuracy is highly dependent on timing being synced correctly between devices. In comparison with asynchronous serial transmission, this method is usually more expensive.

## Advantages and Disadvantages of Using Parallel Data Transmission
The main advantages of parallel transmission over serial transmission are:

* it is easier to program;
* and data is sent faster.

Although parallel transmission can transfer data faster, it requires more transmission channels than serial transmission. This means that data bits can be out of sync, depending on transfer distance and how fast each bit loads. A simple of example of where this can be seen is with a voice over IP (VOIP) call when distortion or interference is noticeable. It can also be seen when there is skipping or interference on a video stream.

## When is parallel transmission used to send data?

Parallel transmission is used when:

* a large amount of data is being sent;
* the data being sent is time-sensitive;
* and the data needs to be sent quickly.

A scenario where parallel transmission is used to send data is video streaming.

Sources:

[https://www.geeksforgeeks.org/difference-between-serial-and-parallel-transmission/](https://www.geeksforgeeks.org/difference-between-serial-and-parallel-transmission/)

[https://www.quantil.com/content-delivery-insights/content-acceleration/data-transmission/](https://www.quantil.com/content-delivery-insights/content-acceleration/data-transmission/)
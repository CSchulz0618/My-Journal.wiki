# Networking
Network - two or more devices that have the capability to communicate with one another and share resources.

## Network Types
![image](https://user-images.githubusercontent.com/90477092/138944901-f7b630b0-8ddb-4052-930d-d3b8b72d03d7.png)

With a server-based network, computer users log in to the main computer called a server where they are authenticated (authorized to use the network). The server is a more powerful computer than a normal workstation. The server contains information about who is allowed to connect to the network, and to what network resources (files, printers, and applications) the network user is allowed access. Server-based networks are more common in businesses A server-based network is more secure than a peer-to-peer network. This is because the server is normally in a locked network room or wiring closet. **Servers have a special operating system loaded on them called a network operating system (NOS)**

![image](https://user-images.githubusercontent.com/90477092/138945503-251e11fb-592d-43fc-a452-6e4327adb91c.png)

## Ethernet Cables
![image](https://user-images.githubusercontent.com/90477092/138945703-68f1c476-6921-45ea-95c2-2317a1d6e9bb.png)

## OSI Models
![image](https://user-images.githubusercontent.com/90477092/138946334-cada161e-c33c-4109-86ed-13b763151bdc.png)

## TCP/IP Models
![image](https://user-images.githubusercontent.com/90477092/138946488-638cab77-8cb6-4e4f-b845-24a3642f322e.png)

![image](https://user-images.githubusercontent.com/90477092/138946598-ecbd00b7-5d5f-4a48-a36a-0a66f9855e7b.png)

# Network Addressing

Network adapters normally have two types of addresses assigned to them: a MAC address and an IP address. A MAC address is a 48-bit unique number that is burned into a chip located on a NIC and is represented in hexadecimal. A MAC address is unique for every computer on the network. However, the MAC address has no scheme to it except that the first 24 bits represent the manufacturer. The MAC address is known as a Layer 2 address or a physical address.

![image](https://user-images.githubusercontent.com/90477092/138946802-5eb753cb-ec1a-452f-b4f8-c98ffc5ed452.png)

### IPv4
The IP address is a much more organized way of addressing a computer and is sometimes known as a Layer 3 address in reference to the OSI network layer. There are two types of IP addresses: IPv4 (IP version 4) and IPv6 (IP version 6). IPv4 is the most common IP addressing used on LANs. The IPv4 address is a 32-bit number that is entered into a NIC’s configuration parameters. This address is used when multiple networks are connected and when accessing the Internet. An IPv4 address is separated into four sections called octets. Each number is separated by periods

### IPv6
IPv6 addresses are 128 bits in length and shown in hexadecimal format. IPv6 addresses are used by corporate devices and by some Internet service providers, with more conversions of IPv4 to IPv6 coming soon. Computers today have both an IPv4 address and IPv6 address assigned. An example of an IPv6 address is fe80::13e:4586:5807:95f7. Each set of four digits represents 16 bits. Anywhere there are just three digits, such as 13e, there is a zero in front that has been left off (013e). Anywhere there are double colons (::), a string of zeros has been omitted. Only one set of double colons is allowed in an IPv6 address. Many network cards are assigned IPv6 addresses, even if IPv6 is not used.

## IP Addressing
An IP address is broken into two major parts: the network number and the host number. The network number is the portion of an IP address that represents which network the computer is on. All computers on the same network have the same network number. The host address (or host portion of the address) represents the specific computer on the network. All computers on the same network have unique host numbers or they could not communicate.

## Bluetooth
Bluetooth works in the 2.4GHz range, similarly to business wireless networks. Has a range of less than 30 feet (less than 10 meters), 33 feet (10 meters), and 328 feet (100 meters), respectively, and a maximum transfer rate of 24Mb/s.

## DHCP
**Dynamic host configuration protocol (DHCP)** is a protocol used to assign IP addresses to network devices. A DHCP server (software configured on a network server, router, or multifunction router/AP) contains a pool of IP addresses. When a network device has been configured for DHCP and it boots, the device sends out a DHCP request for an IP address. A DHCP server responds to this request and issues an IP address to the network device. DHCP makes IP addressing easy and keeps network devices from being assigned duplicate IP addresses.
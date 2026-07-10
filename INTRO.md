## Intro to ethical hacking 

1. IP Address
2. Mac Addres
3. TCP,UDP and the three way handshake
4. Common Ports and protocols
5. OSI models
6. Subnetting



## IP ADDRESS

 History
 IPV4 - 2 with the power 32 , which  is almost the 4B + , but as per the current population , All the IP address has been taken by the 7B people of the world
 so then IPv6 has been invented 

in this IPv6, we have the range of the IP address of 2 with the power of 128 , which is darastically a very large no of range, this is how we all switched to the IPv6 for IP address and the security Purpose 



## Lets start in Root Kali 

Command to check our current IP - ifconfig 
This may return the IP in possibly 3 ways
1. 10.0.0.0 (for a  large businessess and the Where a  no of people are get connected )
2. 172.0.0.0 (usually used for the common places like restro or something like that )
3. 198.162.0.0 t0 198.162.255.255 (use for households IP with the limited host 254


<img width="635" height="356" alt="image" src="https://github.com/user-attachments/assets/eb44ae23-a973-4329-82bd-87a9b3a8acc5" />
 
## MAC Address

Media Access Control 

- its just the physical address of the address that device , what's that device
- To check the MAC machine device using the 1st 6 Digit of the MAC address and lookup for it to find its vendor and all the details
- Justt copy the 1st 6 digit with the colon and all and pasted in lookup websites 
Get all set

MAC address  is used for the network swithing 



## TCP and the UDP 
- Transfer control protocol -Connction oriented protocol -HTTP,SSH, FTP
- UDP - user Datagram Pr otocol - A connectionless protocol -DNS , VoIP

Communication Protocol 

SYN > SYN ACK >ACK 
Actual mean of this arch -

If we wanna connect to a server , we send a SYN package and if the server is  ready for the aknowledgement , then it return in the form of ACK and once its all done , then we send ACK ,when we really need to connect to that 

Message Transmission and its Acknowledgement 


## now Lets Start actually learning it using wireshark (inbuilt)
<img width="888" height="516" alt="image" src="https://github.com/user-attachments/assets/a409c248-4698-421f-941e-c3c62de5fe8d" />

The above was the data three way handshake btw the files and the server 

## common Ports and protocols 

TCP
- FTP 21
- SSH 22
- Telnet 23
- SMTP 25
- DNS 53
- HTTP 80 / HTTPS 443
- POP3 110
- SMB 139+445
- IMAP 143
- 

UDC 
- DNS 53
- DHCP 67 68
- TFTP 69
- SNMP 161





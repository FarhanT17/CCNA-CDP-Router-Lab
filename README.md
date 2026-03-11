# CCNA-CDP-Router-Lab
Cisco Packet Tracer lab demonstrating Cisco Discovery Protocol (CDP) and router remote access using Telnet.


This project demonstrates Cisco Discovery Protocol (CDP) and router remote management using Telnet in Cisco Packet Tracer.

## Lab Topology

Four routers were connected using serial interfaces.

A ↔ B  
B ↔ C  
C ↔ D  
D ↔ A

## Configuration Tasks

• Configured router hostnames (A, B, C, D)  
• Assigned IP addresses to serial interfaces  
• Enabled HDLC encapsulation  
• Configured clock rate on DCE interfaces  
• Enabled interfaces using no shutdown  
• Configured console and enable passwords  
• Configured VTY lines for remote access  
• Verified neighbor discovery using CDP  
• Tested remote login using Telnet  

## Verification Commands

show cdp neighbors  
show cdp neighbors detail  
telnet <router ip>

## Tools Used

Cisco Packet Tracer

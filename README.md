ENTERPRISE BANKING NETWORK
==========================

A multi-site network for a fictional bank (Kigali HQ, Musanze, Huye,
Rubavu and an ISP), built and documented in Cisco Packet Tracer.

Author: Jalaleldin Fadlelmoula Ibrahim Fadalelmoula
Date:   December 2026


DISCLAIMER
----------
This is a simulation for learning. It is not a real network or bank.
All passwords, usernames and hashes in these files are lab-only
placeholders, not real credentials. All IP addresses are private or
documentation addresses. Do not use these configurations on real
equipment without reviewing them.


FOLDERS
-------
Topology/          Packet Tracer file (.pkt) and topology image
IP-Addressing/     IP-Addressing-Table.xlsx (all devices, links, VLANs)
Configurations/    Running-configs
                     Routers/   HQ-R1, HQ-R2, MSZ-R1, Huye-R1, Rubava-R1, ISP
                     Switches/  MLS1, MLS2 and the access switches
Documentation/     Network-Design, VLAN-Design, IP-Addressing-Plan,
                   Security-Policies (.docx)
Screenshots/       Proof of the setup, by topic:
                     Topology, VLANs, OSPF, DHCP, NAT, Security, Failover


HOW TO OPEN
-----------
1. Install Cisco Packet Tracer.
2. Open the .pkt file in the Topology folder.
3. Wait a minute for OSPF and HSRP to converge.
4. Compare with the images in Screenshots and the files in
   Configurations.


WHERE TO START
--------------
- Overview:    Documentation/Network-Design.docx
- Addresses:   IP-Addressing/IP-Addressing-Table.xlsx
- Security:    Documentation/Security-Policies.docx
                (includes known gaps and fixes)


(c) 2026 Jalaleldin Fadlelmoula Ibrahim Fadalelmoula

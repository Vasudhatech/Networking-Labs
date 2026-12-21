Lab 08 – Mega Lab: VLAN, Trunk, Router-on-a-Stick, Static Routing & PAT

Objective

To configure and verify a combined networking lab using VLANs, trunking, router-on-a-stick, subinterfaces, static routing, and PAT (NAT Overload).

Tools Used

- PNETLab
- Cisco IOL Routers
- Cisco IOL Layer 2 Switches
- Virtual PCs (VPCS)

Network Topology

- 2 Routers: R1, R2
- 2 Layer 2 Switches: SW1, SW2
- 4 PCs: PC1, PC2, PC3, PC4

IP Addressing

Device| Interface| IP Address
PC1| eth0| 192.168.10.10/24
PC2| eth0| 192.168.20.10/24
R1| E0/0| 192.168.10.1/24
R1| E0/2| 192.168.20.1/24
R1| E0/1| 10.0.0.1/30
R2| E0/1| 10.0.0.2/30
R2| E0/0.30| 172.16.10.1/24
R2| E0/0.40| 172.16.20.1/24
PC3| eth0| 172.16.10.10/24
PC4| eth0| 172.16.20.10/24

VLAN Configuration

Switch| VLAN| Purpose
SW1| VLAN 10| PC1 Network
SW1| VLAN 20| PC2 Network
SW2| VLAN 30| PC3 Network
SW2| VLAN 40| PC4 Network

1. Inter-VLAN Routing Without Trunk

SW1 uses separate physical connections to R1 for VLAN 10 and VLAN 20.

R1 interfaces:

- E0/0 – 192.168.10.1/24
- E0/2 – 192.168.20.1/24

Both VLANs were configured using access ports and separate router interfaces.

2. Trunk Configuration

SW2 connects to R2 through a trunk link.

- SW2 E0/2 – Trunk port
- SW2 E0/0 – Access VLAN 30
- SW2 E0/1 – Access VLAN 40

3. Router-on-a-Stick

R2 subinterface configuration:

interface ethernet0/0
 no ip address
 no shutdown
exit

interface ethernet0/0.30
 encapsulation dot1Q 30
 ip address 172.16.10.1 255.255.255.0
exit

interface ethernet0/0.40
 encapsulation dot1Q 40
 ip address 172.16.20.1 255.255.255.0
exit

4. Static Routing

R1:

ip route 172.16.10.0 255.255.255.0 10.0.0.2
ip route 172.16.20.0 255.255.255.0 10.0.0.2

R2:

ip route 192.168.10.0 255.255.255.0 10.0.0.1
ip route 192.168.20.0 255.255.255.0 10.0.0.1

5. PAT Configuration (NAT Overload)

R1:

interface ethernet0/0
 ip nat inside
exit

interface ethernet0/2
 ip nat inside
exit

interface ethernet0/1
 ip nat outside
exit

access-list 1 permit 192.168.10.0 0.0.0.255
access-list 1 permit 192.168.20.0 0.0.0.255

ip nat inside source list 1 interface ethernet0/1 overload

PAT translates the inside network addresses to the R1 outside interface address (10.0.0.1).

6. Verification

Commands used:

show vlan brief
show interfaces trunk
show ip interface brief
show ip route
show ip nat translations
show ip nat statistics

Results

- VLAN configuration successful.
- Trunk link verified.
- Router-on-a-stick configured successfully.
- Subinterfaces operational.
- Static routes installed successfully.
- End-to-end connectivity verified through ping.
- PAT translations verified.
- NAT statistics showed 10 hits and 0 misses.

Conclusion

Successfully configured and verified a Mega Lab combining VLANs, inter-VLAN routing with and without trunking, router-on-a-stick, subinterfaces, static routing, and PAT (NAT Overload) using PNETLab.

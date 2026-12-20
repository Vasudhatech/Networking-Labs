Lab 5 – Static Routing Configuration

Objective

To configure static routing between two different LAN networks using two routers and verify end-to-end connectivity.

Tools Used

- PNETLab
- Cisco IOL Routers
- Cisco IOL Layer 2 Switches
- Virtual PCs (VPCS)

Topology

PC1 → SW1 → R1 → R2 → SW2 → PC2

IP Addressing Table

Device| Interface| IP Address
PC1| eth0| 192.168.10.10/24
R1| Ethernet0/0| 192.168.10.1/24
R1| Ethernet0/1| 10.0.0.1/30
R2| Ethernet0/1| 10.0.0.2/30
R2| Ethernet0/0| 172.16.10.1/24
PC2| eth0| 172.16.10.10/24

PC Configuration

PC1:

ip 192.168.10.10/24 192.168.10.1

PC2:

ip 172.16.10.10/24 172.16.10.1

Static Routing Configuration

On R1:

ip route 172.16.10.0 255.255.255.0 10.0.0.2

On R2:

ip route 192.168.10.0 255.255.255.0 10.0.0.1

Verification

On both routers:

show ip route

Static routes were verified in the routing table with the "S" route code.

Connectivity tests:

From PC1:

ping 172.16.10.10

From PC2:

ping 192.168.10.10

Result: Successful end-to-end connectivity between PC1 and PC2.

Conclusion

Static routing was successfully configured between two different LAN networks. Both routers learned the remote LAN through manually configured static routes, and bidirectional connectivity was verified using ping.

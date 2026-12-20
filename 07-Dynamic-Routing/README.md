Lab 7: Dynamic Routing (RIPv2)

Objective

To configure RIPv2 dynamic routing between two routers and establish end-to-end connectivity between two different LAN networks.

Topology

PC1 — SW1 — R1 — R2 — SW2 — PC2

IP Addressing

Device| Interface| IP Address
PC1| eth0| 192.168.10.10/24
R1| Ethernet0/0| 192.168.10.1/24
R1| Ethernet0/1| 10.0.0.1/30
R2| Ethernet0/1| 10.0.0.2/30
R2| Ethernet0/0| 172.16.10.1/24
PC2| eth0| 172.16.10.10/24

RIPv2 Configuration

Router 1 (R1)

router rip
version 2
no auto-summary
network 192.168.10.0
network 10.0.0.0

Router 2 (R2)

router rip
version 2
no auto-summary
network 172.16.10.0
network 10.0.0.0

Verification

- Used "show ip route" to verify RIP routes.
- R1 learned 172.16.10.0/24 through RIP.
- R2 learned 192.168.10.0/24 through RIP.
- PC1 to PC2 ping: Successful.
- PC2 to PC1 ping: Successful.

Conclusion

Successfully configured RIPv2 dynamic routing. Both routers automatically learned remote network routes, and end-to-end connectivity was established.

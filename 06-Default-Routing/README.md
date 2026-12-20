Lab 6: Default Routing

Objective

To configure default routes on two routers and establish end-to-end connectivity between two different networks.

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

Default Route Configuration

Router 1 (R1)

ip route 0.0.0.0 0.0.0.0 10.0.0.2

Router 2 (R2)

ip route 0.0.0.0 0.0.0.0 10.0.0.1

Verification

- Checked routing tables using "show ip route".
- Confirmed default route entries on both routers.
- Ping from PC1 to PC2: Successful.
- Ping from PC2 to PC1: Successful.

Conclusion

Successfully configured default routing between two routers and verified end-to-end connectivity between both LAN networks.

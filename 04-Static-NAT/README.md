Lab 4 – Static NAT Configuration

Objective

To configure Static Network Address Translation (NAT) and allow an outside network device to access an inside host using its translated IP address.

Tools Used

- PNETLab
- Cisco IOL Routers
- Cisco IOL Layer 2 Switches
- Virtual PCs (VPCS)

Topology

PC1 → SW1 → R1 → R2 → SW2 → PC2

IP Addressing

Device| Interface| IP Address
PC1| eth0| 192.168.10.10/24
R1| e0/0| 192.168.10.1/24
R1| e0/1| 10.0.0.1/30
R2| e0/1| 10.0.0.2/30
R2| e0/0| 172.16.10.1/24
PC2| eth0| 172.16.10.10/24

Static NAT Configuration

On R1:

interface ethernet0/0
ip nat inside

interface ethernet0/1
ip nat outside

ip nat inside source static 192.168.10.10 10.0.0.10

Routing Configuration

On R1:

ip route 172.16.10.0 255.255.255.0 10.0.0.2

On R2:

ip route 10.0.0.10 255.255.255.255 10.0.0.1

Verification

Command:

show ip nat translations

Verified translation:

- Inside Local: 192.168.10.10
- Inside Global: 10.0.0.10

Connectivity test from PC2:

ping 10.0.0.10

Result: Successful.

Conclusion

Static NAT was successfully configured and verified. The inside local IP address was translated to the inside global IP address, allowing successful connectivity from PC2 to PC1 through the translated address.

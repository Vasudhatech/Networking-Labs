Lab 03 – DHCP Configuration

Objective

To configure Dynamic Host Configuration Protocol (DHCP) on a Cisco router and automatically assign IP addresses, subnet masks, and default gateways to PCs in different VLANs.

Tools Used

- PNETLab
- Cisco IOL Router
- Cisco IOL Layer 2 Switch
- Virtual PCs (VPCS)

Network Topology

- 1 Router: R1
- 1 Layer 2 Switch: SW1
- 2 PCs: PC1 and PC2

IP Addressing Plan

Device| Interface| IP Address
R1| E0/0.10| 192.168.10.1/24
R1| E0/0.20| 192.168.20.1/24
PC1| eth0| DHCP
PC2| eth0| DHCP

VLAN Configuration

VLAN| Name| Connected Device
VLAN 10| SALES| PC1
VLAN 20| HR| PC2

1. Switch Configuration

vlan 10
name SALES
exit

vlan 20
name HR
exit

interface ethernet0/0
switchport mode access
switchport access vlan 10
no shutdown
exit

interface ethernet0/1
switchport mode access
switchport access vlan 20
no shutdown
exit

interface ethernet0/2
switchport mode trunk
no shutdown
exit

2. Router-on-a-Stick Configuration

interface ethernet0/0
no ip address
no shutdown
exit

interface ethernet0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit

interface ethernet0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit

3. DHCP Configuration

Excluded Addresses

ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10

VLAN 10 DHCP Pool

ip dhcp pool VLAN10_POOL
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 8.8.8.8
exit

VLAN 20 DHCP Pool

ip dhcp pool VLAN20_POOL
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
dns-server 8.8.8.8
exit

4. DHCP Client Configuration

On PC1 and PC2:

ip dhcp

The PCs automatically receive their IP configuration from the router.

5. Verification Commands

On R1:

show ip interface brief
show ip dhcp pool
show ip dhcp binding
show ip dhcp server statistics

On SW1:

show vlan brief
show interfaces trunk

On PCs:

show ip

6. Connectivity Testing

Ping between PC1 and PC2 using their actual DHCP-assigned IP addresses.

ping <PC2-DHCP-IP>

Expected Results

- VLAN 10 and VLAN 20 configured successfully.
- Trunk link operational.
- Router subinterfaces configured.
- DHCP pools created successfully.
- PCs receive automatic IP addresses.
- Default gateways assigned correctly.
- DHCP bindings visible on the router.
- Inter-VLAN connectivity verified using ping.

Conclusion

Successfully configured and verified DHCP on a Cisco router in PNETLab. Both PCs received IP addressing information automatically through separate DHCP pools for VLAN 10 and VLAN 20.

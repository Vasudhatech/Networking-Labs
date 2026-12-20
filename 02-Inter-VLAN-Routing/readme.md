Lab 2: Inter-VLAN Routing (Router-on-a-Stick)

Objective

To configure communication between two different VLANs using Router-on-a-Stick.

Tools Used

- PNETLab
- Cisco IOL Router
- Cisco IOL L2 Switch
- Virtual PC (VPCS)

Topology

- 1 Router (R1)
- 1 Layer 2 Switch (SW1)
- 2 PCs (PC1 and PC2)

IP Addressing

Device| IP Address| Gateway
PC1| 192.168.10.10/24| 192.168.10.1
PC2| 192.168.20.10/24| 192.168.20.1

VLAN Configuration

- VLAN 10 – SALES
- VLAN 20 – HR

Router Configuration

- Configured subinterface Ethernet0/0.10 for VLAN 10.
- Configured subinterface Ethernet0/0.20 for VLAN 20.
- Configured 802.1Q encapsulation.
- Assigned gateway IP addresses.

Switch Configuration

- Configured access ports for VLAN 10 and VLAN 20.
- Configured trunk port between router and switch.

Verification

- Verified VLAN configuration.
- Verified trunk configuration.
- Tested connectivity using ping between PC1 and PC2.
- Both ping tests were successful.

Result

Inter-VLAN Routing using Router-on-a-Stick was successfully completed in PNETLab.

Learning Outcomes

- Learned VLAN configuration.
- Learned trunk configuration.
- Learned router subinterfaces.
- Understood 802.1Q encapsulation.
- Successfully established communication between different VLANs.

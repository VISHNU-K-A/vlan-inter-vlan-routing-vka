# VLAN and Inter-VLAN Routing Configuration

## Project Overview

This project demonstrates VLAN segmentation and Inter-VLAN Routing using Cisco Packet Tracer. It establishes communication between devices within the same VLAN across two switches and enables communication between different VLANs using Router-on-a-Stick.

## Technologies Used

- Cisco Packet Tracer
- VLAN Configuration
- 802.1Q Trunking
- Router-on-a-Stick
- Inter-VLAN Routing

## Network Topology

The network consists of:
- 1 Cisco Router
- 2 Cisco 2960 Switches
- 4 PCs
- VLAN 10 and VLAN 20

## Configuration Tasks

1. Created VLAN 10 and VLAN 20 on both switches.
2. Assigned switch ports to the appropriate VLANs.
3. Configured trunk links between the switches.
4. Configured Router-on-a-Stick using router subinterfaces.
5. Assigned IP addresses and default gateways to PCs.
6. Tested communication within and between VLANs using ping commands.

## Screenshots

### Network Topology
![Network Topology](vlan-topology.png)

### Switch 1 VLAN Configuration
![Switch 1 VLAN](s1-vlan-configuration.png)

### Switch 2 VLAN Configuration
![Switch 2 VLAN](s2-vlan-configuration.png)

### Inter-VLAN Routing Configuration
![Router Configuration](inter-vlan-routing-configuration.png)

### Router Interface Status
![Router Interface Status](router-interface-status.png)

### Ping Test
![Ping Test](inter-vlan-ping-test.png)

## Packet Tracer File

## Packet Tracer File

You can download the complete Cisco Packet Tracer project here:

[⬇ Download VLAN and Inter-VLAN Routing Project (.pkt)](./vlan-inter-vlan-routing.pkt)

## Learning Outcomes

- Understanding VLAN segmentation.
- Configuring access and trunk ports.
- Understanding 802.1Q encapsulation.
- Implementing Inter-VLAN Routing using Router on a Stick.
- Testing connectivity between different network segments.
  

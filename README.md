# CCNA Lab: VLAN Configuration and Access Port Assignment

## Description
This lab demonstrates how to configure Virtual Local Area Networks (VLANs) on a Cisco 2960 switch using Cisco Packet Tracer.

Three departments—HR, Finance, and IT—are separated into different VLANs. The lab demonstrates VLAN creation, access port assignment, broadcast domain isolation, same-VLAN communication, and MAC address table verification.

## Objectives
- Understand VLANs and broadcast domains.
- Create and name VLANs.
- Configure switch access ports.
- Assign PCs to different VLANs.
- Verify VLAN configuration.
- Test communication within and between VLANs.
- Inspect dynamically learned MAC addresses.

## Network Topology

**Devices:**
- 1 Cisco 2960 Switch (SW1)
- 4 PCs (PC-HR, PC-FIN, PC-IT, PC3)

**Connections:**

| Device | Switch Port |
|---|---|
| PC-HR | Fa0/1 |
| PC-FIN | Fa0/2 |
| PC-IT | Fa0/3 |
| PC3 | Fa0/4 |

## VLAN Configuration

| VLAN ID | VLAN Name | Assigned Ports | Department |
|---|---|---|---|
| 10 | HR | Fa0/1, Fa0/4 | Human Resources |
| 20 | FINANCE | Fa0/2 | Finance |
| 30 | IT | Fa0/3 | Information Technology |

## IP Addressing Table

| Device | IP Address | Subnet Mask | VLAN |
|---|---|---|---|
| PC-HR | 192.168.10.10 | 255.255.255.192 | 10 |
| PC3 | 192.168.10.11 | 255.255.255.192 | 10 |
| PC-FIN | 192.168.10.70 | 255.255.255.224 | 20 |
| PC-IT | 192.168.10.100 | 255.255.255.240 | 30 |

Default gateways were left blank because inter-VLAN routing was not configured in this lab.

## Switch Configuration

### 1. Create VLANs

```cisco
enable
configure terminal

vlan 10
name HR
exit

vlan 20
name FINANCE
exit

vlan 30
name IT
exit
```

### 2. Assign Access Ports

```cisco
interface fastEthernet 0/1
switchport mode access
switchport access vlan 10
exit

interface fastEthernet 0/2
switchport mode access
switchport access vlan 20
exit

interface fastEthernet 0/3
switchport mode access
switchport access vlan 30
exit

interface fastEthernet 0/4
switchport mode access
switchport access vlan 10
no shutdown
exit

end
```

## Verification Commands

### Verify VLANs

```cisco
show vlan brief
```

Expected VLAN assignments:

- VLAN 10: Fa0/1, Fa0/4
- VLAN 20: Fa0/2
- VLAN 30: Fa0/3

### Verify Connected Ports

```cisco
show interfaces status
```

Confirmed Fa0/1 through Fa0/4 were connected.

### Verify MAC Address Table

```cisco
show mac address-table dynamic
```

Verified dynamically learned MAC addresses on Fa0/1 and Fa0/4 in VLAN 10.

## Connectivity Testing

| Source | Destination | Expected Result | Actual Result |
|---|---|---|---|
| PC-HR | PC-FIN | Fail | Passed |
| PC-HR | PC-IT | Fail | Passed |
| PC3 | PC-HR | Success | Passed |

### Successful Same-VLAN Test

Command:

```cmd
ping 192.168.10.10
```

Result:
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%

### VLAN Isolation

PC-HR could not communicate with PC-FIN or PC-IT because they belonged to different VLANs and no inter-VLAN routing was configured.

## Step-by-Step Lab Procedure

1. Add one Cisco 2960 switch and three PCs to Packet Tracer.
2. Connect the PCs to Fa0/1, Fa0/2, and Fa0/3.
3. Create VLANs 10, 20, and 30.
4. Assign the switch ports to their respective VLANs.
5. Verify the VLAN assignments using `show vlan brief`.
6. Configure the PCs with their respective IP addresses and subnet masks.
7. Test communication between different VLANs.
8. Add a fourth PC and connect it to Fa0/4.
9. Assign Fa0/4 to VLAN 10.
10. Configure PC3 with IP address 192.168.10.11/26.
11. Verify same-VLAN communication using ping.
12. Inspect the MAC address table.

## Key Learnings

- VLANs logically separate a physical switch into multiple Layer 2 broadcast domains.
- Each VLAN has its own broadcast domain.
- Access ports carry traffic for a single VLAN.
- Devices in the same VLAN can communicate through a Layer 2 switch.
- Devices in different VLANs require inter-VLAN routing to communicate.
- Switches dynamically learn MAC addresses and associate them with VLANs and ports.

## Technologies Used
- Cisco Packet Tracer
- Cisco Catalyst 2960 Switch
- VLANs
- IPv4 Addressing
- Ethernet
- ICMP
- MAC Address Learning

## Project File

`Day-16-VLAN-Basics-Lab.pkt`

## Author
CCNA 200-301 Practical Networking Labs

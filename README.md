# caffee-tounsi-network
Enterprise network infrastructure designed and simulated with Cisco Packet Tracer, including VLAN segmentation, Router-on-a-Stick, DHCP, ACL, Guest Wi-Fi isolation and SSH administration.
# Caffee Tounsi — Enterprise Network Infrastructure

## 📌 Project Overview

Caffee Tounsi is an enterprise network infrastructure designed and simulated using Cisco Packet Tracer.

The project focuses on network segmentation, inter-VLAN routing, DHCP services, Guest Wi-Fi isolation, ACL-based security, and secure network administration through SSH.

## 🏗️ Network Architecture

The infrastructure is based on:

- Cisco Catalyst 3560 switch
- Cisco 2911 router
- 802.1Q trunk
- Router-on-a-Stick
- VLAN segmentation
- DHCP
- Extended ACL
- SSH
- Guest Wi-Fi

## 🔐 VLAN Architecture

| VLAN | Name | Network | Gateway |
|---|---|---|---|
| 10 | MANAGEMENT | 192.168.10.0/24 | 192.168.10.1 |
| 20 | POS | 192.168.20.0/24 | 192.168.20.1 |
| 30 | GUEST-WIFI | 192.168.30.0/24 | 192.168.30.1 |
| 99 | NATIVE-MGMT | 192.168.99.0/24 | 192.168.99.1 |

## 🔒 Security

The project implements:

- VLAN segmentation
- Guest network isolation
- Extended ACL
- Dedicated management VLAN
- SSH instead of Telnet
- Restricted VLANs on the trunk
- Native VLAN 99
- PortFast on access ports
- Secure remote administration

## 🌐 Network Services

- Inter-VLAN routing
- DHCP
- Guest Wi-Fi
- Router-on-a-Stick
- 802.1Q trunking
- Network management through VLAN 99

## 🧪 Validation and Testing

The following components were tested and validated:

- VLAN configuration
- Access ports
- 802.1Q trunk
- Native VLAN 99
- Inter-VLAN routing
- DHCP
- Guest Wi-Fi connectivity
- Guest network isolation
- ACL filtering
- CDP
- MAC address table
- SSH on the switch
- SSH on the router

## 📂 Project Files

### Cisco Packet Tracer

The complete network topology and configuration are available here:

`packet-tracer/Caffee_Tounsi_Network.pkt`

### Technical Documentation

Detailed technical documentation:

`documentation/Caffee_Tounsi_Documentation_Technique.pdf`

## 🛠️ Technologies

- Cisco IOS
- Cisco Packet Tracer
- VLAN
- 802.1Q
- Router-on-a-Stick
- DHCP
- ACL
- SSH
- Wi-Fi
- TCP/IP

## 👨‍💻 Author

**Nasser Souidi**

Telecommunications Engineer  
Network & Security Engineer | SOC Analyst | Blue Team

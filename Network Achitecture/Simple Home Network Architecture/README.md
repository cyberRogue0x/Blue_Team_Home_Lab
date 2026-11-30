# 5-Bedroom Bungalow Home Network with Dedicated Office and Guest Wi-Fi

## Cisco Packet Tracer network design and simulation

A simulated home network for a five-bedroom bungalow with a dedicated office. The design supports wired desktop devices, wireless laptops and smartphones, a shared network printer, and a separate guest Wi-Fi SSID.
## Project Overview
This project models a home network using Cisco Packet Tracer. A wireless router provides wireless connectivity and DHCP services, while a network switch expands the available wired connections across the home.

The network provides connectivity for household devices and the office, and offers visitors a separate wireless network name (SSID).
## Network Layout
The simulated network includes:
- Wireless router: Central connectivity device, wireless access and DHCP.
- Switch: Extends wired connectivity for network devices.
- Dedicated office: Supports desktop computers and shared network resources.
- Wireless clients: Laptops and smartphones connect over Wi-Fi.
- Network printer: Shared printer available on the home network.

## Network Devices


| Device | Quantity	| Intended role |
|---|---|---|
| Wireless router | 1 | Wireless access, central connectivity and DHCP |
| Network switch | 1 | Wired network expansion |
| Desktop PCs | 6 | Desktop and office computing |
| Laptops | 5 | Wireless computing |
| Smartphones | 5 | Wireless mobile access |
| Network printer | 1 | Shared printing |


## Wireless Network Configuration
The router is configured with three wireless network names (SSIDs):
| SSID	| Band | Intended users |
|---|---|---|
| Cyber 1 | 5 GHz | Household users |
| Cyber 2 | 5 GHz | Household users |
| Guest | 2.4 GHz | Visitors |


The household SSIDs use the 5 GHz band, while visitors are directed to the Guest SSID on the 2.4 GHz band.
Security consideration: Different SSIDs and frequency bands do not, by themselves, isolate guest traffic from the main home network. Actual guest isolation requires a supported guest-network feature, VLANs, firewall rules or other access-control configuration. Confirm that isolation is configured and tested before describing the guest network as isolated.

## DHCP Configuration
The home router acts as the DHCP server and dynamically assigns IP configuration to participating devices. This reduces the need to manually configure IP addresses on individual clients.
##Network Connectivity
- Wired: Desktop PCs and other designated wired devices connect through the switch and router.
- Wireless: Laptops and smartphones connect using the configured household or guest SSIDs.
- Shared resource: The network printer is included for shared home and office printing.
## Project Objectives
- Design and simulate a home network for a five-bedroom bungalow.
- Provide wired connectivity for desktop PCs through a switch.
- Provide wireless access for laptops and smartphones.
- Configure the home router to provide DHCP services.
- Configure household wireless SSIDs on the 5 GHz band.
- Configure a guest SSID on the 2.4 GHz band.
- Include a shared network printer in the design.
## Tools and Technologies
- Cisco Packet Tracer
- Wireless router
- Ethernet switch
- DHCP
- Ethernet networking
- 2.4 GHz and 5 GHz Wi-Fi

## Skills Learned
- Network Topology Design
- Cisco Packet Tracer
- Router Configuration
- DHCP Configuration
- Wireless Network Configuration
- 2.4 GHz and 5 GHz Wi-Fi
- Ethernet Networking
- Network Device Integration
- Network Infrastructure Planning
- Network Connectivity Testing
- Basic Network Troubleshooting
- Technical Documentation
<!--Screenshots
Add screenshots from the Packet Tracer project in the screenshots/ directory and embed them here.
Physical Layout
<!-- Add a screenshot: screenshots/physical_layout.png -->Logical Network Topology
<!-- Add a screenshot: screenshots/network_topology.png -->Router and Wireless Configuration
<!-- Add a screenshot: screenshots/router_configuration.png -->Connectivity Testing
<!-- Add a screenshot: screenshots/connectivity_tests.png -->

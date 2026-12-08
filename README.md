Cisco Packet Tracer: Home Network Setup & Troubleshooting Lab

📌 Project Overview
This repository contains the configuration files and documentation for a Home Network Simulation built using Cisco Packet Tracer. The project demonstrates how to set up a local area network (LAN) with both wired and wireless end devices, configure a wireless router, install physical wireless modules on a laptop, and verify network connectivity and DNS resolution.

🗺️ Network Topology
The network consists of the following components:
Cloud (Internet): Simulates the external Wide Area Network (WAN) / ISP infrastructure.
Server (cisco.srv): External web server connected to the Internet cloud.
Cable Modem: Bridges the coaxial WAN connection from the Internet cloud to the local router via Ethernet.
Wireless Router (Wireless Router0 / HomeRouter-PT-AC): Acts as the central gateway, DHCP server, and wireless access point.
Wired End Device (PC): Connected via Ethernet (FastEthernet0) to the wireless router.
Wireless End Device (Laptop): Upgraded with a wireless network adapter to connect to the router over Wi-Fi.

⚙️ Configuration Steps & Details

1. Wireless Router Configuration
Accessed the router's GUI (Wireless -> Basic Wireless Settings).
Configured the 2.4 GHz wireless interface:
Network Mode: Auto
Network Name (SSID): HomeNetwork
SSID Broadcast: Enabled
Standard Channel: 1 - 2.412GHz
Left the 5 GHz - 2 band on default settings (Default SSID).

2. Laptop Hardware & Wireless Setup
Physical Module Installation: Powered off the Laptop, removed the default wired Ethernet module, and installed the Linksys-WPC300N 2.4 GHz wireless network interface card (NIC) in the physical device view.
Wireless Connection: Opened the PC Wireless utility (Desktop -> PC Wireless -> Connect), refreshed the available networks list, selected HomeNetwork (97% signal strength on Channel 1), and established a connection.
IP Verification (ipconfig): Verified DHCP lease assignment on the Wireless0 interface:
IPv4 Address: 192.168.0.101 (later updated/renewed to 192.168.0.3)
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.0.1

3. Wired PC Configuration
Configured static IP settings on the FastEthernet0 interface (Desktop -> IP Configuration):
IPv4 Address: 192.168.0.2 (previously tested with 192.168.0.3)
Subnet Mask: 255.255.255.0
Default Gateway: 0.0.0.0 (Note: Needs to be set to 192.168.0.1 for external routing)
DNS Server: 0.0.0.0
Verified local interface status via Command Prompt using ipconfig.

🔍 Testing & Troubleshooting Observations:
During testing, accessing http://cisco.srv from the Web Browser on both the Laptop and the PC resulted in the following error:
Host Name Unresolved

Root Cause Analysis:
Missing DNS Server Configuration: Neither the Wireless Router's DHCP settings nor the PC's static IP configuration points to a valid DNS server IP address capable of resolving cisco.srv.
PC Default Gateway: The wired PC has its Default Gateway set to 0.0.0.0 instead of the router's LAN IP (192.168.0.1), preventing traffic from leaving the local subnet.
Cloud / Cable Modem Mapping: Ensure the Cable Modem and Cloud (Coaxial-to-Ethernet port mappings) and the cisco.srv HTTP/DNS services are properly configured to route traffic between the LAN and WAN.

🛠️ How to Run This Project
Download and install Cisco Packet Tracer (version 8.0 or higher recommended).
Clone this repository or download the .pkt project file.
Open the .pkt file in Cisco Packet Tracer.
Click on any device (Laptop, PC, or Wireless Router0) to inspect the physical modules, desktop IP configurations, and command-line outputs.

📸 Project Screenshots Included
createdAHomeNetwork.png – Full logical topology view.
WiFiHostNameConfigration.png – Wireless Router SSID setup.
LaptopPhysicalConfigurtion.png – Installation of the WPC300N wireless adapter.
LaptopPCWielessConnect.png – Connecting the laptop to HomeNetwork.
AboutLaptopIpAddress.png – Laptop ipconfig verification.
PCIPAddress.png & PCipconfig.png – PC static IP setup and CLI verification.
LaptopWebBrowserCheckStatus.png & PCWebBrowserStatusCheck.png – Web browser DNS resolution testing.

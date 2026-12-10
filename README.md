# Network-Plus-Project


## Project Overview

On this project, I designed, deployed, and secured a simulated small-business network using VirtualBox. The goal is to demonstrate practical competency in Network+ objectives, specifically network segmentation, inter-VLAN routing, firewall rule precedence, and network services.

The environment consists of a pfSense firewall acting as the network edge, an Ubuntu Server hosting web services, and a Windows 10 client workstation. The network is divided into four distinct segments (Management, Servers, Users, and Guests) to enforce a Zero-Trust, default-deny security posture.

### Network topology and IP address plan:

To simulate VLANs in a VirtualBox environment, I utilized multiple "Internal Networks" attached to the pfSense firewall.

#### -IP Addressing Scheme:

WAN: DHCP (via VirtualBox NAT)

LAN (Management): 192.168.10.0/24 (Gateway: .1)

OPT1 (Servers): 192.168.20.0/24 (Gateway: .1, Server IP: .10)

OPT2 (Users): 192.168.30.0/24 (Gateway: .1, DHCP Range: .100-.200)

OPT3 (Guest): 192.168.40.0/24 (Gateway: .1, DHCP Range: .100-.200)

Below is a visual representation of the topology if it were implemented in reality:

<img width="1407" height="561" alt="Screenshot 2026-12-10 165833" src="https://github.com/user-attachments/assets/2edaf96b-5a9c-4f39-834b-8af49116ffec" />


### Firewall & Routing:

I deployed pfSense CE as the network edge device. I configured five virtual network adapters, assigning em0 to the WAN and em1 through em4 to the four internal segments.

#### -Interface configuration:

<img width="720" height="400" alt="VirtualBox_pfSense-Firewall_10_12_2026_17_04_39" src="https://github.com/user-attachments/assets/a792484d-6484-4dd9-9036-9ae91d15ccd2" />

#### -Firewall rules:

I implemented a strict firewall policy based on the Principle of Least Privilege. For the Users network (OPT2), I created an Alias named SERVER_PORTS (containing ports 80, 443, and 445) to allow specific access to the internal web server, while explicitly blocking access to the Management network.

<img width="1518" height="597" alt="Screenshot 2026-12-10 170733" src="https://github.com/user-attachments/assets/e5e86e51-5871-4ae8-bce4-56040dbf6b47" />

### Server Deployment & Services:

I deployed an Ubuntu Server VM on the OPT1 (Servers) segment. I configured a permanent static IP address (192.168.20.10) using Netplan to ensure it is always reachable by internal clients.
To provide a testable service, I installed Apache2 and created a custom internal "Intranet" homepage.

<img width="847" height="721" alt="Screenshot 2026-12-07 185257" src="https://github.com/user-attachments/assets/d8878d9b-75d5-47dd-a506-628625b5fd8a" />

<img width="1280" height="800" alt="VirtualBox_NetPlus-Ubuntu-Server_10_12_2026_17_16_53" src="https://github.com/user-attachments/assets/4aa0503b-b344-49da-bb07-03cf8412c519" />

### Client Verification & Connectivity Testing:

I configured a Windows 10 VM on the OPT2 (Users) segment. The VM successfully pulled an IP address via DHCP from pfSense, proving that Layer 2 and Layer 3 connectivity was established.

#### -Connectivity Tests:

To validate the firewall rules, I performed ping tests from the Windows VM:

Ping to Gateway (192.168.30.1): Successful (proves network connectivity).

Ping to Server (192.168.20.10): Successful (proves inter-VLAN routing and allowed firewall rules).

Ping to Management (192.168.10.1): Blocked (proves default-deny firewall policy is working).

<img width="1024" height="768" alt="VirtualBox_NetPlus-Win10-User_09_12_2026_17_03_10" src="https://github.com/user-attachments/assets/bc48c7db-8fab-4cc7-b2fd-4ca0fdf0da37" />

<img width="1024" height="768" alt="VirtualBox_NetPlus-Win10-User_09_12_2026_17_34_40" src="https://github.com/user-attachments/assets/9115db69-2e0d-48f5-9f5e-dd1221658e3f" />

### Web Service Verification:

I opened a web browser on the Windows VM and navigated to http://192.168.20.10, successfully loading the internal Apache web page.

<img width="1024" height="768" alt="VirtualBox_NetPlus-Win10-User_09_12_2026_17_39_18" src="https://github.com/user-attachments/assets/f7af8651-907a-43c3-9892-072ea9b42cd9" />

### Troubleshooting & Resolutions:

A critical part of network administration is the ability to diagnose and resolve issues. The following are key challenges I encountered and resolved during this build.

#### -Issue 1: VirtualBox Adapter Limit

Symptom: VirtualBox’s graphical interface only allowed me to configure 4 network adapters, but I needed 5 to create four isolated internal networks plus the WAN.

Resolution: I utilized the VirtualBox command-line interface (VBoxManage). By navigating to the VirtualBox installation directory in PowerShell and running .\VBoxManage.exe modifyvm "pfSense-Firewall" --nic5 intnet, I successfully provisioned a 5th virtual adapter.

#### -Issue 2: Ubuntu Installation DNS Failure

Symptom: During the Ubuntu Server installation, the installer failed to connect to the archive mirror with a "Temporary failure resolving" error. However, a ping test from the installer shell to 8.8.8.8 succeeded.

Resolution: This isolated the issue to DNS. pfSense was not passing DNS server information via DHCP. To bypass the installation block, I entered the installer shell and manually added a nameserver by running echo "nameserver 8.8.8.8" > /etc/resolv.conf. After the installation was complete, I configured a permanent static IP and hardcoded the DNS servers in the Netplan configuration.

#### -Issue 3: Firewall Rule Precedence

Symptom: A Windows VM on the Users network was successfully able to ping the Management network (192.168.10.1), despite my intention to block it.

Resolution: pfSense evaluates firewall rules from the top down. I had an "Allow Users to Internet" rule that allowed traffic to "Any" destination. Because this rule was at the top, it allowed the ping to bypass the firewall. I resolved this by adding an explicit Block rule for the Management subnet and dragging it to the very top of the rule list, ensuring traffic was dropped before evaluating the general Internet access rule.

### Reflection & Network+ Alignment:

This project solidified my understanding of several core Network+ domains:
Network Implementation: Demonstrated routing between subnets (inter-VLAN routing) and DHCP configuration.
Network Security: Applied the principle of least privilege using firewall aliases and explicit block rules to isolate sensitive network segments (Management) from general traffic.
Network Troubleshooting: Utilized command-line tools (ping, ipconfig, ip a) and log analysis to isolate and resolve DNS and firewall precedence issues.

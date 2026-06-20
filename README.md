# 🏨 Final Project (UAS) of Computer Networks Course: Hotel Network Design

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet_Tracer-049fd9?style=flat&logo=cisco)
![Networking](https://img.shields.io/badge/Networking-Routing_%26_Switching-success)
![Security](https://img.shields.io/badge/Security-ACLs-red)
![Academic](https://img.shields.io/badge/Status-Completed-brightgreen)

## 📋 Project Overview
This repository contains the design, configuration, and documentation for an enterprise-grade Hotel Network, built as a Final Project (UAS) for the Computer Networks Practicum course. 

The objective of this project was to architect a single physical network infrastructure capable of securely serving six distinct operational groups (Front Office, Management, Finance, Server Farm, Staff Wi-Fi, and Guest Wi-Fi) while ensuring strict logical isolation and internet connectivity.

### 🎥 **[Watch the Full Video Demonstration Here](INSERT_YOUR_YOUTUBE_LINK_HERE)**

## 🛠️ Technologies & Protocols Implemented
* **VLAN Segmentation:** 6 isolated Layer 2 broadcast domains (/24 subnets).
* **Inter-VLAN Routing:** Handled by a Layer 3 Multilayer Switch using Switch Virtual Interfaces (SVIs) for wire-speed routing.
* **DHCP Automation:** 5 distinct IP pools automatically assigning addresses to wired PCs and wireless laptops.
* **Network Security (Extended ACLs):** Strict traffic filtering ensuring Guest Wi-Fi cannot access internal financial databases or staff networks.
* **NAT Overload (PAT):** Translating all internal private IP addresses (`192.168.x.x`) to a single public IP (`200.1.1.1`) for external ISP routing.
* **Application Services:** Internal DNS resolution (`www.hotel.com`) and a customized HTTP Web Server.

## 📂 Repository Contents
* 📄 **`Kelompok_5_Soal5_JaringanHotel.pkt`** - The fully configured Cisco Packet Tracer simulation file.
* 📕 **`Final_Project_Report_Group5.pdf`** - Comprehensive 25-page technical documentation including topology diagrams, IP addressing tables, `show` command verifications, and troubleshooting analysis.
* 📊 **`Presentation_Group5.pptx`** - The slide deck used for the technical video demonstration.

## 🏗️ Network Topology Design
| VLAN | Department | Network Address | Default Gateway | IP Assignment |
| :--- | :--- | :--- | :--- | :--- |
| **10** | Front Office | `192.168.210.0/24` | `192.168.210.1` | DHCP |
| **20** | Management | `192.168.220.0/24` | `192.168.220.1` | DHCP |
| **30** | Finance | `192.168.230.0/24` | `192.168.230.1` | DHCP |
| **40** | Server Farm | `192.168.240.0/24` | `192.168.240.1` | **Static** |
| **50** | Staff Wi-Fi | `192.168.250.0/24` | `192.168.250.1` | DHCP |
| **60** | Guest Wi-Fi | `192.168.26.0/24` | `192.168.26.1` | DHCP |

## 🚀 How to Run and Test
1. Download and install **Cisco Packet Tracer**.
2. Open the `.pkt` file included in this repository.
3. **Test Inter-VLAN Routing:** Open a Front Office PC and ping the Reservation Server (`192.168.240.10`).
4. **Test ACL Security:** Open a Guest Wi-Fi Laptop and attempt to ping the Reservation Server (`192.168.240.10`). You will receive a `Destination host unreachable` message, proving the ACL successfully dropped the unauthorized packet.
5. **Test Web Services:** Open any PC or Laptop, navigate to the Web Browser, and type `www.hotel.com` to view the custom hotel portal.
6. **Test NAT:** Open a Management PC and ping `8.8.8.8`. Run `show ip nat translations` on the Core Router to see the active PAT translation.

## 👥 Team Members - Group 5
* **[Bandar Qaid Ahmed Abdulrab]** - [244110601013]
* **[Fauzan Burhan Panuntun]** - [244110601021]
* **[Setia Sirajan Munawar]** - [244110601047]
* **[Sinta Nuria]** - [244110601048]
* **[Tri Isnani Setyaningsih]** - [244110601050]

*Academic Year 2025/2026 - Computer Networks Practicum*

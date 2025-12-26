# 🏨 Secure Multi-Floor Hotel Network Infrastructure
> **A robust, scalable, and highly secure network design for modern hospitality management.**
---

## 📑 Project Overview
This project presents a comprehensive network architecture for a **Secure Hotel System**, designed using **Cisco Packet Tracer**. The network spans **3 floors** and integrates **7 distinct departments** using advanced switching and routing techniques to ensure maximum security and efficiency.

### 🏢 Building Hierarchy
* **Floor 1 (Service Hub):** Reception, Store, and Logistics.
* **Floor 2 (Operations):** Finance, HR, and Sales.
* **Floor 3 (Executive & IT):** Admin and IT Infrastructure.

---

## 🛡️ Security Implementation (The Core)
The primary focus of this project is **Zero Trust Principles** and **Data Isolation**.

* **Network Segmentation (VLANs):** Logical isolation of departments to prevent unauthorized lateral movement.
* **Port Security:** Implemented on all access switches to prevent "MAC Flooding" and unauthorized hardware connections.
* **Access Control Lists (ACLs):** Fine-grained traffic filtering to protect sensitive areas like the **Finance** and **Admin** networks.
* **Secure Management:** All remote configurations are handled via **SSH (v2)** with encrypted passwords.

---

## ⚙️ Technical Architecture & Protocols

| Category | Protocols / Technologies |
| :--- | :--- |
| **Routing** | OSPF (Dynamic), Inter-VLAN Routing (Router-on-a-Stick) |
| **Switching** | VLANs, VTP, IEEE 802.1Q (Trunking), STP |
| **IP Management** | DHCP (Dynamic IP Allocation), IPv4 Subnetting |
| **Security** | Standard & Extended ACLs, Port Security (Sticky MAC) |

---

## 🚀 Key Features
- [x] **High Availability:** Dynamic routing with OSPF ensures path redundancy.
- [x] **Scalability:** The design allows adding more floors or departments with minimal reconfiguration.
- [x] **Automation:** DHCP services automate IP management for guest and staff devices.
- [x] **Monitoring:** Ready for SNMP and Syslog integration.

---

## 🛠️ Configuration Snippets
> Check the `/configurations` folder for full scripts.

### OSPF Routing Example:
```bash
router ospf 1
 router-id 1.1.1.1
 network 192.168.0.0 0.0.255.255 area 0
 log-adjacency-changes

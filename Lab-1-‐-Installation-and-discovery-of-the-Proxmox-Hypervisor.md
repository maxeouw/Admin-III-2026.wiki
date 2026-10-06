# Network Administration – Lab 1
 
### Installation and Discovery of the Proxmox Hypervisor
 
**Students:** VERGAUWEN Sean, Gay Edward
 
---
 
## 1. Introduction
 
This first lab consists of discovering and installing **Proxmox VE**, an open-source hypervisor based on **KVM** and **Debian**, allowing the management of virtual machines and virtual networks.
This practical exercise serves as the foundation for gradually building a complete infrastructure including a **pfSense firewall**, two **hypervisors interconnected via SAN**, and several virtual machines (domain controller, Windows client, etc.).
 
---
 
## 2. Current Infrastructure
 
### Network View
 
<!-- Add your own topology screenshot here, e.g.:
<img width="904" height="632" alt="image" src="LINK_TO_YOUR_IMAGE" />
-->
 
Legend:
 
`fwnu0001`: first firewall, protects the Internet connection from the internal network
`hyp-01`: physical host containing the entire virtualized infrastructure
`stuWan`: intermediate WAN network used for secure communication through the firewall
`fwns1801`: secondary firewall securing the network segment for virtual machines and management
`stuVmNet`: network segment dedicated to virtual machines
`stuMgm`: management network used for administrative operations
`jmps0001`: jump server providing secure remote administration of the infrastructure
`hyps1801`: hypervisor hosting virtual machines
`VM`: virtual machines deployed on the hypervisor and connected to the `stuVmNet` network
 
### Addressing Plan
 
| Interface / VM      | Role            | IP Address        | VLAN / Network | Gateway        | DNS            |
| -------------------- | --------------- | ------------------ | --------------- | --------------- | --------------- |
| pfSense WAN           | Internet access | 172.31.90.18/24    | stuWan           | 172.31.90.254   | 172.31.90.254   |
| pfSense LAN (MGM)     | Management      | 172.31.80.218/24   | stuMgm           | -                | -                |
| pfSense OPT1 (VMNet)  | VM network       | 10.18.0.254/24      | VLAN 180         | -                | -                |
| Proxmox VE             | Hypervisor       | 172.31.80.18/24     | stuMgm           | 172.31.80.254   | 172.31.80.254   |
| VLAN 180                | VM subnet        | 10.18.0.0/24        | VLAN 180         | 10.18.0.254     | 8.8.8.8          |
 
---
 
## 3. Installation and Configuration
 
### Step 1 – Download pfSense
 
1. Go to [https://hyp-01.lab.ephec-ti.be/](https://hyp-01.lab.ephec-ti.be) using:
   - **Username:** `stu18`
   - **Password:** `Test1234!` (changed on first login)
2. Start the VM `fwns1801`.
3. Identify MAC addresses to match interfaces (`stuWan`, `stuMgm`, `stuVmNet`).
4. Download and install **pfSense CE** with the following configuration:
   - **WAN →** interface linked to `stuWan`: `172.31.90.18/24`
   - **LAN →** interface linked to `stuMgm`: `172.31.80.218/24`
   - **OPT1 →** interface linked to `stuVmNet`
   - **Gateway and DNS:** `172.31.90.254`
5. Once installation is complete:
   - Rename LAN → MGM and OPT1 → VMNet
   - Disable DHCP on all interfaces

<img width="756" height="399" alt="image" src="https://github.com/user-attachments/assets/89d9777f-955e-4908-802a-249b59de95a2" />

---
 
### Step 2 – Network Configuration and VLAN Setup on pfSense
 
1. Create a new **VLAN interface**:
   - **Tag:** `180`
   - **Parent interface:** `VMNet`
2. Enable the corresponding interface (OPT2):
   - **IP address:** `10.18.0.254/24`
3. Under **Firewall → Rules**, add an allow any/any rule on the VLAN interface.
4. Under **Services → DHCP Server**, enable DHCP on OPT2:
   - **Range:** `10.18.0.50 → 10.18.0.100`
5. Verify connectivity:
   - Ping `www.google.com` from Proxmox (internet connectivity)
   - Access the pfSense GUI from the Jump Server via `172.31.80.218`
<!-- Add a screenshot of the pfSense GUI / rules here -->

<img width="740" height="437" alt="image" src="https://github.com/user-attachments/assets/2f67599d-8cc8-4d73-9f8b-0407cd3a2d95" />
 
---
 
### Step 3 – Installing Proxmox VE
 
1. From the portal, start the VM `hyps1801`.
<!-- Add a screenshot of the VM boot/installer here -->
 
2. Install Proxmox VE with the graphical installer:
   - **Disk:** 8 GB
   - **IP address:** `172.31.80.18/24`
   - **Gateway/DNS:** `172.31.80.254`
   - **FQDN:** `hyps1801.lab.ephec-ti.be`
3. Connect to the Proxmox GUI:
   `https://172.31.80.18:8006`

<img width="745" height="408" alt="image" src="https://github.com/user-attachments/assets/e700d4ad-105d-4337-b5b8-140973122960" />

---
 
### Step 4 – Network Configuration in Proxmox
 
1. Create a **Linux Bridge** named `vmnets`:
   - No IP address
   - VLAN aware: enabled
   - Linked interface: `stuVmNet`
2. Apply the changes.
3. Create a ZFS volume in RAID 1 (mirror) using the two available disks.
4. Download a Debian NetInstall ISO:
   [https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso)
<!-- Add a screenshot of the ZFS / bridge configuration here -->
 
---
 
### Step 5 – VLAN Connectivity Verification
 
1. Create a VLAN interface in Proxmox:
   - **Name:** `vmnets.180`
   - **IP address:** `10.18.0.253/24`
2. Test connectivity:
   - `ping 10.18.0.254` (pfSense OPT2)
   - If successful → VLAN operational.
<!-- Add ping screenshots here -->
 
---
 
### Step 6 – Deploying a Debian VM
 
1. Create a new virtual machine:
   - **ISO:** Debian NetInstall (downloaded previously)
   - **Disk:** 8 GB, VirtIO type
   - **Network:** `vmnets`, VLAN tag = `180`
2. Install Debian normally.
3. Verify:
   - Internet access works (`ping 8.8.8.8`)
---
 
## 4. Final Validation
 
- pfSense installed and configured (3 functional interfaces)
- VLAN 180 operational
- Proxmox VE accessible through GUI
- First Debian VM deployed and connected to the Internet
<!-- Add a final screenshot of the deployed VM / Proxmox GUI here -->
# Lab 2 – Clustering & SAN
 
## Introduction
 
In this lab, you build a **Proxmox cluster** from two hypervisors and connect it to a **SAN** (shared storage over iSCSI), then validate it by migrating a VM between nodes.
 
**Key concepts**
 
- **Cluster**: several hypervisors working as a single entity. Benefits: load balancing, high availability, scalability, centralized management (with Proxmox, no dedicated management tool is needed, unlike VMware).
- **Shared storage**: in a cluster, virtual disks should be reachable by all hypervisors so they don't need to be moved when a VM runs on another node.
- **Storage types**:
  - **DAS** (Direct-Attached Storage): physical disks inside the server or in a dedicated enclosure connected directly (SAS, etc.), with or without a hardware RAID controller.
  - **NAS** (Network-Attached Storage): high-level storage shared over the network (NFS, CIFS…).
  - **SAN** (Storage Area Network): a dedicated network giving servers *low-level* (block) access to storage, as if the disks were local. Uses **Fibre Channel** (lossless, high throughput, low latency) or **iSCSI** (runs over TCP/IP, easier for small networks). Disks are exposed on the network as **LUNs**.
- **ZFS vs LVM** (Proxmox storage technologies):
  - **ZFS**: file system + volume manager; RAID across disks, error correction, snapshots, deduplication, compression.
  - **LVM**: flexible Linux partition management; simpler and lighter than ZFS, but with fewer features (native snapshots only).
---
 
## Prerequisites
 
### 1. Two Debian VMs
 
Create a second Debian VM (in addition to the one from the previous lab). It will be used for validation.
 
<img width="1152" height="620" alt="image" src="https://github.com/user-attachments/assets/dedb11ca-9bac-4e92-b636-01b4cb92bdf8" /> 
### 2. Install a second Proxmox
 
Install Proxmox on the new machine as in the previous lab.
 
- IP address: add **100** to the last octet of the first hypervisor's IP (`172.80.30.18` → `172.80.30.118`).
- Put the IP on the interface attached to the **`mgmt`** bridge (not `lan`).
 
<img width="1099" height="621" alt="image" src="https://github.com/user-attachments/assets/1da68761-f535-4c3e-b185-0c5d19835521" /> 

<img width="1098" height="616" alt="image" src="https://github.com/user-attachments/assets/ecf6a664-c1b9-4b7a-9d12-0e2dca49029d" />

<img width="1097" height="614" alt="image" src="https://github.com/user-attachments/assets/dcea28e5-1958-45cf-8a05-4a3424d618f7" />

### 3. Proxmox repositories

---
 
## Instructions
 
### Network preparation
 
#### 4. Interface table (per hypervisor)

| Hypervisor | MAC address | Linux name | Linux bridge |
|------------|-------------|------------|--------------|
| hyp 1      |             |            |              |
| hyp 2      |             |            |              |
 
#### 5. Create the three new Linux bridges (on each Proxmox)
 
| Bridge      | IP (hyp 1)        | IP (hyp 2)         | Physical interface / network | Other settings    |
|-------------|-------------------|--------------------|------------------------------|-------------------|
| `san`       | `10.250.0.18`     | `10.250.0.118`     | `stuSan`                     | **MTU 9000**      |
| `migration` | `10.250.1.18`     | `10.250.1.118`     | `stuMig`                     | –                 |
| `vmNet`     | *none*            | *none*             | `stuVmNet`                   | **VLAN aware**    |

**On hypervisor 1:**

**Bridge `san`**
 
<img width="1100" height="618" alt="image" src="https://github.com/user-attachments/assets/e4139ceb-2d1d-49aa-8dca-76e56f83511a" /> 
 
**Bridge `migration`**
 
<img width="1098" height="621" alt="image" src="https://github.com/user-attachments/assets/284d1690-61ea-4609-ba49-add42f5b7bf9" /> 
 
**Bridge `vmNet`**
 
<img width="1101" height="616" alt="image" src="https://github.com/user-attachments/assets/731db23a-3341-4ccb-8788-f842901ea848" />

**On hypervisor 2:**

<img width="1099" height="618" alt="image" src="https://github.com/user-attachments/assets/d3d4671c-6765-40b0-a911-4406cbd44dac" />
 
---
 
### Creation of the cluster
 
> ⚠️ Proxmox does not allow modifying or deleting a cluster after creation. If you make a mistake, you must reinstall the hypervisors and redo all the labs.
 
#### 6. Create the cluster (on the first hypervisor, the one that already has VMs)
 
`Datacenter > Cluster > Create Cluster`
 
- Name: **`cluster-18`**
- Cluster network: bridge **`migration`**

<img width="1099" height="618" alt="image" src="https://github.com/user-attachments/assets/3372d14d-8617-43ad-b3e2-d20084e5fc70" />

#### 7. Retrieve the join information
 
`Datacenter > Cluster > Join Information`
  
#### 8. Join the cluster from the second hypervisor
 
`Datacenter > Cluster > Join Cluster`
 
#### 9. Use the migration network for migrations
 
`Datacenter > Options > Migration Settings`
 
<img width="1098" height="620" alt="image" src="https://github.com/user-attachments/assets/622fc0c9-a708-428b-8eb5-db1bc487bb22" /> 
---
 
### Configuring the SAN
 
#### 10. Add the iSCSI storage
 
`Datacenter > Storage > Add > iSCSI`
 
<img width="1100" height="618" alt="image" src="https://github.com/user-attachments/assets/b66bf937-ae5e-494d-a368-ac1ebcde2c24" />
 
#### 11. Add the LVM storage
 
`Datacenter > Storage > Add > LVM`
 
- Base storage: your **iSCSI disk**
- Base volume: the one with **your group number**
- **Shared**: enabled
- Nodes: **All (No restrictions)**

<img width="1099" height="619" alt="image" src="https://github.com/user-attachments/assets/c37f47b2-f8b6-4233-bc37-fa7bd605219c" />
---
 
## Validation
 
You now have a working Proxmox cluster.
 
#### 12. Migrate one VM to the new hypervisor
 
Right-click the VM > **Migrate** > choose the other node.
⚠️ Choose the **new LVM** as the destination storage.
 
<img width="1101" height="618" alt="image" src="https://github.com/user-attachments/assets/89cb6be8-6fb0-460b-97b4-ffd5dbd5d233" />
 
#### 13. Check connectivity (after migration)
 
Ping again between the two VMs, now on different hypervisors.
 
<img width="956" height="516.5" alt="image" src="https://github.com/user-attachments/assets/a2bd0632-34fd-4c56-92c8-06c8f742edea" />

# Lab 3 – Active Directory
 
## Introduction
 
In this lab, you deploy two **Windows Server 2025** VMs on the Proxmox cluster (a **Domain Controller** and a **client workstation**), build an **Active Directory** domain (`g18.lab`), manage it with the ADUC console, then enforce a unified configuration with **GPOs**.
 
**Key concepts**
 
- **Active Directory (AD)**: Microsoft's directory service. A centralized database of users, groups and machines that handles authentication and authorization for the whole domain.
- **Domain Controller (DC)**: the server that hosts the AD database and answers authentication requests. AD relies on **DNS** to locate DCs, so the DC is also the DNS server of the domain.
- **OU (Organizational Unit)**: a hierarchical "directory" of objects (an OU can contain objects or other OUs). Unlike the default containers (`Builtin`, `Users`, `Computers`…), OUs can be nested and can have GPOs linked to them.
- **GPO (Group Policy Object)**: a set of settings applied automatically to the users and computers of a site, a domain or an OU.
**Our environment**
 
| Item            | Value                                                                  |
|-----------------|------------------------------------------------------------------------|
| Domain          | `g18.lab` (NetBIOS name `G18`)                                         |
| Server (DC)     | VM `DC01` (ID 100), hostname `dcs1801`, `10.18.0.10/24`, VLAN **180**, gateway `10.18.0.254` |
| Client          | VM `CLI18` (ID 101), `10.18.1.10/24`, VLAN **181**, gateway `10.18.1.254` |
| ISO storage     | `iso18` (Directory, local to each hypervisor, content **ISO image**)    |
 
---
 
## Prerequisites
 
### 1. Storage modification
 
The lab needs space for large ISOs. We free the local disks used by ZFS in the previous lab, then create a Directory storage. Do it on **each hypervisor** (`hyps1801` and `hyps1802`) unless stated otherwise.
 
#### Empty and remove the ZFS storage
 
1. Check that nothing is left on it: `ZFS (hyps18xx) > VM Disks / CT Volumes` must be empty.
2. `Node > Disks > ZFS` > select the pool > `More > Destroy`. Tick **Cleanup storage configuration** and **Cleanup disks** (this removes both the pool and the storage entry).
3. `Node > Disks` > select `/dev/vdb` > **Wipe Disk**, then do the same for `/dev/vdc`.
After a **Reload**, both disks must show no partition and the usage **No**.


#### Create a Directory on the hypervisor
 
`Node > Disks > Directory > Create: Directory`
 
| Field        | Value                                                      |
|--------------|------------------------------------------------------------|
| Disk         | `/dev/vdb`                                                 |
| Filesystem   | `ext4`                                                     |
| Name         | `iso18` (the **same name on both nodes**)                  |
| Add Storage  | **unchecked** (we add it ourselves at the Datacenter level) |
 
The disk is mounted in `/mnt/pve/iso18`.
 
> Check in `Disks > Directory` that `/mnt/pve/iso18` is mounted on `/dev/vdb1`. Otherwise the ISOs would be written on the system disk, which is only 8 GB.

<!-- screenshot 1 -->
<img width="1101" height="616" alt="image" src="https://github.com/user-attachments/assets/98bcf874-7568-4137-80d3-b83f8b9ab6ee" />

#### Add the storage at the Datacenter level
 
`Datacenter > Storage > Add > Directory`
 
| Field      | Value                                              |
|------------|----------------------------------------------------|
| ID         | `iso18`                                            |
| Directory  | `/mnt/pve/iso18`                                   |
| Content    | **ISO image** (mandatory, see the lab footnote)    |
| Nodes      | `hyps1801` and `hyps1802`                          |
| Shared     | **unchecked** (each node has its own disk)         |
 
<!-- screenshot 3 -->
<img width="1099" height="617" alt="image" src="https://github.com/user-attachments/assets/283f6c67-f8ee-4ba6-8a98-ef39580c484e" />

> Because the storage is not shared, an ISO downloaded on `hyps1801` is **not** visible on `hyps1802`. We created both VMs on `hyps1801`. Also, `iso18` is only 17 GB: never put VM disks on it.
 
---
 
### 2. Two separate subnets
 
The server and the client must be in **different subnets**, routed by pfSense. Our supernet is `10.18.0.0/16` (format `10.GID.x.0`).
 
| VM      | VLAN | Subnet         | IP (static)  | Gateway       | DNS                                         |
|---------|------|----------------|--------------|---------------|---------------------------------------------|
| `DC01`  | 180 (already existing) | `10.18.0.0/24` | `10.18.0.10` | `10.18.0.254` | `8.8.8.8` at first, then `127.0.0.1` after the promotion |
| `CLI18` | 181 (new)              | `10.18.1.0/24` | `10.18.1.10` | `10.18.1.254` | `10.18.0.10` (the DC)                        |
 
`.10` is outside the pfSense DHCP pool (`.50` to `.100`), so there is no conflict.
 
**On pfSense: create the VLAN 181** (same procedure as in Lab 1)
 
1. `Interfaces > Assignments > VLANs > Add`: Parent **VMNet (OPT1)**, VLAN Tag **181**, Description `AD_CLIENTS`.
2. `Interfaces > Assignments`: add the new interface (`OPT3`), then open it:
   - **Enable**, rename it `CLIENTS`
   - IPv4: **Static**, `10.18.1.254/24`
3. `Firewall > Rules > CLIENTS`: add an **allow any/any** rule (a new interface blocks everything by default).
**On Proxmox:** in the `Network Device` of each VM, use bridge **`vmNet`** (VLAN aware) with VLAN Tag **180** for `DC01` and **181** for `CLI18`. Leave **Firewall** unchecked.
 
---
 
### 3. Windows Server 2025 VMs
 
#### Download the ISOs
 
`iso18 (hyps1801) > ISO Images > Download from URL` > **Query URL** > **Download**
 
- Windows Server 2025 (evaluation), link given in the lab PDF ("ISO available here"): `https://go.microsoft.com/fwlink/?linkid=2293312&clcid=0x409&culture=en-us&country=us`. Set the file name to `WS2025.iso`.
- VirtIO drivers: `https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso`
<!-- screenshot 4 -->
<img width="1099" height="620" alt="image" src="https://github.com/user-attachments/assets/81cd2124-619e-465b-bf62-95cf1f81b268" />
> The same can be done from the Shell of the hypervisor: `wget -O /mnt/pve/iso18/template/iso/WS2025.iso "<url>"`. Check that the Windows ISO is several GB; if it is much smaller, the download is incomplete.
 
#### Create the two VMs
 
`Create VM` (once for `DC01`, once for `CLI18`, on `hyps1801`)
 
| Tab      | Setting                                                                                                      |
|----------|--------------------------------------------------------------------------------------------------------------|
| General  | Node `hyps1801`, Name `DC01` / `CLI18`                                                                       |
| OS       | ISO `WS2025.iso`, Type **Microsoft Windows**, version **11/2022/2025**, tick **Add additional drive for VirtIO drivers** and choose `virtio-win.iso` |
| System   | Machine **q35**, BIOS **OVMF (UEFI)**, EFI Storage `LVM18`, SCSI Controller **VirtIO SCSI single**, tick **Qemu Agent** |
| Disks    | Bus **SCSI**, Storage **`LVM18`** (not `iso18`), size **50 GB** maximum (lab requirement), tick **Discard** |
| CPU      | 2 cores                                                                                                      |
| Memory   | 4096 MB                                                                                                      |
| Network  | Bridge **`vmNet`**, VLAN Tag **180** (`DC01`) or **181** (`CLI18`), Model **VirtIO**, Firewall unchecked      |
 
> Do not leave `migration` as the bridge: it is the cluster network, the VM would have no access to pfSense nor Internet.
 
<!-- screenshot 5 -->
<img width="1098" height="620" alt="image" src="https://github.com/user-attachments/assets/1edcbe1a-9ccd-4b49-bf92-9d1637afa9b4" />
<!-- screenshot 6 -->
<img width="1103" height="618" alt="image" src="https://github.com/user-attachments/assets/7401958c-8f74-494c-89dc-1b197c043269" />
<!-- screenshot 7 -->
<img width="1099" height="619" alt="image" src="https://github.com/user-attachments/assets/63723fa9-71ab-494e-8964-8c95c3e952fe" />
<!-- screenshot 8 -->
<img width="1098" height="618" alt="image" src="https://github.com/user-attachments/assets/cf0b4c4f-1ce7-41c1-baf4-c565543092b2" />

#### Install Windows (on both VMs)
 
1. Start the VM, open the **Console** and press a key on "Press any key to boot from CD or DVD".
2. Choose **Windows Server 2025 Standard (Desktop Experience)** (without *Desktop Experience* there is no GUI), then **Custom install**.
3. No disk is listed: this is normal, the VirtIO SCSI driver is missing. Click **Load driver > Browse**, select the VirtIO CD, folder `vioscsi\2k25\amd64`, then **Next**. The 50 GB disk appears: select it.

<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/d1c64d64-6768-43dd-ab2e-2a86e15ad0ee" />

4. At the end, set the **Administrator** password. In the noVNC console, use the **Ctrl+Alt+Del** button on the left to log in.
5. Open the VirtIO CD and run **`virtio-win-guest-tools.exe`** (network driver, QEMU agent…). Without it the VM has no network.
6. Put the disk first in the boot order, otherwise the VM reboots on the CD. In the Shell of `hyps1801`:
```bash
qm set 100 --boot order='scsi0;ide2'
qm set 101 --boot order='scsi0;ide2'
```

> **The VM does not react to the keyboard at "Press any key".** The console goes through Guacamole and noVNC, so the key press is lost. Send the keys from the hypervisor Shell instead: `qm set 100 --boot order='ide2;scsi0'` then `qm reset 100; for i in $(seq 1 40); do sleep 0.5; qm sendkey 100 ret; done` (use `101` for the client).
 
> **Windows freezes on the boot circle with the CPU flat at 100 %.** Force the restart with `qm stop 101 --skiplock` then `qm start 101`. If it freezes again, change the CPU type from `host` to **`x86-64-v2-AES`** (`Hardware > Processors > Type`): we are already in nested virtualization and Windows Server 2025 tries to start its own virtualization-based security on top of it.
 
---
 
## Instructions
 
### Domain configuration
 
On the first Windows machine (`DC01`), which becomes the Domain Controller.
 
#### 4. Basic server configuration
 
`Server Manager > Local Server`
 
| Setting         | Value                                                                                         |
|-----------------|-----------------------------------------------------------------------------------------------|
| Ethernet (IPv4) | IP `10.18.0.10`, mask `255.255.255.0`, gateway `10.18.0.254`, DNS `8.8.8.8` (temporary)       |
| Time zone       | **(UTC+01:00) Brussels**                                                                      |
| Computer name   | `dcs1801` (same convention as `hyps1801`), then accept the restart                            |
 
The network settings are also reachable with `Win + R` > `ncpa.cpl` (the last letter is a lowercase **L**).
 
> Do the renaming **before** the promotion. In our case the server was promoted first and kept the name `WIN-K32PUB5TG8M`; a DC can be renamed afterwards with `netdom`:
> ```powershell
> netdom computername WIN-K32PUB5TG8M /add:dcs1801.g18.lab
> netdom computername WIN-K32PUB5TG8M /makeprimary:dcs1801.g18.lab
> Restart-Computer
> # after the restart
> netdom computername dcs1801.g18.lab /remove:WIN-K32PUB5TG8M.g18.lab
> ```

<img width="1004" height="615" alt="image" src="https://github.com/user-attachments/assets/1ef5036e-7685-45eb-866b-f1a6f92e9482" />

#### 5. Install the roles
 
`Server Manager > Manage > Add Roles and Features` > **Role-based installation** > select the server, then tick:
 
- **Active Directory Domain Services**
- **DNS Server**
- **DHCP Server**
- **File and Storage Services > File Server** (often already ticked)
Accept the additional features proposed by the wizard, then **Install**.

<img width="956" height="587" alt="image" src="https://github.com/user-attachments/assets/af1de542-963f-4b87-81ea-c3f688691c78" />
 
#### 6. Promote the server to Domain Controller
 
`Server Manager > yellow flag > Promote this server to a domain controller`
 
- **Add a new forest**, root domain name: **`g18.lab`** (`.lab` TLD)
- Set a **DSRM password** and keep it
- Click **Next** until the end. The server restarts by itself.
Log in afterwards with `G18\Administrator`.

<img width="968" height="584" alt="image" src="https://github.com/user-attachments/assets/213e30f6-ad06-4c9d-970a-32fcddfd6e5b" />
 
#### 7. Check the installation
 
In a command prompt:
 
```
dcdiag
dcdiag /test:DNS
```
 
`dcdiag /test:DNS` passes, and the Connectivity, VerifyReferences, LocatorCheck and Intersite tests are OK.
 
> The `SystemLog` test may fail right after the promotion. It reports Group Policy errors logged at startup, before the AD services were ready, which is normal on a brand-new DC. Run `dcdiag` again after the next restart.

<img width="997" height="532" alt="image" src="https://github.com/user-attachments/assets/c896e342-7c3c-4599-9195-4948dfef6fe9" />

<img width="640" height="530" alt="image" src="https://github.com/user-attachments/assets/39f48229-a19a-4fca-bd15-1a4e2a92fbc5" />

> The Computer name was changed here

#### 8. DNS and DHCP consoles
 
**DNS**
 
- The DC is now its own DNS server: in `ncpa.cpl > IPv4`, the preferred DNS must be `127.0.0.1` (or `10.18.0.10`), not `8.8.8.8` anymore. Check with `Get-DnsClientServerAddress -AddressFamily IPv4`.
- So that the domain can still resolve Internet names, add a **forwarder**: `Tools > DNS > right-click the server > Properties > Forwarders > Edit` > `8.8.8.8`. Or in PowerShell: `Add-DnsServerForwarder -IPAddress 8.8.8.8`.
- Test with `nslookup google.com` and `nslookup g18.lab`.
**DHCP**
 
The lab only requires the role to be installed. To finish its configuration, click the yellow flag > **Complete DHCP configuration > Commit** (this authorizes the server in AD).
 
> We kept **static IPs** for both VMs. To really serve the client subnet (`10.18.1.0/24`) from this DHCP server, we would need a DHCP Relay on the pfSense interface `CLIENTS` pointing to `10.18.0.10`, and disable the pfSense DHCP server on the same VLAN to avoid two DHCP servers.
 
---
 
### Managing AD with the ADUC console
 
`Server Manager > Tools > Active Directory Users and Computers`
 
#### 9. Create the Organizational Units
 
The domain root already contains default **containers** (`Builtin`, `Users`, `Computers`…). We create OUs instead because they are hierarchical.
 
> AD does not allow two sibling objects with the same name, even if one is a container and the other an OU (the case is ignored too). Creating `users` or `Computers` directly at the root of `g18.lab` is therefore refused. We first create a parent OU **`G18`** and put the three OUs inside it.
 
1. Right-click `g18.lab` > `New > Organizational Unit` > **`G18`**
2. Right-click `G18` > `New > Organizational Unit`, three times: **`users`**, **`Groups`**, **`Computers`**
```
g18.lab
├── Builtin, Computers, Users, ...   (default containers)
└── G18
    ├── users
    ├── Groups
    └── Computers
```

<img width="991" height="629" alt="image" src="https://github.com/user-attachments/assets/3659a614-3ccb-46db-87ce-5f027bb03a8a" />

#### 10. Create the user
 
`G18 > users` > right-click > `New > User`
 
- First name `Sean`, last name `Vergauwen`, user logon name **`svergauwen`**
- Choose a complex password, untick **User must change password at next logon**

<img width="933" height="582" alt="image" src="https://github.com/user-attachments/assets/b480e42d-f501-40b6-8bc2-f90ffdb27064" />

#### 11. Create the group
 
`G18 > Groups` > right-click > `New > Group`
 
- Group name **`students`**, scope **Global**, type **Security**
<img width="567" height="381" alt="image" src="https://github.com/user-attachments/assets/a6a06d8b-eb69-4196-bffb-251aa7677d62" />

#### 12. Add the user to the group
 
`G18 > users` > right-click the user > **Add to a group…** > `students` > **Check Names** > OK.

---
 
### Client workstation
 
On `CLI18`.
 
#### 13. Configure the DNS and join the domain
 
1. Install the VirtIO drivers (`virtio-win-guest-tools.exe`) and set the network: IP `10.18.1.10`, mask `255.255.255.0`, gateway `10.18.1.254`, **DNS `10.18.0.10`** (the AD server).
2. Check connectivity and name resolution:
```
ping 10.18.1.254
ping 10.18.0.10
nslookup g18.lab
```

<img width="1914" height="999" alt="image" src="https://github.com/user-attachments/assets/ada1e7b5-9262-44be-871c-6c692345e09b" />

3. `Settings > System > About > Domain or workgroup > Change` > **Domain** `g18.lab`. Authenticate with `G18\Administrator`, then restart.
> The ping to the DC only works if the ICMP echo is allowed in the Windows firewall of the DC: `Enable-NetFirewallRule -DisplayGroup "File and Printer Sharing"`.

<img width="974" height="616" alt="image" src="https://github.com/user-attachments/assets/338e33cb-e7c6-4899-8231-3d3fe01de70d" />

#### 14. Move the machine to the Computers OU
 
Back in ADUC on the server, press **F5**. `CLI18` is in the default container `Computers`: right-click it > **Move…** > `G18 > Computers`.

<img width="652" height="457" alt="image" src="https://github.com/user-attachments/assets/d89b6129-b658-4923-9d08-e9bb958c9f36" />
 
#### 15. Log in with the domain user
 
On the login screen, choose **Other user** and log in with **`G18\svergauwen`**.
 
---
 
### Domain management (GPO)
 
`Server Manager > Tools > Group Policy Management`
 
To create a GPO: right-click the location > **Create a GPO in this domain, and Link it here…**, name it, then right-click it > **Edit**.
 
| GPO                      | Linked to          | Purpose                                      |
|--------------------------|--------------------|----------------------------------------------|
| `Default Domain Policy`  | `g18.lab`          | Password complexity policy                   |
| `GPO_NTP`                | `g18.lab`          | NTP settings                                 |
| `GPO_RDP`                | `G18 > Computers`  | RDP access for the `students` group          |

#### 16. Password complexity
 
Password policies only work at the domain level, so we edit the **Default Domain Policy**.
 
`Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy`
 
- **Password must meet complexity requirements**: Enabled
- **Minimum password length**: 12
- **Maximum password age**: 90 days

<img width="688" height="493" alt="image" src="https://github.com/user-attachments/assets/e83b3f80-ad5f-497d-baf4-f37aa3786cde" />

#### 17. NTP
 
`GPO_NTP`, in `Computer Configuration > Policies > Administrative Templates > System > Windows Time Service > Time Providers`
 
- **Enable Windows NTP Client**: Enabled
- **Configure Windows NTP Client**: Enabled, `NtpServer` = `dcs1801.g18.lab,0x9`, `Type` = `NT5DS`

<img width="988" height="491" alt="image" src="https://github.com/user-attachments/assets/fb333329-9b52-47be-9fb1-2bcb09ab5f2c" />

> Optional (not required by the lab): to make the DC itself synchronize with an external source, run on the DC `w32tm /config /manualpeerlist:"be.pool.ntp.org,0x8" /syncfromflags:manual /reliable:yes /update`. As `GPO_NTP` is linked to the domain root, it also applies to the DC and may override this.
 
#### 18. RDP for the `students` group
 
**RDP** (Remote Desktop Protocol) is the Windows remote desktop. By default it is disabled and only administrators may use it. `GPO_RDP`, linked to `G18 > Computers`, does three things (all under `Computer Configuration`):
 
1. **Enable RDP**: `Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections` > **Allow users to connect remotely by using Remote Desktop Services**: Enabled.

<img width="983" height="483" alt="image" src="https://github.com/user-attachments/assets/032de6fe-d9cd-4752-b3c1-dce4386f9df7" />

2. **Open the firewall**: `Policies > Administrative Templates > Network > Network Connections > Windows Defender Firewall > Domain Profile` > **Windows Defender Firewall: Allow inbound Remote Desktop exceptions**: Enabled, with `*` in "Allow unsolicited incoming messages from".

<img width="984" height="481" alt="image" src="https://github.com/user-attachments/assets/6aba2e68-7d4b-4378-b71a-347ba6dc8ccc" />

3. **Allow the group**: `Preferences > Control Panel Settings > Local Users and Groups` > right-click > `New > Local Group`: Action **Update**, Group name **Remote Desktop Users (built-in)**, Members > **Add…** > `G18\students`.
> The GPO is only applied to machines located in `G18 > Computers`, so `CLI18` must have been moved there (step 14).

<img width="767" height="435" alt="image" src="https://github.com/user-attachments/assets/d9f241e7-ea7d-423b-9ad6-268abd775b7a" />
 
---
 
## Validation
 
#### 19. Check that the GPOs are applied
 
On `CLI18`, in an elevated PowerShell:
 
```powershell
gpupdate /force
gpresult /r
net localgroup "Remote Desktop Users"
w32tm /query /source
```
 
- `gpresult` lists `Default Domain Policy`, `GPO_NTP` and `GPO_RDP` under **Computer Settings > Applied Group Policy Objects**.
- `Remote Desktop Users` contains `G18\students`.
- `w32tm` returns the DC.
#### 20. Test the RDP connection
 
From `DC01`, run `mstsc`, connect to `10.18.1.10` with **`G18\svergauwen`**. Reaching the desktop of `CLI18` validates the GPO.
 
#### 21. Test the password policy
 
In ADUC, create a user with the password `abc`: it must be **refused**.
 
---
 
## Questions
 
**1. What does the acronym "FSMO" stand for in this course? Briefly explain the associated concept.**
 
**F**lexible **S**ingle **M**aster **O**peration. AD is *multi-master*: every DC can modify the directory. Some operations must nevertheless be handled by a **single** DC to avoid conflicts. There are 5 FSMO roles:
 
- **Forest-wide**: **Schema Master** (changes to the schema) and **Domain Naming Master** (adding or removing domains).
- **Domain-wide**: **RID Master** (hands out the blocks of RIDs used to create SIDs), **PDC Emulator** (password changes, account lockouts, time source of the domain) and **Infrastructure Master** (references to objects of other domains).
 
`netdom query fsmo` shows which DC holds them. In our lab, our single DC holds all five.
 
**2. What is a GPO? What is it for?**
 
A **Group Policy Object** is a set of configuration settings for computers and users. It is linked to a site, a domain or an OU and applied automatically to the objects they contain, in the order **Local, Site, Domain, OU**. It allows managing configuration and security in a centralized and uniform way (password policy, NTP, RDP, software, restrictions…).
 
**3. Security Group vs Distribution Group, and scopes of a Security Group**
 
- **Security group**: has a **SID**, so it can be given **permissions** (ACLs on files or shares) and rights. It can also be used as a mailing list.
- **Distribution group**: only used for **mailing lists** (e.g. Exchange). It has no security role, so no permission can be granted to it.
Scopes of a Security group:
 
| Scope            | Members                                         | Can grant access to                                                  |
|------------------|-------------------------------------------------|----------------------------------------------------------------------|
| **Domain Local** | from **any domain**                             | resources of **its own domain** only                                 |
| **Global**       | from **its own domain** only                    | resources of the **whole forest** and trusted domains                |
| **Universal**    | from **any domain of the forest**               | resources **anywhere in the forest** (stored in the Global Catalog)  |
 


<img width="765" height="591" alt="image" src="https://github.com/user-attachments/assets/18fc3a82-8d01-4006-87b5-17013302025e" />
<img width="1101" height="616" alt="image" src="https://github.com/user-attachments/assets/79e63bed-a156-4434-b4bb-dce59d77a56c" />
<img width="1099" height="617" alt="image" src="https://github.com/user-attachments/assets/283f6c67-f8ee-4ba6-8a98-ef39580c484e" />
<img width="1099" height="620" alt="image" src="https://github.com/user-attachments/assets/81cd2124-619e-465b-bf62-95cf1f81b268" />
<img width="1098" height="620" alt="image" src="https://github.com/user-attachments/assets/1edcbe1a-9ccd-4b49-bf92-9d1637afa9b4" />
<img width="1103" height="618" alt="image" src="https://github.com/user-attachments/assets/7401958c-8f74-494c-89dc-1b197c043269" />
<img width="1099" height="619" alt="image" src="https://github.com/user-attachments/assets/63723fa9-71ab-494e-8964-8c95c3e952fe" />
<img width="1098" height="618" alt="image" src="https://github.com/user-attachments/assets/cf0b4c4f-1ce7-41c1-baf4-c565543092b2" />
<img width="960" height="510" alt="image" src="https://github.com/user-attachments/assets/3ec5ceb5-cef6-4b17-96cd-38ac1aa94e0c" />
<img width="502" height="307.5" alt="image" src="https://github.com/user-attachments/assets/c0fec642-a4b9-4143-8dea-b9a3f169842f" />
<img width="478" height="293.5" alt="image" src="https://github.com/user-attachments/assets/308c161a-7c03-492c-a2e9-35bf8aa72daf" />
<img width="498.5" height="266" alt="image" src="https://github.com/user-attachments/assets/1bfadc2f-add5-47b1-a178-b1a431863bb7" />
<img width="320" height="265" alt="image" src="https://github.com/user-attachments/assets/eccc66d6-14da-437a-818e-eb9f4423b634" />
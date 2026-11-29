# Lab 4 – Active Directory: FSMO roles

**Students:** VERGAUWEN Sean, Gay Edward

---

## Introduction

This lab explores the **FSMO roles** (*Flexible Single Master Operations*) of Active Directory.
AD is a **multi-master** directory: every domain controller can write changes, which are then replicated to the others. A few operations, however, would create conflicts if several DCs performed them at the same time, so they are handled by **a single DC**, the role holder.

| Role | Scope | Responsibility |
|---|---|---|
| **Schema Master** | Forest | Only DC allowed to modify the AD schema |
| **Domain Naming Master** | Forest | Adds or removes domains in the forest |
| **RID Master** | Domain | Hands out pools of RIDs (used to build SIDs) to the DCs |
| **PDC Emulator** | Domain | Password changes, account lockouts, domain time source, default GPO target |
| **Infrastructure Master** | Domain | Updates references to objects from other domains (on non-GC DCs) |

For each role, we shut down its holder and observe what breaks. We then transfer two roles to another DC.

---

## 1. Prerequisites

### 1.1 Infrastructure for this lab

To observe the failure of a role, the role holder must be off while **another DC stays available**. We therefore built:

| Server | Role | Domain | IP | VLAN |
|---|---|---|---|---|
| `dcs1801` (DC01) | First DC, holds the 5 FSMO roles | g18.lab | 10.18.0.10/24 | 180 |
| `dcs1802` (DC02) | Second DC (former client CLI18) | g18.lab | 10.18.1.10/24 | 181 |
| `dcs1803` (DC03) | DC of a second domain | child.g18.lab | 10.18.0.11/24 | 180 |

All DCs are DNS servers and Global Catalogs.

### 1.2 Second domain controller (DC02)

The client from Lab 3 was reused and promoted:

1. Renamed to `dcs1802` (before promotion).
2. Installed the **Active Directory Domain Services** role (*Server Manager → Manage → Add Roles and Features*).
3. Promoted it: *Promote this server to a domain controller → Add a domain controller to an existing domain → g18.lab*, with DNS and Global Catalog, replicating from `dcs1801`.
4. Network card DNS: preferred `10.18.0.10`, alternate `127.0.0.1`. DNS forwarder `8.8.8.8` added (*DNS Manager → Properties → Forwarders*).

<!-- 📸 Screenshot 01: Active Directory Sites and Services → Default-First-Site-Name → Servers, showing DCS1801 and DCS1802 with their NTDS Settings connections -->

<!-- 📸 Screenshot 02: ADUC → g18.lab → Domain Controllers, showing DCS1801 and DCS1802 -->

### 1.3 Third server (DC03)

A new Windows Server 2025 VM (`dcs1803`, 32 GB disk, CPU type `x86-64-v2-AES`, VLAN 180) was installed, left in a **workgroup**, and given the AD DS role **without promoting it**. It is used to create the second domain (`child.g18.lab`).

DNS: preferred `10.18.1.10` (DC02), alternate `10.18.0.10` (DC01), so that it can still reach the forest when DC01 is off.

### 1.4 Initial FSMO role holders

<!-- 📸 Screenshot 03: `netdom query fsmo` on DC01, showing the 5 roles on dcs1801 -->

All five roles are held by `dcs1801`.

---

## 2. FSMO failure scenarios

For scenarios 2.1 to 2.4, **DC01 is shut down** (it holds every role). Tests are run from DC02, or from DC03 for the Domain Naming Master.

<!-- 📸 Screenshot 04: Proxmox tree showing DC01 stopped while DC02 and DC03 are running -->

### 2.1 Schema Master

**Scenario:** the DC that holds the Schema Master role is turned off.

**Steps (on DC02):**
1. *Server Manager → Tools → ADSI Edit → Connect to... → Select a well known Naming Context: **Schema***.
2. Right-click `CN=Schema,CN=Configuration,DC=g18,DC=lab` → *New → Object... → **attributeSchema***.
3. Values entered: cn `g18-TestAttribute`, attributeID `1.2.840.113556.1.8000.2554.18.1`, attributeSyntax `2.5.5.12`, oMSyntax `64`, isSingleValued `TRUE`, lDAPDisplayName `g18TestAttribute`.
4. *Finish*.

<!-- 📸 Screenshot 05: ADSI Edit connected to the Schema partition, with the New Object (attributeSchema) wizard -->

<!-- 📸 Screenshot 06: error message shown when clicking Finish -->

**What do we see?**
> TODO: paste the exact error message.

**Why can't schema changes be made?**
There is only **one writable copy of the schema in the whole forest**, held by the Schema Master. All other DCs have a read-only copy that they receive through replication. A DC that receives a schema change request must forward it to the Schema Master. Since the Schema Master is unreachable, the change is refused.
This avoids two DCs defining conflicting classes or attributes at the same time. A schema change affects the whole forest and cannot be undone.

### 2.2 Domain Naming Master

**Scenario:** the DC that holds the Domain Naming Master role is turned off.

**Steps:**
1. On DC02: *Tools → Active Directory Domains and Trusts*, right-click the root → *Operations Master...*
2. On DC03: *Promote this server to a domain controller → Add a new domain to an existing forest*, Child Domain, parent `g18.lab`, new domain name `child`, credentials `G18\Administrator`.

<!-- 📸 Screenshot 07: AD Domains and Trusts → Operations Master dialog, showing the Domain Naming Master as unavailable (ERROR) -->

<!-- 📸 Screenshot 08: DC03 promotion wizard, Prerequisites Check (or installation) failing -->

**What do we see?**
> TODO: describe what the Operations Master dialog shows and paste the error message from the promotion wizard.

The *Active Directory Domains and Trusts* console shows which DC holds the role, but it cannot create a domain. A domain is always created by **promoting a DC** with the *Add a new domain to an existing forest* option.

**Why does the creation of the new domain fail?**
Adding a domain creates a `crossRef` object in the `Partitions` container of the configuration partition. Only the Domain Naming Master is allowed to add or remove these objects. This guarantees that **two domains with the same name can never exist** in the forest. Without the role holder, no domain (or application partition) can be added or removed.

### 2.3 RID Master

**Scenario:** the DC that holds the RID Master role is turned off.

**Steps (on DC02):**
1. *ADUC → G18 → users → New → User*: `test01`.
2. `test02` to `test10` created with *right-click → Copy...*.
3. `dcdiag /test:RidManager /v` to show DC02's RID pool.

<!-- 📸 Screenshot 09: ADUC on DC02 showing test01 to test10 created -->

<!-- 📸 Screenshot 10: `dcdiag /test:RidManager /v` output, showing rIDAllocationPool of DC02 -->

**What do we see?**
> TODO: e.g. "The 10 users are created without any error."

**Why might new users fail to create?**
Every AD object has a SID made of the domain SID plus a unique **RID** (*Relative ID*). To avoid duplicates, the RID Master gives each DC a **pool of 500 RIDs** in advance. The DC uses this local pool for every new user, group or computer.
As long as the local pool is not exhausted, a DC can create objects even when the RID Master is down, which is why our 10 users were created. Once the pool is used up, the DC can no longer request a new one, and **object creation fails**. A large import, such as hundreds of accounts, would hit this limit.

### 2.4 PDC Emulator

**Scenario:** the DC that holds the PDC Emulator role is turned off.

**Steps:**
1. On DC02: *ADUC → right-click test01 → Reset Password...*
2. On DC02: open *Group Policy Management*.
3. Start DC01 again, then *Sites and Services → NTDS Settings → right-click the connections → Replicate Now*.
4. On DC01: *ADUC → View → Advanced Features → test01 → Properties → Attribute Editor → pwdLastSet*.

<!-- 📸 Screenshot 11: password reset confirmation on DC02 -->

<!-- 📸 Screenshot 12: Group Policy Management warning that the PDC Emulator is unavailable -->

<!-- 📸 Screenshot 13: pwdLastSet of test01 on DC01 after it came back (date = time of the change made on DC02) -->

**What do we see?**
> TODO: e.g. "The password reset works on DC02. GPMC warns that the PDC Emulator cannot be contacted. Once DC01 is back, the change is replicated and pwdLastSet matches."

**Why might password changes fail?**
- A password change made on any DC is normally **sent immediately to the PDC Emulator** (urgent replication). When another DC receives a wrong password, it checks with the PDC before rejecting the logon.
  Without the PDC, a user who has just changed their password may be **refused on a DC that has not replicated the change yet**.
- **Account lockouts** are also processed by the PDC Emulator.
- The PDC Emulator is the **time source of the domain**. Without it, clocks drift. Above 5 minutes of difference, **Kerberos authentication fails**.
- GPMC edits GPOs on the PDC Emulator by default, as the warning in screenshot 12 shows.

### 2.5 Creating the second domain

With DC01 back online, the promotion of DC03 as `child.g18.lab` is run again and succeeds. The forest now contains two domains.

<!-- 📸 Screenshot 14: AD Domains and Trusts showing g18.lab with child.g18.lab below it -->

### 2.6 Infrastructure Master

**Scenario:** the DC that holds the Infrastructure Master role of g18.lab is turned off.

**Preparation (DC01 on):**
1. On DC03: create the user `childuser` in `child.g18.lab`.
2. On DC02: create the group `cross_test` (scope **Domain local**, type Security) in *G18 → Groups*. In *Members*, use *Add → Locations → child.g18.lab* to add `childuser`.

<!-- 📸 Screenshot 15: Members tab of cross_test, showing CHILD\childuser -->

**Steps (DC01 off):**
1. On DC02: try to move a user from g18.lab to child.g18.lab (*ADUC → right-click → Move...*).
2. On DC03: move `childuser` to a new OU (`Moved`) in child.g18.lab. This changes its DN.
3. *Sites and Services → Replicate Now* between DC03 and DC02.
4. On DC02: *ADSI Edit → Default naming context → OU=G18 → OU=Groups → CN=cross_test → Properties → member*.

<!-- 📸 Screenshot 16: Move dialog in ADUC, only showing containers of g18.lab (no cross-domain move possible) -->

<!-- 📸 Screenshot 17: ADSI Edit, member attribute of cross_test after moving childuser -->

**What do we see?**
> TODO: e.g. "ADUC cannot move an object to another domain. Cross-domain moves require a tool such as ADMT. In ADSI Edit on DC02, the member attribute already shows the new DN of childuser."

**Why might references to moved objects not be updated correctly?**
When a group contains a member from another domain, a DC that is **not a Global Catalog** only stores a lightweight reference to that member, called a **phantom**: its DN, GUID and SID. The **Infrastructure Master** periodically compares these phantoms with the data of a Global Catalog and updates them when the object is renamed or moved.
If the Infrastructure Master is down, non-GC DCs keep **outdated DNs** for cross-domain members.
In our lab, **every DC is a Global Catalog**. A GC holds a partial copy of every domain, so it does not need phantoms, and the reference was up to date. This is why Microsoft states that the Infrastructure Master has nothing to do when all DCs are Global Catalogs.

---

## 3. Failover: transferring two roles to DC02

The **RID Master** and **PDC Emulator** roles were transferred from `dcs1801` to `dcs1802`. Both DCs were online, so this is a **transfer** and not a seizure.

**Steps (on DC02):**
1. *ADUC → right-click "Active Directory Users and Computers" → Change Domain Controller... → dcs1802.g18.lab*. The console must be connected to the **target** DC.
2. Right-click `g18.lab` → *Operations Masters...*
3. **RID** tab → *Change...* → *Yes* → confirmation that the role was transferred.
4. **PDC** tab → *Change...* → *Yes* → confirmation.
5. Check with `netdom query fsmo`.

<!-- 📸 Screenshot 18: Operations Masters dialog (RID tab) before the transfer, holder = dcs1801, target = dcs1802 -->

<!-- 📸 Screenshot 19: `netdom query fsmo` after the transfer: RID pool manager and PDC on dcs1802 -->

---

## 4. Procedure: transferring FSMO roles to another DC

This procedure is meant for any IT professional who needs to move one or more FSMO roles.

### 4.1 Before starting

- **Required rights:**
  - Domain Admins for RID, PDC and Infrastructure.
  - Enterprise Admins for Domain Naming.
  - Schema Admins for Schema.
- **Check the health of AD** on both DCs: `dcdiag` and `repadmin /replsummary`. There must be no replication errors.
- **Identify the current holders:** `netdom query fsmo`.

### 4.2 Transfer (the current holder is online)

| Role | Console | Path |
|---|---|---|
| RID Master, PDC Emulator, Infrastructure Master | Active Directory Users and Computers | Right-click the root → *Change Domain Controller* → target DC. Right-click the domain → *Operations Masters* → tab → *Change* |
| Domain Naming Master | Active Directory Domains and Trusts | Right-click the root → *Change Active Directory Domain Controller* → target DC. Right-click the root → *Operations Master* → *Change* |
| Schema Master | Active Directory Schema (run `regsvr32 schmmgmt.dll` once, then add the snap-in in `mmc`) | Right-click *Active Directory Schema* → *Change Active Directory Domain Controller* → target DC. Right-click → *Operations Master* → *Change* |

PowerShell equivalent:
```powershell
Move-ADDirectoryServerOperationMasterRole -Identity "<target DC>" -OperationMasterRole PDCEmulator, RIDMaster, InfrastructureMaster, DomainNamingMaster, SchemaMaster
```

### 4.3 Seizure (the current holder is permanently lost)

Only seize a role if the holder **will never come back**. Two DCs that both believe they hold the same role corrupt the directory.

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity "<target DC>" -OperationMasterRole <roles> -Force
```
Alternative: `ntdsutil` → `roles` → `connections` → `connect to server <target DC>` → `quit` → `seize <role>`.

After a seizure:
- **never reconnect the old DC** to the network; reinstall it;
- clean up its metadata: delete its computer object in *ADUC → Domain Controllers*, which triggers the metadata cleanup.

### 4.4 Verification

- `netdom query fsmo`: the roles are on the new DC.
- `dcdiag` and `repadmin /replsummary`: no errors.
- If the PDC Emulator moved, configure the time source on the new holder:
  ```
  w32tm /config /manualpeerlist:"be.pool.ntp.org,0x8" /syncfromflags:manual /reliable:yes /update
  ```

---

## 5. Questions

### 5.1 What are the impacts of each FSMO role crashing?

| Role | Impact | Urgency |
|---|---|---|
| **Schema Master** | No schema extension possible (e.g. installing Exchange, raising the forest level). No impact on daily use. | Low |
| **Domain Naming Master** | Domains and application partitions cannot be added or removed. Rare operation. | Low |
| **RID Master** | DCs keep creating objects with their local pool. Once a pool is exhausted, creating users, groups and computers fails on that DC. | Medium (depends on the creation rate) |
| **PDC Emulator** | Recent password changes not recognised on all DCs, lockouts not centralised, time drift leading to Kerberos failures, GPO editing disturbed. Users see it quickly. | **High** |
| **Infrastructure Master** | References to objects from other domains are not updated on non-GC DCs. No impact if all DCs are Global Catalogs. | Low |

### 5.2 Which strategies can minimise these impacts?

- **Redundancy:** at least **two DCs per domain**, on different hypervisors or hosts, so that the roles can be transferred or seized.
- **Every DC is a Global Catalog:** this removes the dependency on the Infrastructure Master.
- **Role placement:**
  - put the PDC Emulator on the most reliable and best-connected DC;
  - keep the PDC Emulator and the RID Master together;
  - keep the forest roles on a DC of the forest root domain.
- **Monitoring:** run `dcdiag` and `repadmin` regularly and watch the *Directory Service* event logs, for example from the monitoring machine of our infrastructure.
- **Backups:** regular **System State** backups of the DCs.
- **Documented procedure:** a tested procedure to transfer and seize roles (section 4), and a rule to **transfer the roles before any planned maintenance** of the holder.
- **Reliable time:** the PDC Emulator synchronises with an external NTP source, and every other machine follows the domain hierarchy.

---

## References

- [What is a domain controller – Malwarebytes / ThreatDown](https://www.threatdown.com/glossary/what-is-a-domain-controller/)
- [5 FSMO Roles in Active Directory – Varonis](https://www.varonis.com/blog/fsmo-roles)
- [Active Directory FSMO roles in Windows – Microsoft](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles)

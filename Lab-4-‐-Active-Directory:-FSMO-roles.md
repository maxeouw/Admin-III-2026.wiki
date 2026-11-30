# Lab 4 – Active Directory: FSMO

**Students:** VERGAUWEN Sean, Gay Edward

---

## Introduction

In this fourth lab, we learn more about Active Directory, and in particular about the **FSMO roles** (*Flexible Single Master Operations*).

Active Directory is **multi-master**: every domain controller can write changes, which are then replicated to the others. A few operations would cause conflicts if two DCs did them at the same time, so they are handled by **one single DC**, called the role holder.

| Role | Scope | What it does |
|---|---|---|
| Schema Master | Forest | Only DC allowed to modify the schema |
| Domain Naming Master | Forest | Adds or removes domains in the forest |
| RID Master | Domain | Gives each DC a pool of RIDs, used to build the SIDs of new objects |
| PDC Emulator | Domain | Password changes, account lockouts, time source of the domain |
| Infrastructure Master | Domain | Updates references to objects of other domains |

---

## 1. Laboratory

### Prerequisite

#### Reading

- [What is a domain controller – Malwarebytes](https://www.threatdown.com/glossary/what-is-a-domain-controller/)
- [5 FSMO Roles in Active Directory – Varonis](https://www.varonis.com/blog/fsmo-roles)
- [Active Directory FSMO roles in Windows – Microsoft](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles)

#### Second Domain Controller

| Server | Role | Domain | IP |
|---|---|---|---|
| `dcs1801` | First DC. Holds the 5 FSMO roles at the start of the lab | g18.lab | 10.18.0.10 |
| `dcs1802` | Second DC (our client from Lab 3, reused) | g18.lab | 10.18.1.10 |
| `dcs1803` | DC of the second domain | child.g18.lab | 10.18.0.11 |

**Second DC of g18.lab (`dcs1802`)**
1. Rename the client to `dcs1802`.
2. *Server Manager → Manage → Add Roles and Features* → **Active Directory Domain Services**.
3. Yellow flag → *Promote this server to a domain controller* → **Add a domain controller to an existing domain** → `g18.lab`, with DNS and Global Catalog.

**Second domain (`child.g18.lab`)**
A new VM, `dcs1803`, was installed with the AD DS role.
Creating the second domain is itself the Domain Naming Master test. The domain was therefore created after that test, with every DC online: *Promote → Add a new domain to an existing forest → Child Domain*, parent `g18.lab`, name `child`.

<img width="254" height="356" alt="image" src="https://github.com/user-attachments/assets/94edc276-fc9a-4f6f-aa5d-71f9bfcf0abf" />
<img width="643" height="449" alt="image" src="https://github.com/user-attachments/assets/e4c33e53-e9f9-456b-99ca-af043aa30c29" />
<!-- 📸 Screenshot 3: AD Domains and Trusts, with g18.lab and child.g18.lab -->
<!-- 📸 Screenshot 4: ADUC → right-click g18.lab → Operations Masters, showing dcs1801 as the role holder -->

---

### FSMO

In every scenario, the role holder is `dcs1801`, which is **shut down from Proxmox**. The actions are done from `dcs1802`, or from `dcs1803` where noted.

#### Schema Master

**Scenario:** the domain controller that holds the Schema Master role is turned off.

**Actions**
1. Shut down `dcs1801`.
2. On `dcs1802`: *Tools → ADSI Edit → Connect to... → Schema*.
3. Right-click `CN=Schema,CN=Configuration,DC=g18,DC=lab` → *New → Object → attributeSchema*.
4. Fill in the attribute: cn `g18-TestAttribute`, attributeID `1.2.840.113556.1.8000.2554.18.1`, attributeSyntax `2.5.5.12`, oMSyntax `64`, isSingleValued `TRUE`.
5. Click *Finish*.

<img width="729" height="370" alt="image" src="https://github.com/user-attachments/assets/300137b6-4d87-46e3-a76d-c125d31b93df" />

**What do you see?**
The creation fails with:

`Operation failed. Error code: 0x202b – A referral was returned from the server.`

`dcs1802` does not accept the change. It redirects the request to another server (*referral*): the Schema Master, which is off.

**Why can't schema changes be made?**
There is only **one writable copy of the schema in the forest**, held by the Schema Master. The other DCs only have a read-only copy. A schema change applies to the whole forest and cannot be undone, so only one DC is allowed to make it, to avoid conflicts. When the Schema Master is off, nobody can modify the schema.

---

#### Domain Naming Master

**Scenario:** the domain controller that holds the Domain Naming Master role is turned off.

**Actions**
1. Shut down `dcs1801`.
2. On `dcs1802`: *Tools → Active Directory Domains and Trusts* → right-click the root → *Operations Master*.
3. On `dcs1803`: *Promote this server to a domain controller → Add a new domain to an existing forest* → Child Domain, parent `g18.lab`, name `child`, credentials `G18\Administrator`.

<img width="1915" height="922" alt="image" src="https://github.com/user-attachments/assets/fcf2d98b-90c0-4ce4-aaea-8a6378389e1c" />

**What do you see?**
- With `dcs1801` off, the promotion wizard on `dcs1803` stops at the first page with:
  `Could not log onto the domain with the specified credential. Supply a valid credential and try again.`
- Once `dcs1801` was back on, the domain `child.g18.lab` could be created (screenshot 3).

**Why does the creation of the new domain fail?**
Adding a domain modifies the list of domains of the forest, stored in the configuration partition. Only the Domain Naming Master is allowed to add or remove a domain. This guarantees that two domains with the same name can never exist. Without it, no domain can be created. Note that the *Active Directory Domains and Trusts* console only shows the role holder. A domain is always created by promoting a new DC.

---

#### RID Master

**Scenario:** the domain controller that holds the RID Master role is turned off.

**Actions**
1. Shut down `dcs1801`.
2. On `dcs1802`: *ADUC → G18 → users → New → User* → `test01`.
3. *Right-click test01 → Copy...* to create `test02` to `test10`.

<img width="1910" height="818" alt="image" src="https://github.com/user-attachments/assets/a7fc5b53-0d5e-4cef-ae2c-7e19f9018128" />

**What do you see?**
The 10 users are created without any error, although the RID Master (`dcs1801`) is off.
`dcs1802` still had RIDs left in the block it had received from the RID Master, so it did not need to contact it.

**Why might new users fail to create?**
Every object (user, group, computer) gets a unique SID: the domain identifier plus a **RID** (*Relative ID*). To avoid two DCs giving the same RID, the RID Master hands out **blocks of 500 RIDs** to each DC in advance.
A DC can keep creating objects with its own block even when the RID Master is off. Once the block is used up, it cannot get a new one, and **creating objects fails**.

---

#### PDC Emulator

**Scenario:** the domain controller that holds the PDC Emulator role is turned off.

**Actions**
1. Shut down `dcs1801`.
2. On `dcs1802`: *ADUC → right-click test01 → Reset Password*.
3. On `dcs1802`: open *Tools → Group Policy Management*.
4. Turn `dcs1801` back on and wait a few minutes.
5. On `dcs1801`: *ADUC → View → Advanced Features → test01 → Properties → Attribute Editor → pwdLastSet*, to check that the change has arrived.

<img width="1922" height="845" alt="image" src="https://github.com/user-attachments/assets/cda1ff78-ccb1-4c19-95e3-f46790fdf6f8" />
<img width="1919" height="772" alt="image" src="https://github.com/user-attachments/assets/0bfad9b4-4fcb-4055-a0f5-628e068e0433" />

**What do you see?**
- The password reset of `test01` on `dcs1802` works (screenshot 9).
- When opening Group Policy Management, an error appears:
  `The specified domain controller could not be contacted. [...] The specified domain either does not exist or could not be contacted.`
  By default, this console connects to the PDC Emulator, which is off. We have to choose another DC to keep working.
- Once `dcs1801` is back on, the change has been replicated: on `dcs1801`, the `pwdLastSet` attribute of `test01` shows 29/11/2026 5:54:49 PM, the time of the reset made on `dcs1802` (screenshot 11).
  While the PDC was off, the change only existed on `dcs1802`. A user logging on through another DC during that time could have been refused with the new password.

**Why might password changes fail?**
- A password change is normally **sent immediately to the PDC Emulator**. When a DC receives a wrong password, it asks the PDC before refusing the logon.
  Without the PDC, a user who has just changed their password can be **refused on a DC that does not know the new password yet**.
- The PDC Emulator also handles **account lockouts**.
- It is the **time source** of the domain. Above 5 minutes of difference between machines, Kerberos authentication fails.

---

#### Infrastructure Master

**Scenario:** the domain controller that holds the Infrastructure Master role is turned off.

**Preparation (every DC on)**
1. On `dcs1803`: *ADUC → child.g18.lab → Users → New → User* → `childuser`.
2. On `dcs1802`: *ADUC → G18 → Groups → New → Group* → `cross_test`, scope **Domain local**.
3. *cross_test → Properties → Members → Add → Locations → child.g18.lab* → `childuser`.

**Actions**
1. Shut down `dcs1801`.
2. On `dcs1802`: *ADUC → right-click a user → Move...*, to try to move it to `child.g18.lab`.
3. On `dcs1803`: create an OU `Moved` and move `childuser` into it.
4. On `dcs1802`: *ADSI Edit → Default naming context → OU=G18 → OU=Groups → CN=cross_test → Properties → member*.

<!-- 📸 Screenshot 12: Members tab of cross_test with childuser -->
<img width="1911" height="763" alt="image" src="https://github.com/user-attachments/assets/64d8b75d-8348-4c2a-9c02-9fb1faee8758" />
<img width="1913" height="750" alt="image" src="https://github.com/user-attachments/assets/520c2a9c-4efe-4e0d-b7e7-9276f29ea094" />

**What do you see?**
- The *Move* window of ADUC only shows the containers of `g18.lab`. An object cannot be moved to another domain with the standard tools: this requires a dedicated tool, such as ADMT (screenshot 13).
- After moving `childuser` into the `Moved` OU of `child.g18.lab`, the `member` attribute of `cross_test`, read on `dcs1802`, shows `CN=childuser,OU=Moved,DC=child,DC=g18,DC=lab` (screenshot 14).
  The reference is up to date, although the Infrastructure Master (`dcs1801`) is off.

**Why might references to moved objects not be updated correctly?**
When a group contains a member from another domain, a DC that is **not a Global Catalog** only keeps a small reference to it (name and identifier). The **Infrastructure Master** regularly checks these references and updates them when the object is renamed or moved. If it is off, these references stay **outdated**.
A Global Catalog keeps a copy of the objects of every domain, so it does not need this update. In our lab every DC is a Global Catalog, which explains why the reference read on `dcs1802` was up to date.

---

### Failover

The **RID Master** and **PDC Emulator** roles were switched from `dcs1801` to `dcs1802`, with both DCs on.

1. On `dcs1802`: *ADUC → right-click "Active Directory Users and Computers" → Change Domain Controller → dcs1802*.
2. Right-click `g18.lab` → *Operations Masters*.
3. **RID** tab → *Change* → *Yes*.
4. **PDC** tab → *Change* → *Yes*.

<img width="1915" height="799" alt="image" src="https://github.com/user-attachments/assets/bbd44efa-8e70-4701-bee2-5fbdde13620f" />
<img width="1921" height="810" alt="image" src="https://github.com/user-attachments/assets/9ada3077-9003-4416-ad1d-df7eafaaf8fa" />

**Result:** after the transfer, the *Operations Masters* window shows `dcs1802.g18.lab` as the holder of the RID Master and PDC Emulator roles (screenshot 16). The other three roles stay on `dcs1801`.

---

## 2. Questions

### 1. What are the impacts of each FSMO role crashing?

| Role | Impact |
|---|---|
| Schema Master | The schema cannot be modified (e.g. installing Exchange). No impact on daily use. |
| Domain Naming Master | Domains cannot be added or removed. Rare operation. |
| RID Master | DCs can create objects until their block of RIDs is used up. After that, creation fails. |
| PDC Emulator | Password changes and lockouts are disturbed, time drifts (Kerberos), GPO editing is disturbed. **Users see it quickly: the most critical role.** |
| Infrastructure Master | References to objects of other domains are not updated, except on Global Catalogs. |

### 2. What strategies could you put in place to minimize these impacts?

- Have **at least two DCs per domain**, so that roles can be switched.
- Make **every DC a Global Catalog**.
- Put the **PDC Emulator on the most reliable DC**.
- **Switch the roles before any planned maintenance** of the role holder.
- **Monitor** the DCs and **back them up** regularly.
- Keep a **written procedure** to switch the roles (see below).

---

## 3. Deliverables – Procedure to switch FSMO roles

**Before you start:** both DCs must be on, and you must be an administrator of the domain (Enterprise Admins for Domain Naming, Schema Admins for Schema).

| Role | Console | Steps |
|---|---|---|
| RID Master, PDC Emulator, Infrastructure Master | Active Directory Users and Computers | Right-click the root → *Change Domain Controller* → target DC. Right-click the domain → *Operations Masters* → tab of the role → *Change* → *Yes* |
| Domain Naming Master | Active Directory Domains and Trusts | Right-click the root → *Change Active Directory Domain Controller* → target DC. Right-click the root → *Operations Master* → *Change* → *Yes* |
| Schema Master | Active Directory Schema (hidden console: *Win+R* → `regsvr32 schmmgmt.dll`, then *Win+R* → `mmc` → *File → Add/Remove Snap-in → Active Directory Schema*) | Right-click → *Change Active Directory Domain Controller* → target DC. Right-click → *Operations Master* → *Change* → *Yes* |

**Check:** reopen the same windows. The target DC must now be shown as the role holder.

**If the old holder is permanently broken**, the roles cannot be transferred: they must be **seized**, with the `ntdsutil` tool. The old DC must then **never be reconnected** to the network.

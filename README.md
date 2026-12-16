# Active Directory Home Lab: Windows Server 2025 on VMware Workstation

A two-server Active Directory environment built from scratch: a domain controller, a domain-joined second server, a branch-based OU structure, users, security groups, and end-to-end authentication testing.

---

## 1. Summary

I deployed a Windows Server 2025 domain controller, created a new forest and domain, built a branch-based OU structure, provisioned users and security groups, joined a second server to the domain, and verified Kerberos authentication and group membership from the client. I also completed all the bonus tasks. Every checkpoint was verified, and the build went smoothly with no major issues.

## 2. Lab Environment

| Component | Details |
|---|---|
| **Host OS** | Windows 11 Pro |
| **Hypervisor** | VMware Workstation Pro |
| **DC01** | Windows Server 2025 Standard, 8 GB RAM, 2 vCPU. Roles: AD DS, DNS, Global Catalog. Static IP: `192.168.161.128` / `255.255.255.0` |
| **CLIENT01** | Windows Server 2025 Standard, 8 GB RAM, 2 vCPU. Domain-joined, acting as the client. Static IP: `192.168.161.129` / `255.255.255.0`. DNS: `192.168.161.128` (DC01) |
| **Lab network** | Both VMs on a VMware NAT network so they can reach each other |
| **Host network** | Separate host-only network for the host OS |
| **Domain** | `lab.local` (NetBIOS: `LAB`) |

Both servers run on a local hypervisor, so no lab ports are exposed to the internet.

<!-- SCREENSHOT 1: VMware settings for both VMs showing RAM, CPU and network adapters -->
![VM settings](screenshots/01_vmware_vm_settings.png)

## 3. Build Walkthrough

### 3.1 Install the AD DS role on DC01
Installed Active Directory Domain Services through Server Manager without promoting the server yet. Confirmed the role installed and that Server Manager showed the prompt to promote the server.

<!-- SCREENSHOT 2: Server Manager showing AD DS installed and the promotion notification -->
![AD DS role installed](screenshots/02_adds_role_installed.png)

### 3.2 Promote DC01 and create the forest
Created a new forest named `lab.local` with DNS and Global Catalog enabled, default functional levels, and a DSRM password. The DNS delegation warning was expected in a lab. The server rebooted, and I signed in as `LAB\Administrator`.

<!-- SCREENSHOT 3: Promotion wizard summary or Server Manager showing DC01 as a domain controller -->
![Domain controller promotion](screenshots/03_dc_promotion.png)

### 3.3 Build the OU structure
Created a location-based structure with accidental-deletion protection on every OU:

```
lab.local
├── _Branches
│   └── Houston
│       ├── Users
│       ├── Workstations
│       └── Laptops
└── _Groups
```

<!-- SCREENSHOT 4: Active Directory Users and Computers showing the full OU tree -->
![OU structure](screenshots/04_ou_structure.png)

### 3.4 Create users
Created three accounts in `_Branches > Houston > Users`:

| User | Logon name |
|---|---|
| Alice Johnson | `ajohnson` |
| Bob Martinez | `bmartinez` |
| Chris Walker | `cwalker` |

<!-- SCREENSHOT 5: The Houston > Users OU listing all three users -->
![Users](screenshots/05_users.png)

### 3.5 Create security groups and assign members
Created three global security groups in `_Groups` and assigned one user to each:

| Group | Member |
|---|---|
| Helpdesk | `ajohnson` |
| Accounting | `bmartinez` |
| ITSupport | `cwalker` |

<!-- SCREENSHOT 6: The _Groups OU, plus one group's Members tab -->
![Security groups](screenshots/06_groups.png)

### 3.6 Join CLIENT01 to the domain
Set CLIENT01's DNS server to DC01 (`192.168.161.128`) before joining, since Active Directory finds domain controllers through DNS, and verified the setting. Joined `lab.local` with a domain administrator account and rebooted. The computer account appeared in the default Computers container.

<!-- SCREENSHOT 7: ipconfig /all on CLIENT01 showing DNS set to 192.168.161.128 -->
![Client DNS](screenshots/07_client_dns.png)

<!-- SCREENSHOT 8: CLIENT01 System > About showing the domain, and the computer account in AD -->
![Domain join](screenshots/08_domain_join.png)

### 3.7 Test authentication
Signed in to CLIENT01 as the domain user `LAB\ajohnson`, confirmed no local account was used, then ran `whoami /groups` to check the Kerberos token. The output listed the **Helpdesk** group, which confirms group membership is evaluated at logon.

<!-- SCREENSHOT 9: Domain login on CLIENT01 and the whoami /groups output -->
![Domain login and group token](screenshots/09_login_whoami.png)

### 3.8 Bonus tasks
- Set a domain password policy (maximum age, minimum length) in the Default Domain Policy.
- Created a logon script in SYSVOL and assigned it to a user.
- Delegated password-reset rights on the Houston Users OU to the Helpdesk group.
- Moved CLIENT01 from the Computers container into `Houston > Workstations`.

<!-- SCREENSHOT 10: Delegation wizard result and CLIENT01 in the Workstations OU -->
![Bonus tasks](screenshots/10_bonus_tasks.png)

## 4. Troubleshooting Approach

I hit no major issues. Most Active Directory failures come from networking or DNS, so this is the order I work in:
1. Confirm the machines can reach each other.
2. Confirm the client's DNS points at the domain controller (`ipconfig /all`).
3. Confirm credentials and use the `DOMAIN\username` format.
4. Check group membership and the user's token (`whoami /groups`).
5. Reboot, and have users sign out and back in after group changes.

## 5. Skills Demonstrated

- Windows Server 2025 deployment and VMware networking (NAT and host-only)
- Active Directory Domain Services, DNS and forest and domain creation
- OU structure, user and group administration, delegation of control
- Domain join, Kerberos authentication testing and token verification
- Group Policy basics and structured troubleshooting

## 6. Next Steps

- Add Group Policy objects scoped to the Houston OUs
- Add a Windows 11 client in place of the server-as-client
- Sync the lab domain to Microsoft Entra ID with Microsoft Entra Connect to practice hybrid identity

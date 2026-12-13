# 🖥️ Enterprise Active Directory Lab (Windows Server 2025): `labsons.lan`

## 📌 Overview

An end-to-end enterprise **Active Directory Domain Services (AD DS)** environment, built from scratch on VMware Workstation. The lab focuses on core Windows Server administration, high availability, Group Policy management and PowerShell automation.

## 📑 Table of Contents

- [Lab Architecture and IP Plan](#-lab-architecture-and-ip-plan)
- [Module Roadmap](#-module-roadmap)
- [Core Concepts](#-core-concepts-explained-simply)

## 🏗️ Lab Architecture and IP Plan

```mermaid
flowchart TB
    subgraph NET["VMnet2 (isolated): 192.168.50.0/24"]
        DC01["WIN25DC01<br/>192.168.50.11<br/>Primary DC"]
        CL01["WIN11-CL01<br/>192.168.50.100<br/>Client"]
    end
    CL01 -->|DNS and authentication| DC01
```

| Role | Hostname | Operating System | Static IP (VMnet2) | Purpose |
|---|---|---|---|---|
| Primary DC | `WIN25DC01` | Windows Server 2025 Datacenter | `192.168.50.11` | Forest root (`labsons.lan`), DNS, Global Catalog, FSMO roles |
| Client Workstation | `WIN11-CL01` | Windows 11 Enterprise | `192.168.50.100` | Domain-joined workstation for GPO testing and RSAT administration |

## 🗺️ Module Roadmap

| Module | Domain | Labs and Administration Focus | Status |
|---|---|---|---|
| [01-core-forest-and-dns](./01-core-forest-and-dns/) | Core Infrastructure and DNS | Isolated VMnet2, `labsons.lan` forest, forward/reverse DNS, RSAT, Windows 11 domain join | 🔄 In Progress |
| [02-iam-rbac-and-delegation](./02-iam-rbac-and-delegation/) | Identity and Access Management | Enterprise OU design, RBAC security groups, bulk CSV onboarding, AD Recycle Bin | ⏳ Planned |
| [03-high-availability-and-replication](./03-high-availability-and-replication/) | High Availability and Replication | Additional DC, Sites and Services, Global Catalog, FSMO roles | ⏳ Planned |
| [04-group-policy-engineering](./04-group-policy-engineering/) | Group Policy | Domain password policies, mapped drives, desktop restrictions, `gpresult` | ⏳ Planned |
| [05-ad-administration-and-laps](./05-ad-administration-and-laps/) | Advanced AD and LAPS | Windows LAPS, Kerberos/NTLM authentication, RODC, AD best practices | ⏳ Planned |
| [06-disaster-recovery-and-migration](./06-disaster-recovery-and-migration/) | Backup and Migration | System State backup, DSRM restore, forest trusts, Server 2019 → 2025 migration | ⏳ Planned |
| [07-ad-monitoring-and-health](./07-ad-monitoring-and-health/) | Health and Troubleshooting | `dcdiag` health checks, `repadmin` diagnostics, AD performance monitoring | ⏳ Planned |

## 📖 Core Concepts (Explained Simply)

| Term | Simple Analogy | Technical Meaning |
|---|---|---|
| **Hypervisor (VMware)** | A building holding separate flats | Software that runs isolated virtual machines on one host PC |
| **VM** | One flat inside the building | A virtual computer with its own OS, vCPU, RAM and disk |
| **ISO** | An installation DVD as a single file | Disk image used to install an OS |
| **Static IP** | A house with a fixed address | A manually assigned IP that does not change; essential for Domain Controllers |
| **Subnet Mask / Gateway** | Street boundary / road out of town | `255.255.255.0` defines the local subnet; a gateway routes traffic to other networks |
| **DNS** | The network's phonebook | Resolves names to IPs; SRV records help clients locate a DC |
| **Hostname** | The building's name board | The computer's name, e.g. `WIN25DC01` |
| **Role (AD DS)** | Installing security-desk equipment | Server feature binaries; installing them alone does not create a DC |
| **Promotion** | Opening the desk for business | Converts a server into a Domain Controller |
| **Forest / Domain** | Company group / one company in it | Forest is the top-level security boundary; a domain is a logical container of AD objects (`labsons.lan`) |
| **Functional Level** | Feature unlock level | Determines available AD features; limited by the oldest DC OS |
| **DSRM Password** | Emergency vault key | Directory Services Restore Mode password for offline AD recovery |
| **NetBIOS Name** | A short nickname | Legacy single-label domain name (`LABSONS`) |
| **SYSVOL / NETLOGON** | Shared company notice board | SYSVOL is replicated between DCs and holds GPO files and scripts; NETLOGON shares the logon scripts folder |
| **Reverse Lookup Zone** | "Who lives at this address?" | Resolves IP to hostname using PTR records |
| **Domain Join** | Registering a new employee badge | Creates a trust so a workstation can authenticate through AD |
| **Snapshot** | A video game save point | Point-in-time VM state for rollback during testing (use with care on DCs) |

---

**Author:** Arjun · Aspiring Network Security Engineer

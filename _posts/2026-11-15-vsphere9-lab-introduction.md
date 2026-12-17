---
title: A Second Lab on the Same Box — Mapping the vSphere 9 / VCF 9 Nested Lab
author: uzrg
date: 2026-11-15 00:00:00 +0800
categories: [Blogging, Homelab, Virtualization, VMware, vSphere]
tags: [VMware, vSphere, VCF, ESXi, vCenter, NSX, vSAN, VMware Workstation, Nested Virtualization, FreeBSD, Kubernetes, AI Agent]
pin: false
---

# Executive summary

**Goal.** This series builds a second lab on the server that already
runs the Hyper-V lab: a private cloud based on VMware Cloud Foundation
(VCF) 9, the platform many enterprises run their data centers on. The
purpose is to practice how that platform is operated day to day —
updates, configuration control and health checks — and to document the
results.

**How.** The existing lab is not touched. The server gets a second
boot entry, so it can run one lab or the other, and the VMware lab
runs as virtual servers inside it. A short pilot tests the two risks
that can be checked cheaply before any build work: whether the
processor is accepted, and whether the virtual network carries the
traffic VCF needs.

**Where we are.** This post is the plan. Nothing has been built yet. It
sets out the design, the deliberate compromises that fit it on one
server, and the risks, stated up front. Each later post covers one step
of the build and ends with evidence that the step works.

---

# The Architecture

Since July, every post on this site has covered the Hyper-V lab: domain
controllers, a SQL Always On tier, MECM, SCOM and an RDS farm. That lab
stays exactly as it is. This post opens a second series on the same
physical server: a nested **vSphere 9 / VMware Cloud Foundation 9** lab.
Its purpose is to practice how vSphere 9 is operated day to day —
image-based lifecycle management, configuration profiles, VCF bring-up
and health monitoring — and to document the process for later
reference.

Nothing in this post has been built yet. This is the map: what the lab
will look like, why it is shaped this way, and what could still stop
it. As in the Hyper-V series, an AI agent did the groundwork — a
read-only hardware survey of the host and the first draft of the design.
I made the decisions and reviewed the result, including this post.

## The two non-negotiable rules

The agent had two rules before it looked at anything:

- **The Hyper-V lab must not be put at risk.** It is not migrated, not
  converted and not "temporarily" exported.
- **The server must be able to boot into either lab.** Hyper-V today,
  VMware tomorrow, Hyper-V again the day after.

These two rules drive most of the design.

## What the host can and cannot do

The survey was read-only: nothing on the host or in any VM was changed.

| Item | Finding |
|---|---|
| Board / CPU | Supermicro M11SDV-8C+-LN4F, AMD EPYC 3251, 8 cores / 16 threads (Zen 1) |
| Memory | 256 GB |
| Storage | 2 TB NVMe for the host OS; a 7.15 TB SSD volume shared by both labs, with no redundancy |
| Host OS | Windows Server 2025 Datacenter, Hyper-V role enabled |
| VMware Workstation | An older 17.5 install, to be replaced by 26H1u1 |
| GPU | NVIDIA Tesla P4 |

Three findings shaped the plan:

- **Nested ESXi and Hyper-V cannot run at the same time.** Workstation
  can pass the CPU's virtualization extensions (AMD-V) through to a
  nested ESXi host only when the Hyper-V hypervisor is not loaded. When
  Hyper-V or virtualization-based security (VBS) is running, Workstation
  falls back to a mode in which nested ESXi fails. Running both labs
  side by side is therefore not an option.
- **The CPU is deprecated for VCF 9, not blocked.** Broadcom lists
  first-generation EPYC as deprecated in 9.x. Deprecated means the
  installer warns and continues. The `allowLegacyCPU=true` boot option
  is a fallback only if the installer blocks on this board. How the
  installer behaves on this exact CPU is not yet confirmed, which is why
  it is the first thing the pilot tests.
- **The GPU is out of scope.** The Tesla P4 cannot be used by
  Workstation guests or by nested ESXi, and it is no longer covered by
  NVIDIA's vGPU support. It stays with the host.

## The approach: two boot entries

The host keeps Windows Server 2025 and gets a second boot entry,
identical to the first except for one setting: the Hyper-V hypervisor
does not load.

- **Default entry:** Hyper-V on. The existing lab runs as it does
  today.
- **Lab entry:** Hyper-V off. VMware Workstation runs in native mode
  and hosts the vSphere lab as nested VMs.

The default stays on Hyper-V, and the VMware entry is selected for one
boot at a time. An unattended reboot, such as one after Windows
updates, therefore always returns to the Hyper-V lab.

Two alternatives were considered and rejected. Installing ESXi on bare
metal from spare disks would be the cleaner architecture, but the spare
disks are too small for the design, and running an ESXi installer next
to a volume that holds 26 VMs is an unnecessary risk. Running ESXi as a
Hyper-V guest is not a supported path for what VCF requires.

The cost of this choice is that only one lab runs at a time. For a lab,
that is an acceptable trade-off.

## The map

```text
Home network
│
│  bridged network (WAN side of the router)
│
SUPERLAB  ·  Supermicro  ·  AMD EPYC 3251 8-Core  ·  256 GB RAM
Windows Server 2025 Datacenter  ·  Hyper-V OFF for this boot
VMware Workstation Pro (native mode)
│
├── Infra VMs  (directly in Workstation, outside the nested clusters)
│   ├── FBSDRTR1     FreeBSD router: VLANs, routing, NAT, pf
│   │                  ├─ Region 1 trunk   VLAN 10 / 20 / 30 / 40 / 50 / 60
│   │                  └─ Region 2 trunk   VLAN 10 / 20 / 30 / 50
│   ├── R1DC1        ADDS, DNS, NTP, certificate authority
│   ├── R1ADFS1      ADFS (single sign-on)
│   ├── CENTOSSRV1   Ansible, GitLab, Yum mirror, NFS export ──┐
│   ├── IPAM1        phpIPAM                                   │
│   ├── R1SDDC1      VCF Installer -> SDDC Manager             │
│   └── UBUNTUSRV1   Guacamole / VPN (optional, not built)     │
│                                                              │
├── Region 1  ·  VCF 9 management domain  (Region 1 trunk)     │
│   ├── Nested ESXi 9 hosts  (vSAN ESA datastore)              │
│   │   ├── R1ESXI1                                            │
│   │   ├── R1ESXI2                                            │
│   │   └── R1ESXI3                                            │
│   ├── Management appliances  (VLAN 10)                       │
│   │   ├── R1VCENTER1   vCenter 9 + VCF Identity Broker       │
│   │   ├── R1NSX1       NSX Manager (single node)             │
│   │   ├── R1VCFOPS1    VCF Operations                        │
│   │   ├── R1FLEET1     VCF Operations fleet management       │
│   │   └── R1VCFCOL1    VCF Operations collector              │
│   └── Workloads  (VLAN-backed port groups)                   │
│       ├── K3S1          k3s: Elasticsearch, Kibana, Logstash │
│       ├── RHEL-MAIL1    Postfix ─┐                           │
│       ├── RHEL-MAIL2    Postfix ─┴─ keepalived virtual IP    │
│       ├── ZABBIX1       Zabbix + PostgreSQL                  │
│       ├── PROMETHEUS1   Prometheus                           │
│       └── GRAFANA1      Grafana                              │
│                                                              │
└── Region 2  ·  vSphere 9 only, optional  (Region 2 trunk)    │
    ├── Nested ESXi 9 hosts  (NFS datastore) <─────────────────┘
    │   ├── R2ESXI1
    │   ├── R2ESXI2
    │   └── R2ESXI3
    ├── R2VCENTER1   vCenter 9 (standalone)
    └── R2DC1        ADDS, DNS
```

The design has three layers.

**Infra VMs** run directly in Workstation, outside the nested clusters.
VCF requires working forward and reverse DNS and NTP *before* it
deploys, so the domain controller cannot live inside the cluster that
depends on it. The same reasoning places ADFS, the IP address manager
and the Git/Ansible server at this layer: they remain available when
Region 1 is down.

**Region 1** is a VCF 9 management domain on three nested ESXi hosts.
It follows Broadcom's *Basic / minimal-footprint* blueprint: a single
cluster for management and workloads, one distributed switch, vSAN
ESA, a single-node NSX Manager and a single-node VCF Operations.

**Region 2** is a plain vSphere 9 cluster on three small hosts, with
its own vCenter and NFS storage. It is optional and stays powered off
unless needed. R2VCENTER1 and R2DC1 run inside the Region 2 hosts, the
same way the Region 1 appliances run inside theirs. It exists for the
Day-2 operations work described below.

## What is deliberately left out

- **VCF Automation is not deployed.** It requires a host with at least
  12 cores / 24 threads, and this server has 8 / 16. The blueprint
  allows it to be left out.
- **No NSX Edge cluster.** Without VCF Automation, workloads run on
  VLAN-backed port groups and do not need one. NSX is still installed
  and prepares the hosts, but with no Edge cluster there is no NSX
  routing in or out of the lab; the FreeBSD router handles that.
- **No vSphere Supervisor.** Kubernetes is part of the lab, but the
  Supervisor needs more memory than the host has, and pods running
  directly on ESXi would need the Edge cluster that was just left out. A
  single k3s VM covers the requirement instead.
- **No Kafka.** The original drawing had three Kafka VMs with nothing
  producing to or consuming from them. They were removed from the
  design.

## Network

Workstation provides three virtual networks: one bridged to the home
network and one isolated trunk per region. The Windows host itself is
not connected to the lab networks. VLAN tags are applied by the router
and by the nested distributed switch.

| VLAN | Purpose | Region 1 | Region 2 | MTU |
|---|---|---|---|---|
| 10 | ESXi and appliance management | 10.100.10.0/24 | 172.16.10.0/24 | 1500 |
| 20 | vMotion | 10.100.20.0/24 | 172.16.20.0/24 | 9000 |
| 30 | vSAN (R1) / NFS (R2) | 10.100.30.0/24 | 172.16.30.0/24 | 9000 |
| 40 | Tier 1 servers | 10.100.40.0/24 | — | 1500 |
| 50 | Monitoring (R1) / region servers (R2) | 10.100.50.0/24 | 172.16.50.0/24 | 1500 |
| 60 | NSX host TEP (tunnel endpoints) | 10.100.60.0/24 | — | 9000 |

The router is a plain **FreeBSD** VM rather than pfSense. Everything
this design needs from a router — VLAN subinterfaces, routing, NAT,
jumbo frames and a packet filter — is in the FreeBSD base system, and
the entire configuration fits in three text files. That means it can
be kept in Git and deployed with Ansible like everything else. The
trade-off is the lack of a web interface, which is acceptable here.
(The pfSense firewall in the Hyper-V lab is a separate machine and is
not affected by any of this.)

## Inventory

**Infra VMs (in Workstation)**

| VM | OS | RAM | Role |
|---|---|---|---|
| FBSDRTR1 | FreeBSD | 2 GB | Router, VLANs, NAT, `pf` |
| R1DC1 | Windows Server 2025 | 4 GB | ADDS, DNS, NTP, certificate authority |
| R1ADFS1 | Windows Server 2025 | 4 GB | ADFS — single sign-on for vCenter, Grafana, Zabbix, GitLab, phpIPAM |
| CENTOSSRV1 | RHEL / Rocky | 8 GB | Ansible, GitLab, Yum mirror, NFS export for Region 2 |
| IPAM1 | RHEL / Rocky | 2 GB | phpIPAM, the source of truth for the IP plan |
| R1SDDC1 | Appliance | 16 GB | VCF Installer, which becomes SDDC Manager |
| UBUNTUSRV1 | Ubuntu Server | 4 GB | Guacamole / VPN entry point — **optional, not built by default** |

CENTOSSRV1 is the name used at planning time; the VM will be built on
Rocky Linux as ROCKYSRV1.

**Region 1 — nested hosts and management appliances**

| Component | Size |
|---|---|
| R1ESXI1-3 | 8 vCPU / 56 GB each, 2 × 300 GB vSAN ESA disks each |
| vCenter (Small) | 4 vCPU / 21 GB |
| NSX Manager (single node) | 6 vCPU / 24 GB |
| VCF Operations | 4 vCPU / 16 GB |
| VCF Operations fleet management | 4 vCPU / 12 GB |
| VCF Operations collector | 4 vCPU / 16 GB |

**Region 1 — workloads**

| VM | RAM | Role |
|---|---|---|
| K3S1 | 12 GB | Single-node k3s running Elasticsearch, Kibana and Logstash through Elastic's ECK operator |
| RHEL-MAIL1 / RHEL-MAIL2 | 2 GB each | Postfix, made highly available with a keepalived virtual IP |
| ZABBIX1 | 6 GB | Zabbix server with PostgreSQL |
| PROMETHEUS1 | 4 GB | Prometheus and exporters |
| GRAFANA1 | 2 GB | Dashboards over Prometheus and Zabbix |

Log shipping into Logstash uses mutual TLS with certificates from the
lab CA, and the Elasticsearch API is not exposed outside the k3s node.
A lab is the right place to practice doing this properly.

**Region 2 — optional**

| Component | Size |
|---|---|
| R2ESXI1-3 | 4 vCPU / 12 GB each |
| R2VCENTER1 (Tiny) | about 14 GB |
| R2DC1 | 4 GB |

## The memory budget

Memory is the tightest constraint in the design, so the full budget is
shown here.

| Consumer | RAM |
|---|---|
| Windows host reserve | 16 GB |
| Infra VMs (without the optional Guacamole / VPN VM) | 36 GB |
| Region 1: 3 × 56 GB nested hosts | 168 GB |
| **Region 1 only** | **220 GB** |
| Region 2: 3 × 12 GB nested hosts | 36 GB |
| **Everything on** | **256 GB of 256 GB** |

With everything powered on, there is no margin. That is why the
Guacamole / VPN VM is optional: including it brings the total to
260 GB, over the host's capacity. Region 2 runs only when it is needed,
and the Region 1 hosts will be re-measured after bring-up. If the
actual ESXi, vSAN and NSX overhead allows, trimming each host to 54 GB
recovers 6 GB.

On paper, CPU is a tighter constraint than memory: 16 threads shared
between Windows and 36 nested vCPUs. Appliance deployments will be
slow, and Region 2 stays off during VCF bring-up.

Storage is the other shared resource. Every VMware disk goes into its
own folder on the same SSD volume that holds the Hyper-V lab. That
volume has no redundancy, so a single SSD failure would take down both
labs. A free-space floor is enforced on the volume, and a dedicated
backup target remains an open item.

## What Region 2 is for

Region 2 is where the vSphere 9 Day-2 operations work happens, because
it is small, optional and inexpensive to break:

- **vLCM image.** vSphere 9 supports only image-managed clusters
  (vSphere Lifecycle Manager images). Define the image, introduce drift
  on one host deliberately, confirm the compliance check detects it,
  then remediate.
- **vSphere Configuration Profiles as code.** Host Profiles are
  deprecated. Export the cluster configuration as JSON, keep it in
  GitLab, introduce drift on a host, then remediate from the profile.
- **Certificate rotation rehearsal** on the Region 2 vCenter, with
  snapshots taken first.
- **A single operations view.** The Region 2 vCenter is added to VCF
  Operations, so the VCF region and the plain vSphere region appear in
  one console.

Region 1 gets a **VCF Health baseline** immediately after bring-up,
repeated after every lifecycle change.

## What could still stop this

It is better to state these risks now than to discover them in a later
post.

- **The CPU.** If ESXi 9 rejects the EPYC 3251 even with the legacy
  CPU option, the VCF 9 plan does not work on this hardware.
- **Jumbo frames on Workstation's isolated networks.** NSX requires an
  MTU of at least 1600 on the TEP network, and VCF bring-up validates
  it. (TEPs, or tunnel endpoints, are the addresses each ESXi host uses
  to carry NSX overlay traffic to the other hosts; the overlay wrapping
  adds bytes to every packet, which is why the network needs larger
  frames than the standard 1500.) Whether Workstation passes tagged, oversized frames between VMs is
  not yet confirmed.
- **Hyper-V re-enabling itself.** A Windows update or a policy that
  turns virtualization-based security back on for the lab boot entry
  would break nested ESXi without warning.
- **No headroom.** Memory is fully allocated, CPU is heavily
  overcommitted, and the disk has no redundancy. On paper, the
  management appliances alone take 89 of the 168 GB on the Region 1
  hosts, leaving about 79 GB for ESXi, vSAN and NSX overhead and every
  workload. Whether the stack fits is the biggest open question, and it
  cannot be answered before bring-up.
- **Three hosts is the vSAN minimum.** The cluster survives one host
  failure, but it cannot rebuild redundancy until that host returns.
- **Unsupported shortcuts.** vSAN ESA on nested hosts needs a
  hardware-compatibility workaround, and the single-node NSX and
  Operations deployments are lab-only. None of this reflects how a
  production environment should be built.

The first two risks are inexpensive to test, so they form the gate.
Before the real build starts, the pilot is one nested ESXi 9 host on
this CPU and one jumbo-frame test across a tagged VLAN. If either test
fails, the design changes before more time is invested. Passing the
pilot does not prove that the management appliances fit in memory or
that storage performance is adequate; those are tested at bring-up.

## The download list

Everything is downloaded before the host is changed, so a missing ISO
never stalls a build halfway through. Installers and ISOs are kept in
one folder on the host's OS drive, not on the shared lab volume, with a
SHA-256 manifest next to them. The versions below are the ones actually
downloaded; the links point to each vendor's download page.

**From VMware (Broadcom)**

All of these come from the Broadcom support portal and require a
Broadcom account. The VCF items also require an entitlement: an
evaluation, VMUG Advantage or a VCP-VCF lab license.

| Software | Version | Used for | Download |
|---|---|---|---|
| VMware Workstation Pro (Windows installer) | 26H1u1, build 25688693 | The host hypervisor, replacing the old 17.5 | [Broadcom portal: Workstation Pro](https://support.broadcom.com/group/ecx/productdownloads?subfamily=VMware%20Workstation%20Pro) |
| ESXi installer ISO | 9.1.1, build 25782009 | The six nested hosts | [Broadcom portal: VMware Cloud Foundation](https://support.broadcom.com/group/ecx/productdownloads?subfamily=VMware%20Cloud%20Foundation) |
| VCF Installer / SDDC Manager appliance OVA | 9.1.1, build 25801071 | R1SDDC1, which becomes SDDC Manager | same page |
| vCenter Server ISO | 9.1.1, build 25784172 | R2VCENTER1, the standalone Region 2 vCenter | same page |
| VCF Download Tool | 9.1.1, build 25801073 | Fetching the VCF 9 component bundles for an offline depot | same page |
| VCF 9 component bundles | matched to the 9.1.1 installer | vCenter, NSX, VCF Operations, fleet management and the collector for Region 1 bring-up | pulled at bring-up by the VCF Installer, from the online depot with a download token or from an offline depot; not stored in advance |

Two VMware-related components are distributed outside the portal:

| Software | Version | Used for | Download |
|---|---|---|---|
| PowerCLI (`VCF.PowerCLI` module) | 9.1.1 | Scripted compliance checks for the Day-2 work. Saved with its dependencies and installed only when needed | [PowerShell Gallery](https://www.powershellgallery.com/packages/VCF.PowerCLI) |
| Nested vSAN ESA mock hardware VIB (William Lam) | 1.0 | The vSAN ESA hardware-compatibility workaround on nested hosts. Published for ESXi 7.x and 8.x; compatibility with 9.1 is still to be tested | [GitHub: lamw/nested-vsan-esa-mock-hw-vib](https://github.com/lamw/nested-vsan-esa-mock-hw-vib) |

**Operating systems**

| Software | Version | Used for | Download |
|---|---|---|---|
| FreeBSD (amd64 disc1 ISO) | 15.1-RELEASE (15.2 is still in beta) | FBSDRTR1 | [freebsd.org](https://www.freebsd.org/where/) |
| Windows Server 2025 ISO | the same ISO the Hyper-V lab uses | R1DC1, R1ADFS1, R2DC1 | [Microsoft Evaluation Center](https://www.microsoft.com/evalcenter/evaluate-windows-server-2025) |
| Rocky Linux (DVD ISO) | 10.3 | CENTOSSRV1, IPAM1, K3S1, and the RHEL-labeled VMs until a RHEL subscription is in place | [rockylinux.org](https://rockylinux.org/download) |
| RHEL (free developer subscription) | not downloaded yet; Rocky 10.3 stands in until then | RHEL-MAIL1/2, ZABBIX1, PROMETHEUS1, GRAFANA1 | [Red Hat Developer](https://developers.redhat.com/products/rhel/download) |
| Ubuntu Server LTS | not downloaded; needed only if the optional VM is built | UBUNTUSRV1, the optional Guacamole / VPN VM | [ubuntu.com](https://ubuntu.com/download/server) |

**Infra services**

| Software | Used for | Download |
|---|---|---|
| GitLab CE (Linux package) | CENTOSSRV1 | [GitLab install](https://about.gitlab.com/install/) |
| Ansible | CENTOSSRV1, from the distribution repos or pip | [Ansible installation guide](https://docs.ansible.com/ansible/latest/installation_guide/) |
| phpIPAM | IPAM1 | [GitHub releases](https://github.com/phpipam/phpipam/releases) |
| ADFS Rapid Restore Tool | Backing up the ADFS configuration | [Microsoft Learn](https://learn.microsoft.com/windows-server/identity/ad-fs/operations/ad-fs-rapid-restore-tool) |
| Apache Guacamole | UBUNTUSRV1 (optional) | [guacamole.apache.org](https://guacamole.apache.org/releases/) |

**Logging (K3S1)**

| Software | Used for | Download |
|---|---|---|
| k3s | Kubernetes on K3S1 (plus the `k3s-selinux` package) | [GitHub releases](https://github.com/k3s-io/k3s/releases) |
| Elastic Cloud on Kubernetes (ECK) operator | Elasticsearch, Kibana and Logstash | [elastic.co](https://www.elastic.co/downloads/elastic-cloud-kubernetes) |
| Filebeat, Winlogbeat | Log shippers on the VMs | [elastic.co](https://www.elastic.co/downloads/beats) |

**Monitoring**

| Software | Used for | Download |
|---|---|---|
| Zabbix server, web front end, agent 2 | ZABBIX1 and every monitored VM | [zabbix.com](https://www.zabbix.com/download) |
| Prometheus, node_exporter | PROMETHEUS1 and the Linux VMs | [prometheus.io](https://prometheus.io/download/) |
| Grafana OSS | GRAFANA1 | [grafana.com](https://grafana.com/grafana/download) |
| Zabbix plugin for Grafana | Grafana data source | [Grafana plugins](https://grafana.com/grafana/plugins/alexanderzobnin-zabbix-app/) |
| vSphere exporter for Prometheus | vCenter metrics | [GitHub: pryorda/vmware_exporter](https://github.com/pryorda/vmware_exporter) |
| postfix_exporter | Mail node metrics | [GitHub: kumina/postfix_exporter](https://github.com/kumina/postfix_exporter) |

What is *not* on the list matters too. ADDS, DNS, the certificate
authority and ADFS are Windows Server roles. VLANs, `pf` and `ntpd` are
part of the FreeBSD base system. Postfix, keepalived, MariaDB, Apache,
PHP, PostgreSQL and the NFS tools come directly from the Rocky / RHEL
repositories. The Elastic container images are pulled by the ECK
operator at deployment time, so K3S1 needs internet access through the
router.

## What's next

The software above is downloaded and verified. The next steps, in
order: shut down the Hyper-V lab cleanly, upgrade Workstation, create
the second boot entry and run the pilot. If the pilot passes, the infra
VMs come first — router, domain controller, ADFS and Git — followed by
the three Region 1 hosts, then VCF bring-up. Each step gets its own
post in this series, and the
[series index]({% post_url 2024-03-25-Homelab-Setup-VMWare-Workstation %})
keeps the list current.

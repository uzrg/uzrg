---
title: Before the First Nested ESXi — Shutting Down Hyper-V, a Second Boot Entry, and the Pilot Plan
author: uzrg
date: 2026-11-18 00:00:00 +0800
categories: [Blogging, Homelab, Virtualization, VMware, vSphere]
tags: [VMware, vSphere, ESXi, VMware Workstation, Nested Virtualization, Hyper-V, bcdedit, Boot Configuration, Disaster Recovery, AI Agent]
pin: false
---

# Executive summary

**Goal.** Prepare the server for the VMware lab without putting the
Hyper-V lab at risk, and find out early whether the hardware can run
VCF 9 at all.

**How.** All software is downloaded first. The Hyper-V lab is shut down
in dependency order, Workstation is upgraded, and a second boot entry is
added with a recovery plan for likely failure cases. A
small pilot on two throwaway hosts then answers two questions: does
ESXi accept the CPU, and does the virtual network carry tagged jumbo
frames?

**Risk.** The Hyper-V lab is down while the VMware session runs, but
nothing in it changes. Its VMs and data stay exactly as they are. The
one step that could cause real trouble is the change to the server's
boot menu, so each way it can go wrong has a written way to back out.
If the pilot fails, the loss is one short session and a trip back to
the design, not half a lab.

**Where things stand.** This post is the runbook, written and reviewed before
anything is executed. The results follow in the next post.

---

# The Runbook

The previous post in this series was
[the map]({% post_url 2026-11-15-vsphere9-lab-introduction %}): a nested vSphere 9 /
VCF 9 lab running in VMware Workstation on the same server that hosts
the Hyper-V lab. This post is the step between the map and the build.
It covers everything that has to happen before the first nested ESXi
host is powered on, and the pilot that decides whether the rest of the
plan goes ahead.

Nothing in this post has been run yet. It is the runbook to follow,
written down first so it can be reviewed calmly instead of improvised
at a boot menu. The agent checked the host's current state read-only
and drafted it, and it is reviewed before anything is executed.

The order is:

1. Confirm that all the software is on hand, with its hashes recorded.
2. Shut the Hyper-V lab down gracefully.
3. Upgrade VMware Workstation from 17.5 to 26H1u1.
4. Back up the boot configuration and add a second boot entry **without
   touching the default**.
5. Boot into the VMware entry and run the pilot.
6. Boot back into Hyper-V and bring the lab back.

## 1. What has to be on hand before the work starts

Download everything before touching a machine. Finding out halfway
through a build that an ISO is missing, or is the wrong version, or
stopped at 9.8 GB of 10, costs far more time than the download ever
did. Don't trust the file size either. A truncated file can look close
enough, so check the hash.

Here is how the downloads for this project are kept:

- **One folder on the host's OS drive, not the shared lab volume.** If
  the lab disk fills up, a reinstall is still possible. The Broadcom files and
  the Windows Server ISO sit at the top of that folder. The Linux
  distributions, the PowerCLI modules and the vSAN mock VIB each have
  their own subfolder, so it is always clear which files belong
  together.
- **A hash for every file, written down.** `SHA256SUMS.txt` in the same
  folder lists every file. The Linux ISOs have also been checked
  against their publishers' checksum files.
- **Store now, install later.** The PowerCLI modules, for example, are
  saved to the folder and left alone. They get installed on the day
  they're needed, on the machine that needs them.
- **The Windows Server ISO is a copy.** The original stays where it is,
  because 17 of the lab's VMs still have it mounted.

The list below comes in three groups: what has to be ready before
anything changes, what the pilot uses, and what carries on into the
build.

### Before anything changes: the safety net

These do not build anything. They make sure that whatever goes wrong
can be put right.

| Item | Why it has to be ready first | Status |
|---|---|---|
| Windows Server 2025 ISO | Recovery media if the boot configuration breaks (section 4). It goes onto a bootable USB key, or gets mounted through the BMC's virtual media from another machine, because an ISO on a server that will not boot is no use. | ISO on hand; USB key **to build** |
| Remote console (the Supermicro BMC, IPMI KVM and virtual media) | The only way to see the boot menu or repair Windows without being in front of the server | IPMI device present; login **to confirm before the first VMware boot** |
| Baseline of the lab | The "before" picture to compare against when the Hyper-V lab comes back: which VMs are running, which SQL replica is primary, and whether the AG is healthy | Recorded on the day |

### The pilot: what gets used in the test

The pilot is deliberately small: one upgrade and two throwaway nested
hosts.

| Software | Version | Used for | Status |
|---|---|---|---|
| VMware Workstation Pro | 26H1u1 (build 25688693), Windows installer | Replaces the old 17.5; runs every VMware VM from here on | On hand; Authenticode signature valid, signed by Broadcom Inc |
| ESXi installer ISO | 9.1.1 (build 25782009) | The two pilot hosts: CPU test and jumbo-frame test | On hand; SHA-256 recorded, still to be matched against the Broadcom portal |

That is the whole pilot. Everything else waits until the pilot passes.

The Broadcom hashes are recorded but not yet checked against the
portal. Until they are, the only independent check on a Broadcom file
is the Workstation installer's signature, and anything built from the
others rests on the recorded hashes alone.

### The build-out: what stays in use afterward

If the pilot passes, these take over. Workstation and the ESXi ISO from
the pilot carry on too: the same installer builds all six nested hosts.

**VMware (Broadcom)**

| Software | Version | Used for | Status |
|---|---|---|---|
| VCF Installer / SDDC Manager appliance (OVA) | 9.1.1 | Region 1 bring-up; becomes SDDC Manager | On hand; hash to match against the portal |
| vCenter Server ISO | 9.1.1 | The standalone Region 2 vCenter | On hand; hash to match against the portal |
| VCF Download Tool | 9.1.1 | Offline depot for the VCF component bundles, if the online depot is not used | On hand; hash to match against the portal |
| VCF.PowerCLI (37 modules with dependencies) | 9.1.1 | Scripted compliance and drift checks for the Day-2 work | Saved from the PowerShell Gallery, **not installed** |
| Nested vSAN ESA mock hardware VIB and offline bundle (William Lam) | 1.0 | Lets vSAN ESA pass its hardware-compatibility check on nested hosts | On hand. **Caveat:** published for ESXi 7.x and 8.x; whether it works on 9.1 is unproven, and gets tested when vSAN ESA is enabled |

**Operating systems**

| Software | Version | Used for | Status |
|---|---|---|---|
| FreeBSD (disc1 ISO) | 15.1-RELEASE | FBSDRTR1, the lab router | On hand; SHA-256 matches the official checksum file. 15.2 is still in beta, so 15.1 is the current release |
| Rocky Linux (DVD ISO) | 10.3 | ROCKYSRV1 (CENTOSSRV1 in the original plan), IPAM1, K3S1, and the RHEL-labeled VMs until a RHEL developer subscription is set up | On hand; SHA-256 matches the official checksum file |
| Windows Server 2025 ISO | — | R1DC1, R1ADFS1, R2DC1 (the same ISO as the recovery media) | On hand |

**Fetched at build time, not stored**

Everything else (GitLab, phpIPAM, k3s and the Elastic operator,
Zabbix, Prometheus, Grafana, the log shippers) comes from the
distribution repositories or the vendor's own installer on the day the
VM is built. Storing those in advance buys little, because a package
downloaded today may well be out of date by the time it is used.

## 2. Shut the Hyper-V lab down gracefully

Workstation can run on top of Hyper-V, but in that mode it can't pass
hardware virtualization through to a guest, and a nested ESXi host
needs exactly that. The Hyper-V hypervisor therefore has to be off,
and with it the Hyper-V lab, for as long as the host runs in VMware
mode. The first real step is a clean shutdown of all 24 running VMs
(the other two are already off).

> **Do not let the host reboot shut the VMs down.** Every VM in this lab
> has its automatic stop action set to *Save*. If the host restarts with
> VMs running, they are saved to disk rather than shut down. They then
> sit in saved state through the whole VMware session, and resume days
> later with stale clocks. A domain controller or a SQL Always On
> replica shouldn't go through that. Every VM is shut down by hand, and
> the host goes down only once `Get-VM` shows all of them Off.
{: .prompt-danger }

### Before shutting down

- Record the baseline: which VMs are running, and the AG's replica
  roles and synchronization health. That is what the return trip gets
  compared against.
- Write down which SQL replica is the AG **primary**. It is shut down
  last and started first.
- Confirm no maintenance is in flight: no patch ring mid-deployment, no
  half-finished change on any VM.
- Pause Windows Update on the host for the length of the VMware session
  (see section 4).

### Shutdown order

Dependents first, foundations last. This is the same order used for
the September shutdown, and it worked:

| Tier | VMs |
|---|---|
| 1. Clients and apps | WKS01, RDSSH01, RDSSH02, RDSGW, RDSCB, RDSLC, UBUNTU01, WEF01, DEVOPS01, OPSMGR01/02/03, NPS01, WSUS01, DHCP01 |
| 2. Config Manager | MECM02, then MECM01 |
| 3. SQL Always On | the two secondaries, then the **primary last** |
| 4. File server | FS01 (cluster witness and SQL backups) |
| 5. Domain controllers | DC02, then DC01 |
| 6. Firewall | pfSense, only after everything else is off |

`Stop-VM` asks the guest to shut down through the Hyper-V integration
services and waits for it:

```powershell
# One tier at a time; wait for each tier to reach Off before the next
$tier1 = 'WKS01','RDSSH01','RDSSH02','RDSGW','RDSCB','RDSLC','UBUNTU01',
         'WEF01','DEVOPS01','OPSMGR01','OPSMGR02','OPSMGR03','NPS01',
         'WSUS01','DHCP01'
Stop-VM -Name $tier1   # returns only once each guest has shut down

# ...repeat for each tier, in order...

# Gate: this must return nothing before the host is shut down
Get-VM | Where-Object State -ne 'Off'
```

The SQL tier needs one extra note. As the cluster nodes go down one
after another, WSFC dynamic quorum takes votes away from the nodes that
leave. On the way back up, the cluster won't form until the nodes that
still hold a vote are online. A simple majority of nodes isn't enough.
This lab has been caught by it before. So once the SQL tier is down, the
nodes that still hold a vote are written down and started first. If the
cluster still won't form, event 5398 in the System log names the nodes
it is waiting for.

With every VM Off, the host is shut down, not restarted, and stays off
long enough to cool down, then the Workstation upgrade and the boot
entry work can start.

## 3. Upgrade VMware Workstation to 26H1u1

The installed Workstation is 17.5.0, which predates ESXi 9 and has no
guest type for it. Its inventory is empty, so the upgrade has nothing
to lose, and it can run while the host is still on the Hyper-V entry.

1. **Check the installer.** The Authenticode signature is valid
   (Broadcom Inc), and the SHA-256 matches `SHA256SUMS.txt`.
2. **Upgrade in place**, with automatic update checks and the customer
   experience program turned off. If the upgrade won't go in place,
   uninstall 17.5 and install fresh. If it asks for a reboot, that can
   wait and be combined with the first boot into the VMware entry, but
   only once section 4 has created and verified that entry.
3. **Confirm** that Help → About shows 26H1u1.

## 4. The second boot entry

The default entry stays exactly as it is: Hyper-V on, first in the
list, selected automatically, so an unattended reboot always lands in
the Hyper-V lab. The new `VMware Lab` entry is a copy of it with the
hypervisor and virtualization-based security turned off.

### Pre-flight

- **A console that doesn't depend on Windows.** The boot menu only
  shows on the physical console, which on this Supermicro board means
  the remote KVM of the BMC (the server's built-in management
  controller, which works even when Windows doesn't). Adding the entry
  changes nothing until the host reboots, so the hard gate is the first boot into the VMware entry: no
  reboot until the KVM and virtual media are confirmed working.
- **Recovery media that doesn't live on the host:** a bootable USB key
  made from the Windows Server 2025 ISO, or the ISO mounted through the
  BMC's virtual media.
- **VBS.** Virtualization-based security (VBS) uses the hypervisor to
  protect parts of Windows, and it and memory integrity (HVCI) are
  running on this host today. Windows can turn VBS on from its own
  registry settings whatever the boot entry says. So the first VMware boot isn't trusted
  until the checks in section 5 pass.

### Back up, create, verify

```powershell
# Back up: binary export plus a readable copy, on C: and V:
$stamp = Get-Date -Format 'yyyyMMdd-HHmm'
New-Item -ItemType Directory -Force C:\BCDBackup, V:\BCDBackup | Out-Null
bcdedit /export "C:\BCDBackup\BCD-$stamp"
bcdedit /enum all > "C:\BCDBackup\BCD-$stamp.txt"
Copy-Item "C:\BCDBackup\BCD-$stamp*" V:\BCDBackup\
# ...and a third copy on the recovery USB key, which works even if V: doesn't

# Create: copy the running entry, then change ONLY the copy, by its GUID
bcdedit /copy '{current}' /d "VMware Lab"   # prints the new GUID
$vmw = '{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}'
bcdedit /set $vmw hypervisorlaunchtype off
bcdedit /set $vmw vsmlaunchtype off

# Verify
bcdedit /enum '{bootmgr}'   # default is still the Hyper-V entry
bcdedit /enum $vmw          # hypervisorlaunchtype Off, vsmlaunchtype Off
bcdedit /enum '{default}'   # hypervisorlaunchtype Auto, unchanged
```

> **Every `bcdedit /set` names its target.** Without an identifier, it
> changes the entry the host booted from, and the Hyper-V lab won't start
> next time. In PowerShell, quote the braces (`'{default}'`).
{: .prompt-danger }

### Switching labs: a one-time boot

```powershell
bcdedit /bootsequence $vmw   # VMware entry for the NEXT boot only
Restart-Computer
```

The boot after that goes back to the default. If the host reboots
unexpectedly during a VMware session, it comes back on Hyper-V with
every VM still Off, which is the safe failure. Windows Update is the
likely cause of such a reboot (it rebooted this host twice in one
night the week this was written), so the plan is to pause updates for
the VMware session.

### If it goes wrong

- **The VMware entry boots, but the hypervisor is still there.** Check
  the entry's two values by GUID (`$vmw` is gone after a reboot, so
  take the GUID from `bcdedit /enum`). If they are already `Off`,
  Windows' own VBS settings are the cause. The Kernel-Boot event log
  says why VBS was enabled; read it before changing anything.
- **The Hyper-V entry boots, but VMs won't start.** The default was
  changed by mistake: `bcdedit /set '{default}' hypervisorlaunchtype auto`,
  then reboot.
- **The store is damaged, but Windows boots.**
  `bcdedit /import C:\BCDBackup\BCD-<stamp>`, then re-create the VMware
  entry.
- **Windows doesn't boot.** Boot the recovery media, open **Repair your
  computer → Troubleshoot → Command Prompt**, find the Windows volume
  (drive letters differ there; it is `D:` below), and give the EFI system partition a
  letter with `diskpart`. Then copy the backup over the server's store:

  ```text
  attrib -h -s -r S:\EFI\Microsoft\Boot\BCD
  copy /y D:\BCDBackup\BCD-<stamp> S:\EFI\Microsoft\Boot\BCD
  bcdedit /store S:\EFI\Microsoft\Boot\BCD /enum
  ```

  A plain `bcdedit /import` from the recovery environment can hit the
  recovery media's own store instead. If the copy doesn't help, rebuild
  with `bcdboot D:\Windows /s S: /f UEFI`, and once Windows is up, set
  `hypervisorlaunchtype auto` on the default again, because `bcdboot`
  leaves it off, then re-create the VMware entry. This path hasn't been exercised on this server.

None of this touches the lab's data: the VMs live on a separate volume
that no bcdedit command touches. The worst likely case is a repair
session at the KVM console.

## 5. The pilot: one question at a time

Two throwaway nested ESXi hosts answer the two questions that could
stop the design, before any real build time is spent.

### Boot into the VMware entry and confirm native mode

```powershell
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent      # False
(Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard `
    Win32_DeviceGuard).VirtualizationBasedSecurityStatus      # 0
```

If either value is wrong, the pilot stops here (see "If it goes wrong"
in section 4). Then reconfigure **VMnet10** as the Region 1 trunk:
host-only, no DHCP, and no host virtual adapter.

### Two pilot hosts

PILOTESXI1 and PILOTESXI2, in `V:\VMWare\<name>`: guest OS ESXi 9,
4 vCPU with **Virtualize Intel VT-x/EPT or AMD-V/RVI** ticked, 16 GB,
a 64 GB NVMe disk, UEFI, and two `vmxnet3` NICs: VMnet1 for management
and VMnet10 for the trunk under test.

After the first power-on, the VM's `vmware.log` must show **monitor
mode** `CPL0`, meaning Workstation has the CPU's virtualization
features to itself. `ULM` means it is still running on top of Hyper-V,
and nested ESXi won't work.

### Gate 1: does ESXi 9.1 accept the CPU?

The EPYC 3251 is first-generation Zen. Broadcom's CPU support KB lists
the EPYC 7001 family as **deprecated** for 9.x, but says nothing about
the embedded EPYC 3000 line, so this gate tests it.

1. Boot the ESXi 9.1.1 installer and record exactly what it says about
   the CPU: a warning that can be skipped past, or a hard stop. On a hard
   stop, press **Shift+O** at the boot loader and add
   `allowLegacyCPU=true`. That works on ESXi 8, and whether 9.1 still
   honors it is part of the test. If it was needed, give it again on
   the installed host's first boot, then make it permanent with
   `esxcli system settings kernel set -s allowLegacyCPU -v TRUE`.
2. Inside one pilot host, power on an empty VM. If it reaches its
   firmware screen, the nested host can run VMs of its own, which every
   host in the lab has to do.

**Pass:** both hosts install and boot on their own, and the empty VM
reaches its firmware screen.
**Fail:** a hard CPU block with no override, and the next post is a
different design.

### Gate 2: tagged jumbo frames across VMnet10

NSX carries its overlay traffic between hosts over the TEP (tunnel
endpoint) network, and each packet gets extra headers on the way, so
NSX needs an MTU of at least 1600 there. vMotion and vSAN are designed
for 9000 in this lab. Every lab network will be a VLAN on one trunk,
so the test sends tagged frames. On each pilot host:

```shell
esxcli network vswitch standard add -v vSwitch1
esxcli network vswitch standard uplink add -v vSwitch1 -u vmnic1
esxcli network vswitch standard set -v vSwitch1 -m 9000
esxcli network vswitch standard portgroup add -v vSwitch1 -p PG-VLAN60
esxcli network vswitch standard portgroup set -p PG-VLAN60 --vlan-id 60
esxcli network ip interface add -i vmk1 -p PG-VLAN60 -m 9000
esxcli network ip interface ipv4 set -i vmk1 -t static -I 10.100.60.101 -N 255.255.255.0   # .102 on host 2
```

Read the MTU back from the switch, the port group and `vmk1` on both
hosts, so the result rests on the actual settings. Then from host 1,
with don't-fragment set:

```shell
vmkping -I vmk1 -d -s 1472 10.100.60.102   # 1500: tagging works
vmkping -I vmk1 -d -s 1572 10.100.60.102   # 1600: NSX TEP minimum
vmkping -I vmk1 -d -s 8972 10.100.60.102   # 9000: design target
```

How far the pings get decides what happens next:

- **All three pass:** the design stands as drawn.
- **1572 passes, 8972 fails:** the design drops to MTU 1600 for TEP
  and 1500 for vMotion and vSAN. Slower, but fine for a lab.
- **1472 passes, 1572 fails:** tagging works but the virtual network
  won't carry larger frames. That rules out the NSX overlay as
  designed, so it counts as a fail. Splitting into one network per
  VLAN probably won't help, since the same frame limit would apply.
- **Even 1472 fails:** tagging is the problem. The fallback is one
  Workstation network per VLAN instead of a trunk, with the jumbo tests
  repeated on those.

Passing both gates is necessary, not sufficient: it proves the CPU and
the network can carry the design, not that VCF 9 or vSAN ESA will
deploy on top of them.

### Clean up

Keep the test output, then delete both pilot VMs. Nothing from the
pilot carries into the build except VMnet10, which stays configured as
the trunk.

## 6. Back to Hyper-V

1. Undo any VBS change made during the VMware session (see "If it goes
   wrong" in section 4), then restart. The one-time boot has expired, so the host comes back
   on the Hyper-V entry.
2. Check that `HypervisorPresent` is `True`, VBS is running again, and
   `Get-VM` lists every lab VM as Off.
3. Start the lab in reverse order, **one VM at a time**, checking each
   before the next: pfSense, DC01 and DC02, FS01, SQL (last primary
   first, then by the vote check from section 2, with quorum and AG
   health checked between nodes), then everything else.
4. Check SQL Server Agent and the RD Gateway service by hand; they
   didn't start on their own after the last long power-off.
5. Compare against the baseline, then resume Windows Update.

## What's next

The next post has the results. If both gates pass, the build starts
with the router, the domain controller and the Git server; if not, the
design changes.

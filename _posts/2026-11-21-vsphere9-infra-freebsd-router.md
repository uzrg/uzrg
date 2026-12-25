---
title: "Building the Router: FreeBSD, VLAN Trunks, and NAT"
author: uzrg
date: 2026-11-21 00:00:00 +0800
categories: [Blogging, Homelab, Virtualization, VMware, vSphere]
tags: [VMware, vSphere, VMware Workstation, FreeBSD, pf, NAT, VLAN, 802.1Q, Jumbo Frames, bsdinstall, VNC, PowerShell, Router, AI Agent]
pin: false
---

# Executive summary

**Goal.** Build FBSDRTR1: the gateway for every VLAN in both regions,
and the lab's way out to the internet through the home router.

**Outcome.** FreeBSD 15.1 was installed by script, with keystrokes sent
over the VM's console. The router has ten VLAN gateways across two
trunks, with forwarding and a pf firewall turned on. Before any other VM
existed, tagging was confirmed on both trunks, and NAT was checked with
traffic the router sent itself.

**What didn't go to plan.** Three small surprises. Workstation on
Windows stops at VMnet19, so the Region 2 trunk went on VMnet11 instead
of VMnet20. Checking the firewall rules for mistakes before switching
the firewall on failed on FreeBSD 15 with a cryptic `Failed to open
netlink` error: even that check needs the pf kernel module loaded, and
loading it (without turning filtering on) fixed it. Also, the VM's
clock ran 8 hours off until its virtual clock was switched to UTC.

**Risk.** The only change outside the VM was a temporary Windows
Firewall rule on the server running Workstation:
`LabOps-Block-VNC-5971`, an inbound block on TCP port 5971, the port
of the VNC install console. It was deleted once the install was done.
Three things are still unproven: forwarding for a real client, jumbo
frames through the router, and reaching the lab from the home LAN. All
three need the next VM. Also untested: the VNC block, from another
machine on the home LAN.

---

# The first VM of the real build

The pilot is finished and torn down. Everything from here on is the
actual lab, and the first piece of it is the router. Every other VM in
the design hangs off a VLAN, and every VLAN's gateway lives on one small
FreeBSD VM: **FBSDRTR1**.

It has three network cards:

```text
                     home router (internet)
                              |
                              |  home LAN
                              |
                              |  vmx0  VMnet0, bridged: WAN, NAT out
                              |  DHCP, reservation requested
                    +------------------+
                    |     FBSDRTR1     |
                    | FreeBSD 15.1, pf |
                    +------------------+
                       |            |
          +------------+            +-------+
          |                                 |
  vmx1  VMnet10                     vmx2  VMnet11
  Region 1 trunk (802.1Q)           Region 2 trunk (802.1Q)
  no IP, MTU 9000                   no IP, MTU 9000
          |                                 |
          +- vmx1.10  10.100.10.1           +- vmx2.10  172.16.10.1
          +- vmx1.20  10.100.20.1           +- vmx2.20  172.16.20.1
          +- vmx1.30  10.100.30.1           +- vmx2.30  172.16.30.1
          +- vmx1.40  10.100.40.1           +- vmx2.50  172.16.50.1
          +- vmx1.50  10.100.50.1
          +- vmx1.60  10.100.60.1
```

The important part is the second and third cards: neither has an IP
address of its own, each is a **trunk** that carries several VLANs at
once, and FreeBSD splits them into **VLAN subinterfaces**, one per VLAN,
each with its own gateway address. Section 4 walks through it step by
step, since it's the part most worth spelling out the first time.

As in the rest of the series, an AI agent (Claude Code, running on the
server) did the hands-on work and kept the log. The lab's owner made
the decisions.

## 1. Two surprises before the first command

### There is no VMnet20

The design put the Region 2 trunk on **VMnet20**. On Windows,
Workstation provides only **VMnet0 through VMnet19**. The registry
lists exactly those twenty, and no more can be created. So the Region 2
trunk moved to **VMnet11**. Like VMnet10, it's a host-only network
with no host adapter and no DHCP. A paper design written from memory
meets the real product, and the product wins.

### Four ports on the same LAN

The WAN card is bridged on **VMnet0**, which is set to "automatic"
bridging. This server has four physical network ports, all on the home
LAN, and one of them belongs to the Hyper-V lab's external switch. A
lease comes back whichever port Workstation picks, so the setting was
left on automatic. Pinning VMnet0 to one dedicated port in the Virtual
Network Editor is worth doing before more VMs depend on the router.

## 2. The VM

The VM is created by a script rather than by clicking through the
wizard, so its definition can be recreated the same way:

| Setting | Value | Why |
|---|---|---|
| Location | `V:\VMWare\FBSDRTR1` | All VMware VMs live there, never next to the Hyper-V lab |
| Guest OS | `freebsd15-64` | Workstation 26H1 offers guest types for FreeBSD 11 through 15 |
| Firmware | EFI, Secure Boot off | Not needed for this lab VM |
| CPU / RAM / disk | 2 vCPU, 2 GB, 16 GB thin | A router needs very little |
| Disk controller | PVSCSI | FreeBSD has the driver in base (`pvscsi`, disk `da0`) |
| NICs | 3 × VMXNET3 | `vmx` driver in base; supports VLAN tagging and jumbo frames |
| Serial port | Named pipe `\\.\pipe\fbsdrtr1-com1` | A fallback console that doesn't need the GUI |

The network part of the `.vmx`:

```ini
ethernet0.virtualDev = "vmxnet3"
ethernet0.connectionType = "bridged"     # VMnet0 -> WAN
ethernet1.virtualDev = "vmxnet3"
ethernet1.connectionType = "custom"
ethernet1.vnet = "VMnet10"               # Region 1 trunk
ethernet2.virtualDev = "vmxnet3"
ethernet2.connectionType = "custom"
ethernet2.vnet = "VMnet11"               # Region 2 trunk (VMnet20 doesn't exist)
```

## 3. Installing FreeBSD with nobody at the keyboard

In the pilot, the FreeBSD install was typed into a VM *inside* nested
ESXi, through the vSphere API. That API isn't available for a VM that
runs straight in Workstation. Workstation does have a per-VM **VNC
server**, though, and a VNC client can send keystrokes and fetch
screenshots. VNC was only ever temporary: it was needed until SSH
worked, and then it was switched off.

### Keeping VNC off the network

Workstation's VNC server was found listening on **all** interfaces
(`0.0.0.0` and `::`). The Windows Firewall's defaults on the server
couldn't be relied on to block it. That matters: VNC's password check
is weak (DES, at most 8 characters), the session isn't encrypted, and
the installer's shell is a root prompt. So, before the VM was ever
powered on, four measures were put in place:

1. an inbound **block** rule for the VNC port (Windows Firewall doesn't
   filter loopback, so local connections still work),
2. a random VNC password, stored encrypted and never displayed,
3. a client that refuses to connect anywhere but loopback,
4. and the VNC settings removed from the `.vmx` as soon as SSH worked.

```powershell
New-NetFirewallRule -Name LabOps-Block-VNC-5971 -Direction Inbound `
    -Protocol TCP -LocalPort 5971 -Action Block -Profile Any
```

```ini
RemoteDisplay.vnc.enabled = "TRUE"
RemoteDisplay.vnc.port = "5971"
RemoteDisplay.vnc.password = "..."      # all three removed once SSH worked
```

The block itself wasn't tested from another machine on the home LAN;
a `Test-NetConnection` to port 5971 from outside, expected to fail,
would have confirmed it.

### A VNC client in under 200 lines of PowerShell

The protocol (RFB) is simple enough to implement in under 200 lines: a
version handshake, DES challenge-response for the password, a "key
event" message per key, and raw pixel rectangles for screenshots.
The first run reported a 0 × 0 screen. The server had reported
1024 × 768, but PowerShell's `-shl` on a `[byte]` *stays a byte*, so
`[byte]4 -shl 8` came out as 0, and so did 1024 and 768. The fix was
to multiply instead of shift.

The first screenshot:

![FreeBSD 15.1 installer welcome screen, captured over VNC]({{ '/assets/img/gallery/fbsdrtr1-installer-welcome.png' | relative_url }})

Before anything long was typed, a single line of awkward characters
checked the keyboard mapping: `"`, `$`, `|`, `{}`, `\`, `~` and all
the shifted symbols. Every one arrived correctly.

### A scripted install: `installerconfig`

Pressing keys through menus is fragile. FreeBSD's installer has a
scripted mode, `bsdinstall script <file>`, that is driven by a file
called `installerconfig`. It works like a Red Hat kickstart file: a
preamble of variables, then an optional shell script that runs inside
the new system. So the plan was to choose **Shell** on the welcome
screen, type the file in, and run it.

```sh
PARTITIONS=da0
export nonInteractive="YES"
export COMPONENTS="base"
export BSDINSTALL_PKG_REPOS_DIR=/usr/freebsd-packages/repos/
#!/bin/sh
sysrc hostname="fbsdrtr1.myhomelab.vm.lab"
sysrc ifconfig_vmx0="DHCP"
sysrc sshd_enable="YES"
sysrc dumpdev="NO"
mkdir -p -m 700 /root/.ssh
echo "ssh-ed25519 AAAA... labops@superlab-fbsdrtr1" > /root/.ssh/authorized_keys
chmod 600 /root/.ssh/authorized_keys
printf 'PermitRootLogin prohibit-password\nPasswordAuthentication no\nKbdInteractiveAuthentication no\n' >> /etc/ssh/sshd_config
printf 'boot_multicons="YES"\nconsole="comconsole,efi"\ncomconsole_speed="115200"\nautoboot_delay="3"\n' >> /boot/loader.conf
```

Two lines in it took some reading of the installer's own source code
on the ISO:

- **`BSDINSTALL_PKG_REPOS_DIR`.** The 15.1 disc1 image has no classic
  distribution sets, only base-system *packages* (pkgbase). If
  `DISTRIBUTIONS` is empty, the scripted install uses pkgbase, and this
  variable points it at the package repository on the disc. It's the
  same thing the interactive "Packages → Offline" choice does. Without
  it, the installer tries to fetch from the internet.
- **`COMPONENTS="base"`.** The full base system. The kernel and the
  `minimal` set are always added, so they don't need listing.

The file was typed into the installer's shell as a heredoc, and its
SHA-256 inside the VM was compared with that of the host copy. The
hashes matched, so the file had arrived byte for byte:

![The installerconfig heredoc typed over VNC, and its sha256 matching the host copy]({{ '/assets/img/gallery/fbsdrtr1-installerconfig-sha256.png' | relative_url }})

Before running it, one check confirmed that the disk really was `da0`:

```text
# sysctl kern.disks; camcontrol devlist; ifconfig -l
kern.disks: da0 cd0
<NECVMWar VMware SATA CD01 1.00>   at scbus3 target 0 lun 0 (pass0,cd0)
<VMware, VMware Virtual S 1.0>     at scbus32 target 0 lun 0 (pass1,da0)
vmx0 vmx1 vmx2 lo0
```

```sh
bsdinstall script /tmp/installerconfig; echo INSTALL-RC=$?
```

The install pulled 214 packages from the disc in under a minute and
returned `INSTALL-RC=0`:

![bsdinstall finishing: Installation Completed, INSTALL-RC=0]({{ '/assets/img/gallery/fbsdrtr1-install-complete.png' | relative_url }})

### First boot, and the first SSH login

After `poweroff`, the ISO was disconnected in the `.vmx` and the VM was
started again. It booted from its own disk, generated its SSH host
keys, and showed a login prompt:

![FBSDRTR1 first boot from disk: host keys generated, sshd started, login prompt]({{ '/assets/img/gallery/fbsdrtr1-first-boot.png' | relative_url }})

The fingerprint printed on the VM console provides an independent
reference for the server's SSH host key. The first SSH connection was
accepted **only** after its fingerprint matched that reference:

```text
256 SHA256:IlyT…bsVZU 192.168.x.y (ED25519)   <- same as the console
```

And then: `Permission denied (publickey)`. A debug `sshd` on a spare
port showed that the server *accepted* the key (`Postponed publickey`)
and the client then hung up instead of signing. The cause was on the
Windows side. The key had been generated with `ssh-keygen -N '""'`, and
PowerShell 7 passes `'""'` to a native program as two literal
quote characters. So the "empty" passphrase was actually `""`, and the
client, running in batch mode, couldn't prompt for it. In PowerShell,
`-N ''` is the correct way to pass an empty argument. One
`ssh-keygen -p` later:

```text
FreeBSD fbsdrtr1.myhomelab.vm.lab 15.1-RELEASE FreeBSD 15.1-RELEASE releng/15.1-n283562-96841ea08dcf GENERIC amd64
uid=0(root) gid=0(wheel) groups=0(wheel),5(operator)
```

From here on, everything was done over SSH. Every command and its
output went into a session log, which is where the outputs below come
from.

## 4. VLAN subinterfaces on the trunk vNICs, step by step

### The idea

A **trunk** port carries frames for several VLANs on one link. Each
frame has a 4-byte 802.1Q tag that says which VLAN it belongs to.
FreeBSD handles this with the `vlan(4)` driver, which creates one
pseudo-interface per VLAN:

- the **parent** (`vmx1`) is the physical (here virtual) card. It is
  brought *up*, gets the large MTU, and gets **no IP address**;
- each **child** (`vmx1.10`, `vmx1.20`, …) is a separate interface
  with its own IP address and MTU. Anything sent through `vmx1.10`
  leaves `vmx1` tagged with VLAN 10. Anything arriving on `vmx1` with
  tag 10 is handed to `vmx1.10`.

The name `vmx1.10` simply follows the `parent.tag` convention, which
is what `rc.conf` uses when it creates the interfaces automatically.
On the other side of VMnet10, the nested ESXi hosts' distributed switch
will tag and untag the same VLAN IDs, and VMnet10 itself passes the
tagged frames through untouched (the pilot proved that, 9000-byte
frames included). VMnet11 will do the same for Region 2's hosts. The
two are separate virtual switches, so the two regions' VLANs meet only
at the router.

### Step 1: does the kernel support VLANs?

```sh
sysctl -n kern.conftxt | grep -E "device[[:space:]]+(vlan|pf)$"
# device	vlan              <- compiled into GENERIC, nothing to load
ls /boot/kernel | grep -E "^if_vlan|^pf\.ko"
# if_vlan.ko                <- also shipped as a module; only needed if built without it
# pf.ko                     <- pf is a module; rc.conf's pf_enable loads it
```

On the stock GENERIC kernel, VLAN support is built in. With a custom
kernel that leaves it out, `kldload if_vlan` loads it now, and
`if_vlan_load="YES"` in `/boot/loader.conf` loads it at every boot.

### Step 2: what can the card do?

```sh
ifconfig -m vmx1
```

```text
vmx1: flags=1008802<BROADCAST,SIMPLEX,MULTICAST,LOWER_UP> metric 0 mtu 1500
	options=4e403bb<RXCSUM,TXCSUM,VLAN_MTU,VLAN_HWTAGGING,JUMBO_MTU,VLAN_HWCSUM,TSO4,TSO6,VLAN_HWTSO,...>
	capabilities=4f507bb<RXCSUM,TXCSUM,VLAN_MTU,VLAN_HWTAGGING,JUMBO_MTU,VLAN_HWCSUM,TSO4,TSO6,LRO,VLAN_HWFILTER,VLAN_HWTSO,...>
```

What to look for: the card is **down** with no address (as it should be
out of the box), and it supports:

- `VLAN_MTU`: a tagged frame may be 4 bytes longer than the MTU, so the
  child interfaces keep the full MTU;
- `VLAN_HWTAGGING`: the card (here, the VMXNET3 device) inserts and
  strips tags itself;
- `JUMBO_MTU`: MTU above 1500. This design runs vMotion, vSAN and the
  NSX TEP VLANs at 9000 (the NSX overlay needs at least 1600, 1700
  recommended; 9000 is the lab's choice).

### Step 3: build one VLAN by hand (runtime, not persistent)

First the parent: up, with the jumbo MTU, and TSO/LRO switched off:

```sh
ifconfig vmx1 mtu 9000 -tso -lro -vlanhwtso up
```

```text
vmx1: flags=1008843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST,LOWER_UP> metric 0 mtu 9000
	options=4e000bb<RXCSUM,TXCSUM,VLAN_MTU,VLAN_HWTAGGING,JUMBO_MTU,VLAN_HWCSUM,...>
```

LRO merges received packets into larger ones to save CPU on a host
that is the traffic's destination; a router must not **forward** those
merged packets as they are. TSO, its sending-side counterpart, was
switched off with it to keep offloads out of the picture: `-tso -lro`
on the card, `-vlanhwtso` for the VLAN path.

Then a child for VLAN 10. `create` makes it, `vlan` and `vlandev` say
which tag and which parent, and the second command gives it its
address:

```sh
ifconfig vmx1.10 create vlan 10 vlandev vmx1
ifconfig vmx1.10 inet 10.100.10.1/24 mtu 1500 up
ifconfig vmx1.10
```

```text
vmx1.10: flags=1008843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST,LOWER_UP> metric 0 mtu 1500
	ether 00:0c:29:bf:48:07
	inet 10.100.10.1 netmask 0xffffff00 broadcast 10.100.10.255
	groups: vlan
	vlan: 10 vlanproto: 802.1q vlanpcp: 0 parent interface: vmx1
```

And a second one, VLAN 20, this time **without** an `mtu`:

```sh
ifconfig vmx1.20 create vlan 20 vlandev vmx1
ifconfig vmx1.20 inet 10.100.20.1/24 up
```

```text
vmx1.20: ... mtu 9000
	vlan: 20 vlanproto: 802.1q vlanpcp: 0 parent interface: vmx1
10.100.10.0/24     link#5             U           vmx1.10
10.100.20.0/24     link#6             U           vmx1.20
```

This illustrates the MTU rule worth remembering: **a VLAN child
inherits the parent's MTU** unless one is set. VLAN 20 (vMotion)
should be 9000, so it inherits. VLAN 10 (management) is pinned to 1500
explicitly. Each child gets its own connected route, which is all the
router needs to forward between them.

### Step 4: prove the frames really leave tagged

There's nothing on the far side of the trunk yet, but a router can
still prove its tagging. Pinging a nonexistent address on each VLAN
while capturing on the **parent** shows it: the ARP requests must leave
with the right tags.

```sh
(tcpdump -l -nei vmx1 -c 4 "vlan and arp" > /tmp/tag.txt 2>/dev/null &)
ping -c1 -t1 10.100.10.50; ping -c1 -t1 10.100.20.50
cat /tmp/tag.txt
```

```text
00:0c:29:bf:48:07 > ff:ff:ff:ff:ff:ff, ethertype 802.1Q (0x8100), length 46: vlan 10, p 0, ethertype ARP (0x0806), Request who-has 10.100.10.50 tell 10.100.10.1, length 28
00:0c:29:bf:48:07 > ff:ff:ff:ff:ff:ff, ethertype 802.1Q (0x8100), length 46: vlan 20, p 0, ethertype ARP (0x0806), Request who-has 10.100.20.50 tell 10.100.20.1, length 28
```

`ethertype 802.1Q (0x8100) ... vlan 10` and `vlan 20`: tagged, on the
right VLANs. This took three attempts, and both failures are worth
knowing:

1. **The filter `arp` alone matched nothing.** On a trunk, the frame's
   EtherType is 0x8100 (the VLAN tag), not ARP. tcpdump has to be told
   to look *inside* the tag: `vlan and arp`.
2. **The output file stayed empty.** tcpdump buffers output that goes
   to a file until it exits. `-l` makes it line-buffered.

The two hand-made interfaces were then destroyed
(`ifconfig vmx1.10 destroy`), so the reboot test below would show only
what the configuration file creates.

### Step 5: make it permanent in `/etc/rc.conf`

FreeBSD's network startup reads three kinds of variables for this.
They are set with `sysrc`, which edits `rc.conf` safely and prints each
change:

```sh
sysrc ifconfig_vmx0="DHCP -tso -lro"                       # the WAN, for comparison: DHCP, offloads off too
sysrc ifconfig_vmx1="up mtu 9000 -tso -lro -vlanhwtso"     # the parent: up, jumbo, no offloads, no IP
sysrc vlans_vmx1="10 20 30 40 50 60"                       # create vmx1.10 ... vmx1.60
sysrc ifconfig_vmx1_10="inet 10.100.10.1/24 mtu 1500"      # one line per child
sysrc ifconfig_vmx1_20="inet 10.100.20.1/24"               # (inherits 9000)
sysrc ifconfig_vmx1_30="inet 10.100.30.1/24"
sysrc ifconfig_vmx1_40="inet 10.100.40.1/24 mtu 1500"
sysrc ifconfig_vmx1_50="inet 10.100.50.1/24 mtu 1500"
sysrc ifconfig_vmx1_60="inet 10.100.60.1/24"
```

```text
ifconfig_vmx1:  -> up mtu 9000 -tso -lro -vlanhwtso
vlans_vmx1:  -> 10 20 30 40 50 60
ifconfig_vmx1_10:  -> inet 10.100.10.1/24 mtu 1500
...
```

How the names fit together:

| Variable | Meaning |
|---|---|
| `ifconfig_vmx1` | Options for the parent. No `inet`, so no address. `up` matters: without an `ifconfig_` line the parent stays down and so do its children |
| `vlans_vmx1` | The list of VLAN IDs to create on `vmx1`. A plain number `N` creates `vmx1.N` with tag N |
| `ifconfig_vmx1_10` | Options for `vmx1.10`. The dot in the interface name becomes an underscore in the variable name |

(A list entry can also be a *name* instead of a number, with
`create_args_<name>="vlan 10"` giving the tag. That's useful for
descriptive names like `mgmt0`. This build keeps the numbers, so each
interface name shows its VLAN ID.)

### Step 6: the second trunk, the same way

`vmx2` on VMnet11 carries Region 2's four VLANs:

```sh
sysrc ifconfig_vmx2="up mtu 9000 -tso -lro -vlanhwtso"
sysrc vlans_vmx2="10 20 30 50"
sysrc ifconfig_vmx2_10="inet 172.16.10.1/24 mtu 1500"
sysrc ifconfig_vmx2_20="inet 172.16.20.1/24"
sysrc ifconfig_vmx2_30="inet 172.16.30.1/24"
sysrc ifconfig_vmx2_50="inet 172.16.50.1/24 mtu 1500"
```

The same capture on `vmx2`, taken after the cold boot in section 7:

```text
00:0c:29:bf:48:11 > ff:ff:ff:ff:ff:ff, ethertype 802.1Q (0x8100), length 46: vlan 10, p 0, ethertype ARP (0x0806), Request who-has 172.16.10.50 tell 172.16.10.1, length 28
00:0c:29:bf:48:11 > ff:ff:ff:ff:ff:ff, ethertype 802.1Q (0x8100), length 46: vlan 50, p 0, ethertype ARP (0x0806), Request who-has 172.16.50.50 tell 172.16.50.1, length 28
```

### Further reading

- [FreeBSD Handbook: VLANs](https://docs.freebsd.org/en/books/handbook/advanced-networking/#network-vlan):
  the `vlans_` and `create_args_` method in `rc.conf` used above,
  including named VLAN interfaces.
- [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4):
  the driver itself, its MTU handling, and the hardware tagging
  capabilities that `ifconfig -m` reports.
- [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5):
  the reference for `vlans_<interface>`, `ifconfig_<interface>` and
  `gateway_enable`.
- [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8):
  the `create`, `vlan`, `vlandev`, `mtu` and `-tso`/`-lro`/`-vlanhwtso`
  options used in Step 3.

## 5. Routing, NAT and the firewall

Routing between the VLANs is one line, `gateway_enable="YES"`
(`net.inet.ip.forwarding=1`). The firewall is `pf`. Its ruleset is the
one from the design, with SSH and ping on the WAN limited to the home
LAN:

```text
# /etc/pf.conf - FBSDRTR1
ext_if   = "vmx0"
home_net = "192.168.x.0/24"            # the home LAN
lab_nets = "{ 10.100.0.0/16, 172.16.0.0/16 }"

set skip on lo0

# Lab -> internet: NAT behind the WAN address. Lab <-> home LAN is routed, not NATed.
nat on $ext_if inet from $lab_nets to ! $home_net -> ($ext_if)

block in on $ext_if
pass in on $ext_if inet proto tcp  from $home_net to ($ext_if) port 22
pass in on $ext_if inet proto icmp from $home_net to ($ext_if) icmp-type echoreq
pass in on $ext_if inet from $home_net to $lab_nets   # home LAN reaches the lab via a static route
pass in on ! $ext_if                                  # any-to-any between lab VLANs (it's a lab)
pass out
```

The VLANs are separate broadcast domains, not security zones: this
policy lets any lab VLAN reach any other, and the whole home LAN reach
the lab. Restricting traffic between VLANs is worth doing before more
VMs depend on the router.

```sh
sysrc gateway_enable="YES" pf_enable="YES" pf_rules="/etc/pf.conf" pflog_enable="YES" ntpd_enable="YES"
```

**FreeBSD 15 gotcha:** `pfctl -nf /etc/pf.conf` (a dry run: parse,
don't load) failed with `Failed to open netlink`. In 15, `pfctl` talks
to the kernel over netlink even to check syntax, so the `pf` module has
to be loaded first. `kldload pf` loads it without enabling filtering.
Then the dry run printed the expanded rules (two NAT rules, seven
filter rules) and `SYNTAX-OK`.

## 6. VMware Tools: `open-vm-tools` from the package repository

The offline installer only carries the base system. VMware Tools are
available from the ports tree as a binary package, and now that the WAN
side has an address and a default route, the router can fetch the
package itself. (This is the router's own traffic leaving `vmx0`, so
no NAT is involved.)

Why bother on a router? Two reasons, both about the host rather than
the guest:

- **A clean shutdown from Windows.** Before the server reboots back
  into the Hyper-V lab, every Workstation VM has to be shut down. With
  Tools running, `vmrun stop ... soft` asks the guest to power itself
  off. Without them, the host's only option is a hard power-off
  (short of an SSH session).
- **The guest's IP from the host.** `vmrun getGuestIPAddress` lets
  scripts find the VM without hard-coding an address.

There are two flavors of the package. The plain one pulls in X11 for
the desktop helpers. A headless router wants `-nox11`:

```sh
pkg install -y open-vm-tools-nox11
sysrc vmware_guestd_enable="YES"
service vmware-guestd start
```

`pkg` fetched it from the `FreeBSD-ports` repository with its
dependencies: `open-vm-kmod`, `glib`, `python312` and a handful of
libraries. That's about 5.5 MiB for the tools themselves, plus their
dependencies. The kernel-module package drops two modules into
`/boot/modules`, and both were loaded after the next boot:

```text
# kldstat | grep vm
 4    1 0xffffffff83118000     44b0 vmmemctl.ko     <- memory balloon driver
 5    1 0xffffffff8311d000     4c18 vmblock.ko
```

The daemon is `vmtoolsd` with four plugins: `guestInfo`, `powerOps`,
`timeSync` and `vmbackup`. A check from both sides:

```text
# inside the guest
# vmware-toolbox-cmd -v
13.1.0.0.25218885
# vmware-rpctool "info-get guestinfo.ip"
192.168.x.y

# on the Windows host
PS> vmrun checkToolsState  V:\VMWare\FBSDRTR1\FBSDRTR1.vmx
running
PS> vmrun getGuestIPAddress V:\VMWare\FBSDRTR1\FBSDRTR1.vmx -wait
192.168.x.y
```

**Use `-wait` straight after a boot.** Without it, `getGuestIPAddress`
fails with "VMware Tools are not running" if the daemon hasn't
registered yet. With it, the call blocks until Tools report in. Here,
that took 51 seconds after `vmrun start`.

**Leave Tools time sync off.** `vmware-toolbox-cmd timesync status`
says `Disabled`, and that's intended. `ntpd` already owns the clock
(section 8 explains why that mattered), and two programs adjusting the
same clock fight each other.

### Proving the clean shutdown

The point of the exercise is a soft stop from the host, so that's the
test:

```text
PS> vmrun -T ws stop  V:\VMWare\FBSDRTR1\FBSDRTR1.vmx soft    # returned after 9 s
PS> vmrun list
Total running VMs: 0
PS> vmrun -T ws start V:\VMWare\FBSDRTR1\FBSDRTR1.vmx nogui
```

The guest logged it as a normal shutdown, not a crash:

```text
Nov 21 22:38:55 fbsdrtr1 shutdown[2674]: power-down by root:
```

After 39 seconds of uptime, all 15 interfaces (three NICs, ten VLAN
subinterfaces, `lo0` and `pflog0`) were back up, with forwarding on and
`pf` enabled.

## 7. The test that matters: a cold boot

Root was given a console password (generated, piped over SSH, never
shown). The VM was then powered off, the VNC settings were deleted from
the `.vmx`, and it was cold-started with nothing configured by hand:

```text
 5:46PM  up 16 secs, 0 users, load averages: 0.14, 0.03, 0.01

vmx1.10 vmx1.20 vmx1.30 vmx1.40 vmx1.50 vmx1.60 vmx2.10 vmx2.20 vmx2.30 vmx2.50

vmx0:    mtu 1500   inet 192.168.x.y   (same DHCP lease as before)
vmx1:    mtu 9000   (no address)
vmx2:    mtu 9000   (no address)
vmx1.10: mtu 1500   inet 10.100.10.1   vlan: 10 parent interface: vmx1
vmx1.20: mtu 9000   inet 10.100.20.1   vlan: 20 parent interface: vmx1
vmx1.30: mtu 9000   inet 10.100.30.1   vlan: 30 parent interface: vmx1
vmx1.40: mtu 1500   inet 10.100.40.1   vlan: 40 parent interface: vmx1
vmx1.50: mtu 1500   inet 10.100.50.1   vlan: 50 parent interface: vmx1
vmx1.60: mtu 9000   inet 10.100.60.1   vlan: 60 parent interface: vmx1
vmx2.10: mtu 1500   inet 172.16.10.1   vlan: 10 parent interface: vmx2
vmx2.20: mtu 9000   inet 172.16.20.1   vlan: 20 parent interface: vmx2
vmx2.30: mtu 9000   inet 172.16.30.1   vlan: 30 parent interface: vmx2
vmx2.50: mtu 1500   inet 172.16.50.1   vlan: 50 parent interface: vmx2

net.inet.ip.forwarding: 1
Status: Enabled for 0 days 00:00:09
```

(The `ifconfig` output is condensed to one line per interface.) Every
VLAN, every MTU, forwarding and `pf` came up from `rc.conf` alone.

### Checking NAT before a client exists

No lab VM exists yet to test NAT from. But a NAT rule matches *any*
packet leaving the WAN with a lab source address, including one the
router sends itself. So the router can ping out with a lab address as
the source. The `ping -c3` output is from the first run. The state
table was read right after a second, shorter run (`ping -c2`), and held
one such entry per ping process; one of them is shown:

```sh
ping -c3 -S 10.100.40.1 1.1.1.1
pfctl -ss | grep 1.1.1.1
```

```text
3 packets transmitted, 3 packets received, 0.0% packet loss
all icmp 192.168.x.y:36426 (10.100.40.1:267) -> 1.1.1.1:8       0:0
```

The state entry shows the translation: the original source
`10.100.40.1` in parentheses, sent out as the WAN address, and all
three replies came back. This checks the translation only for traffic
the router sends itself; it doesn't exercise the forwarding path, which
waits for R1DC1.

## 8. One more trap: the clock was 8 hours off during the install

The installer's last line said `Installation Completed at ... 09:37:11
UTC`. That was the host's *local* time, not UTC. Here, Workstation's
virtual real-time clock followed the Windows host's local time zone, and
FreeBSD assumes by default that the hardware clock is UTC. On the
first boot, something stepped the clock to the right time, but relying
on that isn't good enough for a box whose logs will be compared with
everything else's. Two fixes:

```ini
rtc.diffFromUTC = "0"          # in the .vmx: present the virtual RTC as UTC
```

```sh
sysrc ntpd_sync_on_start="YES" # let ntpd step a large offset at boot instead of refusing
```

After one more cold boot, the guest read `17:48:18` UTC at 19 seconds
of uptime, the same second as the host's UTC clock.

## 9. Snapshot, and the config in the repo

A Workstation snapshot, `01-baseline-vlans-pf-nat`, marks this
known-good state. `rc.conf`, `pf.conf` and `loader.conf` have been
copied into the LabOps repository. Once the Git server exists, they'll
live there and be deployed with Ansible.

## Where things stand

| Item | State |
|---|---|
| FBSDRTR1 | FreeBSD 15.1-RELEASE, 2 vCPU / 2 GB / 16 GB, `V:\VMWare\FBSDRTR1` |
| WAN (`vmx0`, VMnet0) | DHCP from the home router; reservation requested so the address never changes |
| Region 1 trunk (`vmx1`, VMnet10) | MTU 9000, six VLAN subinterfaces (10-60), tagging verified with tcpdump |
| Region 2 trunk (`vmx2`, VMnet11) | MTU 9000, four VLAN subinterfaces (10/20/30/50), tagging verified |
| Routing / NAT / firewall | Forwarding on; `pf` with 2 NAT + 7 filter rules; NAT checked with a lab-sourced ping from the router itself |
| Access | SSH with a key only (root, `prohibit-password`, a single-owner lab choice; a named admin account with `doas` would give better accountability); host key pinned from the console fingerprint; serial console on a named pipe as fallback |
| VMware Tools | `open-vm-tools-nox11` 13.1.0; host sees the guest IP; soft stop from the host tested (clean guest shutdown) |
| Clock | Virtual RTC in UTC, ntpd syncing (Tools time sync left off) |
| Install VNC | Removed from the `.vmx`; the temporary firewall rule deleted (the block was never tested from outside) |
| Snapshot | `01-baseline-vlans-pf-nat` |
| Not tested yet | Forwarding for a real client on a VLAN, jumbo frames *through* the router, and reaching the lab from the home LAN (needs a static route there). All three need the next VM |

## What's next

The domain controller, **R1DC1**, on VLAN 40. It's the first client
behind this router, so it will be the first true test of forwarding
and NAT for a client, and it will provide DNS for everything that
comes after it. Once it exists, the router will use it for DNS instead
of the home router.

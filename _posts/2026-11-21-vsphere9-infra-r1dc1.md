---
title: "Building the Domain Controller: Active Directory, DNS, NTP and a Lab CA"
author: uzrg
date: 2026-11-21 12:00:00 +0800
categories: [Blogging, Homelab, Virtualization, VMware, vSphere]
tags: [VMware, vSphere, VMware Workstation, Windows Server 2025, Active Directory, DNS, NTP, AD CS, VLAN, 802.1Q, autounattend, IMAPI2, vmrun, PowerShell, AI Agent]
pin: false
---

# Executive summary

**Goal.** Build R1DC1, the lab's domain controller, DNS server, time
source and certificate authority. Nearly everything that follows
depends on it.

**Outcome.** Windows Server 2025 was installed unattended from an answer
file. R1DC1 now hosts a new forest, `myhomelab.vm.lab`, and provides DNS
for every planned name (all 32 records checked), the lab's time source
(no client has synced from it yet), and a certificate authority. As the
router's first real client, it also confirmed that VLAN tagging and
internet access work.

**What didn't go to plan.** A few automation steps needed manual
intervention, though none affected the build. The new VMware Tools CD
has a single 64-bit installer instead of a separate one, so the
first-logon script couldn't find it and Tools were installed manually.
Promoting the server to domain controller cut the agent's connection
mid-command. That left two scripts in the guest that held the recovery
(DSRM) password; both were found and deleted. The cleanup command that
followed briefly ran away before it was stopped. Finally, the clock
jumped 8 hours during Setup, so a few log entries carry the wrong date.

**Risk.** Low for the home network. Within the lab, R1DC1 is a single
point of failure for logins, DNS, time and certificates. This is
accepted for now, but it makes AD and CA backups a priority. As an extra
safety precaution, a temporary Windows Firewall rule on the host,
`LabOps-Block-VNC-5972`, blocked network connections to the VM's install
console (VNC on port 5972), so only the server itself could reach it.
The rule was removed after the install. Nobody tested the block from
another machine. The router now resolves names through R1DC1. Without
R1DC1 it still routes and performs NAT, but its own lookups fail; R1DC1
therefore starts after the router and must stay up. Three items remain
unproven: traffic between lab VLANs, jumbo frames through the router and
access to the lab from the home LAN.

---

# The second VM: the lab's identity and DNS server

The [FreeBSD router]({% post_url
2026-11-21-vsphere9-infra-freebsd-router %}) gave every lab VLAN a
gateway, but no VLAN had a client yet. The next VM is **R1DC1**, and
most of what follows depends on it:

- **DNS.** VCF bring-up refuses to start unless every appliance and host
  resolves forward and reverse. All of those records live here.
- **NTP.** ESXi, vCenter, NSX and the VCF appliances all take time from
  this one address.
- **Active Directory.** Logins for vCenter (later through ADFS), for
  Grafana and for the other Windows servers.
- **AD CS.** The lab CA: certificates for ADFS, for Logstash's mutual
  TLS and for rehearsing vCenter certificate replacement.

It's also the first real client behind the router, so it could close
some of the checks the router post left open.

| Item | Value |
|---|---|
| Name | `R1DC1.myhomelab.vm.lab` |
| OS | Windows Server 2025 Standard (Desktop Experience), **unactivated** |
| Size | 2 vCPU, 4 GB RAM, 60 GB thin NVMe disk |
| Network | One vmxnet3 vNIC on VMnet10 (the Region 1 trunk), VLAN 40 tagged **inside the guest** |
| Address | 10.100.40.10/24, gateway 10.100.40.1 (FBSDRTR1) |
| Roles | AD DS (new forest `myhomelab.vm.lab`, NetBIOS `MYHOMELAB`), DNS, NTP for the lab, Enterprise Root CA |

Four decisions came first:

- **Unactivated.** The Hyper-V lab activates guests with AVMA keys, but
  AVMA only works on a Hyper-V Datacenter host. Setup uses Microsoft's
  public KMS client key, and there's no KMS server, so the OS stays in
  notification mode. That's acceptable for a lab.
- **NetBIOS name `MYHOMELAB`**, the same as the Hyper-V lab. The two
  forests never run at the same time (the server boots one lab or the
  other) and will never trust each other.
- **The clock is UTC everywhere** (section 3).
- **AD CS now**, so the CA is ready before the next VM, R1ADFS1, needs
  its certificate.

As in the rest of the series, an AI agent did the hands-on work and kept
the log. The lab's owner made the decisions.

## 1. Before the first click: three facts worth checking

**Which guest OS ID?** A Workstation VM's `.vmx` file names the guest
type with an internal ID, and the IDs run one generation behind the
product names. The strings in Workstation 26's own binaries settle it:

| `guestOS` ID | Workstation shows |
|---|---|
| `windows2019srvNext-64` | Windows Server 2022 |
| `windows2022srvNext-64` | **Windows Server 2025** |
| `windows2025srvNext-64` | Windows Server 2028 |

Picking the obvious-looking `windows2025srvNext-64` would have
described a Windows Server release that doesn't exist yet.

**Which drivers are inbox?** Windows Server 2025 ships its own
`vmxnet3` driver (1.8.17), so the paravirtual NIC works without a
driver disk. PVSCSI is inbox too, but its driver (1.3.15) dates from
2018, so the disk uses a virtual **NVMe** controller instead; the inbox
`stornvme` driver handles it in Setup with nothing to load.

**Which edition is on the ISO?** It contains four images: Standard and
Datacenter, each as Core and Desktop Experience. Index 2 is Standard
(Desktop Experience). There's no `ei.cfg`, so the answer file has to
supply a key.

## 2. Installing without a keyboard

For the FreeBSD router, the agent typed the installer commands in over
Workstation's built-in VNC console. Windows Setup has a cleaner way in:
it looks for **`autounattend.xml`** in the root of every removable
drive.

### What goes into the answer file

An answer file is XML, split into *passes* that Setup runs in order.
Each pass holds *components*, named after the part of Windows they
configure. R1DC1's uses three:

- **windowsPE** runs from the install media, before Windows is on the
  disk: language, the GPT layout (EFI, MSR and Windows partitions),
  which image to install (index 2), and the product key. The key is
  Microsoft's public KMS client key for Windows Server 2025 Standard.
- **specialize** runs on the first boot from the disk, before anyone
  logs on: the computer name, the UTC time zone and two registry
  settings: `RealTimeIsUniversal` (section 3) and
  `DoNotOpenServerManagerAtLogon`.
- **oobeSystem** answers the out-of-box screens: the administrator
  password, one autologon, settings that hide the OOBE pages and a
  first-logon command that looks for the first-logon script on drives D:
  through I: (the script is also on the answer ISO) and runs it.

The full file follows, minus its header comment. The password is a
placeholder in the template, filled in only when the ISO is built:

{% raw %}
```xml
<?xml version="1.0" encoding="utf-8"?>
<unattend xmlns="urn:schemas-microsoft-com:unattend" xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State">
  <settings pass="windowsPE">
    <component name="Microsoft-Windows-International-Core-WinPE" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
      <SetupUILanguage><UILanguage>en-US</UILanguage></SetupUILanguage>
      <InputLocale>en-US</InputLocale>
      <SystemLocale>en-US</SystemLocale>
      <UILanguage>en-US</UILanguage>
      <UserLocale>en-US</UserLocale>
    </component>
    <component name="Microsoft-Windows-Setup" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
      <DiskConfiguration>
        <Disk wcm:action="add">
          <DiskID>0</DiskID>
          <WillWipeDisk>true</WillWipeDisk>
          <CreatePartitions>
            <CreatePartition wcm:action="add"><Order>1</Order><Type>EFI</Type><Size>260</Size></CreatePartition>
            <CreatePartition wcm:action="add"><Order>2</Order><Type>MSR</Type><Size>16</Size></CreatePartition>
            <CreatePartition wcm:action="add"><Order>3</Order><Type>Primary</Type><Extend>true</Extend></CreatePartition>
          </CreatePartitions>
          <ModifyPartitions>
            <ModifyPartition wcm:action="add"><Order>1</Order><PartitionID>1</PartitionID><Format>FAT32</Format><Label>System</Label></ModifyPartition>
            <ModifyPartition wcm:action="add"><Order>2</Order><PartitionID>2</PartitionID></ModifyPartition>
            <ModifyPartition wcm:action="add"><Order>3</Order><PartitionID>3</PartitionID><Format>NTFS</Format><Label>Windows</Label><Letter>C</Letter></ModifyPartition>
          </ModifyPartitions>
        </Disk>
      </DiskConfiguration>
      <ImageInstall>
        <OSImage>
          <InstallFrom>
            <MetaData wcm:action="add"><Key>/IMAGE/INDEX</Key><Value>2</Value></MetaData>
          </InstallFrom>
          <InstallTo><DiskID>0</DiskID><PartitionID>3</PartitionID></InstallTo>
        </OSImage>
      </ImageInstall>
      <UserData>
        <AcceptEula>true</AcceptEula>
        <FullName>LabOps</FullName>
        <Organization>myhomelab</Organization>
        <ProductKey><Key>TVRH6-WHNXV-R9WG3-9XRFY-MY832</Key><WillShowUI>OnError</WillShowUI></ProductKey>
      </UserData>
    </component>
  </settings>
  <settings pass="specialize">
    <component name="Microsoft-Windows-Shell-Setup" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
      <ComputerName>R1DC1</ComputerName>
      <TimeZone>UTC</TimeZone>
      <RegisteredOwner>LabOps</RegisteredOwner>
      <RegisteredOrganization>myhomelab</RegisteredOrganization>
    </component>
    <component name="Microsoft-Windows-Deployment" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
      <RunSynchronous>
        <!-- The VM's RTC is UTC (rtc.diffFromUTC = 0): tell Windows so -->
        <RunSynchronousCommand wcm:action="add"><Order>1</Order>
          <Path>reg add HKLM\SYSTEM\CurrentControlSet\Control\TimeZoneInformation /v RealTimeIsUniversal /t REG_DWORD /d 1 /f</Path></RunSynchronousCommand>
        <!-- Server Manager must not pop up on the autologon -->
        <RunSynchronousCommand wcm:action="add"><Order>2</Order>
          <Path>reg add HKLM\SOFTWARE\Microsoft\ServerManager /v DoNotOpenServerManagerAtLogon /t REG_DWORD /d 1 /f</Path></RunSynchronousCommand>
      </RunSynchronous>
    </component>
  </settings>
  <settings pass="oobeSystem">
    <component name="Microsoft-Windows-Shell-Setup" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS">
      <UserAccounts>
        <AdministratorPassword><Value>{{ADMIN_PASSWORD}}</Value><PlainText>true</PlainText></AdministratorPassword>
      </UserAccounts>
      <AutoLogon>
        <Enabled>true</Enabled>
        <LogonCount>1</LogonCount>
        <Username>Administrator</Username>
        <Password><Value>{{ADMIN_PASSWORD}}</Value><PlainText>true</PlainText></Password>
      </AutoLogon>
      <OOBE>
        <HideEULAPage>true</HideEULAPage>
        <HideLocalAccountScreen>true</HideLocalAccountScreen>
        <HideOnlineAccountScreens>true</HideOnlineAccountScreens>
        <HideWirelessSetupInOOBE>true</HideWirelessSetupInOOBE>
        <ProtectYourPC>3</ProtectYourPC>
      </OOBE>
      <FirstLogonCommands>
        <SynchronousCommand wcm:action="add"><Order>1</Order>
          <CommandLine>cmd /c for %d in (D E F G H I) do @if exist %d:\r1dc1-firstlogon.ps1 powershell.exe -NoProfile -ExecutionPolicy Bypass -File %d:\r1dc1-firstlogon.ps1</CommandLine>
          <Description>Install VMware Tools, then reboot</Description></SynchronousCommand>
      </FirstLogonCommands>
    </component>
  </settings>
</unattend>
```
{% endraw %}

**Note:** This file wipes disk 0 without asking. It's meant for a new VM
with an empty virtual disk; review the disk section before reusing it
anywhere else.

### An answer-file ISO without the ADK

The usual tool for making an ISO, `oscdimg`, comes with the Windows ADK,
which isn't installed here. But Windows has an ISO writer built in, the
`IMAPI2FS` COM object that the old disc-burning feature uses. In
PowerShell the whole job takes 45 lines, about half of which are a small
C# helper that copies the COM stream to a file. The whole script,
`New-LabAnswerIso.ps1`:

```powershell
<#
.SYNOPSIS
  Builds a small data ISO (ISO9660 + Joliet + UDF) from a folder, using Windows' built-in
  IMAPI2FS COM object - no ADK / oscdimg needed. Used for autounattend.xml answer media.
.EXAMPLE
  .\New-LabAnswerIso.ps1 -SourceDir C:\temp\answer -IsoPath V:\VMWare\R1DC1\answer.iso -VolumeName R1DC1_ANSWER
#>
param(
    [Parameter(Mandatory)][string]$SourceDir,
    [Parameter(Mandatory)][string]$IsoPath,
    [string]$VolumeName = 'ANSWER'
)
$ErrorActionPreference = 'Stop'
if (-not ('LabIsoWriter' -as [type])) {
    Add-Type -TypeDefinition @'
using System;
using System.IO;
using System.Runtime.InteropServices.ComTypes;
public static class LabIsoWriter {
    public static void Write(object stream, string path) {
        IStream s = (IStream)stream;
        using (FileStream fs = File.Create(path)) {
            byte[] buf = new byte[65536];
            IntPtr pRead = System.Runtime.InteropServices.Marshal.AllocHGlobal(4);
            try {
                while (true) {
                    s.Read(buf, buf.Length, pRead);
                    int n = System.Runtime.InteropServices.Marshal.ReadInt32(pRead);
                    if (n <= 0) break;
                    fs.Write(buf, 0, n);
                }
            } finally { System.Runtime.InteropServices.Marshal.FreeHGlobal(pRead); }
        }
    }
}
'@
}
if (Test-Path $IsoPath) { throw "$IsoPath exists - refusing to overwrite" }
$fs = New-Object -ComObject IMAPI2FS.MsftFileSystemImage
$fs.FileSystemsToCreate = 7          # ISO9660 | Joliet | UDF
$fs.VolumeName = $VolumeName
$fs.Root.AddTree((Resolve-Path $SourceDir).Path, $false)
$img = $fs.CreateResultImage()
[LabIsoWriter]::Write($img.ImageStream, $IsoPath)
Get-Item $IsoPath | Select-Object FullName, Length
```

The script only builds the image and is deliberately minimal: it
performs no input validation, and a failed run leaves a partial file
that the overwrite guard rejects on the next run, so delete that file
before retrying.

The administrator password is generated on the host and stored encrypted
(DPAPI). It's written into the XML only in a staging folder, which the
build step deleted right after the ISO was made; the ISO itself was
deleted after the install. DPAPI protects only the host's stored copy:
the rendered XML, and the ISO until it was deleted, held the password in
plain text, twice (the administrator account and the autologon). Setup
keeps a copy of the answer file it used in its own working folder,
`%WINDIR%\Panther` (here `C:\Windows\Panther`), and strips the password
values from that copy. A check of it found none left. Where Windows
keeps the autologon password (the Winlogon registry key) wasn't checked.

The VM got three CD drives: the Windows ISO, the answer ISO and
Workstation's VMware Tools ISO (`windows.iso`).

### The one keypress

Windows install media on an EFI machine still asks *"Press any key to
boot from CD or DVD"* and waits about five seconds. The VNC console, set
up the same way as for the router (a temporary firewall block rule and a
client that connects only over loopback) took care of it: the client
connected the moment the VM powered on and sent Enter every 400 ms for
20 seconds. A minute later Setup was running from the answer file with
no questions asked.

![Windows Server Setup running unattended]({{ '/assets/img/gallery/r1dc1-setup-unattended.png' | relative_url }})

### The first-logon script missed VMware Tools

The plan was for the first-logon script to install VMware Tools from
the Tools CD and reboot. It started on time, then logged this:

```text
2026-11-21 23:05:04Z firstlogon start
2026-11-21 23:05:05Z ERROR: VMware Tools CD (setup64.exe) not found
```

![First-logon script can't find setup64.exe]({{ '/assets/img/gallery/r1dc1-firstlogon-no-setup64.png' | relative_url }})

For years, the Windows Tools CD had `setup.exe` (32-bit) and
`setup64.exe`. The Tools 13 CD that ships with Workstation 26 no longer
has `setup64.exe`; it has a single 64-bit `setup.exe` next to
`VMwareToolsUpgrader.exe`. The script now finds the CD by
`VMwareToolsUpgrader.exe` instead. For this VM, the agent ran the
installer over VNC: Win+R, `powershell`, the same silent command line.
That meant teaching the agent's small VNC client to send the Windows
key. The installer exited with 3010 (success, reboot needed).

## 3. The clock: UTC, and a trap during Setup

The router post hit the same problem (its section 8): Workstation's
virtual real-time clock follows the Windows host's local time zone. For
R1DC1, the choice was UTC everywhere:

```ini
# .vmx
rtc.diffFromUTC = "0"                  # present the virtual RTC as UTC
tools.syncTime = "FALSE"               # and keep VMware Tools away from the clock:
time.synchronize.continue = "FALSE"    # no periodic sync,
time.synchronize.restore = "FALSE"     # no one-off syncs after snapshot restore,
time.synchronize.resume.disk = "FALSE" # resume, disk shrink or Tools start-up
time.synchronize.shrink = "FALSE"
time.synchronize.tools.startup = "FALSE"
```

Inside the guest, the answer file sets the time zone to UTC, and its
specialize pass sets `RealTimeIsUniversal = 1`. That tells Windows the
hardware clock is UTC, which isn't Windows' default. That matters on a
DC, because Kerberos tolerates only 5 minutes of skew by default.

Even so, the clock was briefly wrong. Until the specialize pass ran,
Windows read the UTC hardware clock as *local time*, and its clock
jumped 8 hours ahead. The event log shows the correction:

```text
TimeCreated            Old                    New
11/21/2026 11:03:11 PM 11/22/2026 7:03:11 AM  11/21/2026 11:03:11 PM
```

The only side effect was a few System-log events stamped with the next
day's date. They're the reason for some of the `dcdiag` noise in
section 9. After that, the guest clock matched the host's UTC clock to
the second.

## 4. Talking to the guest without a network

The Hyper-V lab uses PowerShell Direct: commands go into the guest over
the hypervisor's own channel, with no guest networking involved.
Workstation's equivalent is **VMware Tools guest operations**. `vmrun`
can copy files in and out, run programs, and list or kill processes, all
authenticated as a guest account:

```powershell
vmrun -T ws -gu Administrator -gp <pw> copyFileFromHostToGuest R1DC1.vmx step.ps1 C:\LabOps\run-1a2b.ps1
vmrun -T ws -gu Administrator -gp <pw> runProgramInGuest     R1DC1.vmx powershell.exe -File C:\LabOps\run-1a2b.ps1
vmrun -T ws -gu Administrator -gp <pw> copyFileFromGuestToHost R1DC1.vmx C:\LabOps\run-1a2b.txt out.txt
```

A small wrapper, `Invoke-R1dc1.ps1`, does those three steps for any
snippet or script file, prints the output and keeps a log. Everything
from here on went through it. The first call confirmed:

```text
Microsoft Windows Server 2025 Standard 10.0.26100
vmxnet3 Ethernet Adapter   1.9.21.0   Broadcom Inc.     <- Tools replaced the inbox 1.8.17
Microsoft Hyper-V Generation Counter   OK               <- VM-GenerationID, see below
TimeZoneKeyName UTC, RealTimeIsUniversal 1
Description: Windows(R) Operating System, VOLUME_KMSCLIENT channel
License Status: Notification
```

The "Hyper-V Generation Counter" deserves a closer look. It's the
**VM-GenerationID** device, and Workstation exposes it under that name.
A DC that sees this ID change, for example after a snapshot revert,
protects itself against USN rollback. It is no substitute for backups,
but it is a useful safeguard.

`vmrun` passes the guest password on its command line, so other admins
on the host could see it while the process runs. That exposure is
accepted within this lab's threat model (one admin, no other users on
the host), and the script says so.

## 5. VLAN 40 inside a Windows guest

VMnet10 is a trunk. In vSphere the port group would tag the frames;
in Workstation there's no per-port VLAN setting, so the guest tags its
own, the way the router does. On Windows that's a property of the NIC
driver, not a subinterface. The Tools vmxnet3 driver has it:

```text
DisplayName         RegistryKeyword  DisplayValue
Jumbo Packet        *JumboPacket     1514
Priority / VLAN tag *PriorityVLANTag Priority & VLAN Enabled
VLAN ID             VlanId
```

```powershell
Rename-NetAdapter -Name Ethernet0 -NewName Lab-VLAN40
Set-NetAdapterAdvancedProperty -Name Lab-VLAN40 -RegistryKeyword VlanId -RegistryValue 40
New-NetIPAddress -InterfaceAlias Lab-VLAN40 -IPAddress 10.100.40.10 -PrefixLength 24 -DefaultGateway 10.100.40.1
Set-DnsClientServerAddress -InterfaceAlias Lab-VLAN40 -ServerAddresses 1.1.1.1   # until DNS runs here
```

### Closing the router's open checks

The router post left three things for a client to prove. R1DC1 settled
one of them: forwarding for a real client, though only from VLAN 40 to
the internet. It also confirmed tagging from a Windows guest.

**Tagging from a Windows guest.** A packet capture on the router's trunk
while R1DC1 pinged its gateway:

```text
00:0c:29:67:88:59 > 00:0c:29:bf:48:07, ethertype 802.1Q (0x8100), length 78: vlan 40, p 0,
    ethertype IPv4, 10.100.40.10 > 10.100.40.1: ICMP echo request
00:0c:29:bf:48:07 > 00:0c:29:67:88:59, ethertype 802.1Q (0x8100), length 78: vlan 40, p 0,
    ethertype IPv4, 10.100.40.1 > 10.100.40.10: ICMP echo reply
```

**Forwarding for a real client.** TCP 443 to 1.1.1.1 worked, DNS through
1.1.1.1 worked, and the router's state table shows the translation:

```text
all udp 192.168.x.y:50767 (10.100.40.10:63572) -> 1.1.1.1:53     MULTIPLE:MULTIPLE
```

**Forwarding between VLANs: not yet.** R1DC1 reached the router's own
addresses on VLANs 10, 20 and 50 and on Region 2's 172.16.10.1, but
those are local to the router, so nothing was forwarded between VLANs.
That needs a second VM on another VLAN, and the ESXi hosts on VLAN 10
will be the first.

**Still open:** jumbo frames *through* the router. VLAN 40 is MTU 1500
by design (a 1472-byte ping with Don't Fragment set reached the
gateway), and the jumbo VLANs only get clients with the nested hosts.
Also open: reaching the lab from the home LAN, which needs a static
route on the home router (section 7).

A snapshot, `01-os-tools-vlan40-prepromo`, marked the last state
before AD.

## 6. A new forest

```powershell
Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools
Install-ADDSForest -DomainName myhomelab.vm.lab -DomainNetbiosName MYHOMELAB `
    -ForestMode Win2025 -DomainMode Win2025 -InstallDns `
    -SafeModeAdministratorPassword $dsrm -NoRebootOnCompletion -Force
```

The forest uses the new 2025 functional levels: every DC this lab will
have (R1DC1 and R2DC1) runs Windows Server 2025. The command returned
`Status: Success`. The wrapper's call, though, ended with
`Error: Unknown error`, and the next call couldn't even copy a file in.

The likely reason: **promotion replaces the local account database.**
The local `Administrator` that `vmrun` had signed in as stopped existing
halfway through the command and became `MYHOMELAB\Administrator`. From
then on, every call needed the domain prefix. The console confirmed that
promotion had finished:

![dcpromo.log: promotion complete]({{ '/assets/img/gallery/r1dc1-promotion-complete.png' | relative_url }})

After a soft reset through VMware Tools, the first boot as a DC showed:

```text
Name  Domain           DomainRole       <- 5 = primary domain controller
R1DC1 myhomelab.vm.lab          5
ADWS Running   DNS Running   KDC Running   Netlogon Running   NTDS Running   W32Time Running
```

**Two mistakes to own.** Because the promotion call broke mid-run, its
two scripts, both containing the DSRM password, were never deleted from
the guest's working folder. The agent found both and deleted them, and
confirmed that Setup had scrubbed the password from the copy of the
answer file in `C:\Windows\Panther`. On the host, the log records only
the script's path, but the script itself was generated in the agent's
temporary working folder and held the same password; that folder is
normally cleared when the agent session ends. Neither snapshot holds the
guest files: the first predates them and the second came after the
deletion.

Then the agent's own cleanup command used the wildcard `run-*.txt`,
which matched the *cleanup command's own* output file. The command
therefore read its own output while appending to it, and the file grew
to 189 MB before the agent killed it with `vmrun killProcessInGuest`.
The lesson: never use a wildcard that can match the wrapper's own files.

## 7. DNS, NTP and the OU tree

One script, run as `MYHOMELAB\Administrator`:

- **Forwarders** 1.1.1.1 and 9.9.9.9, with root hints as the fallback.
  The home router is deliberately not a forwarder: lab traffic to the
  home LAN is routed, not NATed, and the home router has no route back
  to the lab yet.
- **Five reverse zones** (`10.100.10`, `10.100.40`, `10.100.50`,
  `172.16.10`, `172.16.50`), AD-integrated, forest-wide, secure updates
  only.
- **Every record the design lists**, created from a CSV rather than by
  hand: the ESXi hosts of both regions, vCenters, SDDC Manager, NSX, the
  VCF Operations appliances, ADFS, the router, mail and monitoring.
  Names that share an address, such as `sts`, `kibana` and `logstash`,
  get an A record only, so each address has a single PTR.
- **A check of every record against the server**, forward and reverse.
  The script queried R1DC1 directly and compared each A record, and each
  PTR where the CSV asks for one, with the CSV; names marked "no PTR" in
  the CSV were checked forward only. The AD service (SRV) records
  weren't part of this check. `dcdiag`'s `advertising` test, which finds
  the DC through them, passed (section 9), but the full registration
  test (`/DnsRecordRegistration`) wasn't run:

```text
r1vcenter1               10.100.10.10    OK              r1vcenter1.myhomelab.vm.lab
r1nsx                    10.100.10.16    OK              r1nsx.myhomelab.vm.lab
sts                      10.100.40.20    OK              (no PTR by design)
...
records checked: 32, mismatches: 0
```

- **NTP.** As the forest root's PDC emulator, R1DC1 is the lab's time
  source. It syncs from `de.pool.ntp.org` through the router's NAT.
  `/reliable:yes` makes it advertise itself as a reliable time source:

```powershell
w32tm /config /manualpeerlist:"0.de.pool.ntp.org,0x8 1.de.pool.ntp.org,0x8 2.de.pool.ntp.org,0x8" /syncfromflags:manual /reliable:yes /update
```

The `0x8` flag on each peer makes R1DC1 query it in client mode.

```text
Stratum: 4 (secondary reference - syncd by (S)NTP)
Source: 0.de.pool.ntp.org,0x8
Peer: 0.de.pool.ntp.org,0x8   State: Active   (and 1., 2.)
```

That proves the upstream side only. No downstream client has synced
from R1DC1 yet, and the firewall's NTP rule wasn't checked; the ESXi
hosts will be the first real test.

- **The OU tree**, copied from the Hyper-V lab's convention: new
  objects never go into `CN=Users` or `CN=Computers`:

```text
OU=LabOU
├── Users, Groups, Workstations
├── Servers
│   └── Linux
└── Administration
    └── Users, Groups, ServiceAccounts
```

## 8. AD CS: an Enterprise Root CA on the DC

```powershell
Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools
Install-AdcsCertificationAuthority -CAType EnterpriseRootCA -CACommonName 'myhomelab-vm-R1DC1-CA' `
    -CryptoProviderName 'RSA#Microsoft Software Key Storage Provider' -KeyLength 4096 `
    -HashAlgorithmName SHA256 -ValidityPeriod Years -ValidityPeriodUnits 10 -Force
```

This is the same compromise as in the Hyper-V lab: co-locating the CA
with a DC means that losing the DC also loses the CA; a production CA
would be offline, or at least on a separate server.

It's also a single-server lab CA, not a PKI design: at this point there
was no backup of the CA or its private key, the CRL and AIA locations
were left at their defaults, and no custom certificate templates existed
yet. What follows proves that the CA works; it does not exercise the
full PKI lifecycle.

The first payoff came immediately. The DC auto-enrolled a *Domain
Controller* certificate from its own CA, and that switched on **LDAPS**
with no further setup:

```text
DomainController  CN=R1DC1.myhomelab.vm.lab   valid to 2027-11-21
LDAPS TLS Tls13, cert subject CN=R1DC1.myhomelab.vm.lab, issuer CN=myhomelab-vm-R1DC1-CA
```

The check negotiated TLS and read the certificate, but it accepted any
certificate, so chain trust and revocation weren't tested here.

## 9. Health check, honestly

`dcdiag /q` printed two failures, **DFSREvent** and **SystemLog**.
DFSREvent flags any DFSR warning or error from the last 24 hours, and
SystemLog flags recent System-log errors. On a DC built an hour
earlier, the events behind them were first-boot ones: a Group Policy
read that ran before SYSVOL was shared, a one-off KDC lookup error, two
OCSP lookups, a stock interactive-service error, and a future-dated
event from the Setup clock jump. Neither test was re-run after the
24-hour window, so both stay open. The targeted checks passed:

- `SYSVOL` and `NETLOGON` are shared, and DFSR reports SYSVOL in
  state 4 (Normal).
- The targeted `dcdiag` tests (`netlogons`, `advertising`,
  `sysvolcheck`, `fsmocheck`, `services`, basic DNS) are clean.
- All five FSMO roles are on R1DC1, at the `Windows2025Forest` and
  `Windows2025Domain` levels.

R1DC1's own DNS client now points at `127.0.0.1`.

## 10. The router moves to the lab's DNS

The router post planned this step: once R1DC1 exists, the router
resolves through it, and the DHCP client on the WAN interface must stop
overwriting that setting. On FreeBSD, that's `/etc/dhclient.conf`:

```text
interface "vmx0" {
  supersede domain-name-servers 10.100.40.10;
  supersede domain-name "myhomelab.vm.lab";
}
```

```text
# after `service dhclient restart vmx0`
search myhomelab.vm.lab
nameserver 10.100.40.10

r1esxi1.myhomelab.vm.lab has address 10.100.10.101
10.10.100.10.in-addr.arpa domain name pointer r1vcenter1.myhomelab.vm.lab.
pkg.freebsd.org is an alias for pkgmir.geo.freebsd.org.
```

The cost: while R1DC1 is down, the router still routes and performs NAT,
but its own name lookups fail. The start order is now fixed. FBSDRTR1
starts first, then R1DC1. At shutdown it's the reverse.

## 11. Cleanup and the cold boot

- A soft stop, then the VM config script's `-Finalize` switch: VNC
  settings removed and all three CD drives disconnected.
- The answer ISO deleted (it held the administrator password), and the
  temporary firewall rule removed. Nothing listens on the VNC port
  anymore.
- A snapshot taken while the VM was off: `02-dc-dns-ntp-adcs-poweredoff`.
- A cold start with nothing touched by hand:

```text
boot: 2026-11-22 00:02:22Z
ADWS Running  CertSvc Running  DNS Running  KDC Running  Netlogon Running  NTDS Running  VMTools Running  W32Time Running
VLAN: 40  IP: 10.100.40.10
1.de.pool.ntp.org,0x8
Server "myhomelab-vm-R1DC1-CA" ICertRequest2 interface is alive
dcdiag targeted exit 0
r1vcenter1 -> 10.100.10.10
NAT 443: True
```

## Where things stand

| Item | State |
|---|---|
| R1DC1 | Windows Server 2025 Standard, unactivated, 2 vCPU / 4 GB / 60 GB NVMe, `V:\VMWare\R1DC1` |
| Network | vmxnet3 (Tools driver 1.9.21) on VMnet10, VLAN 40 tagged in the guest, 10.100.40.10/24 |
| AD | Forest `myhomelab.vm.lab` / `MYHOMELAB`, 2025 functional levels, all FSMO roles, LabOU tree |
| DNS | 5 reverse zones, 31 design records + R1DC1's own, 32 forward/reverse checks with 0 mismatches; forwarders 1.1.1.1 / 9.9.9.9 |
| NTP | Forest-root PDC syncing from `de.pool.ntp.org` through NAT; VMware Tools time sync fully off; no downstream client yet |
| AD CS | Enterprise Root CA `myhomelab-vm-R1DC1-CA`, RSA 4096 / SHA-256, valid to 2036; LDAPS on 636 (chain trust not tested); no CA backup yet |
| Clock | RTC in UTC, guest in UTC, matches the host |
| Router | Resolves through R1DC1; NAT and VLAN tagging verified with a real client |
| Snapshots | `01-os-tools-vlan40-prepromo`, `02-dc-dns-ntp-adcs-poweredoff` (deployment checkpoints, not a substitute for AD and CA backups) |
| Not tested yet | `dcdiag` DFSREvent and SystemLog after the 24-hour window; NTP from a downstream client; forwarding between VLANs (needs a second VM on another VLAN); jumbo frames through the router (needs VLAN 20/30/60 clients); reaching the lab from the home LAN (needs a static route) |

## What's next

**R1ADFS1**, the federation server for vCenter logins. It needs the
three things this VM just made possible: a domain to join, a KDS root
key for its group-managed service account, and a TLS certificate from
the new CA for `sts.myhomelab.vm.lab`. That's also the point where the
CA's templates, trust distribution and revocation endpoints have to be
ready for real clients.

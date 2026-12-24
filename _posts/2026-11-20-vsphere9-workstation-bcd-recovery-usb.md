---
title: Upgrading Workstation, Adding a Second Boot Entry, and Running the Pilot
author: uzrg
date: 2026-11-20 00:00:00 +0800
categories: [Blogging, Homelab, Virtualization, VMware, vSphere]
tags: [VMware, vSphere, ESXi, Nested Virtualization, PowerCLI, FreeBSD, GPU Passthrough, NVIDIA Tesla P4, Jumbo Frames, VMware Workstation, Hyper-V, VBS, bcdedit, Boot Configuration, Disaster Recovery, DISM, Recovery Media, AI Agent]
pin: false
---

# Executive summary

**Goal.** Carry out the runbook from the previous post: upgrade
Workstation, add a second boot entry, build recovery media, and run the
pilot.

**Outcome.** Both pilot gates passed. ESXi 9.1.1 installs on the EPYC
3251 with a deprecation warning only, a VM runs inside a nested host,
and VLAN-tagged 9000-byte frames cross Workstation's virtual network.
The server now starts in either of two modes, Hyper-V (the existing
lab, still the default) or VMware (the new lab), with one command to
switch each way.

**What didn't go to plan.** The first boot into the VMware entry still
loaded the hypervisor. Two Windows security settings were turning it
back on, and it took two more reboots to find and handle both
(section 5).

**Risk.** The existing lab's VMs and data were never touched, and the
boot settings were backed up in three places first. A backup nobody
can find at a recovery prompt is no backup, so here they are:
`C:\BCDBackup` on the system disk, `V:\BCDBackup` on the lab volume,
and `\BCDBackup` on the recovery USB key (drive letters can differ at a
recovery prompt). An unplanned
restart lands in the Hyper-V lab, but with both of those security
settings off until the toggle script runs. Still open: the USB key isn't boot-tested yet.

---

# From runbook to keyboard

The previous post,
[Before the First Nested ESXi]({% post_url 2026-11-18-vsphere9-pilot-prep %}),
was the runbook. This post is that runbook carried out, with every
command and every surprise left in.

The order:

1. Upgrade VMware Workstation from 17.5.0 to 26H1u1 (section 1).
2. Back up the boot configuration, then add a second boot entry
   **without touching the default** (sections 2 and 3).
3. Turn a new 32 GB USB key into recovery media that can put the boot
   configuration back if step 2 ever goes wrong (section 4).
4. Boot into the new entry (section 5), then run the pilot (sections 6
   to 9).

Two extra tests ran before the pilot hosts were deleted: FreeBSD 15.1
installed in a VM inside a nested host, driven entirely through the
vSphere API (section 10), and GPU passthrough to a nested host, tried
and ruled out (section 11). Section 12 proves the round trip back to
Hyper-V and back again.

The commands are easy to find elsewhere; the habits are the point:
write down the "before" state, prove the target before every
destructive command, check that a tool did what it said and not just
that it exited, and leave the default alone.

The agent on the host ran the work, and the lab's owner approved each
destructive step first. The Hyper-V lab was already shut down from the
previous post, and all 26 VMs stayed Off until section 12.

## 1. Upgrade VMware Workstation 17.5.0 → 26H1u1

### Record the "before" state

Before an upgrade, write down what the upgrade could change. For
Workstation, that is its virtual networks:

```powershell
$rd = "C:\LabOps\reports\2026-11-20"
New-Item -ItemType Directory -Force $rd | Out-Null

# Full export of Workstation's virtual network config - a restore point
reg export "HKLM\SOFTWARE\WOW6432Node\VMware, Inc.\VMnetLib" "$rd\vmnetlib-pre-upgrade.reg" /y

# And a readable summary
Get-ChildItem "HKLM:\SOFTWARE\WOW6432Node\VMware, Inc.\VMnetLib\VMnetConfig" |
  ForEach-Object { $p = Get-ItemProperty $_.PSPath
    [pscustomobject]@{ VMnet = $_.PSChildName; Subnet = $p.IPSubnetAddress; Mask = $p.IPSubnetMask } }
```

```text
# trimmed to the three networks with a subnet set; vmnet1 and vmnet8 store no mask
vmnet1  192.168.111.0
vmnet8  192.168.59.0
vmnet10 10.0.0.0      255.0.0.0     <- the stale leftover from 2024
```

### Prove the installer is the real thing

```powershell
$exe = "C:\Tools\ISOs\VSphere9Lab\VMware-Workstation-Full-26H1u1-25688693.exe"
(Get-FileHash $exe -Algorithm SHA256).Hash.ToLower()   # compare to SHA256SUMS.txt
$s = Get-AuthenticodeSignature $exe
"$($s.Status)  $($s.SignerCertificate.Subject)"         # Valid  CN=Broadcom Inc, ...
```

The hash matches the value recorded at download, and the signature is
valid and Broadcom's. Two independent checks: the hash proves the file
did not change since it was downloaded; the signature proves who made it.

### The silent install that did nothing

The first attempt:

```powershell
# DON'T copy this one
Start-Process $exe -ArgumentList "/s /v`"/qn EULAS_AGREED=1 ... /l*v \`"C:\...\install.log\`"`"" -Wait -PassThru
```

```text
ExitCode: 0
```

Exit code 0, which looks like success. But Workstation was still 17.5.0, and the
requested log file did not exist.

The launcher's own log (`%TEMP%\vminst.log`) told the real story: it
could not parse the nested quotes around the log path inside `/v`, so
it showed its usage dialog, invisibly, because `/s` hides dialogs, and
exited 0.

> **Exit code 0 means "the program ended", not "the job got done".**
> Always verify the outcome directly: the version number, the file, the
> service. Check the thing that was meant to change, not the tool's
> opinion of how it went.
{: .prompt-warning }

### The silent install that worked

Use the launcher's own `/l` switch for logging and keep the `/v`
properties free of nested quotes:

```powershell
$log = "C:\LabOps\reports\2026-11-20\workstation-26H1u1-install.log"
$p = Start-Process -FilePath $exe -Wait -PassThru -ArgumentList `
  "/s /l `"$log`" /v`"/qn EULAS_AGREED=1 AUTOSOFTWAREUPDATE=0 DATACOLLECTION=0 REBOOT=ReallySuppress`""
"ExitCode: $($p.ExitCode)"
```

```text
ExitCode: 3010
```

`3010` is the Windows Installer code for "succeeded, reboot required".
`REBOOT=ReallySuppress` is why the server did not restart on its own.
On a host that runs other things, the operator decides when it
reboots, not an installer.

| Property | What it does |
|---|---|
| `/s` | Hide the launcher's own dialogs |
| `/l <path>` | Detailed log, written by the launcher |
| `/v"..."` | Pass the rest to the MSI |
| `/qn` | MSI: no UI at all |
| `EULAS_AGREED=1` | Accept the license (required for silent install) |
| `AUTOSOFTWAREUPDATE=0` | No automatic update checks |
| `DATACOLLECTION=0` | Opt out of the customer experience program |
| `REBOOT=ReallySuppress` | Never reboot, even when needed |

### Verify the outcome, not the exit code

```powershell
Get-ChildItem "C:\Program Files\VMware\VMware Workstation\vmware.exe" |
  Select-Object FullName, @{n='Ver'; e={ $_.VersionInfo.ProductVersion }}
# C:\Program Files\VMware\VMware Workstation\vmware.exe  26.0.1 build-25688693
```

Three things worth noticing:

- **The install folder moved** from `Program Files (x86)` to
  `Program Files`: 26H1 installs as a 64-bit application. The
  previous post allowed for an uninstall and a fresh install if the
  32-bit install wouldn't upgrade in place. That wasn't needed: the
  installer handled it as a normal major upgrade.
- **The virtual networks survived**, but moved too: from the
  `WOW6432Node` (32-bit) registry hive to the 64-bit one. Same subnets.
  Any script that reads the old path now finds nothing, so update it.
- **The VMware Autostart service** was running before the upgrade and
  is now Manual/Stopped. With an empty inventory that is harmless; it is noted
  for later, when VMs exist that should start with the host.

And the other lab is untouched:

```powershell
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent   # True - Hyper-V still on
(Get-VM | Where-Object State -ne 'Off').Count              # 0 - lab still off
```

The reboot the installer asked for is still pending at this point. It
waits until the boot work is finished. Then one deliberate reboot does
both jobs: it completes the install and is the first boot into the new
entry (section 5).

## 2. Back up the boot configuration

Before editing the boot store, export it. The binary export is the
restore copy; the text dump is the readable record of what things
looked like. Keep copies in more than one place: C: (the system disk
itself), V: (the separate lab volume), and later the USB key (off the
server entirely).

```powershell
$stamp = Get-Date -Format 'yyyyMMdd-HHmm'      # 20261120-1315
New-Item -ItemType Directory -Force C:\BCDBackup | Out-Null

bcdedit /export "C:\BCDBackup\BCD-$stamp"                               # restorable copy
bcdedit /enum all /v      | Out-File -Encoding utf8 "C:\BCDBackup\BCD-$stamp.txt"
bcdedit /enum firmware /v | Out-File -Encoding utf8 "C:\BCDBackup\BCD-$stamp-firmware.txt"

New-Item -ItemType Directory -Force V:\BCDBackup | Out-Null
Copy-Item "C:\BCDBackup\BCD-$stamp*" V:\BCDBackup\ -Force

# Prove the copies are identical
Get-FileHash "C:\BCDBackup\BCD-$stamp", "V:\BCDBackup\BCD-$stamp"
```

Use `/v` with `/enum`: it shows the real GUIDs instead of aliases like
`{current}`. At a recovery prompt, reading a backup, `{current}`
means nothing; the GUID does.

The "before" store, in short (the plain view, aliases kept for
readability):

```text
Windows Boot Manager
  default        {current}           <- Windows Server
  displayorder   {current}           <- only one entry
  timeout        30

Windows Boot Loader {current}
  description            Windows Server
  hypervisorlaunchtype   Auto        <- Hyper-V on
```

The firmware dump also turned up a leftover "Hard Drive" entry pointing
at `\EFI\VMware\safeboot64.efi`. It was noted and left alone.

## 3. Add the second boot entry, without touching the default

### The rules

- The new entry is a **copy** of the running one.
- Every change after the copy names **the new entry's GUID**. Never a
  bare `bcdedit /set`, which changes the entry the host is booted into.
- The default entry is not renamed, not reordered, not edited.
  "Without touching the default" means exactly that.

### Create it

```powershell
# Braces must be quoted in PowerShell, or {current} is a script block
$out = bcdedit /copy '{current}' /d "VMware Lab"
$out
# The entry was successfully copied to {034450a6-850f-11f0-a045-002590bb70c1}.

# Capture the GUID from the output instead of retyping it
$vmw = [regex]::Match(($out -join ' '), '\{[0-9a-fA-F-]{36}\}').Value
if (-not $vmw) { throw "no GUID parsed - stop" }

bcdedit /set $vmw hypervisorlaunchtype off   # no Hyper-V: Workstation gets hardware virtualization directly
bcdedit /set $vmw vsmlaunchtype off          # meant to keep VBS off too; section 5 shows why it didn't
```

Parsing the GUID matters more than it looks. Retyping 36 hex
characters by hand is exactly how a `/set` lands on the wrong entry.
And the `throw` means that if the copy failed, the script stops before
the `/set` lines. Without it, `$vmw` would be empty, and
`bcdedit /set hypervisorlaunchtype off` with no target would apply to
`{current}`, the running entry, which here is the **default** one, and
switch Hyper-V off for the lab.

### Verify before any reboot

```powershell
bcdedit /enum '{bootmgr}'
bcdedit /enum $vmw
bcdedit /enum '{default}'
```

```text
Windows Boot Manager
  default        {current}                                <- unchanged
  displayorder   {current}
                 {034450a6-850f-11f0-a045-002590bb70c1}   <- new one added LAST
  timeout        30

Windows Boot Loader {034450a6-...}
  description            VMware Lab
  hypervisorlaunchtype   Off
  vsmlaunchtype          Off

Windows Boot Loader {current}
  description            Windows Server                    <- unchanged
  hypervisorlaunchtype   Auto                              <- unchanged
```

That is the whole check: the default still points at the Hyper-V entry,
it is still first, and its hypervisor setting is still `Auto`. The new
entry is last, and is the only one with the hypervisor off.

Then export the store again, as the "after" picture:

```powershell
$stamp = Get-Date -Format 'yyyyMMdd-HHmm'
bcdedit /export "C:\BCDBackup\BCD-$stamp-after-vmware-entry"
bcdedit /enum all /v | Out-File -Encoding utf8 "C:\BCDBackup\BCD-$stamp-after-vmware-entry.txt"
Copy-Item "C:\BCDBackup\BCD-$stamp-after*" V:\BCDBackup\ -Force
```

Now there are two restore points: one without the VMware entry (undo
everything) and one with it (repair, but keep the work). (The new
entry later dropped out of the boot menu; see "Where things stand".)

## 4. A recovery USB key

The previous post named two ways to boot recovery media: the BMC's
virtual media, or a USB key. This section builds the key. It is
meant as a second, independent way back in, one that works with a dead
BMC, a dead network, or a borrowed monitor and keyboard. Until it has been
boot-tested, though, it is a plan rather than a proven control (see
"Where things stand").

### Prove the target before wiping it

This is the most destructive command in the post, so it gets the
most ceremony. Identify the disk by more than one property, and check
it is empty:

```powershell
Get-Disk | Format-Table Number, FriendlyName, BusType, Size, PartitionStyle, IsBoot, IsSystem
```

```text
Number FriendlyName              BusType          Size PartitionStyle IsBoot IsSystem
     1 Crucial_CT1024MX200SSD1   SATA    1000204886016 RAW             False    False
     0 INTEL SSDSC2BF240A4H      SATA     240057409536 MBR             False    False
     4 Samsung SSD 970 EVO Plus  NVMe    2000398934016 GPT              True     True
     5 LABSTORAGEPOOL            Spaces  7677254041600 GPT             False    False
     6 ASolid USB                USB       31037849600 MBR             False    False
```

Notice disk 1: a 1 TB SSD that is RAW, with no partitions. A tired
engineer looking for "the empty disk" could pick that one. That is why
the check is never just "it's empty". It is: bus type USB, not boot,
not system, and this exact name and serial number, all checked in code.

```powershell
$d = Get-Disk -Number 6
if ($d.BusType -ne 'USB' -or $d.IsBoot -or $d.IsSystem -or
    $d.SerialNumber -ne '0000000005' -or $d.FriendlyName -ne 'ASolid USB') {
  throw 'STOP: disk 6 is not the expected USB key'
}
```

Put the guard in the **same script** as the wipe. A check run
earlier in another window proves nothing about disk numbers now;
plugging in another USB device can renumber them.

### The guard that refused the right disk

The first run of that guard stopped with `STOP: disk 6 is not the
expected USB key`, even though every value it printed matched. That is
the guard doing its job: when in doubt, it does nothing.

The cause was invisible:

```powershell
$d = Get-Disk -Number 6
"Serial=[{0}] len={1}" -f $d.SerialNumber, $d.SerialNumber.Length
# Serial=[0000000005] len=12          <- 10 characters visible, 12 in the string

($d.SerialNumber.ToCharArray() | ForEach-Object { '{0:X2}' -f [int]$_ }) -join ' '
# 30 30 30 30 30 30 30 30 30 35 06 18  <- two control bytes on the end
```

Some cheap USB controllers pad their serial numbers with junk bytes.
The console does not print them, so the value *looks* identical. Compare
the printable characters only, and keep every other check:

```powershell
$serial = $d.SerialNumber -replace '[^\x21-\x7E]', ''   # visible ASCII only (0x21-0x7E)
$name   = $d.FriendlyName.Trim()

if ($d.BusType -ne 'USB' -or $d.IsBoot -or $d.IsSystem -or
    $serial -ne '0000000005' -or $name -ne 'ASolid USB') {
  throw 'STOP: disk 6 is not the expected USB key'
}
```

> **When a safety check fails, investigate. Do not delete it.** The
> tempting fix was to drop the serial-number test, since "it's obviously
> the right disk". The right fix was to find out why the comparison
> failed and make it compare the right thing. The guard stayed exactly
> as strict as before.
{: .prompt-tip }

### Format: MBR, one active FAT32 partition

```powershell
Clear-Disk      -Number 6 -RemoveData -RemoveOEM -Confirm:$false
Initialize-Disk -Number 6 -PartitionStyle MBR
New-Partition   -DiskNumber 6 -UseMaximumSize -IsActive -DriveLetter R
Format-Volume   -DriveLetter R -FileSystem FAT32 -NewFileSystemLabel "WS25RECOVER" -Confirm:$false
```

```text
Initialize-Disk : The disk has already been initialized.

DriveLetter FriendlyName FileSystemType DriveType SizeRemaining     Size
R           WS25RECOVER  FAT32          Removable      28.89 GB 28.89 GB

PartitionNumber DriveLetter        Size IsActive Type
              1           R 31036801024     True FAT32 XINT13
```

The `Initialize-Disk` error is harmless. Here, the disk was still
MBR-initialized after `Clear-Disk`, so there was nothing to
initialize. Read errors before reacting to them: this one says
"already done", and the next three lines show the result is correct.

Why these choices:

- **FAT32**, because the FAT family is the only file system the UEFI
  specification requires firmware to read. An NTFS key boots on some
  boards and not others; FAT32 is the safe choice on any UEFI board.
- **MBR with an active partition.** UEFI firmware boots removable FAT32
  media from either partition style, and an active MBR partition is
  also what legacy BIOS expects. Legacy boot would additionally need
  boot code written with `bootsect /nt60`, which wasn't done here: this
  server boots UEFI.
- **A 32 GB key is the right size**: big enough for the whole ISO, and
  small enough that Windows formats it as FAT32 without complaint.

> The agent prepared the script, but the format itself was run by hand.
> The agent's permission rules block disk wipes even after approval,
> and that is the right default: an irreversible action on hardware is
> worth a human hand on the keyboard, even when the script is correct.
{: .prompt-info }

### The FAT32 4 GB problem, and the fix

FAT32 cannot hold a file larger than 4 GB. The Windows Server 2025
image, `sources\install.wim`, is 4.83 GB. Copying the ISO onto the key
fails on that one file.

The answer is not NTFS. DISM can split the image into parts, and Windows
Setup reads split images (`install.swm`, `install2.swm`, ...) natively.

```powershell
$iso = 'C:\Tools\ISOs\VSphere9Lab\en-us_windows_server_2025_x64_dvd_b7ec10f3.iso'
(Get-FileHash $iso -Algorithm SHA256).Hash   # matches SHA256SUMS.txt - check first

$img = Mount-DiskImage -ImagePath $iso -PassThru
$src = "$(($img | Get-Volume).DriveLetter):\"

# Everything except install.wim
robocopy $src R:\ /E /XF install.wim /R:1 /W:1

# install.wim -> install.swm + install2.swm, each under 4 GB
dism /Split-Image /ImageFile:"$($src)sources\install.wim" /SWMFile:"R:\sources\install.swm" /FileSize:3800

Dismount-DiskImage -ImagePath $iso
```

```text
               Total    Copied   Skipped  Mismatch    FAILED    Extras
    Dirs :       100        99         1         0         0         1
   Files :      1067      1066         1         0         0         0
   Bytes :   5.595 g  781.05 m   4.832 g         0         0         0

install.swm    3984346355
install2.swm   1194738568
```

The one skipped file is `install.wim` itself, 4.83 GB, exactly as
intended. Then prove the split image is usable, not just present:

```powershell
dism /Get-WimInfo /WimFile:R:\sources\install.swm
# Index 1  Windows Server 2025 Standard
# Index 2  Windows Server 2025 Standard (Desktop Experience)
# Index 3  Windows Server 2025 Datacenter
# Index 4  Windows Server 2025 Datacenter (Desktop Experience)
```

All four editions readable from the split set.

Note `robocopy`'s exit codes: anything below 8 is success. A `1` means
"files copied", which is the expected result. Scripts that treat any non-zero
code as failure will report a successful copy as broken.

### Put the boot backups on the key

The key is only half useful if the backup it restores is still on the
server's own disk.

```powershell
New-Item -ItemType Directory -Force R:\BCDBackup | Out-Null
Copy-Item C:\BCDBackup\* R:\BCDBackup\ -Force

# Same file on the server and on the key?
(Get-FileHash C:\BCDBackup\BCD-20261120-1315).Hash -eq (Get-FileHash R:\BCDBackup\BCD-20261120-1315).Hash
# True
```

Plus a one-page `README-RECOVERY.txt` on the key with the restore
commands. Mid-outage, at a recovery prompt, nobody remembers `bcdboot`
syntax.

The whole thing is wrapped in a reusable, non-destructive script,
`New-RecoveryUsb.ps1`. It refuses to run unless the target is a FAT32
volume on a USB disk that is neither boot nor system. It never formats;
formatting stays a separate, deliberate step.

## 5. The first boot into `VMware Lab`, and the hypervisor that came anyway

The BMC console was confirmed working first. The test boot from the
USB key was skipped for now, with the BMC as the way back in. The first
switch used a one-time boot, so the default entry stays in charge for
every boot after this one. The same reboot also completed the
Workstation install:

```powershell
bcdedit /bootsequence '{034450a6-850f-11f0-a045-002590bb70c1}'
shutdown /r /t 60
```

The server came back. The first question after any boot switch is
the obvious one: *which mode is the host actually in?* Here the answer
was: the right boot entry, but not the right mode.

### Check 1: which entry booted

```powershell
bcdedit /enum '{current}' | Select-String 'description|hypervisorlaunchtype|vsmlaunchtype'
```

```text
description             VMware Lab
hypervisorlaunchtype    Off
vsmlaunchtype           Off
```

The System log agrees (`Microsoft-Windows-Kernel-Boot`, event 26: *"A
one-time boot sequence was used during this boot."*), and all 26 Hyper-V
VMs report `Off`. So the boot entry did its part.

### Check 2: is a hypervisor running anyway

The boot entry only shows what was *asked for*. These show what
actually *happened*:

```powershell
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent
systeminfo | Select-String 'Hyper-V Requirements'
Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard -ClassName Win32_DeviceGuard |
    Select-Object VirtualizationBasedSecurityStatus, SecurityServicesConfigured, SecurityServicesRunning
Get-Process 'Secure System', LsaIso -ErrorAction SilentlyContinue
```

```text
True
Hyper-V Requirements:  A hypervisor has been detected. Features required for Hyper-V will not be displayed.

VirtualizationBasedSecurityStatus SecurityServicesConfigured SecurityServicesRunning
--------------------------------- -------------------------- -----------------------
                                2 {2}                        {2}

Name           Id
----           --
LsaIso       1412
Secure System 236
```

| Value | Meaning |
|---|---|
| `VirtualizationBasedSecurityStatus` 2 | VBS is **running** (0 = off, 1 = configured but not running) |
| `SecurityServicesRunning` {2} | **HVCI** (Memory integrity) is running (1 would be Credential Guard) |
| `Secure System` process | the VBS secure kernel is up, so the hypervisor is under it |

So the entry said `Off`, Windows loaded the hypervisor anyway, and VBS
with HVCI is running on top of it. That matters for this lab. With a
hypervisor present, Workstation doesn't get the CPU's VT-x/AMD-V
directly. It falls back to running on Microsoft's Windows Hypervisor
Platform. That is slower, and a nested ESXi host, which needs
virtualization passed through, is the first thing to break.

### Check 3: what turned it on

The boot log names the reason, and it is the most useful single line in
this whole investigation:

```powershell
$boot = (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
Get-WinEvent -FilterHashtable @{ LogName='System'; ProviderName='Microsoft-Windows-Kernel-Boot';
                                 Id=153; StartTime=$boot.AddMinutes(-5) } |
    Select-Object -ExpandProperty Message
```

```text
Virtualization-based security (policies: VBS Enabled,VSM Required,Iommu Protection,Mmio Nx,
Strong MSR Filtering,Hvci,Boot Chain Signer Soft Enforced) is enabled due to VBS registry configuration.
```

*"Due to VBS registry configuration."* So the next stop is the registry:

```powershell
$dg = 'HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard'
Get-ItemProperty $dg | Select-Object EnableVirtualizationBasedSecurity, RequirePlatformSecurityFeatures, Locked
Get-ItemProperty "$dg\Scenarios\HypervisorEnforcedCodeIntegrity" | Select-Object Enabled, Locked
Get-ItemProperty "$dg\Scenarios\CredentialGuard" | Select-Object Enabled
Get-ItemProperty HKLM:\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard -ErrorAction SilentlyContinue  # Group Policy
```

```text
EnableVirtualizationBasedSecurity : 0
RequirePlatformSecurityFeatures   : 2
Locked                            : 0

Enabled : 1        <- HypervisorEnforcedCodeIntegrity: Memory integrity is ON
Locked  : 0

Enabled : 0        <- Credential Guard off

(no output)        <- no Device Guard Group Policy
```

The top-level VBS switch is `0`, but the **Memory integrity (HVCI)
scenario is `1`**, and HVCI can't run without VBS. So Windows starts VBS
for it, and VBS brings the hypervisor along. On this build the
registry setting won over `hypervisorlaunchtype off` and
`vsmlaunchtype off` in the boot entry. The same boot also logged
Kernel-Boot event 124, *"The virtualization-based security enablement
policy check at phase 7 failed with status 0xc02809a2"*. What that
code means hasn't been pinned down, so it is noted here without reading
anything into it.

The lesson for section 3: **a boot entry with the hypervisor
off isn't the whole job.** Memory integrity is an OS-wide registry
setting, and it can override the boot entry. The previous post's
pre-flight already warned that Windows can turn VBS on from its own
registry settings whatever the boot entry says. This boot is the proof.
The process fix is cheap: before the first boot into a no-hypervisor
entry, list every key under `DeviceGuard\Scenarios` and note any set to
`Enabled = 1`. That check would have found both triggers in this
section up front and saved two reboots.

### Check 4: is it UEFI-locked

This is the check with the most at stake. When VBS or HVCI is turned on *"with UEFI
lock"* (registry `Locked = 1`, or the Group Policy option of the same
name), Windows copies the policy into a firmware variable, `VbsPolicy`,
under the vendor GUID `{77fa9abd-0359-4d32-bd60-28f4e78f784b}`. From
then on, changing the registry does nothing. Undoing it takes a special
opt-out boot (`SecConfig.efi`) and someone physically at the console
pressing a key to confirm. On a remote server, that means a BMC session
at best.

Three things to check. The registry `Locked` values (both `0` above),
Secure Boot, and the firmware variable itself:

```powershell
Confirm-SecureBootUEFI      # False on this host
```

PowerShell has no cmdlet that reads arbitrary UEFI variables, so the
check wraps `GetFirmwareEnvironmentVariableW` in a small read-only C#
helper. It needs an elevated prompt and the *Modify firmware
environment values* privilege, which administrators hold but have
disabled until a process enables it. The helper only reads:

```powershell
Add-Type @'
using System; using System.Runtime.InteropServices;
public class FwVar {
 [DllImport("kernel32.dll", SetLastError=true, CharSet=CharSet.Unicode)]
 static extern uint GetFirmwareEnvironmentVariableW(string n, string g, byte[] b, uint s);
 [DllImport("kernel32.dll")] static extern IntPtr GetCurrentProcess();
 [DllImport("advapi32.dll", SetLastError=true)] static extern bool OpenProcessToken(IntPtr h, uint a, out IntPtr t);
 [DllImport("advapi32.dll", SetLastError=true, CharSet=CharSet.Unicode)] static extern bool LookupPrivilegeValueW(string s, string n, out long l);
 [StructLayout(LayoutKind.Sequential, Pack=1)] struct TP { public int C; public long L; public int A; }
 [DllImport("advapi32.dll", SetLastError=true)] static extern bool AdjustTokenPrivileges(IntPtr t, bool d, ref TP n, int l, IntPtr p, IntPtr r);
 public static string Read(string name, string guid) {
   IntPtr t; OpenProcessToken(GetCurrentProcess(), 0x28, out t);
   TP tp = new TP(); tp.C = 1; tp.A = 2; LookupPrivilegeValueW(null, "SeSystemEnvironmentPrivilege", out tp.L);
   AdjustTokenPrivileges(t, false, ref tp, 0, IntPtr.Zero, IntPtr.Zero);
   byte[] b = new byte[1024]; uint n = GetFirmwareEnvironmentVariableW(name, guid, b, 1024);
   int e = Marshal.GetLastWin32Error();
   if (n > 0) return "PRESENT (" + n + " bytes)";
   return e == 203 ? "absent" : "read failed (Win32 " + e + ")"; }
}
'@
$vbsGuid = '{77fa9abd-0359-4d32-bd60-28f4e78f784b}'
[FwVar]::Read('VbsPolicy',         $vbsGuid)
[FwVar]::Read('VbsPolicyDisabled', $vbsGuid)
# Control: a variable that MUST exist, to prove the read path itself works
[FwVar]::Read('SecureBoot', '{8be4df61-93ca-11d2-aa0d-00e098032b8c}')
```

```text
absent
absent
PRESENT (1 bytes)      <- the value is 00, which matches Secure Boot being off
```

`203` is `ERROR_ENVVAR_NOT_FOUND`: the variable doesn't exist, so
**there's no UEFI lock.** The control read matters. Without it,
"absent" could just as well mean "the code is broken". It proves the
read path, though, not the `VbsPolicy` GUID: with a wrong GUID, the
variable would read as absent too. The independent evidence is the
registry, where both `Locked` values are `0`.

Two traps came up while writing this check:

- **`CharSet.Unicode` is required** on the `...W` function. Without it,
  .NET marshals the strings as ANSI, and *every* read fails with error
  87 (invalid parameter), including the `SecureBoot` control. That is
  exactly the case the control read is there to catch.
- **Do the privilege enable, the read and `GetLastWin32Error` in one C#
  method.** Called as separate steps from a PowerShell script,
  the read came back as 1314 (privilege not held), even though
  the same calls typed one after another at the prompt worked fine.
  Putting them in a single native call made the result consistent.

### Verdict, and the fix (not applied yet)

| Question | Answer |
|---|---|
| Which entry booted? | `VMware Lab` (one-time boot sequence, default untouched) |
| Is a hypervisor running? | **Yes**: VBS + HVCI running, secure kernel up |
| Why? | HVCI (Memory integrity) is enabled in the registry, and that overrides the boot entry's `Off` |
| UEFI lock? | **No**: `Locked = 0`, no Group Policy, Secure Boot off, no `VbsPolicy` variable |
| Hyper-V VMs affected? | No, all 26 still Off |

Because there's no UEFI lock, this is a normal settings change, not a
trip to the console. The fix is to turn Memory integrity off
(`...\Scenarios\HypervisorEnforcedCodeIntegrity\Enabled = 0`) and reboot
into `VMware Lab` again. **The catch:** that registry key belongs to
the Windows installation, not to a boot entry. Both entries boot the
same Windows, so turning it off for VMware turns it off for the Hyper-V
lab too. The choices are:

1. Leave Memory integrity off permanently. Simple, but the Hyper-V
   host loses a real hardening layer.
2. Turn it off before each VMware session and back on before returning
   to Hyper-V. Safer, but it's one more step to forget. It needs no
   extra reboot: the change takes effect on the reboot that switches
   modes anyway.

That's a security trade-off for the owner of the host, not the agent,
so it waited for the owner's decision: **option 2, toggle it each
session.** The Hyper-V host keeps Memory integrity, and the cost is
one script run per mode switch.

### The toggle, as a script

An extra step that's easy to forget should be a script, not a habit.
`Switch-LabBootMode.ps1` does both directions:

```powershell
# Going to VMware: back up the DeviceGuard key, HVCI off, one-time boot into VMware Lab
.\Switch-LabBootMode.ps1 -Mode VMware -WhatIf     # dry run first
.\Switch-LabBootMode.ps1 -Mode VMware -Restart

# Coming back: HVCI on, clear any pending one-time boot, normal restart lands on the default entry
.\Switch-LabBootMode.ps1 -Mode HyperV -Restart
```

It refuses to run if the `VMware Lab` entry's GUID no longer matches
its description, if either scenario is `Locked`, or (for `-Mode VMware`) if any
Hyper-V VM isn't `Off`. On this host every VM has
`AutomaticStopAction = Save`, so a reboot with a VM running would
leave it in a saved state. The core of it is short (this is the
final version, after the second trigger further down was found):

```powershell
$root = 'HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios'
foreach ($s in 'HypervisorEnforcedCodeIntegrity', 'Host-Guardian') {
    Set-ItemProperty "$root\$s" -Name Enabled -Value 0 -Type DWord   # 1 when going back to Hyper-V
}
bcdedit /bootsequence '{034450a6-850f-11f0-a045-002590bb70c1}'     # VMware direction only
```

The dry run, then the real one (both from the first version, before
Host-Guardian was added):

```text
What if: Performing the operation "Export DeviceGuard registry key" on target "C:\BCDBackup\DeviceGuard-...-before-VMware.reg".
What if: Performing the operation "Set 1 -> 0" on target "...\HypervisorEnforcedCodeIntegrity\Enabled".
What if: Performing the operation "bcdedit /bootsequence (one-time)" on target "{034450a6-...}".

Mode         : VMware
HvciEnabled  : 0
BootSequence : {current}      <- run from inside VMware Lab, so bcdedit calls it {current}
Default      : {default}      <- the Hyper-V entry, unchanged
```

**The remaining risk, written down so it isn't forgotten:** an
*unplanned* restart during a VMware session (a crash, Windows Update,
a power blip) lands in the default Hyper-V entry, with Memory
integrity still **off**. The lab still works in that state, it's just
less hardened. Windows Update wasn't paused for this session, despite
the previous post's plan, so that risk was real. The rule is simple:
whenever the host comes up in Hyper-V mode, run `Get-VbsBootState.ps1`.
If `RegHvciEnabled` is `0`, run `-Mode HyperV -Restart`.

The whole check, all four steps in one read-only report, is saved as a
script. Run it after every mode switch:

```powershell
.\Get-VbsBootState.ps1 | Format-List
```

```text
BootEntry           : VMware Lab
BcdHypervisorLaunch : Off
BcdVsmLaunch        : Off
HypervisorPresent   : True        <- want False in VMware Lab
VbsStatus           : Running     <- want Off
ServicesRunning     : HVCI
RegEnableVBS        : 0
RegHvciEnabled      : 1           <- the cause
RegCredGuardEnabled : 0
RegLocked           : 0
RegHvciLocked       : 0
GpoDeviceGuard      : False
SecureBoot          : False
UefiVbsPolicy       : absent      <- no UEFI lock
UefiVbsPolicyOff    : absent
BootVbsReason       : Virtualization-based security (...) is enabled due to VBS registry configuration.
```

### Second reboot: HVCI off, hypervisor still on

The toggle did its job: after the reboot, `RegHvciEnabled` was `0`.
And the hypervisor was **still running**. `HypervisorPresent` was
`True`, VBS was running with *no* security services listed, the secure
kernel was up, and the boot log had the same event 153: "enabled due
to VBS registry configuration".

So something else in the registry was asking for VBS. Listing every
key under `DeviceGuard\Scenarios` found it:

```text
Scenarios\HypervisorEnforcedCodeIntegrity   Enabled = 0   <- the toggle worked
Scenarios\Host-Guardian                     Enabled = 1   <- the second trigger
(every other scenario 0, no Group Policy or MDM DeviceGuard keys, LsaCfgFlags 0)
```

`Host-Guardian` is set by the **Host Guardian Hyper-V Support**
feature, which is used for shielded VMs. Before touching it, a check
for anything that depends on it:

```powershell
Get-VM | Get-VMSecurity | Where-Object { $_.TpmEnabled -or $_.Shielded }
# (nothing) - none of the 26 VMs uses a vTPM or shielding
```

There were two options: uninstall the feature (permanent, since
nothing uses it), or toggle it alongside HVCI. **The choice was to toggle
it for each session**, the same as HVCI, so the Hyper-V host goes back to
exactly how it was. `Switch-LabBootMode.ps1` now handles both
scenarios, and the unplanned-restart caveat above now applies to both:
on any Hyper-V boot, both values must read `1`.

### Third reboot: native mode

```text
BootEntry           : VMware Lab
BcdHypervisorLaunch : Off
BcdVsmLaunch        : Off
HypervisorPresent   : False       <- the goal
VbsStatus           : Off
ServicesRunning     : none
RegHvciEnabled      : 0
BootVbsReason       : Virtualization-based security (policies: 0) is disabled.
```

**The lesson, for anyone else trying this:** `hypervisorlaunchtype Off`
in a boot entry is a request, not a guarantee. A `DeviceGuard`
scenario set to `Enabled = 1` (two of them, on this host) can turn VBS
back on, and VBS brings the
hypervisor with it. Event 153 in the Kernel-Boot log shows that this
happened, but not which scenario caused it. To find that, list
every key under `Scenarios`.

## 6. The pilot, part 1: ESXi 9.1.1 on an EPYC 3251

With the hypervisor gone, the pilot from the previous post could start.

### VMnet10 becomes the trunk

The old Workstation 17.5 install had left VMnet10 with a host adapter at
`10.0.0.1/8`. That's a stale leftover, and it also put a `10.0.0.0/8`
route on the host. The plan wants a pure host-only trunk, with the
Windows host not on it at all. Export first, then remove the adapter:

```powershell
vnetlib.exe -- export C:\BCDBackup\vnetlib-export-<stamp>-before-VMnet10.hive
vnetlib.exe -- remove adapter vmnet10
```

`vnetlib` returned exit codes that don't mean much (`12` for the
removal), so the result was checked directly instead. The adapter and the
`10.0.0.0/8` route were gone, and the registry showed `UseAdapter 0`
and `UseDHCP 0`. One detail is saved for Gate 2: VMnet10 carries
`JumboPacket = 1514` in its registry config.

### Two throwaway hosts

PILOTESXI1 and PILOTESXI2 were built exactly as specified in the
previous post, in `V:\VMWare\<name>`. Workstation 26H1 has a real
**ESXi 9** guest type (`guestOS = "vmkernel9"`), so no fallback to the
8.x type was needed. Before the installer even mattered, `vmware.log`
answered the most important question:

```text
Monitor Mode: CPL0          <- native; ULM would mean Hyper-V was still underneath
AMD-V enabled.              <- on all four vCPUs: nested virtualization reaches the guest
```

### Gate 1, the CPU: a warning, not a block

The ESXi 9.1.1 boot loader recognized the processor without complaint:

![ESXi 9.1.1 boot loader on PILOTESXI1, showing AMD EPYC 3251 8-Core Processor and 16 GiB]({{ '/assets/img/gallery/pilotesxi1-loader-epyc3251.png' | relative_url }})

The installer found the 64 GB virtual NVMe disk:

![ESXi installer disk selection showing the 64 GiB VMware Virtual NVMe Disk]({{ '/assets/img/gallery/pilotesxi1-installer-nvme-disk.png' | relative_url }})

The deciding screen comes during the system scan, just before the
install is confirmed:

![CPU_SUPPORT WARNING: the CPU on this host may not be supported in future ESXi releases, KB 82794]({{ '/assets/img/gallery/pilotesxi1-cpu-support-warning.png' | relative_url }})

> CPU_SUPPORT WARNING: The CPU on this host may not be supported in
> future ESXi releases. Please plan accordingly. Please refer to KB
> 82794 for more details.

That's a **warning, with Enter to continue**: the same "deprecated,
still supported" status that Broadcom's list gives the EPYC 7001
family. It's not a hard stop, and `allowLegacyCPU=true` was not needed.
The install finished, and after the reboot the host came up on its
own, on the installed 9.1.1 build, with a DHCP address from VMnet1:

![PILOTESXI1 console after install: ESXi 9.1.1.0100.25782009, AMD EPYC 3251, management at https://192.168.111.128/]({{ '/assets/img/gallery/pilotesxi1-dcui-installed.png' | relative_url }})

From the Windows host, `https://192.168.111.128/` answers with HTTP
200, so the Host Client is reachable over VMnet1.

PILOTESXI2 was installed the same way the next day, and it showed
exactly the same thing: one CPU warning, Enter, install, boot.

![PILOTESXI2 installer showing the same CPU_SUPPORT WARNING, KB 82794]({{ '/assets/img/gallery/pilotesxi2-cpu-support-warning.png' | relative_url }})

![PILOTESXI2 booting the installed ESXi 9.1.1.0100.25782009 on the EPYC 3251]({{ '/assets/img/gallery/pilotesxi2-boot-9.1.1.png' | relative_url }})

## 7. The pilot, part 2: driving the hosts from PowerShell

The original plan was to type `esxcli` commands over SSH. Two things
changed that:

- SSH is off by default on ESXi, and turning it on is another manual
  step on each host.
- An agent can't type into an SSH password prompt, and a root
  password shouldn't pass through a chat window anyway.

The alternative is PowerCLI's `Get-EsxCli -V2`. It exposes the
**whole `esxcli` namespace over the vSphere API**, so
`esxcli network vswitch standard add` becomes
`$esxcli.network.vswitch.standard.add.Invoke(...)`. Same commands, same
results, and nothing to enable on the host.

### Install PowerCLI offline, and check it first

VCF.PowerCLI 9.1.1 was already saved in the lab software folder
(`Save-Module` from the PowerShell Gallery), so there's no `SHA256SUMS`
line for it. The publisher's signature is the check instead:

```powershell
$src = 'C:\Tools\ISOs\VSphere9Lab\VCF.PowerCLI-9.1.1'
Get-ChildItem $src -Recurse -Include *.psd1,*.dll,*.cat |
    Get-AuthenticodeSignature | Group-Object Status
# Valid  163      (signers: Broadcom Inc, Microsoft Windows)
```

PowerCLI is 37 modules, and this job only needs
`VMware.VimAutomation.Core` plus what it depends on. The first attempt,
copying five modules picked by *guesswork*, failed with
`The required module 'VMware.OpenAPI' is not loaded`. So the script
follows the `RequiredModules` chain itself and copies exactly that, for
the current user only:

```powershell
$dst  = "$HOME\Documents\PowerShell\Modules"
$todo = [Collections.Generic.Queue[string]]::new(); $todo.Enqueue('VMware.VimAutomation.Core'); $seen = @{}
while ($todo.Count) {
    $m = $todo.Dequeue(); if ($seen[$m]) { continue }; $seen[$m] = 1
    $psd = Get-ChildItem "$src\$m" -Recurse -Filter "$m.psd1" | Select-Object -First 1
    foreach ($r in @((Import-PowerShellDataFile $psd.FullName).RequiredModules)) {
        if ($r) { $todo.Enqueue($(if ($r -is [hashtable]) { $r.ModuleName } else { $r })) }
    }
}
$seen.Keys | ForEach-Object { Copy-Item "$src\$_" "$dst\$_" -Recurse }
# VMware.OpenAPI, VMware.Vcf.Sso, VMware.Vim, VMware.VimAutomation.Cis.Core,
# VMware.VimAutomation.Common, VMware.VimAutomation.Core, VMware.VimAutomation.Sdk

Import-Module VMware.VimAutomation.Core          # 13.5.1.25718932
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false `
    -InvalidCertificateAction Ignore -Confirm:$false   # pilot hosts use self-signed certs
```

Ignoring certificate errors is acceptable for two throwaway hosts on a
host-only network. It's something to switch back once the real lab has
certificates from its own CA.

### The root password never enters the chat

The owner saved the credential by hand, in a separate PowerShell
window, as Administrator. DPAPI ties the file to that Windows account
on this machine, so the agent (running as the same account) can use it, but
the file is useless anywhere else:

```powershell
Get-Credential -UserName root -Message 'PILOTESXI root' |
    Export-Clixml $CredPath   # readable only by this account, on this machine
```

The management IPs came from Workstation, with no console needed:

```powershell
vmrun -T ws getGuestIPAddress V:\VMWare\PILOTESXI1\PILOTESXI1.vmx   # 192.168.111.128
vmrun -T ws getGuestIPAddress V:\VMWare\PILOTESXI2\PILOTESXI2.vmx   # 192.168.111.129
```

## 8. Gate 2: tagged jumbo frames across VMnet10

### What gets built on each host

This is the same design as in the previous post, step for step. Here's
the core of `Test-PilotGate2.ps1`, run against each host:

```powershell
$vi  = Connect-VIServer -Server $h -Credential (Import-Clixml $CredPath) -Force
$esx = Get-EsxCli -VMHost (Get-VMHost -Server $vi) -V2

# esxcli network vswitch standard add / uplink add / set -m 9000
$esx.network.vswitch.standard.add.Invoke(@{ vswitchname = 'vSwitch1' })
$esx.network.vswitch.standard.uplink.add.Invoke(@{ vswitchname = 'vSwitch1'; uplinkname = 'vmnic1' })
$esx.network.vswitch.standard.set.Invoke(@{ vswitchname = 'vSwitch1'; mtu = 9000 })

# esxcli network vswitch standard portgroup add / set --vlan-id 60
$esx.network.vswitch.standard.portgroup.add.Invoke(@{ vswitchname = 'vSwitch1'; portgroupname = 'PG-VLAN60' })
$esx.network.vswitch.standard.portgroup.set.Invoke(@{ portgroupname = 'PG-VLAN60'; vlanid = 60 })

# esxcli network ip interface add -m 9000 / ipv4 set (.101 on host 1, .102 on host 2)
$esx.network.ip.interface.add.Invoke(@{ interfacename = 'vmk1'; portgroupname = 'PG-VLAN60'; mtu = 9000 })
$esx.network.ip.interface.ipv4.set.Invoke(@{ interfacename = 'vmk1'; type = 'static'
                                            ipv4 = '10.100.60.101'; netmask = '255.255.255.0' })
```

The real script checks for each object before creating it, so it's
safe to run again. It also **reads everything back** rather than
trusting the calls:

```text
192.168.111.128 connected: ESXi 9.1.1 build 25782009
  nic vmnic0 mac 00:0c:29:b8:04:ab link Up mtu 1500 driver nvmxnet3
  nic vmnic1 mac 00:0c:29:b8:04:b5 link Up mtu 1500 driver nvmxnet3
  READBACK vSwitch1 mtu=9000 uplinks=vmnic1 | PG-VLAN60 vlan=60 | vmk1 mtu=9000 ip=10.100.60.101/255.255.255.0
192.168.111.129 connected: ESXi 9.1.1 build 25782009
  nic vmnic0 mac 00:0c:29:d2:20:f6 link Up mtu 1500 driver nvmxnet3
  nic vmnic1 mac 00:0c:29:d2:20:00 link Up mtu 1500 driver nvmxnet3
  READBACK vSwitch1 mtu=9000 uplinks=vmnic1 | PG-VLAN60 vlan=60 | vmk1 mtu=9000 ip=10.100.60.102/255.255.255.0
```

Is `vmnic1` really the VMnet10 NIC? Compare the MACs against the
`.vmx` files, rather than assuming the PCI order:

```powershell
Select-String V:\VMWare\PILOTESXI*\*.vmx -Pattern '^ethernet1\.(generatedAddress|vnet) '
# PILOTESXI1  ethernet1.vnet = "VMnet10"   ethernet1.generatedAddress = "00:0c:29:b8:04:b5"
# PILOTESXI2  ethernet1.vnet = "VMnet10"   ethernet1.generatedAddress = "00:0c:29:d2:20:00"
```

### The test

`esxcli network diag ping` is `vmkping` over the API. It's run from
host 1 to host 2, out of `vmk1`, with the don't-fragment bit set:

```powershell
# $esx1 / $esx2: the Get-EsxCli -V2 objects for PILOTESXI1 / PILOTESXI2, as above
foreach ($size in 1472, 1572, 8972) {
    $esx1.network.diag.ping.Invoke(@{ host = '10.100.60.102'; interface = 'vmk1'
                                      df = $true; size = $size; count = 3 })
}
```

```text
PING 10.100.60.101 -> 10.100.60.102 df size 1472 (MTU 1500): tx 3 rx 3 loss 0% => PASS
PING 10.100.60.101 -> 10.100.60.102 df size 1572 (MTU 1600): tx 3 rx 3 loss 0% => PASS
PING 10.100.60.101 -> 10.100.60.102 df size 8972 (MTU 9000): tx 3 rx 3 loss 0% => PASS
```

**All three passed, on the first run.** 8972 was the one in doubt,
because VMnet10's registry config says `JumboPacket = 1514`.
Whatever that value controls, it doesn't limit frames between two VMs
on the same host-only network.

### Proving the pass means something

A pass is only worth something if the test can also fail, so three
controls followed:

```powershell
# 1. Wrong VLAN on host 2: if tags were ignored, this would still answer
$esx2.network.vswitch.standard.portgroup.set.Invoke(@{ portgroupname = 'PG-VLAN60'; vlanid = 61 })
$esx1.network.diag.ping.Invoke(@{ host = '10.100.60.102'; interface = 'vmk1'; df = $true; size = 1472; count = 3 })
# tx 3 rx 0 loss 100%        <- VLANs really are separated
$esx2.network.vswitch.standard.portgroup.set.Invoke(@{ portgroupname = 'PG-VLAN60'; vlanid = 60 })
# 8972 again: tx 3 rx 3       <- and back

# 2. One byte over the MTU: a 9001-byte packet with DF set must be refused
$esx1.network.diag.ping.Invoke(@{ host = '10.100.60.102'; interface = 'vmk1'; df = $true; size = 8973; count = 2 })
# sendto() failed (Message too long)   <- DF is honored, so the 8972 pass was a real 9000-byte packet
```

The third control, persistence, came without extra work (see the next section).
PILOTESXI1 had to be shut down and restarted, and afterwards `vmk1`
was still at MTU 9000 with the same IP, and 8972 still went `3/3`.

**Gate 2: PASS.** Workstation 26H1's host-only network carries
802.1Q-tagged 9000-byte frames between nested ESXi hosts. The design's
single trunk network (VMnet10) with VLANs stays as it is, and so do
MTU 9000 for vMotion and vSAN and 1600+ for NSX TEP.

## 9. Gate 1, finished: a VM two levels deep

The last Gate 1 check is a VM *inside* a nested host. If it reaches its
firmware, the nested host can run VMs of its own.

### No datastore

The first attempt failed straight away:

```text
Nested VM test on 192.168.111.128, datastore  free 0 GB
Cannot validate argument on parameter 'Datastore'. The argument is null or empty.
```

PILOTESXI1 had **no datastore at all**. Its only disk is the 64 GB boot
device, and ESXi 9.1 keeps all of it for the system and OSDATA
partitions. That's worth knowing for the real build: the nested hosts
get separate disks for vSAN anyway, but any host meant to hold local
VMs needs a second disk.

So: a clean shutdown, a 20 GB second NVMe disk, and back up:

```powershell
Stop-VMHost -VMHost (Get-VMHost -Server $vi) -Force -Confirm:$false   # graceful; powered off in ~10 s

$d = 'V:\VMWare\PILOTESXI1'
vmware-vdiskmanager -c -s 20GB -a lsilogic -t 0 "$d\PILOTESXI1-data.vmdk"   # -a is only a descriptor hint; the disk is attached as NVMe below
Copy-Item "$d\PILOTESXI1.vmx" "$d\PILOTESXI1.vmx.bak-before-datadisk"
Add-Content "$d\PILOTESXI1.vmx" "nvme0:1.present = `"TRUE`"`nnvme0:1.fileName = `"PILOTESXI1-data.vmdk`""
vmrun -T ws start "$d\PILOTESXI1.vmx" gui                             # Host Client answering again in ~65 s

$vmh = Get-VMHost -Server (Connect-VIServer 192.168.111.128 -Credential (Import-Clixml $CredPath))   # reconnect after the reboot
$lun = Get-ScsiLun -VMHost $vmh -LunType disk | Where-Object CapacityGB -lt 30
New-Datastore -VMHost $vmh -Name pilot1-ds -Path $lun.CanonicalName -Vmfs
# pilot1-ds  VMFS 6.82  19.75 GB
```

### The nested VM

An empty VM: no OS, 1 vCPU, 512 MB, a 1 GB thin disk. Then power it
on, and ask the host for a console screenshot:

```powershell
$vm = New-VM -VMHost $vmh -Name NESTEDTEST1 -Datastore pilot1-ds -NumCpu 1 -MemoryMB 512 `
             -DiskMB 1024 -DiskStorageFormat Thin -GuestId otherGuest64
Start-VM $vm
$shot = $vm.ExtensionData.CreateScreenshot()      # "[pilot1-ds] NESTEDTEST1/NESTEDTEST1-1.png"
# then Copy-DatastoreItem through a VimDatastore PSDrive to get the PNG
```

The first screenshot, taken 15 seconds after power-on, was **all
black**. Powered on doesn't prove the VM is running code. The nested
VM's own `vmware.log`, pulled off the datastore, is the real evidence:

```text
IOPL_Init: VMware nested VM support detected
Monitor Mode: ULM
Nested Paging:          yes
BIOS-UUID is 56 4d c5 64 48 4c af 20-b6 06 c4 b4 f2 db f3 22
[msg.Backdoor.OsNotFound] No operating system was found. ...
```

The BIOS ran, found the empty disk, and gave up looking for an OS,
which is exactly what an empty VM should do. A second screenshot a
little later shows it:

![NESTEDTEST1, a VM inside nested ESXi: Intel E1000e PXE boot, PXE-E53 no boot filename, Operating System not found]({{ '/assets/img/gallery/pilot-nestedtest1-pxe-firmware.png' | relative_url }})

That's three levels of software on one EPYC 3251: Windows Server
running Workstation, Workstation running ESXi 9.1.1, and ESXi running a
VM whose BIOS and PXE ROM execute.

One thing noted rather than explained: the nested host logs
`Monitor Mode: ULM` for its VM, where the Workstation VMs on the
Windows host log `CPL0`. On the Windows host, `ULM` was the warning
sign for "Hyper-V is still underneath". Inside a nested ESXi, together
with `nested VM support detected`, it seems to be just how ESXi runs a
VM when it is itself a guest. The VM ran fine. If guest performance in
the real build turns out to be poor, this is the first line to look
at. (The script now waits 40 seconds before the screenshot.)

**Gate 1: PASS.** Both hosts install with a deprecation warning only
and boot without intervention, and PILOTESXI1 runs a guest one level
further down.

## 10. Before cleanup: a real OS two levels down

A BIOS screen proves the CPU can run a nested guest. It doesn't prove
the guest gets usable virtual hardware. So, before the pilot hosts are
deleted, NESTEDTEST1 gets a real operating system: FreeBSD 15.1, shell
only, no GUI. Then a few commands to show what hardware it sees.

### Reshape the test VM to what ESXi recommends

ESXi 9.1.1 knows FreeBSD 15. Asking the host (hardware version
`vmx-22`) what it recommends:

```powershell
# $env: the host's EnvironmentBrowser (the vSphere object that answers "what does this host support?")
$co = $env.QueryConfigOptionEx((New-Object VMware.Vim.EnvironmentBrowserConfigOptionQuerySpec -Property @{ Key = 'vmx-22' }))
$co.GuestOSDescriptor | Where-Object Id -match 'freebsd15_64'
# freebsd15_64Guest | FreeBSD 15 or later versions (64-bit) | mem 1024 disk 8192
#   nic VirtualVmxnet3  scsi ParaVirtualSCSIController  fw bios
```

So the 512 MB, LSI Logic, E1000e test VM from Gate 1 becomes:

```powershell
Set-VM $vm -GuestId freebsd15_64Guest -NumCpu 2 -MemoryMB 2048
$vm | Get-HardDisk | Set-HardDisk -CapacityGB 10                  # still thin
$vm | Get-NetworkAdapter | Remove-NetworkAdapter
New-NetworkAdapter -VM $vm -NetworkName 'VM Network' -Type Vmxnet3 -StartConnected
$vm | Get-ScsiController | Set-ScsiController -Type ParaVirtual
New-CDDrive -VM $vm -IsoPath '[pilot1-ds] iso/FreeBSD-15.1-RELEASE-amd64-disc1.iso' -StartConnected
```

The ISO came from `download.freebsd.org` (15.2 was still at BETA3, so
15.1-RELEASE), was checked against the published SHA256 before use, and
uploaded to `pilot1-ds` with `Copy-DatastoreItem` (1.3 GB in 164 s).

### Typing into a VM that has no network yet

The installer is interactive, and there is no SSH into an installer.
The vSphere API has two calls that cover it: `CreateScreenshot` (used in
Gate 1) and `PutUsbScanCodes`, which sends keystrokes as USB HID codes.
A small helper wraps them:

```powershell
. .\NestedConsole.ps1     # Send-VMText, Send-VMKey, Send-VMSecret, Save-VMShot

function New-HidEvent([int]$Code, [bool]$Shift) {
    $e = New-Object VMware.Vim.UsbScanCodeSpecKeyEvent
    $e.UsbHidCode = ($Code -shl 16) -bor 0x0007          # HID usage code in the high 16 bits
    if ($Shift) { $e.Modifiers = New-Object VMware.Vim.UsbScanCodeSpecModifierType -Property @{ LeftShift = $true } }
    $e
}
# 'a' = 0x04 ... 'z' = 0x1d, '1' = 0x1e ... '0' = 0x27, Enter 0x28, Tab 0x2b, Space 0x2c, arrows 0x4f-0x52
```

Each install step is one call to a wrapper (`Invoke-NestedStep.ps1`):
send keys, wait, take a screenshot, and *look at it* before choosing the
next key. Every screen of the install was read before the next keypress.

Two bugs in the helper, both caught on the first test:

- `@(0x04 + $_, $false)` is not `@((0x04 + $_), $false)`. In PowerShell
  the comma binds tighter than `+`.
- A PowerShell hashtable ignores case, so `$map['a']` and `$map['A']`
  are the same key, and every lowercase letter would have been typed
  shifted. The fix is a case-sensitive dictionary:
  `[Collections.Generic.Dictionary[string,object]]::new([StringComparer]::Ordinal)`.

The root password was generated on the host, saved as a DPAPI
credential, and typed by `Send-VMSecret`. It never appears in a command
line, a log or this post. The installer's masked fields showed 20
characters each, which matched the generated length.

### The install, and the one wrong turn

The keys, in order: **Install** → default keymap → hostname
`nestedtest1` → ...

FreeBSD 15 asks whether to install the base system as traditional
**distribution sets** or as **packages** (pkgbase, "technology
preview"). Distribution sets looked like the conservative option. The
result:

```text
Some installation files were not found on the boot volume. The next few
screens will allow you to configure networking so that they can be
downloaded from the Internet.
```

This VM has host-only networking, no internet. Mounting the ISO on the
host explained it: the 15.1 disc1 image has **no** `usr/freebsd-dist`
(the distribution sets) and does have `usr/freebsd-packages/repos`. On
15.1, disc1 installs offline *only* through the packages path. Nothing
had been written to disk yet, so: reset the VM, choose **Packages**,
then **Offline (Limited Packages)**.

The rest: Auto (UFS) on the entire disk `da0`, GPT (boot, 9.5 GB UFS,
512 MB swap), commit. Components: `base` kept (so tools like `pciconf`
are definitely there), `kernel-dbg` and `lib32` unticked. Then 214
packages from the ISO:

![FreeBSD 15.1 installer: pkgbase packages being installed offline, 69 of 214]({{ '/assets/img/gallery/pilot-freebsd151-pkgbase-offline-install.png' | relative_url }})

Root password, `vmx0` (VMware VMXNET3) on Auto/DHCP, UTC, default
services (sshd, dumpdev), no hardening changes, no extra users,
**Finish**. At the last screen, **Shutdown**, not Reboot: the ISO
was still connected, and shutting down first meant the next boot could
only come from the disk. Eject, then power on:

```powershell
$vm | Get-CDDrive | Set-CDDrive -NoMedia
Start-VM $vm
```

The first screenshot at 60 seconds was black, like the first boot from
the ISO. At 90 seconds:

![FreeBSD 15.1 first boot inside nested ESXi: host keys generated, sshd started, login prompt on nestedtest1]({{ '/assets/img/gallery/pilot-freebsd151-first-boot-login.png' | relative_url }})

### What the guest sees

Logged in as root through the same keystroke helper, then:

```sh
freebsd-version -ku; uname -mr
sysctl kern.vm_guest hw.hv_vendor hw.model hw.ncpu hw.physmem
dmesg | grep -E "^(CPU:|Hypervisor:|real memory|avail memory|FreeBSD/SMP:)"
```

![FreeBSD 15.1 hardware detection: kern.vm_guest vmware, hypervisor VMwareVMware, AMD EPYC 3251, 2 CPUs, 2048 MB]({{ '/assets/img/gallery/pilot-freebsd151-hw-cpu-hypervisor.png' | relative_url }})

- `kern.vm_guest: vmware` and `Hypervisor: Origin = "VMwareVMware"`:
  FreeBSD knows it is a VMware guest. (Workstation and ESXi report the
  same vendor string, so this alone doesn't say which layer is
  directly above it.)
- `hw.model: AMD EPYC 3251 8-Core Processor` at 2499.99 MHz: the real
  CPU name is passed all the way through both layers.
- 2 CPUs (1 package × 2 cores) and 2048 MB, exactly what the VM was
  given.

```sh
dmesg | grep -E "^(pvscsi0|vmx0|da0|cd0|vgapci0|atapci0): <" | cut -c1-79
camcontrol devlist
ifconfig vmx0 | grep -E "flags|ether|inet |media|status"
gpart show -p da0
```

![FreeBSD 15.1 device detection: pvscsi0, vmx0 with DHCP address, da0 VMware Virtual disk 2.0 10 GB GPT layout]({{ '/assets/img/gallery/pilot-freebsd151-hw-devices.png' | relative_url }})

- `pvscsi0: <VMware Paravirtual SCSI Controller>` and `vmx0: <VMware
  VMXNET3 Ethernet Adapter>` both work with the drivers in the base
  system. No VMware Tools are needed for the disk or the NIC.
- `vmx0` came up `active` and got `192.168.111.130` by DHCP. Its traffic
  goes through the nested host's `vSwitch0` and out to Workstation's
  host-only VMnet1, which hands out the address.
- `da0: <VMware Virtual disk 2.0>`, 10 GB, with the GPT layout the
  installer made.

**Result:** a current FreeBSD installs and runs inside a VM, inside
nested ESXi 9.1.1, inside Workstation, on the EPYC 3251, with
paravirtual disk and network devices. That matters for the build,
because the lab's router (FBSDRTR1) is going to be FreeBSD.

## 11. One more try before cleanup: GPU passthrough to nested ESXi

The server has an NVIDIA Tesla P4 that currently does nothing. Handing
it to a nested ESXi host, and then on to a VM inside it, would have been
a nice bonus for the lab. The expectation was that Workstation
can't do this. Before the pilot hosts were deleted, that was
worth confirming by a test, not assuming.

### The card, as the host sees it

Read-only checks first:

```powershell
Get-PnpDevice -PresentOnly | Where-Object InstanceId -match 'VEN_10DE' | Select-Object Status, FriendlyName, InstanceId
# OK  NVIDIA Tesla P4  PCI\VEN_10DE&DEV_1BB3&SUBSYS_11D810DE&REV_A1\...

$id = (Get-PnpDevice -PresentOnly | Where-Object InstanceId -match 'VEN_10DE').InstanceId
'DEVPKEY_Device_BusNumber', 'DEVPKEY_Device_Address', 'DEVPKEY_Device_DriverVersion' |
    ForEach-Object { "$_ = " + (Get-PnpDeviceProperty -InstanceId $id -KeyName $_).Data }
# BusNumber = 6, Address = 0  ->  PCI 06:00.0
# DriverVersion = 32.0.15.8142  (the Windows NVIDIA driver owns the card)

(Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard -ClassName Win32_DeviceGuard).AvailableSecurityProperties
# 1,3,4,5,6,8   <- 3 = DMA protection, i.e. an IOMMU is present and usable
```

So the hardware side is fine: the card is healthy at PCI `06:00.0`, and
the platform has an IOMMU, which device passthrough needs.

### The test

Workstation's GUI has no passthrough option, but `.vmx` files from ESXi
use `pciPassthru*` keys. Would Workstation honor them if they were added
by hand? PILOTESXI2 is the throwaway: put it in maintenance mode, shut
it down cleanly, back up the `.vmx`, add the keys, power on:

```powershell
Set-VMHost $h -State Maintenance; Stop-VMHost $h -Force      # PILOTESXI2, over PowerCLI
Copy-Item PILOTESXI2.vmx PILOTESXI2.vmx.bak-before-pcipassthru
```

```ini
pciPassthru0.present = "TRUE"
pciPassthru0.id = "0000:006:00.0"
pciPassthru0.vendorId = "0x10de"
pciPassthru0.deviceId = "0x1bb3"
pciPassthru0.systemId = ""
pciPassthru0.pciSlotNumber = "256"
```

```powershell
vmrun -T ws start PILOTESXI2.vmx nogui
# Error: Unknown error
```

The VM's `vmware.log` gives the real answer. Workstation read the keys
(they appear in its config dump), then:

```text
DICT      pciPassthru0.present = "TRUE"
DICT           pciPassthru0.id = "0000:006:00.0"
...
PANIC: NOT_IMPLEMENTED bora\devices\pcipassthru\pciPassthruStubs.c:73
```

`pciPassthruStubs.c`: Workstation's VM process contains the PCI
passthrough device only as an empty stub that panics when called. That
leaves no hidden setting to look for: the feature isn't in this
version of the product. And with no
passthrough into the nested host, there's nothing for it to pass on to
a VM.

Cleanup, verified: the `.vmx` was restored from the backup (zero
`pciPassthru` lines left), and PILOTESXI2 booted, left maintenance mode,
and kept its Gate 2 setup (`vmk1` still `10.100.60.102`). The P4 still
shows `OK` on the Windows driver. Workstation never touched the card.

**Result: GPU passthrough to nested ESXi on Workstation 26H1 is not
possible.** Not "not supported", but not implemented.

### Ways the P4 could still be used in this lab

1. **Hyper-V Discrete Device Assignment (DDA)** to a VM in the Hyper-V
   lab. This is the supported route on this server: the card is
   dismounted from the host and given whole to one VM. For example, a
   Linux VM for CUDA or local AI inference, or a GPU for a Remote
   Desktop session host. It isn't nested ESXi, but it puts an idle card
   to work. **That gets its own post, once the server is back in the
   Hyper-V lab.**
2. **ESXi on bare metal, as a third boot option.** A real (not nested)
   ESXi host can pass the whole P4 to a VM with DirectPath I/O, which is
   the result the nested test was after. DirectPath I/O needs
   no NVIDIA software on the host, only the driver in the guest. Before
   it's worth trying, two things need checking: whether ESXi 9 has a
   driver for this board's built-in network ports, and, if the card were
   ever to be shared between VMs (vGPU), whether NVIDIA's ESXi software
   still covers the P4's Pascal generation. It also carries a real risk:
   the server's data disks hold the Hyper-V lab, so ESXi could only ever
   go on a dedicated disk of its own, never on those.

## 12. The round trip: back to Hyper-V, and back again

The whole point of the second boot entry is that the Hyper-V lab is
never more than one reboot away. Up to now that was only a claim: every
reboot in this post went *into* `VMware Lab`. With the pilot cleaned
up, it was time to prove the other direction, with the real lab on the
other side of it.

### Going back

All Workstation VMs were already gone, so the switch was one command:

```powershell
.\Switch-LabBootMode.ps1 -Mode HyperV -Restart
# HVCI 0 -> 1, Host-Guardian 0 -> 1, no one-time boot armed,
# so the normal restart lands on the default entry
```

### Check 1: is Hyper-V really back, with its hardening?

The same read-only report as before, plus the Host-Guardian value read
from the registry, now expecting the opposite answers. All of them came back right:

| Check | In `VMware Lab` | Back in Hyper-V |
|---|---|---|
| `HypervisorPresent` | `False` | **`True`**: the hypervisor is back |
| `VbsStatus` | `Off` | **`Running`** |
| `ServicesRunning` | none | **HVCI**: Memory integrity is on again |
| HVCI scenario `Enabled` | `0` | **`1`** |
| Host-Guardian scenario `Enabled` | `0` | **`1`** |

Then the Hyper-V side itself: the Virtual Machine Management service
was running, all 26 VMs were listed and `Off`, exactly as they were
left, and the only Hyper-V admin error since the boot was a known,
harmless one about live migration (it needs a domain-joined host).

### The surprise: `Get-VM` belonged to someone else now

The first lab command failed in a way that looked alarming:

```text
PS> Get-VM
Get-VM: You are not currently connected to any servers. Please connect first using a Connect cmdlet.
```

That isn't a Hyper-V error at all. It's PowerCLI's. Section 7
installed PowerCLI for the pilot, and PowerCLI has its own `Get-VM`
(for vSphere VMs). When two modules export the same name, PowerShell
uses the one it finds first in its module search path, and the
per-user folder PowerCLI went into comes first:

```powershell
Get-Command Get-VM
# CommandType Name   Source
# Cmdlet      Get-VM VMware.VimAutomation.Core   <- not Hyper-V
```

The lab's own PowerShell module (the helpers that list, checkpoint
and remote into the Hyper-V VMs) called plain `Get-VM` and
`Checkpoint-VM`, so every one of those helpers broke too. The fix is
to name the module explicitly, which always works no matter what else
is installed:

```powershell
Hyper-V\Get-VM               # instead of Get-VM
Hyper-V\Checkpoint-VM ...    # instead of Checkpoint-VM
```

Five lines in the module, and the habit for interactive use from now
on. **Lesson:** installing PowerCLI on a Hyper-V host quietly changes
what `Get-VM` means. Scripts that run on such a host should always use
the module-qualified names.

### Check 2: does the lab actually come up?

An empty Hyper-V that boots isn't the same as a lab that works, so
the owner asked for a partial start: the firewall, one domain controller,
and the three-node SQL Server Always On cluster that most of the lab's
services depend on. One VM at a time, each checked before the next.

1. **pfSense**, then **DC01**: the directory, DNS, Kerberos and SYSVOL
   replication services all running.
2. **SQL02** first, because it was the last primary replica. Alone, it
   sat in `Joining`. That looks bad but is expected: dynamic quorum had
   left SQL03 holding the other vote at the last shutdown, and the
   file-share witness lives on FS01, which stayed off, so SQL02 alone
   had no majority.
3. **SQL03**: two nodes form a majority, the cluster came up, and the
   availability group came online on SQL02.
4. **SQL01**: all three replicas connected and healthy, and all eight
   databases in the availability group reported healthy within about 90
   seconds. SQL Server Agent, which the previous post said to check by
   hand, was running on all three nodes; SQL01's is set to delayed start
   and came up a few minutes later.

The only red mark was the cluster's core resource group showing
`Failed`, and that was the file-share witness alone, because its file
server was still off. Expected, and not worth starting another VM to
make the dashboard green.

### The shutdown order matters as much as the start order

Then everything went down again, in reverse: SQL01, SQL03, SQL02 (the
primary stayed on SQL02 the whole time), DC01, pfSense.

With dynamic quorum, the cluster takes the vote away from each node as
it leaves. When the last one, SQL02, went down, it was the **only node
still holding a vote**. That decides the next start: SQL02 has to come
up first, then SQL03, then SQL01. Start one of the others first and it
waits for a majority that can't form without SQL02. That order went
into the operations log before the reboot, because it's exactly the kind
of detail that's gone from memory by the next session.

### And back to VMware

```powershell
.\Switch-LabBootMode.ps1 -Mode VMware -Restart
```

```text
BootEntry           : VMware Lab
BcdHypervisorLaunch : Off
BcdVsmLaunch        : Off
HypervisorPresent   : False
VbsStatus           : Off
ServicesRunning     : none
RegHvciEnabled      : 0
BootVbsReason       : Virtualization-based security (policies: 0) is disabled.
```

Native mode on the first try, and all 26 Hyper-V VMs still `Off` and
listed. The round trip works in both directions with one command each
way, and the Hyper-V lab came back healthy. That was the condition for
starting the real build.

## Where things stand

| Item | State |
|---|---|
| Workstation | 26H1u1 (26.0.1 build 25688693), 64-bit, virtual networks preserved |
| Pending reboot | Taken with the first boot into `VMware Lab`; three one-time boots in all before native mode |
| VBS / HVCI in `VMware Lab` | **Off, confirmed**: `HypervisorPresent False`. Two registry triggers (HVCI and Host-Guardian), both toggled for each session with `Switch-LabBootMode.ps1`. No UEFI lock |
| Default boot entry | Unchanged: Windows Server, Hyper-V on |
| New boot entry | `VMware Lab`, hypervisor and VBS set to `Off` in the entry. It was added to the boot menu, but after the session's reboots it **no longer appears in `displayorder`** (cause not yet known). It still exists and the one-time boot reaches it, so the menu is currently Hyper-V only. Re-adding it is one command (`bcdedit /displayorder <GUID> /addlast`), held back until the cause is understood |
| VMnet10 | Host adapter removed; pure host-only trunk, no DHCP |
| Gate 1 (CPU) | **PASS**: both hosts on ESXi 9.1.1 with a CPU deprecation warning only (KB 82794), no `allowLegacyCPU`; a VM inside a nested host reaches its BIOS/PXE |
| Gate 2 (network) | **PASS**: VLAN 60, DF set, 1472 / 1572 / 8972 all `3/3`; wrong VLAN `0/3`; 8973 refused; survives a reboot |
| Nested guest | NESTEDTEST1 on PILOTESXI1: FreeBSD 15.1-RELEASE (pkgbase, offline install), PVSCSI + VMXNET3, boots from its own disk |
| GPU passthrough | **Not possible** to nested ESXi on Workstation 26H1: `pciPassthru` keys make the VM panic (`NOT_IMPLEMENTED ... pciPassthruStubs.c`). Change reverted; the Tesla P4 is untouched and still idle |
| Pilot hosts | **Deleted**: both shut down cleanly over PowerCLI (the nested FreeBSD VM was hard-stopped first), removed with `vmrun deleteVM`, folders and Workstation library entries gone; `V:\VMWare` is empty again |
| PowerCLI | VCF.PowerCLI 9.1.1 core modules, current user only. Certificate checks are still ignored, on purpose: the build's nested hosts and vCenter start with self-signed certificates. Shadows Hyper-V's `Get-VM`: use `Hyper-V\Get-VM` on this host |
| Round trip | **Proven both ways**: VMware Lab → Hyper-V (hypervisor, HVCI and Host-Guardian back, lab healthy) → VMware Lab (native mode again) |
| BCD backups | Before and after, on C:, V: and the USB key |
| Recovery USB | WS2025 Setup / WinRE, split image (4 editions readable), BCD backups, recovery README; 23.3 GB free. **Not yet boot-tested** |
| Hyper-V lab | Started and checked during the round trip (firewall, a DC, the SQL cluster: healthy apart from the witness, whose file server stayed off), then shut down again. All VMs Off, as planned. Next start: SQL02 first |
| Broadcom downloads | SHA-256 recorded and the Workstation installer's signature checked; **not yet compared against the Broadcom portal** |
| Windows Update | **Not paused** during the session, contrary to the previous post's plan |
| Still open | A test boot from the USB key (F11); why `VMware Lab` left the boot menu; the portal hash check |

## What's next

The pilot did its job: nothing found so far stops the design. The
pilot hosts are deleted, and nothing from the pilot carries into the
build except VMnet10, which stays configured as the trunk.

1. The build starts with the infra VMs: the FreeBSD router, the domain
   controller and the Git server. The router's internet-facing side
   will take an address from the home router by DHCP, with a
   reservation so it never changes.
2. One lesson goes straight into the design: a nested host's 64 GB boot
   disk leaves **no** local datastore, so plan disks for that.
3. Another: the FreeBSD 15.1 disc1 ISO installs offline only as
   packages (pkgbase). Distribution sets come from the network; whether
   the dvd1 image carries them wasn't checked. Worth knowing before
   building FBSDRTR1.
4. The Tesla P4 stays out of the vSphere lab. Giving it to a Hyper-V VM
   with DDA gets its own post, back in the Hyper-V lab.

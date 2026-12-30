---
title: "Building the Federation Server: ADFS for Single Sign-On"
author: uzrg
date: 2026-11-21 18:00:00 +0800
categories: [Blogging, Homelab, Virtualization, VMware, vSphere]
tags: [VMware, vSphere, VMware Workstation, Windows Server 2025, ADFS, Federation, SAML, OIDC, gMSA, AD CS, PKI, Single Sign-On, PowerShell, AI Agent]
pin: false
---

# Executive summary

**Goal.** Build R1ADFS1, the lab's Active Directory Federation Services
(ADFS) server, through which applications such as vCenter, Grafana and
GitLab will sign users in with their AD accounts instead of each needing
local user names and passwords.

**Outcome.** A one-node ADFS farm now answers at `sts.myhomelab.vm.lab`.
It runs under a group Managed Service Account (gMSA) and serves HTTPS
with a certificate from the lab CA. In tests from another machine, the
certificate was trusted with no overrides, the OIDC and SAML metadata
were reachable, a test user signed in and a wrong password was rejected.
No application is connected yet.

**What didn't go to plan.** Three errors, each fixed:

- **Certificate request denied.** The request was checked against the
  computer account, not the admin, so the template had to allow the
  ADFS servers to enroll.
- **Vague farm-install error.** It most likely came from the install
  script's error handling, which hid the real error.
- **gMSA not found (the real blocker).** ADFS setup only looks for its
  gMSA in AD's default `Managed Service Accounts` container, not under
  `LabOU`. Moving the account fixed it, and it is now a documented
  exception to the lab's placement rule.

**Risk.** Low for the home network: R1ADFS1 is a single node, so while
it is down every federated sign-in fails, and each application will need
a recovery path that doesn't depend on ADFS, where it supports one. ADFS
also depends on R1DC1 for authentication and DNS. Two lab-only changes
remain: the WebServer certificate template now grants Enroll to the ADFS
servers' group, and the IdP-initiated sign-on page is still enabled from
testing. The certificate's private key isn't exportable, so a second
node would need a different template.

---

# The third VM: single sign-on for the lab's applications

With [R1DC1]({% post_url 2026-11-21-vsphere9-infra-r1dc1 %}) running,
the lab has accounts, DNS and a certificate authority. The next VM,
**R1ADFS1**, runs **Active Directory Federation Services (ADFS)**. It
turns those AD accounts into a single sign-in for the applications that
come later: vCenter, Grafana, Zabbix, GitLab and phpIPAM.

This post is written so that an administrator who knows Active Directory
but has never built ADFS can follow it. It covers the concepts before
the commands. Each step explains the **why**, gives the **commands**
and, where it matters, ends with a **check** that proves it worked. It
also includes the three errors hit along the way and how each one was
tracked down, because that's the part most guides leave out.

As in the rest of the series, an AI agent did the hands-on work and kept
the log. The lab's owner made the decisions.

## 1. The concepts, before any commands

### What problem does ADFS solve?

Without federation, every application keeps its own user list or
authenticates users itself against Active Directory (over LDAP or
Kerberos). The LDAP ones each need a service account to read AD and see
users' passwords, and every application needs its own configuration.

With federation, applications **don't check passwords at all**. They
send the user to one trusted place, the *identity provider*. The
identity provider checks who the user is and sends them back with a
signed note that says "this is adfs.test, and here is what I know about
them". The application checks the signature, that the note was issued
for it and that it hasn't expired, and then believes it.

A good comparison is a passport. The airline doesn't phone a traveler's
home town to check who they are. It trusts the government that issued
the passport, because the passport is hard to forge. ADFS is the
passport office, the signed note is the passport, and the application is
the airline.

### The terms that appear everywhere

| Term | Meaning | In this lab |
|---|---|---|
| **Identity provider (IdP)** | The service that authenticates users and issues tokens | ADFS on R1ADFS1 |
| **Relying party (RP)** / application | The service that *trusts* the IdP instead of checking passwords itself | vCenter, Grafana, Zabbix... (later) |
| **Token** | The signed note: who the user is, issued for one application, valid for a short time | A SAML assertion or an OIDC ID token |
| **Claims** | The facts inside the token: user name, email, group memberships | Taken from the user's AD account |
| **SAML 2.0** | An older XML-based token protocol | Zabbix, phpIPAM |
| **OpenID Connect (OIDC)** | A newer JSON/OAuth 2.0-based protocol | vCenter, Grafana |
| **Federation service name** | The single DNS name every client uses to reach ADFS | `sts.myhomelab.vm.lab` |
| **Token-signing certificate** | The certificate whose private key ADFS signs tokens with; applications trust its public key | Self-signed by ADFS, rolled over automatically |
| **SSL (service communication) certificate** | The ordinary HTTPS certificate on port 443 (ADFS's name for it; the protocol is TLS) | Issued by the lab CA on R1DC1 |

Two of these are easy to mix up. The **SSL certificate** protects the
connection: the browser checks it. The **token-signing certificate**
protects the token: the application checks it. They're different
certificates with different jobs.

### Why a separate service name (`sts`) instead of the server name?

The service is called `sts.myhomelab.vm.lab` (STS = *security token
service*), not `r1adfs1.myhomelab.vm.lab`. Every application stores this
name in its configuration. If the server is replaced, or a second node
joins behind a load balancer, the name stays the same and no application
needs reconfiguring. ADFS **requires** the service name to differ from
the host name.

Microsoft's AD FS requirements say that for Windows Integrated
authentication the federation service name must be an **A record**, not
a CNAME, and the lab follows that. The requirement doesn't give a
reason. The usual explanation is that with a CNAME, Windows browsers
request the Kerberos ticket for the name the CNAME points to, which
doesn't match the `host/sts` name registered on the gMSA (section 8).

### Why a gMSA instead of a normal service account?

The ADFS service needs an AD identity to run as. A normal user account
typically has a password that someone types once, writes down somewhere
and never changes. A **group Managed Service Account (gMSA)** has a long
random password that **Active Directory generates and rotates by
itself** (every 30 days by default). Nobody knows it. Only the
principals listed on the account, here a group of computers, may ask AD
for it.

gMSAs depend on a **KDS root key**, a forest-wide master key that the
domain controllers use to compute gMSA passwords. Windows normally won't
let a new KDS root key be used for 10 hours, to make sure every DC has a
copy first. In a lab with one DC, it's common to create the key with its
start time 10 hours in the past.

### What is WID?

ADFS stores its configuration (applications, rules, certificates) in a
database. **Windows Internal Database (WID)** is a small SQL engine
built into Windows, so no SQL Server is needed. WID handles farms of up
to 30 servers with up to 100 applications, far more than a lab needs.

## 2. The design

| Item | Value |
|---|---|
| Server | `R1ADFS1.myhomelab.vm.lab`, Windows Server 2025 Standard, 2 vCPU / 4 GB / 60 GB, domain member |
| Network | VMnet10 trunk, VLAN 40 tagged in the guest, 10.100.40.20/24, gateway 10.100.40.1, DNS 10.100.40.10 (R1DC1) |
| Federation service name | `sts.myhomelab.vm.lab` (A record → 10.100.40.20, created with the R1DC1 build) |
| Farm | One node, WID database |
| Service account | gMSA `MYHOMELAB\gmsa-adfs$` |
| SSL certificate | From the lab CA, *WebServer* template, subject `CN=sts.myhomelab.vm.lab`, SANs `sts`, `enterpriseregistration` and `certauth.sts` |
| Token signing / decryption | Self-signed by ADFS, with automatic rollover |

Why three names on the certificate:

- `sts.myhomelab.vm.lab` is the service itself.
- `enterpriseregistration.myhomelab.vm.lab` is the name devices use to
  register with ADFS (Workplace Join).
- `certauth.sts.myhomelab.vm.lab` is the endpoint for certificate or
  smart-card sign-in.

Adding them now costs nothing. Adding them later means a new
certificate.

The certificate is only half of it: each name also needs a DNS record
before a client can use it. `sts` and `enterpriseregistration` have A
records pointing at 10.100.40.20. `certauth.sts` doesn't have one yet,
so it has to be added before smart-card sign-in can work.

## 3. Prepare Active Directory (on R1DC1)

All of this runs on the domain controller as a Domain Admin, **before**
the ADFS server joins the domain. The script is
`scripts\r1adfs1\step0-dc-prep.ps1`.

**a) KDS root key.** It's backdated 10 hours: this is a lab with one DC.

```powershell
Add-KdsRootKey -EffectiveTime ((Get-Date).AddHours(-10))
Test-KdsRootKey -KeyId (Get-KdsRootKey).KeyId     # True
```

**b) A group for the computers that may use the gMSA.** Granting a
*group* instead of a single computer means a second ADFS node later is
just "add it to the group".

```powershell
New-ADGroup -Name 'gMSA-ADFS-Hosts' -GroupScope Global -GroupCategory Security `
    -Path 'OU=Groups,OU=Administration,OU=LabOU,DC=myhomelab,DC=vm,DC=lab'
```

**c) Pre-create the computer object and put it in the group now.** A
computer only picks up new group memberships when it gets a new Kerberos
ticket, normally at boot (or after `klist -li 0x3e7 purge`). If the
object exists *before* the join, the very first boot as a domain member
already includes the group. That saves a reboot. The join reuses the
pre-created object, so it also lands in the right OU.

```powershell
New-ADComputer -Name 'R1ADFS1' -SamAccountName 'R1ADFS1$' -Path 'OU=Servers,OU=LabOU,DC=myhomelab,DC=vm,DC=lab'
Add-ADGroupMember -Identity 'gMSA-ADFS-Hosts' -Members 'R1ADFS1$'
```

**d) The gMSA.** Note the path: `CN=Managed Service Accounts`. That's
the corrected version. The first run created it under `LabOU`, following
the lab's rule, and section 10 explains why ADFS can't use it there.

```powershell
New-ADServiceAccount -Name 'gmsa-adfs' -DNSHostName 'gmsa-adfs.myhomelab.vm.lab' `
    -Path 'CN=Managed Service Accounts,DC=myhomelab,DC=vm,DC=lab' `
    -PrincipalsAllowedToRetrieveManagedPassword 'gMSA-ADFS-Hosts' `
    -KerberosEncryptionType AES128, AES256
```

**e) Let ADFS servers request a certificate from the WebServer
template.** This step was added after the first certificate request was
denied (section 10). In production, a duplicate of the template is the
cleaner choice; here the built-in one was changed, which the summary
lists as a lab-only change:

```powershell
$tpl = 'CN=WebServer,CN=Certificate Templates,CN=Public Key Services,CN=Services,CN=Configuration,DC=myhomelab,DC=vm,DC=lab'
dsacls $tpl /G 'MYHOMELAB\gMSA-ADFS-Hosts:CA;Enroll'
```

**f) A test user**, `adfs.test`, in `OU=Users,OU=LabOU`, so the end of
the build can prove a real sign-in. Its password was generated and is
stored encrypted on the host.

**Check** (from the first run, before the gMSA was moved):

```text
Name                                       : gmsa-adfs
PrincipalsAllowedToRetrieveManagedPassword : {CN=gMSA-ADFS-Hosts,OU=Groups,OU=Administration,OU=LabOU,...}
KerberosEncryptionType                     : {AES128, AES256}

gMSA-ADFS-Hosts members: R1ADFS1  (CN=R1ADFS1,OU=Servers,OU=LabOU,...)
```

## 4. The VM

This is the same recipe as R1DC1, so it's only summarized here. The
scripts are now generic and are meant to work for R2DC1 too:

1. **Answer file.** `New-LabWinVm.ps1 -Name R1ADFS1 -BuildAnswerIso`
   fills in the computer name and a generated local Administrator
   password, then builds a small ISO with Windows' built-in `IMAPI2FS`.
2. **VM.** `New-LabWinVm.ps1 -Name R1ADFS1 -EnableVnc` creates it:
   NVMe disk, vmxnet3 on VMnet10, clock in UTC, VMware Tools time sync
   off.
3. **One keypress.** A keypress over the VNC console gets past *"Press
   any key to boot from CD"*. Setup then runs on its own.
4. **VMware Tools.** The first-logon script installs Tools and reboots.
   This time it worked without help: it now finds the Tools CD by
   `VMwareToolsUpgrader.exe` and runs its single 64-bit `setup.exe`.

From then on, every command went into the guest through **VMware Tools
guest operations** (`vmrun`), Workstation's equivalent of PowerShell
Direct. The wrapper is `Invoke-LabGuest.ps1`.

## 5. Network

The same as R1DC1, but with **DNS pointing at the DC**. Joining a
domain, and finding DCs at all, works through DNS SRV records that only
R1DC1 serves.

```powershell
Rename-NetAdapter -Name Ethernet0 -NewName Lab-VLAN40
Set-NetAdapterAdvancedProperty -Name Lab-VLAN40 -RegistryKeyword VlanId -RegistryValue 40
New-NetIPAddress -InterfaceAlias Lab-VLAN40 -IPAddress 10.100.40.20 -PrefixLength 24 -DefaultGateway 10.100.40.1
Set-DnsClientServerAddress -InterfaceAlias Lab-VLAN40 -ServerAddresses 10.100.40.10
```

**Check:** the gateway and R1DC1 answer, and the DC locator record
resolves:

```text
ping gateway 10.100.40.1 : True
ping R1DC1 10.100.40.10  : True
_ldap._tcp.dc._msdcs.myhomelab.vm.lab  ->  r1dc1.myhomelab.vm.lab:389
sts.myhomelab.vm.lab : 10.100.40.20
```

A snapshot, `01-os-tools-vlan40-prejoin`, marked the last state before
the join.

## 6. Join the domain

```powershell
Add-Computer -DomainName 'myhomelab.vm.lab' -Credential $domainAdmin -Force
Restart-Computer
```

There's no `-OUPath` because the object already exists in
`OU=Servers`.

**Check:** the secure channel to the DC works, the pre-created object
was reused, and the group membership is already in the computer's
token:

```text
nltest /sc_query:myhomelab.vm.lab
Trusted DC Name \\R1DC1.myhomelab.vm.lab
Trusted DC Connection Status Status = 0 0x0 NERR_Success

gpresult /scope computer /r
    CN=R1ADFS1,OU=Servers,OU=LabOU,DC=myhomelab,DC=vm,DC=lab
        gMSA-ADFS-Hosts
```

## 7. Test the gMSA, then get the certificate

**The gMSA first.** `Test-ADServiceAccount` asks AD: "May *this*
computer use this gMSA, and can it fetch the password?" It needs the AD
PowerShell module on the ADFS server.

```powershell
Install-WindowsFeature RSAT-AD-PowerShell
Test-ADServiceAccount -Identity gmsa-adfs      # True
```

**Then the SSL certificate.** It goes in the computer's store
(`LocalMachine\My`), because ADFS is a service, not a user:

```powershell
Get-Certificate -Template WebServer -SubjectName 'CN=sts.myhomelab.vm.lab' `
    -DnsName 'sts.myhomelab.vm.lab', 'enterpriseregistration.myhomelab.vm.lab', 'certauth.sts.myhomelab.vm.lab' `
    -CertStoreLocation Cert:\LocalMachine\My
```

**Check:**

```text
enrollment status: Issued
Subject       : CN=sts.myhomelab.vm.lab
Issuer        : CN=myhomelab-vm-R1DC1-CA, DC=myhomelab, DC=vm, DC=lab
NotAfter      : 2028-11-21
HasPrivateKey : True
SANs          : DNS Name=sts.myhomelab.vm.lab, DNS Name=enterpriseregistration.myhomelab.vm.lab,
                DNS Name=certauth.sts.myhomelab.vm.lab
EKU           : Server Authentication
chain builds to the lab root: True
```

The first try failed with *"You do not have permission to request this
type of certificate"*. Section 3e fixes that, and section 10 explains
why.

A second snapshot, `02-joined-cert-prefarm`, marked the state before the
farm install.

## 8. Install ADFS and create the farm

```powershell
Install-WindowsFeature ADFS-Federation -IncludeManagementTools

Install-AdfsFarm -CertificateThumbprint <thumbprint of the sts certificate> `
    -FederationServiceName 'sts.myhomelab.vm.lab' `
    -FederationServiceDisplayName 'MyHomeLab VM Lab' `
    -GroupServiceAccountIdentifier 'MYHOMELAB\gmsa-adfs$'
```

Three details:

- **The `$` at the end of the gMSA name.** gMSAs, like computer
  accounts, have a `$` at the end of their logon name.
- **Run it as a Domain Admin.** Setup creates a container in AD for the
  key that protects ADFS's own certificates (the "DKM" container). It
  also registers the Kerberos name `host/sts.myhomelab.vm.lab` on the
  gMSA.
- **No `-SQLConnectionString`.** Leaving it out means WID.

Setup printed a warning that's worth understanding rather than ignoring:
the KDS root key is new, and on a forest with *several* DCs, the right
move is to wait 10 hours. Here there's one DC, so there's nothing for
the key to replicate to, and the key was backdated to skip the wait.
The gMSA test in section 7 had already shown that R1ADFS1 could use the
account. Then:

```text
Status  : Success
Message : The configuration completed successfully.
A machine restart is required to complete ADFS service configuration.
```

For testing only, the *IdP-initiated sign-on page* was turned on: a
built-in page for signing in to ADFS directly. It's been off by default
since ADFS 2016:

```powershell
Set-AdfsProperties -EnableIdPInitiatedSignonPage $true
```

**Check:**

```text
HostName / Identifier : sts.myhomelab.vm.lab / http://sts.myhomelab.vm.lab/adfs/services/trust
AutoCertificateRollover : True

CertificateType        Subject                                    NotAfter
Service-Communications CN=sts.myhomelab.vm.lab                    2028-11-21   <- from the lab CA
Token-Decrypting       CN=ADFS Encryption - sts.myhomelab.vm.lab  2027-11-22   <- self-signed by ADFS
Token-Signing          CN=ADFS Signing - sts.myhomelab.vm.lab     2027-11-22   <- self-signed by ADFS

adfssrv  Running  Automatic   runs as MYHOMELAB\gmsa-adfs$
SPN on the gMSA: host/sts.myhomelab.vm.lab
SSL bindings: sts, localhost, certauth.sts, EnterpriseRegistration -> same certificate
```

After the restart, the *AD FS/Admin* event log showed event **100**:
*"The Federation Service started successfully."* The role also added
inbound firewall rules for HTTP (TCP 80), HTTPS (TCP 443) and smart-card
authentication. The last one is also TCP 443, not a separate port.
Because the certificate carries the `certauth.sts` name, setup bound
certificate sign-in to that host name on port 443. Without that name
it would have used a second port, 49443, on the `sts` host name.

## 9. Test it like a client would

Testing on the ADFS server itself proves very little, because the
server trusts itself. All of these checks ran from **R1DC1**, a
different machine on the lab network. Checks 1 to 5 are in
`scripts\r1adfs1\step5-verify-from-client.ps1`; check 6 was run
separately with the same steps.

| # | Check | What it proves | Result |
|---|---|---|---|
| 1 | `Resolve-DnsName sts.myhomelab.vm.lab` | The A record exists and points at R1ADFS1 | `A 10.100.40.20` |
| 2 | TLS handshake on 443, validated normally, **no "ignore certificate errors"** | The certificate matches the name and chains to a CA the client trusts | TLS 1.3, `CN=sts.myhomelab.vm.lab`, issuer the lab CA |
| 3 | `GET /adfs/.well-known/openid-configuration` | The OIDC discovery document that OIDC clients, such as the planned vCenter and Grafana integrations, read | issuer `https://sts.myhomelab.vm.lab/adfs` |
| 4 | `GET /FederationMetadata/2007-06/FederationMetadata.xml` | The SAML metadata that SAML applications will read | HTTP 200, entityID `http://sts.myhomelab.vm.lab/adfs/services/trust` |
| 5 | Sign in as `adfs.test` on the IdP-initiated page | ADFS really authenticates AD users against R1DC1 | *"You are signed in"*, ADFS session cookies issued |
| 6 | The same sign-in with a **wrong** password | Check 5 isn't passing by accident | *"Incorrect user ID or password"*, no session cookies |

Check 6 matters. A test that can't fail proves nothing.

One limit: R1DC1 hosts the CA, so its trust in the certificate shows
little about an ordinary client. The browser run below shows R1ADFS1
trusting it too, but R1ADFS1 is the server that holds the certificate.
A test from a separate workstation is still to come.

These checks show that ADFS is reachable, that its certificate is
trusted by a domain member, that its metadata endpoints respond and
that it authenticates AD users. They don't yet show a token issued to
an application, or an application accepting one: that test starts with
the first relying party, GitLab.

The same flow in a browser, on the console of R1ADFS1. This is for
illustration; the scripted run above is the proof:

![ADFS IdP-initiated sign-on page]({{ '/assets/img/gallery/r1adfs1-idp-signon-page.png' | relative_url }})
*The sign-on page, with no certificate warning: the browser accepted the certificate from the lab CA.*

![ADFS forms sign-in]({{ '/assets/img/gallery/r1adfs1-forms-login.png' | relative_url }})
*The user types their AD user name (UPN) and password into ADFS, never into the application.*

![Signed in]({{ '/assets/img/gallery/r1adfs1-signed-in.png' | relative_url }})
*Signed in. In real use, ADFS would now send a token back to the application.*

## 10. The three errors and how each was found

The most useful skill in infrastructure work isn't knowing the commands.
It's working out what an error *actually* means. Here are the three
errors from this build, including the attempts that didn't help.

### Error 1: "You do not have permission to request this type of certificate"

```text
CertEnroll::CX509Enrollment::Enroll: You do not have permission to request this type of certificate.
0x80094012 (CERTSRV_E_TEMPLATE_DENIED)
```

The request ran as a Domain Admin, and Domain Admins may enroll on the
WebServer template. So why was it denied?

**Who was actually asking:** a request into `Cert:\LocalMachine\My` runs
in the **machine context**, so the CA checks the computer account's
(`R1ADFS1$`) permissions, not the logged-on admin's. Listing the
template's permissions showed only *Domain Admins* and *Enterprise
Admins* with Enroll, and no computers. The fix was to grant Enroll to
`gMSA-ADFS-Hosts`, the group of ADFS servers (section 3e).

One diagnostic misfired along the way: `certutil -config - -ping` opens
a dialog to pick a CA, and in the guest-operations session nobody could
see or answer it. It hung until the agent killed it with
`vmrun killProcessInGuest`. Over guest operations, name the CA
explicitly with `-config <host>\<CA name>`.

**The lesson:** with certificates, always ask "*whose* request is this:
the user's or the machine's?"

### Error 2: "The pipeline has been stopped"

The first `Install-AdfsFarm` ran inside a script with
`$ErrorActionPreference = 'Stop'`, and its output was piped straight
into `Format-List`. It ended with *"An unexpected error occurred: The
pipeline has been stopped"*, and nothing had been configured (no AD
container, no database). Running it again without `Stop`, and with the
result saved to a variable first, got past this, straight into the real
error.

The first run's underlying error wasn't recorded. It was most likely
the gMSA error below: the retry hit it at once, and nothing else had
changed in between.

**The lesson:** if an installer fails with a vague message, remove
anything the calling script adds around it before blaming the product.

### Error 3: "Unable to retrieve group Managed Service Account information"

```text
Status  : Error
Message : Unable to retrieve group Managed Service Account information. The system cannot find the file specified
```

This one took the longest, so here's how it went.

1. **The gMSA itself was fine.** `Test-ADServiceAccount` returned
   `True`, and `Install-ADServiceAccount` worked.
2. **Two guesses that didn't help.** Guest operations log on with a
   temporary profile, so the logon was the first suspect. Passing an
   explicit `-Credential`: same error. Running the install from a
   scheduled task, with a normal logon and real profile: same error.
   Both stay in the story, because ruling things out is part of
   the work.
3. **The Windows API was fine too.** A small script called the same
   Windows functions that check service accounts (`NetIsServiceAccount`,
   `NetQueryServiceAccount`) with four spellings of the name. All four
   said: managed account, usable by this machine.
4. **So the problem was inside ADFS setup.** The error's stack trace
   named `GroupManagedAccountTask.DoGetGroupManagedAccountInformation`.
   .NET reflection can list the method calls and text strings inside a
   method of a Microsoft DLL without any special tools. Following the
   calls down to `GetGroupManagedPassword` turned up this LDAP search
   base and the attribute it reads:

   ```text
   ldstr: CN={0},CN=Managed Service Accounts,{1}
   ldstr: msDS-ManagedPassword
   ```

5. **That was the answer.** In the ADFS setup examined here (Windows
   Server 2025, patch level not recorded), the lookup reads the gMSA's
   password from a **fixed** location:
   `CN=gmsa-adfs,CN=Managed Service Accounts,DC=...`.
   The gMSA had been created in the lab's own OU
   (`OU=ServiceAccounts,OU=Administration,OU=LabOU`), following the
   lab's "everything in LabOU" rule. LDAP answered *"no such object"*,
   and Windows translated that into the misleading *"the system cannot
   find the file specified"*.

The fix was one command, and the farm installed on the next try:

```powershell
Move-ADObject -Identity 'CN=gmsa-adfs,OU=ServiceAccounts,OU=Administration,OU=LabOU,DC=myhomelab,DC=vm,DC=lab' `
    -TargetPath 'CN=Managed Service Accounts,DC=myhomelab,DC=vm,DC=lab'
```

The gMSA **stays** in `CN=Managed Service Accounts`. It's the default
container for these accounts anyway, and adding a second ADFS node later
(`Add-AdfsFarmNode`) most likely goes through the same code (not
tested). It's the one documented exception to the LabOU rule.

**The lessons:** "file not found" from a directory call usually means
"object not found". When a product's error makes no sense, its own code
can show what it's looking for.

## 11. Cleanup and the cold boot

- The VNC console was removed and all three CD drives disconnected.
- The answer ISO (it held the local administrator password) and the
  temporary firewall rule were deleted. Nothing listens on the VNC port.
- The VM was snapshotted while off: `03-adfs-farm-poweredoff`.
- Then a cold start, and the full client test again from R1DC1: ADFS
  answered after about two minutes of boot, and all five scripted checks
  passed again, including the real sign-in (the wrong-password test
  wasn't repeated).

## Where things stand

| Item | State |
|---|---|
| R1ADFS1 | Windows Server 2025 Standard, unactivated, 2 vCPU / 4 GB / 60 GB, `V:\VMWare\R1ADFS1`, 10.100.40.20 on VLAN 40 |
| ADFS farm | `sts.myhomelab.vm.lab`, one node, WID, runs as `MYHOMELAB\gmsa-adfs$` |
| Certificates | SSL from the lab CA (to 2028, 3 SANs); token signing/decrypting self-signed with auto-rollover (to 2027) |
| Endpoints | OIDC discovery and SAML metadata reachable and trusted from another machine; forms sign-in works; wrong password rejected |
| AD objects | `gMSA-ADFS-Hosts` (`OU=Administration\Groups`), `R1ADFS1` (`OU=Servers`), `adfs.test` (`OU=Users`), `gmsa-adfs` (`CN=Managed Service Accounts`, by necessity) |
| Snapshots | `01-os-tools-vlan40-prejoin`, `02-joined-cert-prefarm`, `03-adfs-farm-poweredoff` |
| Not tested yet | A token issued to and accepted by an application (first relying party: GitLab); certificate trust from a separate workstation; `Add-AdfsFarmNode` with the gMSA in its container |
| Lab-only changes | IdP-initiated sign-on page still enabled (a candidate to turn off once the first application is federated); built-in WebServer template grants Enroll to `gMSA-ADFS-Hosts` |
| Not done | No relying parties yet. No DNS record for `certauth.sts` yet, needed before smart-card sign-in. SSL certificate key not exportable, so a second node needs a template that allows export. Applications must follow the token-signing rollover (next in 2027), usually through the federation metadata |

## What's next

The ADFS side is ready for its first application. Next is **ROCKYSRV1**,
a Rocky Linux server that provides Ansible, a package mirror and NFS
for Region 2. It will also host GitLab, the first application planned
to sign in through ADFS. Then **IPAM1** (phpIPAM), and vCenter once
the nested ESXi hosts and VCF exist.

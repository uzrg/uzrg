---
title: Home Lab Setup - VMware vSphere
author: uzrg
date: 2024-03-25 11:33:00 +0800
categories: [Homelab, Virtualization]
tags: [VMware, vSphere, VCF, ESXi, vCenter, VMware Workstation, Nested Virtualization, Linux]
pin: true
img_path: /posts/20240325
---

# VMware vSphere Lab

## Overview

This page is the index for my VMware homelab series: a nested
**vSphere 9 / VMware Cloud Foundation 9** lab running in VMware
Workstation on the same Supermicro server that hosts the
[Hyper-V lab]({% post_url 2024-03-26-Homelab-Setup-HyperV %}). The
server boots into one lab or the other; the Hyper-V lab is not
replaced.

## At a glance

- **Host:** SUPERLAB — Supermicro, AMD EPYC 3251 8-core, 256 GB RAM,
  Windows Server 2025 Datacenter
- **Hypervisor layer:** VMware Workstation Pro, with the Hyper-V
  hypervisor switched off for that boot
- **Region 1:** VCF 9 management domain on three nested ESXi 9 hosts
  (vSAN ESA, NSX, VCF Operations)
- **Region 2:** plain vSphere 9 cluster on three small nested hosts,
  used for Day-2 practice

## The approach

The build follows a fixed order, and each step has to work before the
next one starts:

- **Two labs, one boot at a time.** A second boot entry starts Windows
  without the Hyper-V hypervisor, so VMware Workstation can run nested
  ESXi. The default entry stays on Hyper-V, so an unattended reboot
  always comes back to the existing lab.
- **Pilot before the build.** The cheap, decisive questions are tested
  first: does ESXi 9 run on this CPU, and does Workstation pass
  VLAN-tagged jumbo frames? If either fails, the design changes before
  any more time goes into it.
- **Infrastructure first.** The services VCF depends on come before
  any ESXi host: a router for the lab VLANs, a domain controller (DNS,
  NTP, certificates), federation, a toolbox server and an IP plan.
- **Nested hosts, then VCF.** The Region 1 ESXi hosts are installed
  and their networking is checked, and only then is the VCF management
  domain brought up on them.
- **Day-2 operations.** With the lab running, the point of the
  exercise starts: lifecycle updates, configuration profiles and
  health checks on Region 1, and practice on Region 2.
- **Evidence over assumptions.** Each step ends with a check that
  proves it worked. Problems are written up as they happened, including
  the ones that cost a day.

## Posts in this series

1. [A Second Lab on the Same Box — Mapping the vSphere 9 / VCF 9 Nested Lab]({% post_url 2026-11-15-vsphere9-lab-introduction %})
   — the design, the constraints, and what could still stop it
2. [Before the First Nested ESXi — Shutting Down Hyper-V, a Second Boot Entry, and the Pilot Plan]({% post_url 2026-11-18-vsphere9-pilot-prep %})
   — the runbook: a graceful Hyper-V shutdown, the software on hand, and the two pilot gates
3. [Upgrading Workstation, Adding a Second Boot Entry, and Running the Pilot]({% post_url 2026-11-20-vsphere9-workstation-bcd-recovery-usb %})
   — the runbook carried out: a recovery key, the hypervisor that wouldn't stay off, both gates passed, and the round trip back to Hyper-V
4. [Building the Router: FreeBSD, VLAN Trunks, and NAT]({% post_url 2026-11-21-vsphere9-infra-freebsd-router %})
   — FBSDRTR1: a keyboard-free scripted install over VNC, 802.1Q VLAN subinterfaces step by step, pf, and tagging and NAT checked before any other VM existed
5. [Building the Domain Controller: Active Directory, DNS, NTP and a Lab CA]({% post_url 2026-11-21-vsphere9-infra-r1dc1 %})
   — R1DC1: an unattended Windows Server 2025 install, VLAN 40 tagged inside the guest, a new forest with DNS, NTP and an Enterprise Root CA
6. [Building the Federation Server: ADFS for Single Sign-On]({% post_url 2026-11-21-vsphere9-infra-r1adfs1 %})
   — R1ADFS1: an ADFS farm for single sign-on that runs under a gMSA with a TLS certificate from the lab CA, client-side tests and the three errors found along the way

New posts will be added here as the build progresses.

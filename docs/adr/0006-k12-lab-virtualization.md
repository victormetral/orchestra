**English** · [Français](0006-k12-lab-virtualization.fr.md)

# ADR-0006 — Virtualisation on k12-lab: VirtualBox, with VBS turned off

- **Date:** 2026-12-15 (VirtualBox), 2026-12-16 (VBS turned off), checked on 2026-12-20
- **Status:** Accepted

## Context

k12-lab is my x86-64 mini PC with Windows 11 Pro ([runbook](../runbooks/k12-lab.md)). It runs the Windows labs that the Mac cannot run, for the OpenClassrooms "Technicien informatique" path and the courses after it.
The labs need several virtual machines at once on one private network: Windows Server, Windows 11 clients, deployment over the network (PXE).
The OpenClassrooms instructions for projects P2 and P4 assume VirtualBox: a NAT network `192.168.10.0/24` and `.ova` virtual machines to import.

On 2026-12-15, Windows was running virtualisation-based security (VBS) and memory integrity (`VirtualizationBasedSecurityStatus = 2`, `SecurityServicesRunning = {2}`). Hyper-V, Virtual Machine Platform and Windows Hypervisor Platform were all off.

## Options

| Option | Fits the course | Speed on this PC | Cost and limits |
|---|---|---|---|
| A. Hyper-V, built into Windows 11 Pro | The provided `.ova` files must be converted; network steps differ from the instructions | Native | Free; VirtualBox and VMware then run in a slow mode |
| B. VMware Workstation Pro | Imports `.ova`; network steps differ from the instructions | Fast | Free for all users since 2024-11-11 |
| **C. VirtualBox 7.2 + Extension Pack** ✅ | Exactly what the instructions and the provided VMs assume | Slow while VBS runs (green turtle), fast once VBS is off | Free (GPLv3); the Extension Pack is free for personal or educational use (PUEL licence) |
| D. Proxmox VE on the bare machine | Different tools from the course | Native | Replaces Windows, or needs the second M.2 slot; no bridging over Wi-Fi |

Option C raised a second choice: keep VBS (more protection, slow virtual machines) or turn it off (fast virtual machines, less protection).

Sources:

- OpenClassrooms VirtualBox guide, section "Résoudre les problèmes de performances": <https://s3.eu-west-1.amazonaws.com/course.oc-static.com/paths/1051+Technicien+Informatique/Guide+d%E2%80%99utilisation+de+VirtualBox.pdf>
- Oracle, VirtualBox on a host where Hyper-V is active: <https://docs.oracle.com/en/virtualization/virtualbox/6.0/admin/hyperv-support.html>
- Microsoft, memory integrity and the meaning of the VBS status values: <https://learn.microsoft.com/en-us/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity>
- Microsoft, Kernel DMA Protection: <https://learn.microsoft.com/en-us/windows/security/hardware-security/kernel-dma-protection-for-thunderbolt>
- VMware Workstation free for all users: <https://blogs.vmware.com/cloud-foundation/2024/11/11/vmware-fusion-and-workstation-are-now-free-for-all-users/>
- Proxmox VE and Wi-Fi: <https://pve.proxmox.com/wiki/WLAN>

## Decision

Option C: VirtualBox 7.2.24 with the Extension Pack of the same version, and a NAT network `NatNetwork10` (`192.168.10.0/24`, VirtualBox's DHCP off: the lab's Windows Server hands out the addresses).

VBS and memory integrity are turned off, following section 1 of the OpenClassrooms guide, in its order, testing after each step. On this machine, the course comes first.
Section 1 was enough: `hypervisorlaunchtype` (section 2 of the guide) is not set, and the Windows hypervisor features stay off.

```mermaid
flowchart LR
    subgraph before["Before: 2026-12-15"]
        direction TB
        C1["Ryzen 7 H 255<br/>AMD-V"] --> HV["Hyper-V hypervisor<br/>started for VBS"]
        HV --> W1["Windows 11"]
        W1 --> V1["VirtualBox<br/>through Hyper-V: slow"]
    end
    subgraph after["After: 2026-12-16"]
        direction TB
        C2["Ryzen 7 H 255<br/>AMD-V"] --> W2["Windows 11<br/>no hypervisor"]
        W2 --> V2["VirtualBox<br/>AMD-V directly: fast"]
        V2 --> N["NatNetwork10<br/>192.168.10.0/24"]
    end
    before ~~~ after
```

Checked on 2026-12-20, read-only: VBS `0` and `{0}`, `HypervisorPresent` `False`, `vsmlaunchtype Off`, and the virtual machine's log shows `HM: HMR3Init: AMD-V w/ nested paging`.
The exact commands, the checks and the rollback are in [section 8 of the k12-lab runbook](../runbooks/k12-lab.md#8-virtualisation-virtualbox).

## Consequences

- Positive: the virtual machines run directly on AMD-V with nested paging. On 2026-12-19, the PXE deployment of OpenClassrooms P2 (WDS and MDT) worked inside `NatNetwork10`.
- Negative: without VBS and memory integrity, the Windows kernel is less protected against malicious drivers. Accepted: k12-lab is a lab, never production, holds none of Orchestra's secrets, and is reached only through Tailscale.
- Negative: section 1 of the guide also turns off Kernel DMA Protection (`DisableKernelDMAProtection = 1`). A device plugged into the USB4 port could then read memory directly while nobody is there. Accepted with one rule: never plug an unknown device into k12-lab. BitLocker stays on.
- Docker Desktop, WSL 2 and Windows Sandbox are not used on k12-lab: they need the Windows hypervisor, which would bring back the slow mode. Container work for Orchestra on k12-lab goes into a Linux virtual machine in VirtualBox.
- The rollback is written down but not tested (runbook, section 8.5).
- A new ADR if a course or Orchestra ever needs Hyper-V on this machine.

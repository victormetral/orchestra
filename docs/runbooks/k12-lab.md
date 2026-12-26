**English** · [Français](k12-lab.fr.md)

# Runbook — k12-lab (mini PC, Windows 11 Pro)

My lab machine for Windows and networking: a mini PC that stays on, reached from the Mac only, through Tailscale.
It runs the labs that the Mac cannot run (its processor is ARM, Windows Server needs x86-64). It is never production: Orchestra stays on the VPS. Other runbooks: [Mac](mac.md) · [VPS](vps.md) · [debian-lab](debian-lab.md).

```mermaid
flowchart LR
    M["Mac<br/>Windows App"] -->|"Remote Desktop, port 3389<br/>inside the tailnet only"| T(("Tailscale<br/>encrypted tunnel"))
    T --> K["k12-lab<br/>100.96.99.117"]
    K -->|"Ethernet, LAN 1"| R["4G router<br/>TP-Link Archer MR600"]
    R -->|"4G, Orange Multi-SIM"| I["Internet<br/>shared address (CGNAT)"]
```

## Conventions

- **Where:** "Mac" means my Terminal tab; "PC" means PowerShell **as administrator** in the Remote Desktop session. To open it: `Start-Process wt -Verb RunAs`, or Windows search → `terminal` → `Ctrl + Shift + Enter`. The title bar then says "Administrator".
- **No screen, no keyboard:** since 2026-12-13, everything goes through Remote Desktop from the Mac. A screen and a keyboard are only needed for the BIOS.
- **Typing from the Mac:** Windows App in Unicode keyboard mode (`Control + Command + U`) sends the characters typed on the Mac, so `|` is `Option + Shift + L` as on the Mac. Scancode mode (`Control + Command + K`) sends key positions, read with the PC keyboard layout. If PowerShell stops receiving keys in Unicode mode, go back to scancode ([Microsoft](https://learn.microsoft.com/en-us/windows-app/input-keyboard-mouse-touch-pen)).
- **Secrets never appear on screen:** the BitLocker recovery key goes straight into the clipboard (`Set-Clipboard`), then into the Passwords app.
- **Every change has a check.** No check, no change.

## The machine

What was checked on 2026-12-13:

| | k12-lab |
| --- | --- |
| Model | GMKtec NucBox K12 |
| Processor | AMD Ryzen 7 H 255 (`x86-64`), 8 cores, 16 threads |
| Memory | 32 GB DDR5-5600, two 16 GB modules |
| Disk | Crucial 1 TB NVMe (`CT1000E100SSD8`); the second M.2 slot is free |
| BIOS | AMI Aptio, `NucBox K12 1.07` (2025-07-24) |
| System | Windows 11 Pro 24H2 (build 26100), in French |
| TPM | Microsoft Pluton |
| Account | `victor`, local account, administrator |
| Tailscale address | `100.96.99.117` (MagicDNS name: `k12-lab`) |
| Network | Ethernet on a 4G router, in Lyon since 2026-12-26 ([section 7](#7-network)) |
| Virtualisation | VirtualBox 7.2.24 + Extension Pack, NAT network `NatNetwork10` ([section 8](#8-virtualisation-virtualbox), [ADR-0006](../adr/0006-k12-lab-virtualization.md)) |
| Rescue | screen and keyboard (BIOS: `Esc`); BitLocker recovery key in the Passwords app |

### Read the hardware

Read on 2026-12-20, read-only. Only chosen properties are shown: no serial number goes into this public repository. PC:

```powershell
Get-CimInstance -ClassName Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, VirtualizationFirmwareEnabled
Get-CimInstance -ClassName Win32_PhysicalMemory | Select-Object DeviceLocator, Manufacturer, @{Name="Go"; Expression={$_.Capacity / 1GB}}, ConfiguredClockSpeed, SMBIOSMemoryType
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, BusType, @{Name="Go"; Expression={[math]::Round($_.Size / 1GB)}}
```

Expected:

- Processor: `AMD Ryzen 7 H 255 w/ Radeon 780M Graphics`, `8` cores, `16` logical processors, `VirtualizationFirmwareEnabled` at `True`.
- Memory: two modules, each `16` GB at `5600`, `SMBIOSMemoryType` `34` (DDR5). Two identical modules, because the memory runs in dual channel ([GMKtec](https://de.gmktec.com/en/products/gmktec-nucbox-k12-amd-ryzen%e2%84%a2-7-h-255-mini-pc)).
- Disk: `CT1000E100SSD8`, `SSD`, `NVMe`, `932` GB.

- Wrong note: both modules report `DeviceLocator` `DIMM 0`, and `Manufacturer` `Unknown`: the firmware does not fill these fields, so they cannot tell the modules apart.
- Wrong note: the disk is sold as "1 TB" (10¹² bytes), but PowerShell's `1GB` is 2³⁰ bytes, hence `932`.
- `SMBIOSMemoryType` is the raw memory type from the SMBIOS tables; `34` is DDR5 in the SMBIOS specification ([DMTF](https://www.dmtf.org/standards/smbios)), but Microsoft's page for the class does not list it yet ([Microsoft](https://learn.microsoft.com/windows/win32/cimwin32prov/win32-physicalmemory)).
- `VirtualizationFirmwareEnabled` only reads `True` when no hypervisor runs under Windows: with Hyper-V active, Windows is itself a guest and does not see the virtualisation extensions ([Microsoft](https://devblogs.microsoft.com/oldnewthing/20201216-00/?p=104550)).

## 0. BIOS

Done on 2026-12-13, with a screen and a keyboard.
`Esc` at power-on opens the BIOS; `F7` opens the boot menu; `F10` saves and exits.

| Where | Setting | Value | Why |
| --- | --- | --- | --- |
| Advanced | Auto Power On | **Power On** (was Power Off) | The PC starts by itself after a power cut |
| Boot | Boot Option #1 | **Windows Boot Manager** on the NVMe disk (was USB) | A USB stick left plugged in cannot take over the boot |
| Security → Secure Boot | Secure Boot | Enabled, mode Custom (unchanged) | Only signed boot loaders start |
| Advanced → CPU Configuration | SVM, IOMMU | Enabled (unchanged) | AMD virtualisation, needed for virtual machines |

No BIOS password: a user password is asked at every power-on, so the PC could no longer restart by itself.

PC — check:

```powershell
Confirm-SecureBootUEFI
Get-Tpm | Select-Object TpmReady, TpmOwned, RestartPending, LockedOut
```

Expected: `True`, then `TpmReady` and `TpmOwned` at `True`, `RestartPending` and `LockedOut` at `False`.

- Wrong note: the BIOS still shows Secure Boot "Not Active" right after it is changed. It becomes active after one restart.
- Wrong note: plain `Get-Tpm` also prints `OwnerAuth`, a TPM secret. Always filter it as above. The value shown on 2026-12-13 is an accepted risk (only a local administrator can use it); it will be replaced at the next TPM reset.

Auto Power On — check: shut down (`Stop-Computer`), unplug for 30 seconds, plug back in. Expected: the PC starts by itself (tested on 2026-12-13).

## 1. First start of Windows

Done on 2026-12-13, with a screen and a keyboard.

- Language and keyboard: French (AZERTY).
- **Local account `victor`** instead of a Microsoft account: the network step was skipped.
- Privacy screens: everything set to "No"; diagnostic data: required only.
- Wrong note: `Shift + F10` opens a Command Prompt during setup. If typing shows nothing, the window has no focus: `Alt + Tab`.

## 2. Name and Tailscale

Done on 2026-12-13. The factory name, `NucBox_K12`, contains `_`, which is not allowed in DNS names.

PC:

```powershell
Rename-Computer -NewName "k12-lab"
winget search tailscale
winget install --id Tailscale.Tailscale --exact --source winget --accept-source-agreements --accept-package-agreements
Restart-Computer
```

- `winget search` first, then `install` by its exact `--id`: a package with a look-alike name cannot be installed by mistake.
- Wrong note from 2026-12-13: `winget install Taiscale` (typo) → `No package found`.

Then sign in to the tailnet in the Tailscale window, and PC:

```powershell
hostname
tailscale up --unattended=true
Get-NetAdapter -Name Tailscale
```

Expected: `k12-lab`, `Success.`, then the `Tailscale` network adapter with status `Up`.
Unattended mode keeps Tailscale connected after sign-out or a reboot, with nobody logged in ([Tailscale](https://tailscale.com/kb/1088/run-unattended)). Checked on 2026-12-13: after a reboot, Remote Desktop worked without any local login.

Mac:

```bash
brew install --cask tailscale-app
open -a Tailscale
```

Sign in with the same account. Mac — check:

```bash
nc -vz -G 5 k12-lab 3389
```

Expected, once section 3 is done: `succeeded!`.
Wrong note: `nodename nor servname provided` means the Mac is not in the tailnet yet.

## 3. Remote Desktop, through Tailscale only

Done on 2026-12-13.

PC:

```powershell
Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -Group "@FirewallAPI.dll,-28752"
Set-NetFirewallRule -Group "@FirewallAPI.dll,-28752" -RemoteAddress 100.64.0.0/10 -InterfaceAlias Tailscale
Get-NetFirewallRule -Group "@FirewallAPI.dll,-28752" | Format-Table DisplayName, Enabled, Profile
```

- `fDenyTSConnections = 0`: Remote Desktop accepts connections. Network Level Authentication (sign-in before the session opens) stays on, as by default.
- `@FirewallAPI.dll,-28752` is the "Remote Desktop" group of firewall rules, whatever the language of Windows.
- `100.64.0.0/10` is the range of Tailscale addresses: port 3389 only answers inside the tailnet, on the Tailscale interface.

Expected: the Remote Desktop rules, `Enabled` at `True`.

Mac: Windows App (Mac App Store) → Add PC → `k12-lab`, credentials "Ask when required". The first connection shows a certificate warning: the PC signs its own certificate. Then, Mac:

```bash
nc -vz -G 5 k12-lab 3389
```

Expected: `succeeded!`.

## 4. Never sleep on mains power

Done on 2026-12-13.

PC:

```powershell
powercfg /change standby-timeout-ac 0
powercfg /change hibernate-timeout-ac 0
```

- Wrong note from 2026-12-13: `nc` → `Operation timed out`. The PC had gone to sleep after a few minutes.
- The screen still turns off: that is fine, the PC stays reachable.

Mac — check, after the change:

```bash
nc -vz -G 5 k12-lab 3389
```

Expected: `succeeded!`.

## 5. Time

Done on 2026-12-13.

PC:

```powershell
Get-TimeZone
Set-TimeZone -Id "Romance Standard Time"
Start-Service w32time
w32tm /resync
Get-Date
```

- The time zone was already Paris (`Romance Standard Time`), but the hardware clock was about 51 minutes behind.
- Wrong note: before the PC was online, `w32tm /resync` answered that no time data was available.

Expected: `Get-Date` gives the same time as the Mac.

## 6. BitLocker

State found on 2026-12-13: the disk was encrypted (`FullyEncrypted`), but protection was `Off`, with no key protector.
That is Windows' automatic device encryption: with local accounts only, "it remains unprotected even though the data is encrypted" ([Microsoft](https://learn.microsoft.com/windows/security/operating-system-security/data-protection/bitlocker/)).

PC — read the state:

```powershell
Get-BitLockerVolume -MountPoint C: | Format-List VolumeStatus, ProtectionStatus, EncryptionMethod, EncryptionPercentage, KeyProtector
```

PC — create the recovery key and copy it, without showing it:

```powershell
Add-BitLockerKeyProtector -MountPoint C: -RecoveryPasswordProtector -WarningAction SilentlyContinue | Out-Null
(Get-BitLockerVolume -MountPoint C:).KeyProtector | Where-Object KeyProtectorType -eq RecoveryPassword | Select-Object -ExpandProperty RecoveryPassword | Set-Clipboard
```

Remote Desktop shares the clipboard: paste the key straight into the Passwords app on the Mac.

PC — add the TPM protector and turn protection on:

```powershell
Add-BitLockerKeyProtector -MountPoint C: -TpmProtector | Out-Null
Resume-BitLocker -MountPoint C: | Out-Null
Get-BitLockerVolume -MountPoint C: | Format-List VolumeStatus, ProtectionStatus, KeyProtector
```

Expected: `FullyEncrypted`, `On`, `{RecoveryPassword, Tpm}`. The encryption method stays `XtsAes128`.

- Wrong note from 2026-12-13: `-TpmProtector` failed (`0x80280101`), then `Get-Tpm` failed too (`0x80280095`). A cold restart fixed both: `Stop-Computer`, unplug for 30 seconds, plug back in.
- Wrong note: `Get-Tpm` in a normal window → "requires administrator privilege". Open the administrator window first (Conventions).
- Before a BIOS update: `Suspend-BitLocker -MountPoint C: -RebootCount 1`. Otherwise, the next start asks for the recovery key ([Microsoft](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/faq)).

## 7. Network

Since 2026-12-26, in Lyon:

- **Internet:** a 4G router, TP-Link Archer MR600 v5.0 (firmware 1.5.0), with an Orange Multi-SIM Internet card: a second SIM that shares the data of my mobile plan. k12-lab is on an Ethernet cable in **LAN 1**. Never in LAN/WAN: that port is set to WAN and expects a box.
- **Router admin page:** `http://192.168.1.1` (or `http://tplinkmodem.net`), from the local network only. Admin password generated into the clipboard and kept in the Passwords app. TP-Link Cloud is not used: Tailscale already gives remote access.
- **Mobile data profile:** the built-in "Orange World" profile is read-only. Created in Advanced → Network → Internet → Create Profile: `Orange_fr`, APN `orange.fr`, user name and password `orange` / `orange` (public values from Orange, not secrets), PAP/CHAP, IPv4 & IPv6. Then selected in the same page, with mobile data on.
- **Router Wi-Fi:** one name for 2.4 and 5 GHz. The Mac joins on 5 GHz (channel 36, 80 MHz: Option-click on the Wi-Fi icon). The Mac uses this Wi-Fi too; the phone hotspot is no longer needed.
- **Shared address:** Orange gives the router a private address (`10.x.x.x`), shared by many subscribers (carrier-grade NAT). Nothing on the Internet can reach k12-lab directly; remote access goes through Tailscale only.
- **Rejected:** the residence Wi-Fi. Its captive portal asks to sign in again at least once a week, so the PC would drop out of the tailnet. A captive portal also intercepts HTTPS ("Not secure"): never type a password there.

Checks (normal PowerShell is enough, these commands only read):

```powershell
Get-NetAdapter | Select-Object Name, Status, LinkSpeed
Get-NetIPConfiguration | Select-Object InterfaceAlias, IPv4Address, IPv4DefaultGateway
Get-NetConnectionProfile | Select-Object InterfaceAlias, NetworkCategory, IPv4Connectivity
```

Expected on 2026-12-26: `Ethernet 4` `Up` at `1 Gbps`, `192.168.1.100`, a default gateway, category `Public`, `Internet`; `Tailscale` `Up`, `100.96.99.117`, `Private`; `Wi-Fi 2` `Disconnected`.

- `Ethernet 6` (`192.168.56.1`) is the VirtualBox host-only adapter, not a socket. `Ethernet 5` (`169.254.x.x`) has no cable: Windows gives itself that address when nobody hands one out.
- `Public` is the most closed Windows profile. Remote Desktop still works: its firewall rules only accept the tailnet (section 3).

From the Mac:

```bash
nc -vz -G 5 k12-lab 3389
```

Expected: `Connection to k12-lab port 3389 [tcp/ms-wbt-server] succeeded!`

Power cut, tested on 2026-12-26: router unplugged for 10 seconds, then plugged back in without touching its power button. It started by itself, and the `nc` check above succeeded again. k12-lab starts by itself too (Auto Power On, section 0).

Wrong notes from 2026-12-26:

- Connection test failed: SIM ready, signal 100%, but IP address `0.0.0.0`. Fixed by activating the SIM in the Orange app (Mobile → Multi-SIM Internet → "Activer une carte SIM récemment reçue", activate a recently received SIM card), then restarting the router. The `Orange_fr` profile was already selected: which of the two was decisive was not tested.
- The fields of the built-in profile cannot be edited (greyed out): create a new profile instead.
- A profile name with a space is refused: error `89504`, "La valeur ne doit pas contenir de guillemets simples, de guillemets ni d'espaces" (the value must not contain quotes or spaces). Use `_`.
- While the router had no Internet, the Mac on its Wi-Fi had no Internet either: normal. The admin page still answered, by IP address.

## 8. Virtualisation: VirtualBox

Chosen in [ADR-0006](../adr/0006-k12-lab-virtualization.md): the OpenClassrooms projects assume VirtualBox and provide `.ova` virtual machines.

### 8.1 State before the install

Read on 2026-12-15. PC:

```powershell
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard | Select-Object VirtualizationBasedSecurityStatus, SecurityServicesRunning
Get-WindowsOptionalFeature -Online | Where-Object FeatureName -in "Microsoft-Hyper-V-All", "VirtualMachinePlatform", "HypervisorPlatform" | Format-Table FeatureName, State
```

Found: `2` and `{2}` (VBS running, memory integrity running); the three Windows hypervisor features at `Disabled`.

### 8.2 VirtualBox and its Extension Pack

Done on 2026-12-15. PC — the Visual C++ runtime first, which VirtualBox needs:

```powershell
winget list --id Microsoft.VCRedist.2015+.x64 --source winget
winget upgrade --id Microsoft.VCRedist.2015+.x64 --exact --source winget --accept-source-agreements --accept-package-agreements
```

Found 14.38, upgraded to 14.52.37029.0.

- Wrong note from 2026-12-15: `winget list` without `--source winget` asks to accept the Microsoft Store terms; answering `N` cancels the command.

PC — VirtualBox from winget:

```powershell
winget search --id Oracle.VirtualBox --source winget
winget install --id Oracle.VirtualBox --exact --source winget --accept-source-agreements --accept-package-agreements
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" --version
```

Result: `7.2.22r175245`. The same day, VirtualBox 7.2.24 came out on the official site with security fixes, and winget still offered 7.2.22.
So: download the Windows installer and the Extension Pack of the same version from <https://www.virtualbox.org/wiki/Downloads>, then compare their hashes with the `SHA256SUMS` file published next to them. PC:

```powershell
Get-FileHash "$HOME\Downloads\VirtualBox-7.2.24*.exe", "$HOME\Downloads\*7.2.24*.vbox-extpack" -Algorithm SHA256 | Format-List Path, Hash
$installer = (Get-Item "$HOME\Downloads\VirtualBox-7.2.24*.exe").FullName
Start-Process -FilePath $installer -ArgumentList "--silent" -Wait
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" --version
```

Expected: both hashes identical to `SHA256SUMS` (checked on 2026-12-15), then `7.2.24r175303`.

PC — the Extension Pack, always the same version as VirtualBox:

```powershell
$vbm = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
$pack = (Get-Item "$HOME\Downloads\*7.2.24*.vbox-extpack").FullName
& $vbm extpack install --replace $pack
& $vbm list extpacks
```

Expected: version 7.2.24, `Usable: true`.
`install` shows the licence (PUEL: free for personal or educational use) and waits for `y`. For an install without the question, VBoxManage prints an option to add; on 2026-12-15, for 7.2.24: `--accept-license=eb31505e56e9b4d0fbca139104da41ac6f6b98f8e78968bdf01b1f3da3c4f9ae`.

### 8.3 NAT network for the labs

Done on 2026-12-15. PC:

```powershell
$vbm = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
& $vbm natnetwork add --netname NatNetwork10 --network "192.168.10.0/24" --enable --dhcp off
& $vbm natnetwork list
```

Expected: `NatNetwork10`, network `192.168.10.0/24`, gateway `192.168.10.1`, DHCP disabled, enabled, loopback mapping `127.0.0.1=2`.

- No DHCP from VirtualBox: the OpenClassrooms instructions ask for it, because the lab's Windows Server hands out the addresses.
- Loopback mapping `127.0.0.1=2`: from a virtual machine, `192.168.10.2` reaches k12-lab's own `127.0.0.1`.
- Used on 2026-12-19 for OpenClassrooms P2: PXE deployment with WDS and MDT inside this network. Virtual machines on 2026-12-20 (`& $vbm list vms`): `Win11-P2`, `SRV-PCRepair`, `Win11-MDT`.

### 8.4 Speed: VBS and memory integrity turned off

Symptom on 2026-12-16: a green turtle in the status bar of the virtual machine. VBS starts the Hyper-V hypervisor under Windows, so VirtualBox has to go through Hyper-V, which is slow ([Oracle](https://docs.oracle.com/en/virtualization/virtualbox/6.0/admin/hyperv-support.html)).

Done on 2026-12-16, following section 1 of the [OpenClassrooms VirtualBox guide](https://s3.eu-west-1.amazonaws.com/course.oc-static.com/paths/1051+Technicien+Informatique/Guide+d%E2%80%99utilisation+de+VirtualBox.pdf), testing after each step as the guide asks. Section 1 was enough.

PC — before each restart, so that BitLocker does not ask for the recovery key after a change to the boot settings:

```powershell
Suspend-BitLocker -MountPoint C: -RebootCount 1
```

1. Memory integrity off: `start windowsdefender://device-security` → Core isolation (Isolation du noyau) → Memory integrity (Intégrité de la mémoire) → Off.
2. Boot setting and registry. The guide uses one PowerShell line per registry path; this block sets the same values. PC:

```powershell
bcdedit /set vsmlaunchtype off
$dg = "HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard"
$pol = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard"
if (-not (Test-Path $pol)) { New-Item -Path $pol | Out-Null }
foreach ($path in $dg, $pol) {
    New-ItemProperty -Path $path -Name EnableVirtualizationBasedSecurity -Value 0 -PropertyType DWord -Force | Out-Null
    New-ItemProperty -Path $path -Name RequirePlatformSecurityFeatures -Value 0 -PropertyType DWord -Force | Out-Null
    New-ItemProperty -Path $path -Name DisableKernelDMAProtection -Value 1 -PropertyType DWord -Force | Out-Null
}
Restart-Computer
```

- Two registry paths: `SYSTEM\…\DeviceGuard` is Windows' own setting; `SOFTWARE\Policies\…` is where Group Policy writes, and a policy wins over the local setting. The guide sets both, so that neither turns VBS back on.
- Wrong note from 2026-12-16: after the first restart, VBS was still running (`2`). Memory integrity had not been switched off; once it was, one more restart.
- Wrong note: a PowerShell window reopened after a restart is not an administrator window → "Accès refusé" (access denied). Open it again as administrator (Conventions).
- `bcdedit /set hypervisorlaunchtype off` (section 2 of the guide) is **not** set: section 1 was enough. Nothing asks for the Windows hypervisor, so it does not start.

PC — check, read-only (2026-12-20):

```powershell
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard | Select-Object VirtualizationBasedSecurityStatus, SecurityServicesRunning
(Get-CimInstance -ClassName Win32_ComputerSystem).HypervisorPresent
bcdedit /enum "{current}" | Select-String -Pattern "hypervisorlaunchtype", "vsmlaunchtype"
```

Expected: `0` and `{0}` (VBS off, no security service), then `False`, then a single line, `vsmlaunchtype Off`.

```powershell
$dg = "HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard"
$pol = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard"
Get-ItemProperty -Path $dg | Select-Object EnableVirtualizationBasedSecurity, RequirePlatformSecurityFeatures, DisableKernelDMAProtection
Get-ItemProperty -Path $pol | Select-Object EnableVirtualizationBasedSecurity, RequirePlatformSecurityFeatures, DisableKernelDMAProtection
Get-ItemProperty -Path "$dg\Scenarios\HypervisorEnforcedCodeIntegrity" | Select-Object Enabled
```

Expected: `0`, `0`, `1` on both paths, then `Enabled` at `0`.

```powershell
$vbm = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
& $vbm list vms
& $vbm showvminfo "Win11-P2" --log=0 | Select-String -Pattern "Log opened", "HMR3Init"
```

Expected: `Log opened` with a date after the change (2026-12-19T16:14:59Z on 2026-12-20), and `HM: HMR3Init: AMD-V w/ nested paging`: VirtualBox uses AMD-V directly. In slow mode, the same line says `Attempting fall back to NEM`.

- Wrong note: when a filtered command shows nothing, the setting may be absent or the reading may have failed. Here, the `vsmlaunchtype` line proves that `bcdedit` read the boot settings, so the missing `hypervisorlaunchtype` line really means "not set".
- Wrong note: `bcdedit` in a window that is not an administrator window → access denied.
- Wrong note: `Log opened` also matches two `VMMDev: Guest Log` lines, written from inside the virtual machine by the Guest Additions. Only the line without `VMMDev` is VirtualBox's. The log describes the last start of the virtual machine: its date must be after the change.

### 8.5 Rollback (not tested)

To turn VBS and memory integrity back on, for example to use WSL 2 or Docker Desktop on k12-lab. PC:

```powershell
Suspend-BitLocker -MountPoint C: -RebootCount 1
$dg = "HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard"
$pol = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard"
foreach ($path in $dg, $pol) {
    Remove-ItemProperty -Path $path -Name EnableVirtualizationBasedSecurity, RequirePlatformSecurityFeatures, DisableKernelDMAProtection -ErrorAction SilentlyContinue
}
bcdedit /deletevalue vsmlaunchtype
```

Then Windows Security → Memory integrity → On, and `Restart-Computer`. Expected: VBS back at `2` with `{2}` (check in section 8.4).

- The values before 2026-12-16 were not recorded: removing the three values hands the decision back to Windows' defaults.
- `bcdedit /deletevalue` removes a boot option ([Microsoft](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/bcdedit--set)).
- Virtual machines go back to the slow mode (green turtle).

### 8.6 Host key

Changed on 2026-12-19 to Left Ctrl + Left Alt, that is Control + Option from the Mac: the default host key, Right Ctrl, does not exist on a MacBook Air keyboard.
VirtualBox → File → Preferences → Input → Virtual Machine → Host Key Combination.

## Next

In this order:

1. Windows Update until "You're up to date", then write the build number here (`cmd /c ver`).
2. Tailscale admin console → Machines → k12-lab → Disable key expiry, otherwise k12-lab leaves the tailnet when its key expires. Then, in the Tailscale menu on the PC → Preferences → "Automatically install updates" ([Tailscale](https://tailscale.com/docs/features/client/update)).
3. Read back the address and interface filters of the Remote Desktop rules:

```powershell
Get-NetFirewallRule -Group "@FirewallAPI.dll,-28752" | Get-NetFirewallAddressFilter | Format-Table RemoteAddress
Get-NetFirewallRule -Group "@FirewallAPI.dll,-28752" | Get-NetFirewallInterfaceFilter | Format-Table InterfaceAlias
```

4. Morning after the first night in Lyon (2026-12-27): `nc` from the Mac, then the sleep events of the night, expected without any `42` or `506`:

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; Id=41,42,107,506,507,6008} -MaxEvents 20
```

5. Proposed: write the sleep settings changed on 2026-12-24 and 26 for OpenClassrooms into section 4, from its journal.
6. Router Wi-Fi security: WPA2/WPA3 mixed mode, if every device accepts it.
7. Read back the VirtualBox host key (File → Preferences → Input) and write it in section 8.6.

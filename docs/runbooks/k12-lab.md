**English** · [Français](k12-lab.fr.md)

# Runbook — k12-lab (mini PC, Windows 11 Pro)

My lab machine for Windows and networking: a mini PC that stays on, reached from the Mac only, through Tailscale.
It runs the labs that the Mac cannot run (its processor is ARM, Windows Server needs x86-64). It is never production: Orchestra stays on the VPS. Other runbooks: [Mac](mac.md) · [VPS](vps.md) · [debian-lab](debian-lab.md).

```mermaid
flowchart LR
    M["Mac<br/>Windows App"] -->|"Remote Desktop, port 3389<br/>inside the tailnet only"| T(("Tailscale<br/>encrypted tunnel"))
    T --> K["k12-lab<br/>100.96.99.117"]
    K -->|"internet today"| P["phone hotspot<br/>temporary"]
    K -.->|"planned"| R["4G router<br/>Ethernet cable"]
```

## Conventions

- **Where:** "Mac" means my Terminal tab; "PC" means PowerShell **as administrator** in the Remote Desktop session. To open it: `Start-Process wt -Verb RunAs`.
- **No screen, no keyboard:** since 2026-12-13, everything goes through Remote Desktop from the Mac. A screen and a keyboard are only needed for the BIOS.
- **Secrets never appear on screen:** the BitLocker recovery key goes straight into the clipboard (`Set-Clipboard`), then into the Passwords app.
- **Every change has a check.** No check, no change.

## The machine

What was checked on 2026-12-13:

| | k12-lab |
| --- | --- |
| Model | GMKtec NucBox K12 |
| Processor | AMD Ryzen 7 H 255 (`x86-64`) |
| Memory | 32 GB DDR5-5600 |
| Disk | Crucial 1 TB NVMe (`CT1000E100SSD8`); the second M.2 slot is free |
| BIOS | AMI Aptio, `NucBox K12 1.07` (2025-07-24) |
| System | Windows 11 Pro 24H2 (build 26100), in French |
| TPM | Microsoft Pluton |
| Account | `victor`, local account, administrator |
| Tailscale address | `100.96.99.117` (MagicDNS name: `k12-lab`) |
| Rescue | screen and keyboard (BIOS: `Esc`); BitLocker recovery key in the Passwords app |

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

- **Today:** my phone's hotspot, a temporary solution.
- **Rejected:** the residence Wi-Fi. Its captive portal asks to sign in again at least once a week, so the PC would drop out of the tailnet. A captive portal also intercepts HTTPS ("Not secure"): never type a password there.
- **Planned (December 2026):** a 4G router (TP-Link Archer MR600) with its own data SIM, and k12-lab on an Ethernet cable.

## Next

In this order:

1. Windows Update until "You're up to date", then write the build number here (`cmd /c ver`).
2. Tailscale admin console → Machines → k12-lab → Disable key expiry, otherwise k12-lab leaves the tailnet when its key expires. Then, in the Tailscale menu on the PC → Preferences → "Automatically install updates" ([Tailscale](https://tailscale.com/docs/features/client/update)).
3. Read back the address and interface filters of the Remote Desktop rules:

```powershell
Get-NetFirewallRule -Group "@FirewallAPI.dll,-28752" | Get-NetFirewallAddressFilter | Format-Table RemoteAddress
Get-NetFirewallRule -Group "@FirewallAPI.dll,-28752" | Get-NetFirewallInterfaceFilter | Format-Table InterfaceAlias
```

4. 4G router and Ethernet cable, then `nc -vz -G 5 k12-lab 3389` from the Mac.
5. Choose the virtualisation layer in an ADR, before the first Windows Server virtual machine.

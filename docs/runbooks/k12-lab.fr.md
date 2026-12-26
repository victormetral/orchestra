[English](k12-lab.md) · **Français**

# Runbook — k12-lab (mini PC, Windows 11 Pro)

Ma machine de labo pour Windows et le réseau : un mini PC qui reste allumé, joint depuis le Mac seulement, par Tailscale.
Il fait tourner les labos que le Mac ne peut pas faire tourner (son processeur est ARM, Windows Server demande du x86-64). Ce n'est jamais la production : Orchestra reste sur le VPS. Autres runbooks : [Mac](mac.fr.md) · [VPS](vps.fr.md) · [debian-lab](debian-lab.fr.md).

```mermaid
flowchart LR
    M["Mac<br/>Windows App"] -->|"Bureau à distance, port 3389<br/>dans le tailnet seulement"| T(("Tailscale<br/>tunnel chiffré"))
    T --> K["k12-lab<br/>100.96.99.117"]
    K -->|"Ethernet, LAN 1"| R["routeur 4G<br/>TP-Link Archer MR600"]
    R -->|"4G, Multi-SIM Orange"| I["Internet<br/>adresse partagée (CGNAT)"]
```

## Conventions

- **Où :** "Mac" désigne mon onglet Terminal ; "PC" veut dire PowerShell **en administrateur** dans la session Bureau à distance. Pour l'ouvrir : `Start-Process wt -Verb RunAs`, ou recherche Windows → `terminal` → `Ctrl + Maj + Entrée`. La barre de titre affiche alors "Administrateur".
- **Ni écran ni clavier :** depuis le 2026-12-13, tout passe par le Bureau à distance depuis le Mac. Un écran et un clavier ne servent plus que pour le BIOS.
- **Taper depuis le Mac :** Windows App en mode clavier Unicode (`Control + Commande + U`) envoie les caractères tapés sur le Mac : `|` se tape `Option + Maj + L`, comme sur le Mac. Le mode scancode (`Control + Commande + K`) envoie la position des touches, lue avec la disposition du clavier de PC. Si PowerShell ne reçoit plus rien en mode Unicode, revenir en scancode ([Microsoft](https://learn.microsoft.com/fr-fr/windows-app/input-keyboard-mouse-touch-pen)).
- **Un secret ne s'affiche jamais à l'écran :** la clé de récupération BitLocker part directement dans le presse-papiers (`Set-Clipboard`), puis dans l'app Mots de passe.
- **Chaque changement a sa vérification.** Pas de vérification, pas de changement.

## La machine

Ce qui a été vérifié le 2026-12-13 :

| | k12-lab |
| --- | --- |
| Modèle | GMKtec NucBox K12 |
| Processeur | AMD Ryzen 7 H 255 (`x86-64`), 8 cœurs, 16 fils d'exécution |
| Mémoire | 32 Go DDR5-5600, deux barrettes de 16 Go |
| Disque | Crucial NVMe 1 To (`CT1000E100SSD8`) ; le second emplacement M.2 est libre |
| BIOS | AMI Aptio, `NucBox K12 1.07` (2025-07-24) |
| Système | Windows 11 Pro 24H2 (build 26100), en français |
| TPM | Microsoft Pluton |
| Compte | `victor`, compte local, administrateur |
| Adresse Tailscale | `100.96.99.117` (nom MagicDNS : `k12-lab`) |
| Réseau | Ethernet sur un routeur 4G, à Lyon depuis le 2026-12-26 ([section 7](#7-réseau)) |
| Virtualisation | VirtualBox 7.2.24 + Extension Pack, réseau NAT `NatNetwork10` ([section 8](#8-virtualisation--virtualbox), [ADR-0006](../adr/0006-k12-lab-virtualization.fr.md)) |
| Secours | écran et clavier (BIOS : `Échap`) ; clé de récupération BitLocker dans l'app Mots de passe |

### Relever le matériel

Lu le 2026-12-20, en lecture seule. Seules des propriétés choisies sont affichées : aucun numéro de série n'entre dans ce dépôt public. PC :

```powershell
Get-CimInstance -ClassName Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, VirtualizationFirmwareEnabled
Get-CimInstance -ClassName Win32_PhysicalMemory | Select-Object DeviceLocator, Manufacturer, @{Name="Go"; Expression={$_.Capacity / 1GB}}, ConfiguredClockSpeed, SMBIOSMemoryType
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, BusType, @{Name="Go"; Expression={[math]::Round($_.Size / 1GB)}}
```

Attendu :

- Processeur : `AMD Ryzen 7 H 255 w/ Radeon 780M Graphics`, `8` cœurs, `16` processeurs logiques, `VirtualizationFirmwareEnabled` à `True`.
- Mémoire : deux barrettes, chacune de `16` Go à `5600`, `SMBIOSMemoryType` `34` (DDR5). Deux barrettes identiques, parce que la mémoire fonctionne en double canal ([GMKtec](https://de.gmktec.com/en/products/gmktec-nucbox-k12-amd-ryzen%e2%84%a2-7-h-255-mini-pc)).
- Disque : `CT1000E100SSD8`, `SSD`, `NVMe`, `932` Go.

- Fausse note : les deux barrettes annoncent `DeviceLocator` `DIMM 0`, et `Manufacturer` `Unknown` (inconnu) : le micrologiciel ne remplit pas ces champs, ils ne permettent donc pas de distinguer les barrettes.
- Fausse note : le disque est vendu comme "1 To" (10¹² octets), mais le `1GB` de PowerShell vaut 2³⁰ octets, d'où `932`.
- `SMBIOSMemoryType` est le type de mémoire brut lu dans les tables SMBIOS ; `34` correspond à la DDR5 dans la spécification SMBIOS ([DMTF](https://www.dmtf.org/standards/smbios)), mais la page de Microsoft sur cette classe ne le donne pas encore ([Microsoft](https://learn.microsoft.com/windows/win32/cimwin32prov/win32-physicalmemory)).
- `VirtualizationFirmwareEnabled` ne vaut `True` que si aucun hyperviseur ne tourne sous Windows : avec Hyper-V actif, Windows est lui-même un invité et ne voit pas les extensions de virtualisation ([Microsoft](https://devblogs.microsoft.com/oldnewthing/20201216-00/?p=104550)).

## 0. BIOS

Fait le 2026-12-13, avec un écran et un clavier.
`Échap` au démarrage ouvre le BIOS ; `F7` ouvre le menu de démarrage ; `F10` enregistre et quitte.

| Où | Réglage | Valeur | Pourquoi |
| --- | --- | --- | --- |
| Advanced | Auto Power On | **Power On** (avant : Power Off) | Le PC redémarre tout seul après une coupure de courant |
| Boot | Boot Option #1 | **Windows Boot Manager** sur le disque NVMe (avant : USB) | Une clé USB oubliée ne peut pas prendre la main au démarrage |
| Security → Secure Boot | Secure Boot | Enabled, mode Custom (inchangé) | Seuls des chargeurs de démarrage signés démarrent |
| Advanced → CPU Configuration | SVM, IOMMU | Enabled (inchangé) | Virtualisation AMD, nécessaire aux machines virtuelles |

Pas de mot de passe BIOS : un mot de passe utilisateur est demandé à chaque allumage, le PC ne pourrait plus redémarrer seul.

PC — vérification :

```powershell
Confirm-SecureBootUEFI
Get-Tpm | Select-Object TpmReady, TpmOwned, RestartPending, LockedOut
```

Attendu : `True`, puis `TpmReady` et `TpmOwned` à `True`, `RestartPending` et `LockedOut` à `False`.

- Fausse note : juste après le changement, le BIOS affiche encore Secure Boot "Not Active". Il devient actif après un redémarrage.
- Fausse note : `Get-Tpm` seul affiche aussi `OwnerAuth`, un secret du TPM. Toujours le filtrer comme ci-dessus. La valeur affichée le 2026-12-13 est un risque accepté (seul un administrateur local peut s'en servir) ; elle sera remplacée à la prochaine remise à zéro du TPM.

Auto Power On — vérification : éteindre (`Stop-Computer`), débrancher 30 secondes, rebrancher. Attendu : le PC démarre tout seul (testé le 2026-12-13).

## 1. Premier démarrage de Windows

Fait le 2026-12-13, avec un écran et un clavier.

- Langue et clavier : français (AZERTY).
- **Compte local `victor`** au lieu d'un compte Microsoft : l'étape réseau a été passée.
- Écrans de confidentialité : tout sur "Non" ; données de diagnostic : obligatoires seulement.
- Fausse note : `Maj + F10` ouvre une invite de commandes pendant l'installation. Si la frappe n'affiche rien, la fenêtre n'a pas le focus : `Alt + Tab`.

## 2. Nom et Tailscale

Fait le 2026-12-13. Le nom d'usine, `NucBox_K12`, contient `_`, interdit dans les noms DNS.

PC :

```powershell
Rename-Computer -NewName "k12-lab"
winget search tailscale
winget install --id Tailscale.Tailscale --exact --source winget --accept-source-agreements --accept-package-agreements
Restart-Computer
```

- D'abord `winget search`, puis `install` par son `--id` exact : un paquet au nom ressemblant ne peut pas être installé par erreur.
- Fausse note du 2026-12-13 : `winget install Taiscale` (faute de frappe) → `No package found`.

Puis se connecter au tailnet dans la fenêtre de Tailscale, et PC :

```powershell
hostname
tailscale up --unattended=true
Get-NetAdapter -Name Tailscale
```

Attendu : `k12-lab`, `Success.`, puis la carte réseau `Tailscale` à l'état `Up`.
Le mode sans surveillance garde Tailscale connecté après une déconnexion ou un redémarrage, sans personne de connecté ([Tailscale](https://tailscale.com/kb/1088/run-unattended)). Vérifié le 2026-12-13 : après un redémarrage, le Bureau à distance a fonctionné sans aucune connexion locale.

Mac :

```bash
brew install --cask tailscale-app
open -a Tailscale
```

Se connecter avec le même compte. Mac — vérification :

```bash
nc -vz -G 5 k12-lab 3389
```

Attendu, une fois la section 3 faite : `succeeded!`.
Fausse note : `nodename nor servname provided` veut dire que le Mac n'est pas encore dans le tailnet.

## 3. Bureau à distance, par Tailscale seulement

Fait le 2026-12-13.

PC :

```powershell
Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -Group "@FirewallAPI.dll,-28752"
Set-NetFirewallRule -Group "@FirewallAPI.dll,-28752" -RemoteAddress 100.64.0.0/10 -InterfaceAlias Tailscale
Get-NetFirewallRule -Group "@FirewallAPI.dll,-28752" | Format-Table DisplayName, Enabled, Profile
```

- `fDenyTSConnections = 0` : le Bureau à distance accepte les connexions. L'authentification au niveau du réseau (identification avant l'ouverture de la session) reste active, comme par défaut.
- `@FirewallAPI.dll,-28752` est le groupe de règles de pare-feu "Bureau à distance", quelle que soit la langue de Windows.
- `100.64.0.0/10` est la plage des adresses Tailscale : le port 3389 ne répond que dans le tailnet, sur la carte Tailscale.

Attendu : les règles du Bureau à distance, `Enabled` à `True`.

Mac : Windows App (Mac App Store) → Add PC → `k12-lab`, identifiants "Ask when required". La première connexion affiche un avertissement de certificat : le PC signe son propre certificat. Puis, Mac :

```bash
nc -vz -G 5 k12-lab 3389
```

Attendu : `succeeded!`.

## 4. Jamais de veille sur secteur

Fait le 2026-12-13.

PC :

```powershell
powercfg /change standby-timeout-ac 0
powercfg /change hibernate-timeout-ac 0
```

- Fausse note du 2026-12-13 : `nc` → `Operation timed out`. Le PC s'était mis en veille au bout de quelques minutes.
- L'écran s'éteint toujours : c'est normal, le PC reste joignable.

Mac — vérification, après le changement :

```bash
nc -vz -G 5 k12-lab 3389
```

Attendu : `succeeded!`.

## 5. Heure

Fait le 2026-12-13.

PC :

```powershell
Get-TimeZone
Set-TimeZone -Id "Romance Standard Time"
Start-Service w32time
w32tm /resync
Get-Date
```

- Le fuseau horaire était déjà celui de Paris (`Romance Standard Time`), mais l'horloge matérielle avait environ 51 minutes de retard.
- Fausse note : avant que le PC soit en ligne, `w32tm /resync` a répondu qu'aucune donnée de temps n'était disponible.

Attendu : `Get-Date` donne la même heure que le Mac.

## 6. BitLocker

État trouvé le 2026-12-13 : le disque était chiffré (`FullyEncrypted`), mais la protection était à `Off`, sans aucun protecteur de clé.
C'est le chiffrement automatique de l'appareil par Windows : avec des comptes locaux seulement, l'appareil "reste non protégé, même si les données sont chiffrées" ([Microsoft](https://learn.microsoft.com/windows/security/operating-system-security/data-protection/bitlocker/)).

PC — lire l'état :

```powershell
Get-BitLockerVolume -MountPoint C: | Format-List VolumeStatus, ProtectionStatus, EncryptionMethod, EncryptionPercentage, KeyProtector
```

PC — créer la clé de récupération et la copier, sans l'afficher :

```powershell
Add-BitLockerKeyProtector -MountPoint C: -RecoveryPasswordProtector -WarningAction SilentlyContinue | Out-Null
(Get-BitLockerVolume -MountPoint C:).KeyProtector | Where-Object KeyProtectorType -eq RecoveryPassword | Select-Object -ExpandProperty RecoveryPassword | Set-Clipboard
```

Le Bureau à distance partage le presse-papiers : coller la clé directement dans l'app Mots de passe du Mac.

PC — ajouter le protecteur TPM et activer la protection :

```powershell
Add-BitLockerKeyProtector -MountPoint C: -TpmProtector | Out-Null
Resume-BitLocker -MountPoint C: | Out-Null
Get-BitLockerVolume -MountPoint C: | Format-List VolumeStatus, ProtectionStatus, KeyProtector
```

Attendu : `FullyEncrypted`, `On`, `{RecoveryPassword, Tpm}`. La méthode de chiffrement reste `XtsAes128`.

- Fausse note du 2026-12-13 : `-TpmProtector` a échoué (`0x80280101`), puis `Get-Tpm` a échoué aussi (`0x80280095`). Un redémarrage à froid a tout réglé : `Stop-Computer`, débrancher 30 secondes, rebrancher.
- Fausse note : `Get-Tpm` dans une fenêtre normale → "nécessite un privilège d'administrateur". Ouvrir d'abord la fenêtre administrateur (Conventions).
- Avant une mise à jour du BIOS : `Suspend-BitLocker -MountPoint C: -RebootCount 1`. Sinon, le démarrage suivant demande la clé de récupération ([Microsoft](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/faq)).

## 7. Réseau

Depuis le 2026-12-26, à Lyon :

- **Internet :** un routeur 4G, TP-Link Archer MR600 v5.0 (micrologiciel 1.5.0), avec une carte Multi-SIM Internet d'Orange : une deuxième SIM qui partage les données de mon forfait mobile. k12-lab est sur un câble Ethernet, dans la prise **LAN 1**. Jamais dans LAN/WAN : cette prise est réglée en WAN et attend une box.
- **Page d'administration du routeur :** `http://192.168.1.1` (ou `http://tplinkmodem.net`), depuis le réseau local seulement. Mot de passe d'administration généré dans le presse-papiers et rangé dans l'app Mots de passe. TP-Link Cloud n'est pas utilisé : Tailscale donne déjà l'accès à distance.
- **Profil de données mobiles :** le profil fourni "Orange World" est en lecture seule. Créé dans Paramètres avancés → Réseau → Internet → Créer un profil : `Orange_fr`, APN `orange.fr`, nom d'utilisateur et mot de passe `orange` / `orange` (valeurs publiques d'Orange, pas des secrets), PAP/CHAP, IPv4 et IPv6. Puis choisi sur la même page, données mobiles activées.
- **Wi-Fi du routeur :** un seul nom pour le 2,4 et le 5 GHz. Le Mac s'y connecte en 5 GHz (canal 36, 80 MHz : Option + clic sur l'icône Wi-Fi). Le Mac utilise aussi ce Wi-Fi ; le partage de connexion du téléphone ne sert plus.
- **Adresse partagée :** Orange donne au routeur une adresse privée (`10.x.x.x`), partagée par de nombreux abonnés (NAT à l'échelle de l'opérateur, CGNAT). Rien sur Internet ne peut joindre k12-lab directement ; l'accès à distance passe par Tailscale seulement.
- **Écarté :** le Wi-Fi de la résidence. Son portail captif demande de se reconnecter au moins une fois par semaine : le PC sortirait du tailnet. Un portail captif intercepte aussi le HTTPS ("Non sécurisé") : ne jamais y taper de mot de passe.

Vérifications (un PowerShell normal suffit, ces commandes ne font que lire) :

```powershell
Get-NetAdapter | Select-Object Name, Status, LinkSpeed
Get-NetIPConfiguration | Select-Object InterfaceAlias, IPv4Address, IPv4DefaultGateway
Get-NetConnectionProfile | Select-Object InterfaceAlias, NetworkCategory, IPv4Connectivity
```

Attendu le 2026-12-26 : `Ethernet 4` `Up` à `1 Gbps`, `192.168.1.100`, une passerelle par défaut, catégorie `Public`, `Internet` ; `Tailscale` `Up`, `100.96.99.117`, `Private` ; `Wi-Fi 2` `Disconnected`.

- `Ethernet 6` (`192.168.56.1`) est la carte "hôte seul" de VirtualBox, pas une prise. `Ethernet 5` (`169.254.x.x`) n'a pas de câble : Windows se donne cette adresse quand personne ne lui en attribue.
- `Public` est le profil le plus fermé de Windows. Le Bureau à distance marche quand même : ses règles de pare-feu n'acceptent que le tailnet (section 3).

Depuis le Mac :

```bash
nc -vz -G 5 k12-lab 3389
```

Attendu : `Connection to k12-lab port 3389 [tcp/ms-wbt-server] succeeded!` (connexion réussie).

Coupure de courant, testée le 2026-12-26 : routeur débranché 10 secondes, puis rebranché sans toucher à son bouton marche. Il a redémarré seul, et la vérification `nc` ci-dessus a de nouveau réussi. k12-lab redémarre seul aussi (Auto Power On, section 0).

Fausses notes du 2026-12-26 :

- Test de connexion en échec : SIM prête, signal à 100 %, mais adresse IP `0.0.0.0`. Réglé en activant la SIM dans l'app Orange (Mobile → Multi-SIM Internet → "Activer une carte SIM récemment reçue"), puis en redémarrant le routeur. Le profil `Orange_fr` était déjà choisi : lequel des deux a été décisif n'a pas été testé.
- Les champs du profil fourni ne se modifient pas (grisés) : créer un nouveau profil.
- Un nom de profil avec un espace est refusé : erreur `89504`, "La valeur ne doit pas contenir de guillemets simples, de guillemets ni d'espaces". Utiliser `_`.
- Tant que le routeur n'avait pas Internet, le Mac sur son Wi-Fi n'en avait pas non plus : normal. La page d'administration répondait quand même, par son adresse IP.

## 8. Virtualisation : VirtualBox

Choisi dans l'[ADR-0006](../adr/0006-k12-lab-virtualization.fr.md) : les projets d'OpenClassrooms supposent VirtualBox et fournissent des machines virtuelles `.ova`.

### 8.1 État avant l'installation

Lu le 2026-12-15. PC :

```powershell
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard | Select-Object VirtualizationBasedSecurityStatus, SecurityServicesRunning
Get-WindowsOptionalFeature -Online | Where-Object FeatureName -in "Microsoft-Hyper-V-All", "VirtualMachinePlatform", "HypervisorPlatform" | Format-Table FeatureName, State
```

Trouvé : `2` et `{2}` (VBS en cours, intégrité de la mémoire en cours) ; les trois fonctions d'hyperviseur de Windows à `Disabled`.

### 8.2 VirtualBox et son Extension Pack

Fait le 2026-12-15. PC — d'abord le runtime Visual C++, dont VirtualBox a besoin :

```powershell
winget list --id Microsoft.VCRedist.2015+.x64 --source winget
winget upgrade --id Microsoft.VCRedist.2015+.x64 --exact --source winget --accept-source-agreements --accept-package-agreements
```

Trouvé 14.38, mis à jour en 14.52.37029.0.

- Fausse note du 2026-12-15 : `winget list` sans `--source winget` demande d'accepter les conditions du Microsoft Store ; répondre `N` annule la commande.

PC — VirtualBox par winget :

```powershell
winget search --id Oracle.VirtualBox --source winget
winget install --id Oracle.VirtualBox --exact --source winget --accept-source-agreements --accept-package-agreements
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" --version
```

Résultat : `7.2.22r175245`. Le même jour, VirtualBox 7.2.24 est sorti sur le site officiel avec des correctifs de sécurité, et winget proposait encore 7.2.22.
Donc : télécharger l'installeur Windows et l'Extension Pack de la même version sur <https://www.virtualbox.org/wiki/Downloads>, puis comparer leurs empreintes avec le fichier `SHA256SUMS` publié à côté. PC :

```powershell
Get-FileHash "$HOME\Downloads\VirtualBox-7.2.24*.exe", "$HOME\Downloads\*7.2.24*.vbox-extpack" -Algorithm SHA256 | Format-List Path, Hash
$installer = (Get-Item "$HOME\Downloads\VirtualBox-7.2.24*.exe").FullName
Start-Process -FilePath $installer -ArgumentList "--silent" -Wait
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" --version
```

Attendu : les deux empreintes identiques à `SHA256SUMS` (vérifié le 2026-12-15), puis `7.2.24r175303`.

PC — l'Extension Pack, toujours de la même version que VirtualBox :

```powershell
$vbm = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
$pack = (Get-Item "$HOME\Downloads\*7.2.24*.vbox-extpack").FullName
& $vbm extpack install --replace $pack
& $vbm list extpacks
```

Attendu : version 7.2.24, `Usable: true`.
`install` affiche la licence (PUEL : gratuite pour un usage personnel ou éducatif) et attend `y`. Pour une installation sans la question, VBoxManage affiche une option à ajouter ; le 2026-12-15, pour la 7.2.24 : `--accept-license=eb31505e56e9b4d0fbca139104da41ac6f6b98f8e78968bdf01b1f3da3c4f9ae`.

### 8.3 Réseau NAT des labos

Fait le 2026-12-15. PC :

```powershell
$vbm = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
& $vbm natnetwork add --netname NatNetwork10 --network "192.168.10.0/24" --enable --dhcp off
& $vbm natnetwork list
```

Attendu : `NatNetwork10`, réseau `192.168.10.0/24`, passerelle `192.168.10.1`, DHCP désactivé, activé, correspondance de boucle locale `127.0.0.1=2`.

- Pas de DHCP de VirtualBox : les consignes d'OpenClassrooms le demandent, parce que c'est le Windows Server du labo qui distribue les adresses.
- Correspondance de boucle locale `127.0.0.1=2` : depuis une machine virtuelle, `192.168.10.2` joint le `127.0.0.1` de k12-lab lui-même.
- Utilisé le 2026-12-19 pour le projet P2 d'OpenClassrooms : déploiement PXE avec WDS et MDT dans ce réseau. Machines virtuelles le 2026-12-20 (`& $vbm list vms`) : `Win11-P2`, `SRV-PCRepair`, `Win11-MDT`.

### 8.4 Vitesse : VBS et intégrité de la mémoire coupées

Symptôme le 2026-12-16 : une tortue verte dans la barre d'état de la machine virtuelle. La VBS lance l'hyperviseur Hyper-V sous Windows, donc VirtualBox doit passer par Hyper-V, ce qui est lent ([Oracle](https://docs.oracle.com/en/virtualization/virtualbox/6.0/admin/hyperv-support.html)).

Fait le 2026-12-16, en suivant la section 1 du [guide VirtualBox d'OpenClassrooms](https://s3.eu-west-1.amazonaws.com/course.oc-static.com/paths/1051+Technicien+Informatique/Guide+d%E2%80%99utilisation+de+VirtualBox.pdf), en testant après chaque étape comme le guide le demande. La section 1 a suffi.

PC — avant chaque redémarrage, pour que BitLocker ne demande pas la clé de récupération après un changement des réglages de démarrage :

```powershell
Suspend-BitLocker -MountPoint C: -RebootCount 1
```

1. Intégrité de la mémoire coupée : `start windowsdefender://device-security` → Isolation du noyau → Intégrité de la mémoire → Désactivé.
2. Réglage de démarrage et Registre. Le guide utilise une ligne PowerShell par chemin du Registre ; ce bloc pose les mêmes valeurs. PC :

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

- Deux chemins du Registre : `SYSTEM\…\DeviceGuard` est le réglage propre à Windows ; `SOFTWARE\Policies\…` est l'endroit où écrivent les stratégies de groupe, et une stratégie l'emporte sur le réglage local. Le guide pose les deux, pour qu'aucun des deux ne rallume la VBS.
- Fausse note du 2026-12-16 : après le premier redémarrage, la VBS tournait encore (`2`). L'intégrité de la mémoire n'avait pas été coupée ; une fois coupée, un redémarrage de plus.
- Fausse note : une fenêtre PowerShell rouverte après un redémarrage n'est pas une fenêtre administrateur → "Accès refusé". La rouvrir en administrateur (Conventions).
- `bcdedit /set hypervisorlaunchtype off` (section 2 du guide) n'est **pas** posé : la section 1 a suffi. Rien ne demande l'hyperviseur de Windows, donc il ne démarre pas.

PC — vérification, en lecture seule (2026-12-20) :

```powershell
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard | Select-Object VirtualizationBasedSecurityStatus, SecurityServicesRunning
(Get-CimInstance -ClassName Win32_ComputerSystem).HypervisorPresent
bcdedit /enum "{current}" | Select-String -Pattern "hypervisorlaunchtype", "vsmlaunchtype"
```

Attendu : `0` et `{0}` (VBS coupée, aucun service de sécurité), puis `False`, puis une seule ligne, `vsmlaunchtype Off`.

```powershell
$dg = "HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard"
$pol = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard"
Get-ItemProperty -Path $dg | Select-Object EnableVirtualizationBasedSecurity, RequirePlatformSecurityFeatures, DisableKernelDMAProtection
Get-ItemProperty -Path $pol | Select-Object EnableVirtualizationBasedSecurity, RequirePlatformSecurityFeatures, DisableKernelDMAProtection
Get-ItemProperty -Path "$dg\Scenarios\HypervisorEnforcedCodeIntegrity" | Select-Object Enabled
```

Attendu : `0`, `0`, `1` sur les deux chemins, puis `Enabled` à `0`.

```powershell
$vbm = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
& $vbm list vms
& $vbm showvminfo "Win11-P2" --log=0 | Select-String -Pattern "Log opened", "HMR3Init"
```

Attendu : `Log opened` avec une date postérieure au changement (2026-12-19T16:14:59Z le 2026-12-20), et `HM: HMR3Init: AMD-V w/ nested paging` : VirtualBox utilise AMD-V en direct. En mode lent, la même ligne dit `Attempting fall back to NEM`.

- Fausse note : quand une commande filtrée n'affiche rien, le réglage peut être absent ou la lecture avoir échoué. Ici, la ligne `vsmlaunchtype` prouve que `bcdedit` a bien lu les réglages de démarrage : la ligne `hypervisorlaunchtype` manquante veut donc vraiment dire "non posé".
- Fausse note : `bcdedit` dans une fenêtre qui n'est pas en administrateur → accès refusé.
- Fausse note : `Log opened` attrape aussi deux lignes `VMMDev: Guest Log`, écrites depuis l'intérieur de la machine virtuelle par les Additions invité. Seule la ligne sans `VMMDev` vient de VirtualBox. Le journal décrit le dernier démarrage de la machine virtuelle : sa date doit être postérieure au changement.

### 8.5 Retour en arrière (non testé)

Pour rallumer la VBS et l'intégrité de la mémoire, par exemple pour utiliser WSL 2 ou Docker Desktop sur k12-lab. PC :

```powershell
Suspend-BitLocker -MountPoint C: -RebootCount 1
$dg = "HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard"
$pol = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard"
foreach ($path in $dg, $pol) {
    Remove-ItemProperty -Path $path -Name EnableVirtualizationBasedSecurity, RequirePlatformSecurityFeatures, DisableKernelDMAProtection -ErrorAction SilentlyContinue
}
bcdedit /deletevalue vsmlaunchtype
```

Puis Sécurité Windows → Intégrité de la mémoire → Activé, et `Restart-Computer`. Attendu : la VBS revient à `2` avec `{2}` (vérification de la section 8.4).

- Les valeurs d'avant le 2026-12-16 n'ont pas été relevées : retirer les trois valeurs rend la décision aux réglages par défaut de Windows.
- `bcdedit /deletevalue` retire une option de démarrage ([Microsoft](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/bcdedit--set)).
- Les machines virtuelles repassent en mode lent (tortue verte).

### 8.6 Touche hôte

Changée le 2026-12-19 en Ctrl gauche + Alt gauche, soit Control + Option depuis le Mac : la touche hôte par défaut, Ctrl droite, n'existe pas sur le clavier d'un MacBook Air.
VirtualBox → Fichier → Paramètres → Entrée → Machine virtuelle → Combinaison de la touche hôte.

## Suite

Dans cet ordre :

1. Windows Update jusqu'à "Vous êtes à jour", puis noter ici le numéro de build (`cmd /c ver`).
2. Console d'administration de Tailscale → Machines → k12-lab → Disable key expiry, sinon k12-lab quitte le tailnet quand sa clé expire. Puis, dans le menu Tailscale du PC → Preferences → "Automatically install updates" ([Tailscale](https://tailscale.com/docs/features/client/update)).
3. Relire les filtres d'adresse et de carte réseau des règles du Bureau à distance :

```powershell
Get-NetFirewallRule -Group "@FirewallAPI.dll,-28752" | Get-NetFirewallAddressFilter | Format-Table RemoteAddress
Get-NetFirewallRule -Group "@FirewallAPI.dll,-28752" | Get-NetFirewallInterfaceFilter | Format-Table InterfaceAlias
```

4. Le matin après la première nuit à Lyon (2026-12-27) : `nc` depuis le Mac, puis les événements de veille de la nuit, attendus sans aucun `42` ni `506` :

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; Id=41,42,107,506,507,6008} -MaxEvents 20
```

5. Proposé : écrire dans la section 4 les réglages de veille changés les 2026-12-24 et 26 pour OpenClassrooms, d'après son journal.
6. Sécurité du Wi-Fi du routeur : mode mixte WPA2/WPA3, si tous les appareils l'acceptent.
7. Relire la touche hôte de VirtualBox (Fichier → Paramètres → Entrée) et la noter dans la section 8.6.

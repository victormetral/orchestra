[English](k12-lab.md) · **Français**

# Runbook — k12-lab (mini PC, Windows 11 Pro)

Ma machine de labo pour Windows et le réseau : un mini PC qui reste allumé, joint depuis le Mac seulement, par Tailscale.
Il fait tourner les labos que le Mac ne peut pas faire tourner (son processeur est ARM, Windows Server demande du x86-64). Ce n'est jamais la production : Orchestra reste sur le VPS. Autres runbooks : [Mac](mac.fr.md) · [VPS](vps.fr.md) · [debian-lab](debian-lab.fr.md).

```mermaid
flowchart LR
    M["Mac<br/>Windows App"] -->|"Bureau à distance, port 3389<br/>dans le tailnet seulement"| T(("Tailscale<br/>tunnel chiffré"))
    T --> K["k12-lab<br/>100.96.99.117"]
    K -->|"Internet aujourd'hui"| P["partage de connexion<br/>du téléphone, provisoire"]
    K -.->|"prévu"| R["routeur 4G<br/>câble Ethernet"]
```

## Conventions

- **Où :** "Mac" désigne mon onglet Terminal ; "PC" veut dire PowerShell **en administrateur** dans la session Bureau à distance. Pour l'ouvrir : `Start-Process wt -Verb RunAs`.
- **Ni écran ni clavier :** depuis le 2026-12-13, tout passe par le Bureau à distance depuis le Mac. Un écran et un clavier ne servent plus que pour le BIOS.
- **Un secret ne s'affiche jamais à l'écran :** la clé de récupération BitLocker part directement dans le presse-papiers (`Set-Clipboard`), puis dans l'app Mots de passe.
- **Chaque changement a sa vérification.** Pas de vérification, pas de changement.

## La machine

Ce qui a été vérifié le 2026-12-13 :

| | k12-lab |
| --- | --- |
| Modèle | GMKtec NucBox K12 |
| Processeur | AMD Ryzen 7 H 255 (`x86-64`) |
| Mémoire | 32 Go DDR5-5600 |
| Disque | Crucial NVMe 1 To (`CT1000E100SSD8`) ; le second emplacement M.2 est libre |
| BIOS | AMI Aptio, `NucBox K12 1.07` (2025-07-24) |
| Système | Windows 11 Pro 24H2 (build 26100), en français |
| TPM | Microsoft Pluton |
| Compte | `victor`, compte local, administrateur |
| Adresse Tailscale | `100.96.99.117` (nom MagicDNS : `k12-lab`) |
| Secours | écran et clavier (BIOS : `Échap`) ; clé de récupération BitLocker dans l'app Mots de passe |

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

- **Aujourd'hui :** le partage de connexion de mon téléphone, une solution provisoire.
- **Écarté :** le Wi-Fi de la résidence. Son portail captif demande de se reconnecter au moins une fois par semaine : le PC sortirait du tailnet. Un portail captif intercepte aussi le HTTPS ("Non sécurisé") : ne jamais y taper de mot de passe.
- **Prévu (décembre 2026) :** un routeur 4G (TP-Link Archer MR600) avec sa propre carte SIM de données, et k12-lab sur un câble Ethernet.

## Suite

Dans cet ordre :

1. Windows Update jusqu'à "Vous êtes à jour", puis noter ici le numéro de build (`cmd /c ver`).
2. Console d'administration de Tailscale → Machines → k12-lab → Disable key expiry, sinon k12-lab quitte le tailnet quand sa clé expire. Puis, dans le menu Tailscale du PC → Preferences → "Automatically install updates" ([Tailscale](https://tailscale.com/docs/features/client/update)).
3. Relire les filtres d'adresse et de carte réseau des règles du Bureau à distance :

```powershell
Get-NetFirewallRule -Group "@FirewallAPI.dll,-28752" | Get-NetFirewallAddressFilter | Format-Table RemoteAddress
Get-NetFirewallRule -Group "@FirewallAPI.dll,-28752" | Get-NetFirewallInterfaceFilter | Format-Table InterfaceAlias
```

4. Routeur 4G et câble Ethernet, puis `nc -vz -G 5 k12-lab 3389` depuis le Mac.
5. Choisir la couche de virtualisation dans un ADR, avant la première machine virtuelle Windows Server.

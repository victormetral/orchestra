[English](0006-k12-lab-virtualization.md) · **Français**

# ADR-0006 — Virtualisation sur k12-lab : VirtualBox, avec la VBS coupée

- **Date :** 2026-12-15 (VirtualBox), 2026-12-16 (VBS coupée), vérifiée le 2026-12-20
- **Statut :** Acceptée

## Contexte

k12-lab est mon mini PC x86-64 sous Windows 11 Pro ([runbook](../runbooks/k12-lab.fr.md)). Il fait tourner les labos Windows que le Mac ne peut pas faire tourner, pour le parcours "Technicien informatique" d'OpenClassrooms et les formations suivantes.
Les labos demandent plusieurs machines virtuelles à la fois sur un même réseau privé : Windows Server, clients Windows 11, déploiement par le réseau (PXE).
Les consignes d'OpenClassrooms pour les projets P2 et P4 supposent VirtualBox : un réseau NAT `192.168.10.0/24` et des machines virtuelles `.ova` à importer.

Le 2026-12-15, Windows faisait tourner la sécurité basée sur la virtualisation (VBS) et l'intégrité de la mémoire (`VirtualizationBasedSecurityStatus = 2`, `SecurityServicesRunning = {2}`). Hyper-V, la plateforme de machine virtuelle et la plateforme d'hyperviseur Windows étaient toutes désactivées.

## Options

| Option | Adaptée au cours | Vitesse sur ce PC | Coût et limites |
|---|---|---|---|
| A. Hyper-V, intégré à Windows 11 Pro | Les `.ova` fournis doivent être convertis ; les étapes réseau diffèrent des consignes | Native | Gratuit ; VirtualBox et VMware passent alors en mode lent |
| B. VMware Workstation Pro | Importe les `.ova` ; les étapes réseau diffèrent des consignes | Rapide | Gratuit pour tous depuis le 2024-11-11 |
| **C. VirtualBox 7.2 + Extension Pack** ✅ | Exactement ce que supposent les consignes et les VM fournies | Lente tant que la VBS tourne (tortue verte), rapide une fois la VBS coupée | Gratuit (GPLv3) ; l'Extension Pack est gratuit pour un usage personnel ou éducatif (licence PUEL) |
| D. Proxmox VE directement sur la machine | Outils différents de ceux du cours | Native | Remplace Windows, ou demande le second emplacement M.2 ; pas de pont par le Wi-Fi |

L'option C posait un second choix : garder la VBS (plus de protection, machines virtuelles lentes) ou la couper (machines virtuelles rapides, moins de protection).

Sources :

- Guide VirtualBox d'OpenClassrooms, section "Résoudre les problèmes de performances" : <https://s3.eu-west-1.amazonaws.com/course.oc-static.com/paths/1051+Technicien+Informatique/Guide+d%E2%80%99utilisation+de+VirtualBox.pdf>
- Oracle, VirtualBox sur un hôte où Hyper-V est actif : <https://docs.oracle.com/en/virtualization/virtualbox/6.0/admin/hyperv-support.html>
- Microsoft, l'intégrité de la mémoire et le sens des valeurs d'état de la VBS : <https://learn.microsoft.com/en-us/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity>
- Microsoft, la protection DMA du noyau : <https://learn.microsoft.com/en-us/windows/security/hardware-security/kernel-dma-protection-for-thunderbolt>
- VMware Workstation gratuit pour tous : <https://blogs.vmware.com/cloud-foundation/2024/11/11/vmware-fusion-and-workstation-are-now-free-for-all-users/>
- Proxmox VE et le Wi-Fi : <https://pve.proxmox.com/wiki/WLAN>

## Décision

Option C : VirtualBox 7.2.24 avec l'Extension Pack de la même version, et un réseau NAT `NatNetwork10` (`192.168.10.0/24`, DHCP de VirtualBox coupé : c'est le Windows Server du labo qui distribue les adresses).

La VBS et l'intégrité de la mémoire sont coupées en suivant la section 1 du guide d'OpenClassrooms, dans son ordre, en testant après chaque étape. Sur cette machine, le cours passe en premier.
La section 1 a suffi : `hypervisorlaunchtype` (section 2 du guide) n'est pas posé, et les fonctions d'hyperviseur de Windows restent désactivées.

```mermaid
flowchart LR
    subgraph before["Avant : 2026-12-15"]
        direction TB
        C1["Ryzen 7 H 255<br/>AMD-V"] --> HV["hyperviseur Hyper-V<br/>lancé pour la VBS"]
        HV --> W1["Windows 11"]
        W1 --> V1["VirtualBox<br/>par Hyper-V : lent"]
    end
    subgraph after["Après : 2026-12-16"]
        direction TB
        C2["Ryzen 7 H 255<br/>AMD-V"] --> W2["Windows 11<br/>sans hyperviseur"]
        W2 --> V2["VirtualBox<br/>AMD-V en direct : rapide"]
        V2 --> N["NatNetwork10<br/>192.168.10.0/24"]
    end
    before ~~~ after
```

Vérifié le 2026-12-20, en lecture seule : VBS `0` et `{0}`, `HypervisorPresent` `False`, `vsmlaunchtype Off`, et le journal de la machine virtuelle affiche `HM: HMR3Init: AMD-V w/ nested paging`.
Les commandes exactes, les vérifications et le retour en arrière sont dans la [section 8 du runbook de k12-lab](../runbooks/k12-lab.fr.md#8-virtualisation--virtualbox).

## Conséquences

- Positif : les machines virtuelles tournent directement sur AMD-V, avec la pagination imbriquée. Le 2026-12-19, le déploiement PXE du projet P2 d'OpenClassrooms (WDS et MDT) a fonctionné dans `NatNetwork10`.
- Négatif : sans VBS ni intégrité de la mémoire, le noyau de Windows est moins protégé contre les pilotes malveillants. Accepté : k12-lab est un labo, jamais la production, il ne garde aucun secret d'Orchestra et n'est joint que par Tailscale.
- Négatif : la section 1 du guide coupe aussi la protection DMA du noyau (`DisableKernelDMAProtection = 1`). Un appareil branché sur le port USB4 pourrait alors lire la mémoire directement, en l'absence de quiconque. Accepté avec une règle : ne jamais brancher d'appareil inconnu sur k12-lab. BitLocker reste actif.
- Docker Desktop, WSL 2 et le bac à sable Windows ne sont pas utilisés sur k12-lab : ils demandent l'hyperviseur de Windows, qui ramènerait le mode lent. Le travail sur les conteneurs d'Orchestra se fait, sur k12-lab, dans une machine virtuelle Linux sous VirtualBox.
- Le retour en arrière est écrit, mais pas testé (runbook, section 8.5).
- Un nouvel ADR si un cours ou Orchestra a un jour besoin d'Hyper-V sur cette machine.

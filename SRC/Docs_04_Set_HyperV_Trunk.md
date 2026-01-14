<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# on fait la même chose avec celui-ci

Voici une version Markdown prête pour GitHub pour ce document Hyper‑V trunk.[^1]

```markdown
# Configuration du trunk VLAN Hyper‑V pour pfSense

Ce document décrit comment activer PowerShell Hyper‑V, identifier la bonne interface de ta VM pfSense et la configurer en trunk VLAN. [file:4]

---

## 1. Activer le module PowerShell Hyper‑V

Si la commande `Get-VMNetworkAdapter` ne fonctionne pas, il faut activer la gestion Hyper‑V dans PowerShell. [file:4]

1. Ouvrir PowerShell en tant qu’administrateur. [file:4]  
2. Exécuter :  
   ```powershell
   Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-Management-PowerShell
```

3. Vérifier que `Online : True` et `RestartNeeded : False` (ou redémarrer si nécessaire). [file:4]

---

## 2. Identifier l’interface LAN de la VM pfSense

L’objectif est de cibler l’interface connectée au vSwitch LAN (interne) pour la passer en trunk. [file:4]

Dans Hyper‑V Manager : [file:4]

- Clic droit sur la VM pfSense → **Settings**.
- Aller dans **Network Adapter** (celui connecté au vSwitch interne, ex. `vSwitch-LAB-LAN`).
- Noter :
    - Le nom de l’adaptateur (ex. `Carte réseau`).
    - L’adresse MAC (ex. `00155D000207`). [file:4]

Dans PowerShell (admin), lister les interfaces : [file:4]

```powershell
Get-VMNetworkAdapter -VMName "VM-pfsense"
```

On doit voir les deux cartes : WAN (vSwitch-LAB-WAN) et LAN (vSwitch-LAB-LAN) avec leurs MAC. [file:4]

---

## 3. Passer l’interface LAN en trunk VLAN

Une fois la bonne MAC identifiée (celle du vSwitch LAN), la carte est configurée en mode trunk. [file:4]

Exemple de commande : [file:4]

```powershell
Get-VMNetworkAdapter -VMName "VM-pfsense" |
  Where-Object MacAddress -eq "00155d000207" |
  Set-VMNetworkAdapterVlan -Trunk -AllowedVlanIdList "10,20,30,40" -NativeVlanId 0
```

Points importants : [file:4]

- `VM-pfsense` : nom de ta VM.
- `00155d000207` : MAC de l’interface LAN (à adapter).
- `AllowedVlanIdList` : liste des VLANs autorisés (ici 10, 20, 30, 40).
- `NativeVlanId 0` : aucun VLAN natif, les paquets non tagués restent en VLAN 0.

---

## 4. Vérifier la configuration du trunk

Après configuration, il est recommandé de valider l’état des interfaces. [file:4]

Lister les cartes : [file:4]

```powershell
Get-VMNetworkAdapter -VMName "VM-pfsense"
```

Exemple de sortie : [file:4]

- `vSwitch-LAB-WAN` : MAC `00155D000206`, statut `Ok`.
- `vSwitch-LAB-LAN` : MAC `00155D000207`, statut `Ok`.

Vérifier le mode VLAN : [file:4]

```powershell
Get-VMNetworkAdapterVlan -VMName "VM-pfsense"
```

Exemple de résultat : [file:4]

```text
VMName     VMNetworkAdapterName Mode     VlanList
------     -------------------- ----     --------
VM-pfsense Carte réseau         Untagged
VM-pfsense Carte réseau         Trunk    0,10,20,30,40
```

Interprétation : [file:4]

- L’interface WAN est en mode **Untagged** (normal).
- L’interface LAN est en mode **Trunk**, avec les VLAN 0,10,20,30,40 autorisés.
- Le trunk est actif et opérationnel, Hyper‑V a correctement appliqué la configuration.

Tu peux maintenant créer et attacher les VLANs correspondants dans pfSense (VLAN 10/20/30/40 sur l’interface LAN). [file:4]

```
<span style="display:none">[^2][^3][^4]</span>

<div align="center">⁂</div>

[^1]: Docs_04_Set_HyperV_Trunk.txt
[^2]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/788f1d0c-3b76-4cd3-b1f2-cd71061ec903/Docs_01_pfsense_HyperV.txt
[^3]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/a576a657-c07a-4a0b-a689-c0fffb7cf5e0/Docs_02_pfsense_HyperV.txt
[^4]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/65bdf4f2-0650-4a47-b8ec-c2c230d6aa97/Docs_03_pfsense_HyperV.txt```


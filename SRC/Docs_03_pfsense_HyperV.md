<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# on fait la même chose avec celui-ci

Voici une version Markdown prête pour GitHub pour ce troisième document.[^1]

```markdown
# Plan d’adressage, Hyper‑V et règles pfSense

Ce document propose un plan d’adressage, une configuration Hyper‑V et un jeu de règles pfSense adaptés à ton lab actuel pfSense + Hyper‑V. [file:3]

---

## 1. Plan d’adressage par VLAN

Le WAN reste inchangé et le LAN est structuré en plusieurs VLANs simples. [file:3]

- **WAN labo (pfSense)**  
  - IP : `192.168.2.141/24`  
  - Gateway : routeur maison. [file:3]

- **VLAN 10 – Infra / AD** (Samba AD DC, DNS, NTP, etc.) [file:3]  
  - Réseau : `192.168.10.0/24`  
  - Gateway (pfSense VLAN10) : `192.168.10.1`  
  - DHCP : `192.168.10.50–192.168.10.199`  
  - Réservations conseillées :  
    - Samba AD DC : `192.168.10.10` (IP fixe ou réservation DHCP hors pool).  

- **VLAN 20 – Serveurs applicatifs** (n8n, docker, backends) [file:3]  
  - Réseau : `192.168.20.0/24`  
  - Gateway : `192.168.20.1`  
  - DHCP : `192.168.20.50–192.168.20.199`  
  - Exemple de réservation :  
    - n8n : `192.168.20.10`.  

- **VLAN 30 – Clients / postes de test** [file:3]  
  - Réseau : `192.168.30.0/24`  
  - Gateway : `192.168.30.1`  
  - DHCP : `192.168.30.50–192.168.30.199`.  

- **VLAN 40 – DMZ / Web** (nginx, services exposés) [file:3]  
  - Réseau : `192.168.40.0/24`  
  - Gateway : `192.168.40.1`  
  - DHCP : `192.168.40.50–192.168.40.199`  
  - nginx : `192.168.40.10`.  

Dans pfSense : [file:3]

- Interfaces → VLANs : créer VLAN 10, 20, 30, 40 sur l’interface LAN (hn1/vtnet1 reliée au vSwitch interne). [file:3]  
- Interfaces → Assignments : ajouter une interface par VLAN (OPT1→VLAN10, OPT2→VLAN20, etc.), les renommer (LAN_INFRA, LAN_SRV, LAN_CLIENTS, DMZ_WEB) et leur assigner l’IP gateway correspondante. [file:3]

---

## 2. DHCP et DNS dans pfSense

Chaque VLAN dispose de son propre scope DHCP et de paramètres DNS adaptés. [file:3]

- Services → DHCP Server : [file:3]  
  - Activer le DHCP sur chaque interface VLAN.  
  - Définir les plages IP comme ci‑dessus, gateway = IP pfSense du VLAN.  
  - DNS servers pour VLAN 10/20/30 :  
    - DNS principal : `192.168.10.10` (Samba AD DC).  
    - Optionnel : pfSense en DNS secondaire.  

- Services → DNS Resolver / Forwarder : [file:3]  
  - Ajouter un forwarding conditionnel pour `tondomaine.local` vers `192.168.10.10`.  
  - Laisser tout le reste partir vers les DNS publics configurés sur le WAN (1.1.1.1, 8.8.8.8, etc.).  

---

## 3. vSwitch et trunk Hyper‑V

Le principe est d’utiliser un seul vSwitch interne en trunk vers pfSense et de taguer chaque VM avec son VLAN. [file:3]

- Hyper‑V Manager : [file:3]  
  - Conserver le vSwitch externe pour le WAN (vers la NIC physique → pfSense WAN, pas de VLAN).  
  - Créer ou conserver un vSwitch interne unique, par exemple `vSwitch-LAB-LAN`.  

- Carte virtuelle pfSense côté LAN : [file:3]  
  - Connectée à `vSwitch-LAB-LAN`.  
  - Passer l’interface en mode **trunk** via PowerShell, par exemple :  
    ```powershell
    Get-VMNetworkAdapter -VMName "pfSense" |
      Where-Object MacAddress -eq "00155DXXXXXX" |
      Set-VMNetworkAdapterVlan -Trunk -AllowedVlanIdList "10,20,30,40" -NativeVlanId 0
    ```
    (adapter le nom de la VM et la MAC à ton environnement). [file:3]

- Pour chaque VM du lab : [file:3]  
  - Carte réseau connectée à `vSwitch-LAB-LAN`.  
  - Dans les paramètres de la VM : Network Adapter → VLAN → cocher “Enable virtual LAN identification” et renseigner l’ID (10 pour Samba, 20 pour n8n, 30 pour clients, 40 pour nginx, etc.).  

---

## 4. Règles firewall pfSense par VLAN

La politique générale est l’isolation inter‑VLAN, avec uniquement les flux nécessaires pour l’AD, l’admin et Internet. [file:3]

Règles de base sur chaque interface VLAN (Firewall → Rules → VLAN_X) : [file:3]

- Règle 1 : autoriser `VLAN_X net → This firewall` pour :  
  - DNS (UDP/TCP 53).  
  - HTTPS (443) si administration de pfSense depuis ce VLAN.  
- Règle 2 : autoriser `VLAN_X net → any` pour Internet (vers WAN).  
  - Tu peux partir large, puis affiner ensuite.  

Exceptions spécifiques : [file:3]

- **VLAN 30 (clients)** :  
  - Autoriser trafic vers `192.168.10.10` (AD DC) sur :  
    - DNS, Kerberos, LDAP, SMB, RPC (TCP/UDP 53, 88, 389, 445, 135, 1024–65535 si besoin de join domain complet).  

- **VLAN 20 (serveurs applicatifs)** :  
  - Autoriser vers AD DC uniquement les ports nécessaires (join domain, DNS).  

- **VLAN 40 (DMZ)** :  
  - Bloquer par défaut tout trafic vers VLAN 10/20/30.  
  - Ajouter seulement les règles indispensables :  
    - DMZ → AD DC sur 53/88 si nécessaire pour DNS/auth.  
    - DMZ → Internet (HTTP/HTTPS) pour les services web.  

---

## 5. Ajustements futurs

Une fois ce socle en place, la structure est facilement extensible. [file:3]

Pistes d’évolution : [file:3]

- Ajouter d’autres VLANs (lab malware, IoT, test VPN, etc.) en réutilisant le même modèle : VLAN + interface + DHCP + règles.  
- Raffiner les règles (limiter certains VLANs à HTTP/HTTPS, ajouter pfBlockerNG, captive portal, etc.).  

Ce design constitue une base propre pour documenter ensuite un guide pas à pas (écran par écran) pour la configuration de pfSense et des VMs Hyper‑V. [file:3]
```

<span style="display:none">[^2][^3]</span>

<div align="center">⁂</div>

[^1]: Docs_03_pfsense_HyperV.txt

[^2]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/788f1d0c-3b76-4cd3-b1f2-cd71061ec903/Docs_01_pfsense_HyperV.txt

[^3]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/a576a657-c07a-4a0b-a689-c0fffb7cf5e0/Docs_02_pfsense_HyperV.txt


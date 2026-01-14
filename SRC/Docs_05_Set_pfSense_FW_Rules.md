<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# on fait la même chose avec celui-ci

Voici une version Markdown prête pour GitHub pour ce document de règles pfSense.[^1]

```markdown
# Règles firewall pfSense pour le VLAN Infra

Ce document décrit la création des règles pfSense pour le VLAN Infra : accès à pfSense, accès Internet, et accès au contrôleur de domaine Samba AD DC. [file:5]

---

## 1. Où ajouter les règles

Les règles se créent dans l’onglet du VLAN concerné. [file:5]

Dans pfSense : [file:5]

- Aller dans **Firewall → Rules → VLAN_Infra**.  
- Chaque VLAN a son propre onglet de règles, ici on travaille uniquement sur **VLAN_Infra**.  

L’ordre des règles est important : pfSense évalue de haut en bas. [file:5]

---

## 2. Règles de base : VLAN Infra → pfSense et Internet

### 2.1 Autoriser DNS et WebGUI vers pfSense

Objectif : permettre aux machines du VLAN Infra d’utiliser le DNS de pfSense et, si souhaité, d’accéder à l’interface Web. [file:5]

**Règle DNS vers pfSense** : [file:5]

- Action : `Pass`  
- Interface : `VLAN_Infra`  
- Address Family : `IPv4` (ou `IPv4+IPv6` si utilisé)  
- Protocol : `TCP/UDP`  
- Source : `VLAN_Infra subnet`  
- Destination : `This Firewall (self)`  
- Destination port : `DNS (53)`  
- Description : `Allow DNS to pfSense`  

**Règle HTTPS (WebGUI) vers pfSense** (optionnelle) : [file:5]

- Action : `Pass`  
- Interface : `VLAN_Infra`  
- Protocol : `TCP`  
- Source : `VLAN_Infra subnet`  
- Destination : `This Firewall (self)`  
- Destination port : `HTTPS (443)`  
- Description : `Allow WebGUI access`  

### 2.2 Autoriser le VLAN Infra vers Internet

Objectif : permettre aux machines du VLAN Infra de sortir sur Internet. [file:5]

**Règle Internet** : [file:5]

- Action : `Pass`  
- Interface : `VLAN_Infra`  
- Protocol : `Any`  
- Source : `VLAN_Infra net`  
- Destination : `any`  
- Description : `Allow Infra to Internet`  

Remarque : le `any` pourra être restreint plus tard à `WAN net` pour être plus strict. [file:5]

---

## 3. Règles VLAN Infra → contrôleur de domaine (AD DC)

Objectif : autoriser le VLAN Infra à joindre le contrôleur de domaine `192.168.10.10` pour les services AD (DNS, Kerberos, LDAP, SMB, RPC). [file:5]

Toutes les règles suivantes se créent dans **Firewall → Rules → VLAN_Infra**, avec les paramètres communs : [file:5]

- Interface : `VLAN_Infra`  
- Source : `VLAN_Infra subnet`  
- Destination : `Single host / alias` → `192.168.10.10`  
- Action : `Pass`  

**Règle 1 — DNS vers le DC (obligatoire)** : [file:5]

- Protocol : `TCP/UDP`  
- Destination port : `53 (DNS)`  
- Description : `Allow DNS to AD DC`  

**Règle 2 — Kerberos** : [file:5]

- Protocol : `TCP/UDP`  
- Destination port : `88`  
- Description : `Allow Kerberos to AD DC`  

**Règle 3 — LDAP / LDAPS** : [file:5]

- Protocol : `TCP/UDP`  
- Destination port : `389`  
- Description : `Allow LDAP to AD DC`  

Si utilisation de **LDAPS** : [file:5]

- Ajouter une règle avec port `636`.  

**Règle 4 — SMB / CIFS (GPO, fichiers)** : [file:5]

- Protocol : `TCP`  
- Destination port : `445`  
- Description : `Allow SMB to AD DC`  

**Règle 5 — RPC Endpoint Mapper** : [file:5]

- Protocol : `TCP/UDP`  
- Destination port : `135`  
- Description : `Allow RPC Endpoint Mapper`  

**Règle 6 — RPC Dynamic Ports** : [file:5]

- Protocol : `TCP`  
- Destination port range : `1024 → 65535`  
- Description : `Allow RPC Dynamic Ports to AD DC`  

Par défaut, Windows utilise cette plage large pour les ports RPC dynamiques, mais elle peut être réduite si le DC est configuré avec des ports RPC statiques. [file:5]

---

## 4. Ordre des règles recommandé

Dans l’onglet **VLAN_Infra**, l’ordre conseillé est : [file:5]

1. DNS → pfSense (This Firewall).  
2. HTTPS → pfSense (optionnel).  
3. DNS → AD DC `192.168.10.10`.  
4. Kerberos → AD DC.  
5. LDAP / LDAPS → AD DC.  
6. SMB → AD DC.  
7. RPC 135 → AD DC.  
8. RPC 1024–65535 → AD DC.  
9. Règle Internet : `VLAN_Infra net → any`.  
10. Règle implicite de blocage (ou règle explicite de blocage vers autres VLAN si tu la crées).  

Ainsi, le VLAN Infra : peut parler à pfSense, joindre le DC pour toutes les fonctions AD, sortir sur Internet, mais reste isolé des autres VLAN sauf règles spécifiques. [file:5]

---

## 5. Simplifier avec des alias

Pour éviter de multiplier les règles, des alias IP et ports peuvent être utilisés. [file:5]

**Alias IP pour le DC** : [file:5]

- Menu : **Firewall → Aliases → IP**  
- Nom : `AD_DC`  
- Valeur : `192.168.10.10`  

**Alias ports pour les services AD** : [file:5]

- Nom : `AD_Ports`  
- Ports : `53,88,389,445,135,1024:65535`  

Ensuite, créer une seule règle dans **VLAN_Infra** : [file:5]

- Action : `Pass`  
- Source : `VLAN_Infra net`  
- Destination : `AD_DC`  
- Destination port : `AD_Ports`  
- Description : `Allow Infra to AD DC (all needed ports)`  

Cela permet de garder une configuration plus propre et plus facile à maintenir. [file:5]
```

<span style="display:none">[^2][^3][^4][^5]</span>

<div align="center">⁂</div>

[^1]: Docs_05_Set_pfSense_FW_Rules.txt

[^2]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/788f1d0c-3b76-4cd3-b1f2-cd71061ec903/Docs_01_pfsense_HyperV.txt

[^3]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/a576a657-c07a-4a0b-a689-c0fffb7cf5e0/Docs_02_pfsense_HyperV.txt

[^4]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/65bdf4f2-0650-4a47-b8ec-c2c230d6aa97/Docs_03_pfsense_HyperV.txt

[^5]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/01dc9194-c9b7-4825-800a-72b89f50b900/Docs_04_Set_HyperV_Trunk.txt


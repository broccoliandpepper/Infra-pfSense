<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# on fait la même chose avec celui-ci

Voici une version Markdown prête pour GitHub pour ce document DMZ / règles / NAT.[^1]

```markdown
# Règles pfSense pour la DMZ et NAT port forwarding

Ce document décrit la mise en place d’une DMZ dans pfSense : règles firewall, alias RFC1918, isolation des VLAN internes et configuration du NAT port forwarding WAN → DMZ. [file:6]

---

## 1. Principe d’une DMZ

Un hôte placé en DMZ doit : [file:6]

- Pouvoir sortir vers Internet (HTTP/HTTPS, éventuellement quelques ports additionnels).  
- Recevoir du trafic entrant uniquement si un service est publié (HTTP, SMTP, SSH, etc.).  
- Contacter pfSense uniquement pour DNS si pfSense est utilisé comme DNS forwarder.  
- Ne jamais pouvoir atteindre directement les VLAN internes (LAN, Infra, Clients, Serveurs, etc.).  

---

## 2. Règles pfSense pour l’interface DMZ (OPT4DMZ)

Les règles DMZ se configurent dans l’onglet de l’interface DMZ. [file:6]

Dans pfSense : [file:6]

- Aller dans **Firewall → Rules → OPT4DMZ**.  
- Ajouter les règles dans l’ordre suivant.  

### 2.1 Règle 1 — DNS vers pfSense (optionnelle)

À utiliser si les serveurs de la DMZ utilisent pfSense comme DNS. [file:6]

- Action : `Pass`  
- Protocol : `TCP/UDP`  
- Interface : `OPT4DMZ`  
- Source : `OPT4DMZ subnet`  
- Destination : `This Firewall (self)`  
- Port : `53 (DNS)`  
- Description : `Allow DNS to pfSense`  

Si les serveurs DMZ utilisent un DNS externe directement, cette règle peut être omise. [file:6]

### 2.2 Règle 2 — DMZ → Internet (HTTP/HTTPS)

Objectif : n’autoriser que le strict nécessaire vers Internet. [file:6]

**HTTP (80)** : [file:6]

- Action : `Pass`  
- Protocol : `TCP`  
- Source : `OPT4DMZ subnet`  
- Destination : `any`  
- Port : `80 (HTTP)`  
- Description : `Allow DMZ HTTP to Internet`  

**HTTPS (443)** : [file:6]

- Action : `Pass`  
- Protocol : `TCP`  
- Source : `OPT4DMZ subnet`  
- Destination : `any`  
- Port : `443 (HTTPS)`  
- Description : `Allow DMZ HTTPS to Internet`  

D’autres ports sortants peuvent être ajoutés au besoin (NTP, SMTP sortant, etc.). [file:6]

### 2.3 Règle 3 — Bloquer l’accès aux réseaux internes (RFC1918)

Objectif : empêcher la DMZ de contacter les VLAN internes. [file:6]

- Action : `Block`  
- Protocol : `Any`  
- Source : `OPT4DMZ subnet`  
- Destination : `RFC1918` (alias, voir section suivante)  
- Description : `Block DMZ to internal networks`  

Cette règle doit être placée sous les règles autorisant DNS/HTTP/HTTPS, mais avant toute autre règle générique. [file:6]

### 2.4 Règle 4 — Trafic entrant depuis Internet

L’accès entrant à la DMZ ne se gère pas par des règles dans l’onglet DMZ, mais par des règles NAT sur l’interface WAN. [file:6]

- Créer un **NAT Port Forward** WAN → DMZ.  
- pfSense crée automatiquement la règle firewall WAN correspondante.  
- Aucune règle supplémentaire n’est nécessaire dans OPT4DMZ pour ce trafic entrant. [file:6]

### 2.5 Règle implicite — Tout le reste est bloqué

Tout trafic non explicitement autorisé est bloqué par la règle par défaut de pfSense. [file:6]

---

## 3. Alias RFC1918 (réseaux privés)

L’alias **RFC1918** regroupe tous les réseaux privés internes pour faciliter les règles de blocage DMZ → LAN. [file:6]

### 3.1 Création de l’alias RFC1918

Dans pfSense : [file:6]

1. Aller dans **Firewall → Aliases → IP**.  
2. Cliquer sur **Add (+)**.  

Champs : [file:6]

- **Name** : `RFC1918`  
- **Description** : `Private IPv4 networks`  

Ajouter les réseaux suivants (un par ligne) : [file:6]

- `10.0.0.0/8`  
- `172.16.0.0/12`  
- `192.168.0.0/16`  

Enregistrer avec **Save**, puis **Apply Changes**. [file:6]

### 3.2 Utilisation de l’alias dans les règles DMZ

Dans **Firewall → Rules → OPT4DMZ**, la règle de blocage devient : [file:6]

- Action : `Block`  
- Source : `OPT4DMZ subnet`  
- Destination : `RFC1918`  
- Description : `Block DMZ to internal networks`  

Cette approche bloque tous les VLAN internes d’un coup, sans multiplier les règles. [file:6]

---

## 4. NAT Port Forward : publier un service de la DMZ

Pour exposer un service DMZ sur Internet (ex. serveur web), on utilise un port forward sur l’interface WAN. [file:6]

### 4.1 Accéder au menu NAT

Dans pfSense : [file:6]

- Aller dans **Firewall → NAT → Port Forward**.  
- Cliquer sur **Add** (flèche vers le haut pour placer la règle en haut).  

### 4.2 Exemple : publier un serveur web HTTP (port 80)

Configuration type : [file:6]

**General** : [file:6]

- Interface : `WAN`  
- Protocol : `TCP`  
- Destination : `WAN address`  
- Destination port range : `HTTP (80)`  

**Redirect target** : [file:6]

- Redirect target IP : IP de la VM DMZ (ex. `192.168.40.10`)  
- Redirect target port : `HTTP (80)`  

**Description** : `NAT HTTP → DMZ Web Server`  

Cocher **Add associated filter rule** pour créer automatiquement la règle firewall WAN. [file:6]

Enregistrer avec **Save** puis **Apply Changes**. [file:6]

### 4.3 Exemple : publier HTTPS (443)

Même principe que pour HTTP : [file:6]

- Destination port range : `HTTPS (443)`  
- Redirect target port : `HTTPS (443)`  

---

## 5. Vérifications et tests

### 5.1 Vérifier la règle firewall WAN

pfSense crée automatiquement une règle dans **Firewall → Rules → WAN** : [file:6]

- Action : `Pass`  
- Protocol : `TCP`  
- Source : `any`  
- Destination : `WAN address`  
- Port : `80` ou `443` selon le NAT configuré.  

Aucune modification n’est nécessaire dans l’onglet DMZ pour ce trafic. [file:6]

### 5.2 Tester l’accessibilité depuis l’extérieur

Depuis un réseau externe (4G, autre connexion) : [file:6]

- Naviguer vers `http://<ton_ip_publique>` ou `https://<ton_ip_publique>`.  
- Ou lancer :  
  ```bash
  curl -I http://<ton_ip_publique>
```

Le trafic doit atteindre le serveur DMZ publié. [file:6]

---

## 6. Diagnostic ICMP / NAT et durcissement

### 6.1 Cas : HTTP/HTTPS OK mais ping KO

Si `apt update` fonctionne mais `ping` vers l’extérieur échoue, le problème vient généralement de l’ICMP : [file:6]

- ICMP peut être bloqué par pfSense (règle manquante).
- Ou filtré en amont (FAI, box).

Pour autoriser ICMP sortant depuis la DMZ : [file:6]

Dans **Firewall → Rules → OPT4DMZ**, ajouter en haut : [file:6]

- Action : `Pass`
- Interface : `OPT4DMZ`
- Protocol : `ICMP` (ou `Any` si souhaité)
- Source : `OPT4DMZ subnet`
- Destination : `any`
- Description : `Allow DMZ ICMP to Internet`

Après activation, un `ping 8.8.8.8` depuis la VM DMZ doit réussir. [file:6]

### 6.2 Vérifier les logs firewall

Pour confirmer le comportement : [file:6]

- Aller dans **Status → System Logs → Firewall**.
- Filtrer sur `Source = 192.168.40.x` (IP DMZ) ou sur `ICMP`.
- Vérifier que les paquets ICMP sont désormais `Pass` et non plus `Block` par la règle par défaut.


### 6.3 Vérifier / ajuster le NAT Outbound

Si le mode NAT est **Hybrid** ou **Manual**, s’assurer d’avoir une règle pour le réseau DMZ. [file:6]

Dans **Firewall → NAT → Outbound** : [file:6]

- Interface : `WAN`
- Source : `Network` → `192.168.40.0/24`
- Destination : `any`
- Translation / target : `Interface address`
- Static Port : décoché (par défaut)
- Description : `NAT for DMZ 192.168.40.0/24 → WAN`

---

## 7. Résumé fonctionnel de la DMZ

Avec cette configuration : [file:6]

- La DMZ peut sortir vers Internet en HTTP/HTTPS (et autres ports explicitement autorisés).
- La DMZ peut utiliser pfSense comme DNS si la règle DNS est active.
- La DMZ est isolée de tous les réseaux privés internes via l’alias `RFC1918`.
- Les services DMZ peuvent être publiés sur Internet via des règles NAT Port Forward sur WAN.
- ICMP, HTTP, HTTPS et NAT sont vérifiés fonctionnels par des tests (`ping`, `curl`).

Cette structure fournit une DMZ propre, sécurisée et facilement maintenable pour héberger des services exposés. [file:6]

```
<span style="display:none">[^2][^3][^4][^5][^6]</span>

<div align="center">⁂</div>

[^1]: Docs_06_Set_pfSense_FW_Rules_DMZ.txt
[^2]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/788f1d0c-3b76-4cd3-b1f2-cd71061ec903/Docs_01_pfsense_HyperV.txt
[^3]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/a576a657-c07a-4a0b-a689-c0fffb7cf5e0/Docs_02_pfsense_HyperV.txt
[^4]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/65bdf4f2-0650-4a47-b8ec-c2c230d6aa97/Docs_03_pfsense_HyperV.txt
[^5]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/01dc9194-c9b7-4825-800a-72b89f50b900/Docs_04_Set_HyperV_Trunk.txt
[^6]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/acce42db-8b4e-4751-b912-0ecd9b251166/Docs_05_Set_pfSense_FW_Rules.txt```


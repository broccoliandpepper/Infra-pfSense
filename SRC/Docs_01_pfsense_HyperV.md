<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Peux-tu me réécrire ce document comme un doc github en me générant un markdown.

Voici une version prête pour un dépôt GitHub, en Markdown épuré et plus neutre.[^1]

```markdown
# Labo pfSense sous Hyper‑V

Ce document décrit la mise en place d’un environnement de laboratoire pfSense sous Hyper‑V avec une topologie double NAT isolée. [file:1]

---

## 1. Architecture réseau

La topologie réseau mise en place est une **double NAT isolée**, adaptée aux tests sans impacter le réseau domestique. [file:1]

```text
Internet
   ↓
Routeur maison (192.168.2.0/24)
   ↓
pfSense WAN (192.168.2.141)
   ↓
pfSense LAN (192.168.10.0/24)
   ↓
VM Linux (192.168.10.102 via DHCP)
```

- Le réseau maison (192.168.2.0/24) reste intact. [file:1]
- Le réseau labo (192.168.10.0/24) est isolé et indépendant. [file:1]
- pfSense joue le rôle de **routeur/firewall** pour le réseau de labo uniquement. [file:1]

---

## 2. Déploiement de pfSense dans Hyper‑V

La VM pfSense est installée dans Hyper‑V avec deux interfaces réseau. [file:1]

- Création d’une VM pfSense avec deux NIC : [file:1]
    - `hn0` = WAN → connecté au vSwitch externe `vSwitch-LAB-WAN` (vers routeur maison). [file:1]
    - `hn1` = LAN → connecté au vSwitch interne `vSwitch-LAB-LAN`. [file:1]
- Installation standard de pfSense sur la VM. [file:1]
- Configuration des interfaces via la console pfSense (assignation WAN / LAN). [file:1]

---

## 3. Configuration LAN et DHCP

Le LAN de pfSense fournit les adresses IP au réseau de labo via DHCP. [file:1]

- Adresse LAN pfSense : `192.168.10.1/24`. [file:1]
- Plage DHCP LAN : `192.168.10.100` → `192.168.10.199`. [file:1]
- Une VM Linux connectée au vSwitch LAN reçoit une IP via DHCP, par exemple `192.168.10.102`. [file:1]

---

## 4. Accès à l’interface web pfSense

L’administration de pfSense se fait via l’interface web exposée sur l’interface LAN. [file:1]

- URL d’accès :

```text
https://192.168.10.1
```

- Authentification via les identifiants par défaut, à modifier après la première connexion. [file:1]

---

## 5. Diagnostic et configuration DNS

Un problème DNS a été rencontré puis corrigé au niveau de pfSense. [file:1]

- Les tests initiaux montraient : [file:1]
    - Ping vers Internet OK (`8.8.8.8`). [file:1]
    - Ping vers pfSense OK. [file:1]
    - Résolution DNS en échec (erreur `SERVFAIL`). [file:1]
- Cause : aucun serveur DNS configuré côté WAN dans pfSense. [file:1]
- Correction : ajout de serveurs DNS publics (par exemple `1.1.1.1` et `8.8.8.8`), ce qui rétablit la résolution DNS. [file:1]

---

## 6. Isolation du laboratoire

L’objectif est de ne pas impacter le réseau domestique tout en disposant d’un environnement de test complet. [file:1]

- Le réseau labo est totalement autonome derrière pfSense. [file:1]
- Aucun changement n’est nécessaire sur le routeur de la maison. [file:1]
- La configuration actuelle respecte l’isolation souhaitée. [file:1]

---

## 7. État actuel du labo

L’environnement de laboratoire pfSense est opérationnel et prêt pour des scénarios avancés. [file:1]

- Architecture double NAT propre et isolée. [file:1]
- LAN dédié : `192.168.10.0/24`. [file:1]
- Accès web pfSense fonctionnel. [file:1]
- Service DHCP LAN opérationnel. [file:1]
- Configuration DNS corrigée et stable. [file:1]
- VM Linux capable de communiquer via pfSense et d’accéder à Internet. [file:1]

---

## 8. Pistes d’évolution

Cet environnement sert de base pour des expérimentations réseau plus avancées. [file:1]

Exemples possibles : [file:1]

- Mise en place de VLANs. [file:1]
- Création d’une DMZ. [file:1]
- Utilisation de pfBlockerNG. [file:1]
- Mise en place de VPN (ex. WireGuard). [file:1]
- Tests de firewalling, IDS/IPS et NAT avancé. [file:1]

```

Si tu veux, le prochain step peut être un fichier séparé `LABS.md` avec des scénarios pratiques (VLAN, DMZ, WireGuard, etc.).[^1]


<div align="center">⁂</div>

[^1]: Docs_01_pfsense_HyperV.txt```


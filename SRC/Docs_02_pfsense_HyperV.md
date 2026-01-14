<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# on fais la même chose avec celui-ci

Voici une version Markdown prête pour GitHub sur la base de ce second document.[^1]

```markdown
# Design réseau pfSense + Hyper‑V (VLAN, DMZ, AD)

Ce document décrit une architecture cible pour structurer ton labo pfSense sous Hyper‑V autour de VLANs, d’une DMZ et d’un Samba AD DC. [file:2]

---

## 1. Objectifs et principes

L’objectif est d’exploiter ton double NAT existant en structurant le LAN pfSense en segments logiques pour les rôles serveurs et clients. [file:2]

Principes généraux : [file:2]

- Conserver le WAN pfSense sur le réseau maison `192.168.2.0/24`. [file:2]  
- Garder un LAN labo en `192.168.10.0/24` (ou équivalent), en évitant `192.168.0.0/24` et `192.168.1.0/24` pour faciliter les futurs VPN. [file:2]  
- Utiliser des VLANs sur le LAN Hyper‑V au lieu de multiplier les vSwitch internes. [file:2]

---

## 2. Architecture réseau cible

Le LAN Hyper‑V devient un lien **trunk** transportant plusieurs VLANs jusqu’à pfSense. [file:2]

- Interface pfSense LAN : connectée à un vSwitch Hyper‑V configuré en trunk VLAN. [file:2]  
- Chaque VM reçoit un VLAN ID selon son rôle (infra, serveur, client, DMZ, etc.). [file:2]

Cette approche centralise le routage et le filtrage dans pfSense tout en gardant une bonne séparation logique entre les différents types de machines. [file:2]

---

## 3. Segmentation par VLAN

Une première segmentation simple peut être mise en place, puis étendue ensuite. [file:2]

Exemple de plan VLAN dans pfSense : [file:2]

- VLAN 10 : **Infra**  
  - Rôle : Samba AD DC, DNS, services de base. [file:2]  
- VLAN 20 : **Serveurs applicatifs**  
  - Rôle : n8n, nginx, autres services applicatifs. [file:2]  
- VLAN 30 : **Clients / tests**  
  - Rôle : postes de travail, VMs de test utilisateur. [file:2]

Sur Hyper‑V : [file:2]

- La carte réseau virtuelle de pfSense côté LAN est configurée en trunk. [file:2]  
- Chaque VM se voit attribuer un VLAN ID en fonction de son rôle (10, 20, 30, etc.). [file:2]

---

## 4. Mise en place d’une DMZ

Les services potentiellement exposés (comme nginx) doivent être isolés dans une zone de type DMZ. [file:2]

- Création d’un VLAN DMZ, par exemple **VLAN 40**. [file:2]  
  - Héberge le serveur web nginx et tout service susceptible d’être accessible depuis l’extérieur. [file:2]  
- Même en labo sans redirections de ports WAN, cette séparation améliore la sécurité et la lisibilité du design. [file:2]

Règles pfSense recommandées pour la DMZ : [file:2]

- Trafic DMZ → LAN bloqué par défaut. [file:2]  
- Autoriser uniquement le strict nécessaire (ex. HTTP/HTTPS vers une API interne ou un service précis). [file:2]

---

## 5. Intégration du Samba AD DC

Pour un Samba AD DC fonctionnel, le **DNS de domaine** doit être au centre de la résolution interne. [file:2]

- Placer le Samba AD DC dans le VLAN **Infra (VLAN 10)**. [file:2]  
- Configurer le Samba AD DC comme DNS principal pour : [file:2]  
  - Les clients Windows du domaine. [file:2]  
  - Éventuellement les clients Linux intégrés au domaine. [file:2]

Côté pfSense : [file:2]

- Configurer le resolver/forwarder pour : [file:2]  
  - Forwarder les requêtes pour `tondomaine.local` vers le Samba AD DC. [file:2]  
  - Envoyer toutes les autres requêtes DNS vers les DNS publics définis sur le WAN. [file:2]

---

## 6. Règles firewall et services pfSense

Une fois les VLANs en place, la sécurité repose principalement sur les règles inter‑VLAN et quelques services pfSense. [file:2]

Politique de base : [file:2]

- Bloquer tout le trafic inter‑VLAN par défaut. [file:2]  
- Ouvrir uniquement ce qui est nécessaire : [file:2]  
  - VLAN Clients → AD DC : LDAP, Kerberos, DNS, authentification. [file:2]  
  - VLAN Serveurs → AD DC : uniquement si besoin (join domain, DNS). [file:2]  
  - DMZ → autres VLANs : réduire au minimum indispensable (ex. accès ciblé à une base ou une API). [file:2]

pfSense reste le routeur principal (NAT + firewall) pour tout le labo. [file:2]

- Des services comme pfBlockerNG ou des VPN (site‑to‑site, remote access) pourront être ajoutés ultérieurement sans casser cette structure. [file:2]

---

## 7. Étapes possibles pour la suite

Sur cette base, les prochaines étapes possibles sont : [file:2]

- Définir un plan d’adressage complet : plage IP détaillée par VLAN, réservations DHCP, IP fixes pour les services critiques. [file:2]  
- Documenter la configuration Hyper‑V : vSwitch, trunk VLAN, configuration VLAN par VM. [file:2]  
- Documenter les règles pfSense : règles par interface VLAN, objets alias, groupes d’adresses, etc. [file:2]
```

Si tu veux, on peut enchaîner avec un troisième fichier type `NETWORK_DESIGN.md` qui regroupe plan d’adressage + schéma logique des VLANs.[^1]
<span style="display:none">[^2]</span>

<div align="center">⁂</div>

[^1]: Docs_02_pfsense_HyperV.txt

[^2]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/788f1d0c-3b76-4cd3-b1f2-cd71061ec903/Docs_01_pfsense_HyperV.txt


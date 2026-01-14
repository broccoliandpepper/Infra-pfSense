<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# on fait la même chose avec celui-ci

Voici une version Markdown prête pour GitHub pour ce document sur DMZ, NAT et Traefik.[^1]

```markdown
# DMZ pfSense : NAT WAN → DMZ et choix Traefik

Ce document décrit la mise en place d’un port forwarding WAN → DMZ pour un serveur web, la nécessité d’une IP fixe en DMZ, puis l’architecture recommandée autour de Traefik comme reverse proxy. [file:7]

---

## 1. IP DHCP en DMZ pour un serveur exposé

Pour un serveur DMZ publié sur Internet, une IP dynamique est problématique. [file:7]

Raisons : [file:7]

- Le port forwarding NAT pointe vers **une IP précise**.  
- Si la VM DMZ change d’IP (DHCP), la règle NAT devient invalide.  
- Un serveur web exposé doit toujours avoir une IP stable.  

### Solution recommandée : réservation DHCP statique

Dans pfSense → **Services → DHCP Server → OPT4DMZ** : [file:7]

- Repérer le serveur DMZ dans **DHCP Leases**.  
- Cliquer sur **Add static mapping**.  
- Assigner une IP fixe, par exemple `192.168.40.50` (si déjà utilisée, la conserver).  

Une IP fixe via mapping DHCP côté pfSense reste propre et fiable pour un lab. [file:7]

---

## 2. Préparer le port forwarding WAN → DMZ

Même si aucun service (NGINX/Traefik) n’est encore installé, la règle NAT peut déjà être créée. [file:7]

### Exemple : futur serveur web HTTP (port 80)

Dans pfSense : **Firewall → NAT → Port Forward → Add**. [file:7]

**General** : [file:7]

- Interface : `WAN`  
- Protocol : `TCP`  
- Destination : `WAN address`  
- Destination port range : `HTTP (80)`  

**Redirect target** : [file:7]

- Redirect target IP : `192.168.40.50` (serveur DMZ)  
- Redirect target port : `HTTP (80)`  

**Options** : [file:7]

- NAT reflection : désactivé (par défaut).  
- Filter rule association : `Add associated filter rule`.  
- Description : `NAT HTTP → DMZ Web Server`.  

Enregistrer avec **Save**, puis **Apply Changes**. [file:7]

### HTTPS (443)

Même principe à appliquer plus tard : [file:7]

- Destination port : `HTTPS (443)`  
- Redirect target port : `HTTPS (443)`  

---

## 3. Comportement automatique de pfSense

Lors de la création du NAT : [file:7]

- pfSense ajoute automatiquement une **règle firewall WAN** autorisant le trafic entrant sur le port configuré (80/443) vers la VM DMZ.  
- Aucune règle spécifique n’est à ajouter dans l’onglet DMZ pour ce trafic entrant.  

Cette séparation (NAT sur WAN, filtrage DMZ minimal) reste propre et sécurisée. [file:7]

---

## 4. Test du port forwarding (une fois le service installé)

Une fois NGINX ou Traefik déployé sur le serveur DMZ : [file:7]

- Depuis un réseau externe (4G, autre connexion) :  
  - Accéder à `http://<ton_ip_publique>`.  

Le site statique ou la page d’accueil du reverse proxy doit alors s’afficher. [file:7]

### Résumé d’état

| Élément             | Statut                                    |
|---------------------|-------------------------------------------|
| IP DHCP dans DMZ    | ❌ À corriger (passer en statique)        |
| NAT WAN → DMZ       | ✔️ Peut être créé dès maintenant         |
| Règles DMZ          | ✔️ Déjà en place                         |
| NGINX / Traefik     | À installer/configurer ensuite           |
| Test externe        | À faire après mise en place du service   |

[file:7]

---

## 5. Pourquoi envisager Traefik en DMZ

Traefik est particulièrement adapté à une DMZ moderne et évolutive. [file:7]

Bénéfices : [file:7]

- Gestion **automatique** des certificats Let’s Encrypt.  
- Routage dynamique de multiples services via un **seul point d’entrée WAN**.  
- Dashboard intégré pour visualiser routes, certificats, erreurs.  
- Configuration déclarative (fichiers YAML / labels).  
- Ajout de nouveaux services sans modifier les règles NAT.  

Traefik peut coexister avec NGINX, utilisé comme backend ou serveur web derrière le reverse proxy. [file:7]

---

## 6. Architecture proposée avec Traefik

Schéma logique : [file:7]

```text
Internet → WAN → pfSense NAT → Traefik (DMZ) → Services internes DMZ
```

Exemple de répartition en DMZ : [file:7]

- `192.168.40.50` → Traefik (reverse proxy, point d’entrée 80/443).
- `192.168.40.51` → NGINX (site statique).
- `192.168.40.52` → autre service (API, monitoring, etc.).

Il n’y a qu’un seul NAT WAN → DMZ (ports 80/443) vers Traefik, qui se charge ensuite de router vers les différents services DMZ. [file:7]

---

## 7. Étapes pratiques autour de Traefik

### 7.1 Fixer l’IP du serveur DMZ Traefik

Traefik doit être joignable sur une IP fixe, par exemple : [file:7]

```text
192.168.40.50
```

Recommandation : mapping DHCP statique dans pfSense. [file:7]

### 7.2 NAT WAN → DMZ vers Traefik

Dans pfSense : [file:7]

- NAT port 80 → `192.168.40.50:80`.
- NAT port 443 → `192.168.40.50:443`.

La logique est identique au NAT décrit plus haut, mais ciblant l’IP de Traefik. [file:7]

### 7.3 Installer Traefik sur Ubuntu DMZ

Deux options : [file:7]

- **Docker** (recommandé, isolé et flexible).
- Binaire natif (plus simple mais moins modulaire).

Docker permet de gérer facilement Traefik, son dashboard et ses mises à jour. [file:7]

### 7.4 Déployer un premier service derrière Traefik

Une fois Traefik en place : [file:7]

- Déployer un NGINX simple pour héberger un site statique.
- Ajouter d’autres conteneurs ou services applicatifs.
- Laisser Traefik gérer le routage et, si souhaité, Let’s Encrypt.

---

## 8. Choix de déploiement proposés

Trois approches possibles pour la suite : [file:7]

- **Option A** — Traefik + Docker (recommandé) :
    - Fichier `docker-compose.yml`.
    - Dashboard Traefik.
    - Let’s Encrypt.
    - Routage vers un service de test.
- **Option B** — Traefik sans Docker (binaire) :
    - Déploiement plus direct, config via fichiers.
- **Option C** — NGINX d’abord, Traefik ensuite :
    - Mise en place d’un site statique simple.
    - Ajout de Traefik en frontal pour gérer certificats et multi‑services.

Cette base te permet de faire évoluer la DMZ vers un reverse proxy complet et un ensemble de services exposés de manière contrôlée. [file:7]

```
<span style="display:none">[^2][^3][^4][^5][^6][^7]</span>

<div align="center">⁂</div>

[^1]: Docs_07_Set_pfSense_FW_Rules_DMZ.txt
[^2]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/788f1d0c-3b76-4cd3-b1f2-cd71061ec903/Docs_01_pfsense_HyperV.txt
[^3]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/a576a657-c07a-4a0b-a689-c0fffb7cf5e0/Docs_02_pfsense_HyperV.txt
[^4]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/65bdf4f2-0650-4a47-b8ec-c2c230d6aa97/Docs_03_pfsense_HyperV.txt
[^5]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/01dc9194-c9b7-4825-800a-72b89f50b900/Docs_04_Set_HyperV_Trunk.txt
[^6]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/acce42db-8b4e-4751-b912-0ecd9b251166/Docs_05_Set_pfSense_FW_Rules.txt
[^7]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/ad997a97-cde5-4ef7-9702-227a687193f0/Docs_06_Set_pfSense_FW_Rules_DMZ.txt```


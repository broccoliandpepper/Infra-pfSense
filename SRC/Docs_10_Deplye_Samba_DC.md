<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# on fait la même chose avec celui-ci

Voici une version Markdown prête pour GitHub pour ce gros document de déploiement Samba AD DC.[^1]

```markdown
# Déploiement d’un Samba 4 AD DC dans le homelab

Ce document décrit la mise en place complète d’un contrôleur de domaine Samba 4 (AD DC) dans un homelab segmenté en VLAN, avec un DNS interne et une DMZ isolée. [file:10]

---

## 1. Prérequis d’architecture

### 1.1 Domaine interne

- Nom de domaine AD : `homelab.local`.  
- Domaine purement interne, aucun registrar public requis.  
- Utilisation du **DNS interne Samba** recommandée. [file:10]  

Remarque : `.local` est déconseillé à cause de mDNS, mais reste fonctionnel. Des alternatives modernes possibles sont `ad.homelab` ou `homelab.lan`. [file:10]

### 1.2 Segmentation VLAN

D’après le design réseau : [file:10]

| VLAN    | Rôle     | Accès AD |
|---------|----------|----------|
| VLAN 10 | Infra    | ✅       |
| VLAN 20 | Serveurs | ✅       |
| VLAN 30 | Clients  | ✅       |
| VLAN 40 | DMZ      | ❌ hors domaine |

Les VLAN 10/20/30 peuvent joindre l’AD, la DMZ doit rester hors domaine. [file:10]

---

## 2. Choix et propriétés du serveur AD

### 2.1 Paramètres du DC

- VM Samba AD DC sous **Ubuntu Server 25.10**.  
- IP statique : `192.168.15.10`.  
- VLAN : **Infra**.  
- Nom machine : `dc1`.  
- FQDN : `dc1.homelab.local`. [file:10]

Contraintes : un contrôleur de domaine ne doit pas être derrière un NAT, ne doit pas utiliser un DNS externe comme primaire, et ne doit pas être multihomed (une seule interface, un seul VLAN). [file:10]

---

## 3. Préparation réseau du serveur Ubuntu

### 3.1 Configuration netplan (exemple)

Fichier YAML type : [file:10]

```yaml
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: no
      addresses:
        - 192.168.15.10/24
      routes:
        - to: default
          via: 192.168.15.1
      nameservers:
        addresses:
          - 127.0.0.1
```

Appliquer : [file:10]

```bash
sudo netplan apply
```

En cas d’erreur de config (plus d’IP), vérifier l’interface avec `ip a`, corriger le YAML (`/etc/netplan/*.yaml`), tester avec `sudo netplan --debug apply`, et éventuellement attribuer temporairement une IP avec `ip addr add` et `ip route add`. [file:10]

### 3.2 Hostname et /etc/hosts

Définir le hostname : [file:10]

```bash
sudo hostnamectl set-hostname dc1
```

Fichier `/etc/hosts` : [file:10]

```text
127.0.0.1 localhost
192.168.15.10 dc1.homelab.local dc1
```


---

## 4. Installation et provision Samba 4 AD DC

### 4.1 Paquets requis

```bash
sudo apt update
sudo apt install samba krb5-user winbind dnsutils -y
```

Lors de l’installation Kerberos : domaine `HOMELAB.LOCAL`, serveur KDC `dc1.homelab.local`. [file:10]

### 4.2 Désactiver Samba classique

```bash
sudo systemctl stop smbd nmbd winbind
sudo systemctl disable smbd nmbd winbind
```

[file:10]

### 4.3 Provision du domaine

```bash
sudo samba-tool domain provision
```

Réponses recommandées : [file:10]

```text
Realm: HOMELAB.LOCAL
Domain: HOMELAB
Server Role: dc
DNS backend: SAMBA_INTERNAL
DNS forwarder: 1.1.1.1
```


### 4.4 Activer le service AD DC

```bash
sudo systemctl unmask samba-ad-dc
sudo systemctl enable samba-ad-dc
sudo systemctl start samba-ad-dc
```

Vérification du niveau de domaine : [file:10]

```bash
samba-tool domain level show
```


---

## 5. DNS : point central de l’infra

### 5.1 Principe

Toutes les machines membres du domaine doivent utiliser **exclusivement** le DNS Samba (dc1). [file:10]

### 5.2 Configuration DHCP dans pfSense

Dans **Services → DHCP Server** pour les VLAN 10/20/30 : [file:10]

- DNS Server : `192.168.15.10`.
- Domain name : `homelab.local`.

Ne pas configurer pfSense lui‑même comme DNS pour les clients du domaine. [file:10]

### 5.3 VLAN DMZ

- Utiliser des DNS externes (1.1.1.1 / 8.8.8.8).
- Aucune autorisation LDAP/Kerberos vers l’AD depuis la DMZ. [file:10]

---

## 6. Libérer le port 53 pour le DNS Samba

### 6.1 Problème courant : systemd-resolved occupe le port 53

Sur dc1, vérifier qui écoute : [file:10]

```bash
sudo ss -tulpn | grep :53
# ou
sudo lsof -i:53
```

Si `systemd-resolve` utilise 127.0.0.53/54:53, Samba ne peut pas lier 0.0.0.0:53. [file:10]

### 6.2 Désactiver le stub DNS de systemd-resolved

Éditer `/etc/systemd/resolved.conf` : [file:10]

```text
[Resolve]
DNSStubListener=no
```

Mettre à jour le lien `resolv.conf` : [file:10]

```bash
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
```

Redémarrer les services : [file:10]

```bash
sudo systemctl restart systemd-resolved
sudo systemctl restart samba-ad-dc
```

Vérifier que seul Samba écoute sur 53 : [file:10]

```bash
sudo ss -tulpn | grep :53
```

Résultat attendu : uniquement `dns[master]` (Samba) sur `0.0.0.0:53` et `[::]:53`. [file:10]

### 6.3 Tester la résolution DNS AD

```bash
dig @127.0.0.1 dc1.homelab.local
dig @127.0.0.1 _ldap._tcp.dc._msdcs.homelab.local SRV
```

Les réponses doivent contenir l’IP `192.168.15.10` et les enregistrements SRV du domaine. [file:10]

---

## 7. Règles pfSense minimales pour l’AD

### 7.1 VLAN 10/20/30 → DC (autorisations)

Créer des règles permettant aux VLAN 10/20/30 de joindre le DC sur les ports suivants : [file:10]

```text
53     TCP/UDP  DNS
88     TCP/UDP  Kerberos
135    TCP      RPC
389    TCP/UDP  LDAP
445    TCP      SMB
464    TCP/UDP  Kerberos password
3268   TCP      Global Catalog
```

Un alias IP `AD_DC` peut être créé avec `192.168.15.10` pour simplifier les règles. [file:10]

### 7.2 DMZ → AD (blocage)

Bloquer tout trafic DMZ → AD, en particulier sur les ports LDAP/Kerberos/SMB. [file:10]

---

## 8. Jointure des machines au domaine

### 8.1 Clients Linux (Ubuntu)

```bash
sudo apt install realmd sssd sssd-tools adcli -y
sudo realm join homelab.local -U Administrator
```

[file:10]

### 8.2 Clients Windows

- DNS du poste : `192.168.15.10`.
- Domaine : `HOMELAB`.
- Compte utilisé : `Administrator` (ou un compte admin dédié). [file:10]

---

## 9. Bonnes pratiques AD pour le homelab

Recommandations : [file:10]

- Créer des OU : `Servers`, `Clients`, `Users`, `Admins`.
- Créer un compte admin secondaire et éviter d’utiliser `Administrator` au quotidien.
- Mettre en place une sauvegarde régulière du domaine :

```bash
sudo samba-tool domain backup online --targetdir=/backup
```

[file:10]

L’architecture proposée isole correctement la DMZ, place l’AD dans le VLAN Infra, centralise le DNS et n’expose pas le contrôleur de domaine vers le WAN, ce qui est cohérent avec des pratiques de production. [file:10]

```
<span style="display:none">[^10][^2][^3][^4][^5][^6][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: Docs_10_Deplye_Samba_DC.txt
[^2]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/788f1d0c-3b76-4cd3-b1f2-cd71061ec903/Docs_01_pfsense_HyperV.txt
[^3]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/a576a657-c07a-4a0b-a689-c0fffb7cf5e0/Docs_02_pfsense_HyperV.txt
[^4]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/65bdf4f2-0650-4a47-b8ec-c2c230d6aa97/Docs_03_pfsense_HyperV.txt
[^5]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/01dc9194-c9b7-4825-800a-72b89f50b900/Docs_04_Set_HyperV_Trunk.txt
[^6]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/acce42db-8b4e-4751-b912-0ecd9b251166/Docs_05_Set_pfSense_FW_Rules.txt
[^7]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/ad997a97-cde5-4ef7-9702-227a687193f0/Docs_06_Set_pfSense_FW_Rules_DMZ.txt
[^8]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/8f93caee-2b68-414c-8c3f-2573597ac0cf/Docs_07_Set_pfSense_FW_Rules_DMZ.txt
[^9]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/3cacd49b-ebdc-4667-b869-2e6fcaf1efd3/Docs_08_Set_Nginx_WebServer.txt
[^10]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/01b362f8-c648-4410-b079-64f688cb7773/Docs_09_Rename_dc_Server.txt```


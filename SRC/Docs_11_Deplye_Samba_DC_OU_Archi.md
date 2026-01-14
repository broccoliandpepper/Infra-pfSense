<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# on fait la même chose avec celui-ci

Voici une version Markdown prête pour GitHub pour ce document sur l’arborescence d’OU et les services Samba AD DC.[^1]

```markdown
# Architecture d’OU et services Samba AD DC (homelab.local)

Ce document propose une arborescence d’OU adaptée à une PME pour le domaine `homelab.local`, avec les commandes `samba-tool` associées, ainsi qu’un rappel des services fournis par un contrôleur de domaine Samba 4. [file:11]

---

## 1. Principes d’architecture d’OU

Objectifs de l’arborescence : [file:11]

- Séparer clairement **utilisateurs**, **machines**, **groupes**, **serveurs** et **comptes de service**.  
- Garder une profondeur limitée, avec des noms courts et stables.  
- Faciliter l’application de GPO et la délégation d’administration.  

Les exemples ci‑dessous sont pour le domaine `DC=homelab,DC=local`. [file:11]

---

## 2. OU de premier niveau (PME homelab.local)

Sous `DC=homelab,DC=local`, créer les OU racine suivantes : [file:11]

- `OU=Users`  
- `OU=Groups`  
- `OU=Computers`  
- `OU=Servers`  
- `OU=ServiceAccounts`  
- `OU=Admins`  

Commandes `samba-tool` : [file:11]

```bash
sudo samba-tool ou create "OU=Users,DC=homelab,DC=local"
sudo samba-tool ou create "OU=Groups,DC=homelab,DC=local"
sudo samba-tool ou create "OU=Computers,DC=homelab,DC=local"
sudo samba-tool ou create "OU=Servers,DC=homelab,DC=local"
sudo samba-tool ou create "OU=ServiceAccounts,DC=homelab,DC=local"
sudo samba-tool ou create "OU=Admins,DC=homelab,DC=local"
```


---

## 3. OU par département (utilisateurs)

Dans `OU=Users`, créer des OU par service typique de PME : [file:11]

- `OU=Management,OU=Users,DC=homelab,DC=local`
- `OU=IT,OU=Users,DC=homelab,DC=local`
- `OU=Sales,OU=Users,DC=homelab,DC=local`
- `OU=HR,OU=Users,DC=homelab,DC=local`
- `OU=Finance,OU=Users,DC=homelab,DC=local`
- `OU=Operations,OU=Users,DC=homelab,DC=local`

Commandes : [file:11]

```bash
sudo samba-tool ou create "OU=Management,OU=Users,DC=homelab,DC=local"
sudo samba-tool ou create "OU=IT,OU=Users,DC=homelab,DC=local"
sudo samba-tool ou create "OU=Sales,OU=Users,DC=homelab,DC=local"
sudo samba-tool ou create "OU=HR,OU=Users,DC=homelab,DC=local"
sudo samba-tool ou create "OU=Finance,OU=Users,DC=homelab,DC=local"
sudo samba-tool ou create "OU=Operations,OU=Users,DC=homelab,DC=local"
```

Cette structure permet d’appliquer des GPO différentes selon les départements. [file:11]

---

## 4. OU pour postes, serveurs, groupes et comptes de service

### 4.1 Postes clients et serveurs

OU sous `Computers` et `Servers` : [file:11]

- `OU=Workstations,OU=Computers,DC=homelab,DC=local`
- `OU=Laptops,OU=Computers,DC=homelab,DC=local`
- `OU=Production,OU=Servers,DC=homelab,DC=local`
- `OU=Test,OU=Servers,DC=homelab,DC=local`

Commandes : [file:11]

```bash
sudo samba-tool ou create "OU=Workstations,OU=Computers,DC=homelab,DC=local"
sudo samba-tool ou create "OU=Laptops,OU=Computers,DC=homelab,DC=local"
sudo samba-tool ou create "OU=Production,OU=Servers,DC=homelab,DC=local"
sudo samba-tool ou create "OU=Test,OU=Servers,DC=homelab,DC=local"
```


### 4.2 Groupes et comptes spéciaux

OU sous `Groups`, `ServiceAccounts` et `Admins` : [file:11]

- Groupes :
    - `OU=SecurityGroups,OU=Groups,DC=homelab,DC=local`
    - `OU=DistributionGroups,OU=Groups,DC=homelab,DC=local`
- Comptes de service :
    - `OU=Apps,OU=ServiceAccounts,DC=homelab,DC=local`
    - `OU=Infra,OU=ServiceAccounts,DC=homelab,DC=local`
- Comptes d’administration :
    - `OU=DomainAdmins,OU=Admins,DC=homelab,DC=local`
    - `OU=Helpdesk,OU=Admins,DC=homelab,DC=local`

Commandes : [file:11]

```bash
sudo samba-tool ou create "OU=SecurityGroups,OU=Groups,DC=homelab,DC=local"
sudo samba-tool ou create "OU=DistributionGroups,OU=Groups,DC=homelab,DC=local"

sudo samba-tool ou create "OU=Apps,OU=ServiceAccounts,DC=homelab,DC=local"
sudo samba-tool ou create "OU=Infra,OU=ServiceAccounts,DC=homelab,DC=local"

sudo samba-tool ou create "OU=DomainAdmins,OU=Admins,DC=homelab,DC=local"
sudo samba-tool ou create "OU=Helpdesk,OU=Admins,DC=homelab,DC=local"
```

Cette organisation isole les comptes sensibles pour appliquer des politiques de sécurité spécifiques. [file:11]

---

## 5. Arborescence récapitulative (texte)

Vue globale proposée : [file:11]

```text
DC=homelab,DC=local

  OU=Users
    OU=Management
    OU=IT
    OU=Sales
    OU=HR
    OU=Finance
    OU=Operations

  OU=Computers
    OU=Workstations
    OU=Laptops

  OU=Servers
    OU=Production
    OU=Test

  OU=Groups
    OU=SecurityGroups
    OU=DistributionGroups

  OU=ServiceAccounts
    OU=Apps
    OU=Infra

  OU=Admins
    OU=DomainAdmins
    OU=Helpdesk
```

Cette structure reste lisible tout en couvrant les besoins classiques d’une PME. [file:11]

---

## 6. Gestion des OU avec Samba et OpenLDAP (rappel)

### 6.1 Samba AD DC

Les OU peuvent être gérées : [file:11]

- En CLI via `samba-tool ou create "OU=...,DC=homelab,DC=local"`.
- Ou via les outils RSAT « Utilisateurs et ordinateurs Active Directory » depuis un Windows joint au domaine.

Les utilisateurs ou machines peuvent être déplacés avec `samba-tool user move` ou depuis RSAT. [file:11]

### 6.2 OpenLDAP (cas général)

Dans un LDAP classique, les OU sont des entrées `organizationalUnit`. [file:11]

Exemple LDIF : [file:11]

```text
dn: ou=Users,dc=example,dc=com
objectClass: top
objectClass: organizationalUnit
ou: Users
```

Import via : [file:11]

```bash
ldapadd -x -D "cn=admin,dc=example,dc=com" -W -f create_ou.ldif
```


---

## 7. Services actifs par défaut sur un Samba 4 AD DC

### 7.1 Service système principal

Sur un contrôleur de domaine Samba 4 moderne, le service principal est : [file:11]

- `samba-ad-dc.service` : unité systemd qui lance le binaire `samba` en mode contrôleur de domaine AD.

Les services historiques `smbd`, `nmbd` et `winbindd` sont généralement désactivés/masqués sur un DC, car leurs fonctions sont intégrées à `samba-ad-dc`. [file:11]

Exemple de sortie : [file:11]

```bash
sudo systemctl --type=service | grep samba
samba-ad-dc.service loaded active running Samba AD Daemon
```


### 7.2 Rôles AD internes fournis par samba-ad-dc

Le processus `samba` regroupe plusieurs services AD : [file:11]

- LDAP AD (ports 389/636) pour l’annuaire.
- Kerberos KDC (ports 88/464) pour l’authentification.
- DNS AD (port 53) interne ou via backend BIND_DLZ pour la zone du domaine.
- Netlogon / SYSVOL (via SMB sur 445) pour scripts de logon et GPO.
- RPC/Netlogon/LSA/SAMR (ports 135, 139, 445, etc.) pour gestion comptes, groupes, jonctions de machines et GPO.

Ces composants tournent comme sous‑processus dans `samba`, ce qui explique qu’un seul service systemd apparaisse. [file:11]

### 7.3 Vérifier les services exposés

Les ports exposés peuvent être vérifiés avec : [file:11]

```bash
sudo ss -tulpn | grep -E 'samba|53|88|389|445'
```

On y retrouve typiquement : 53 (DNS), 88 (Kerberos), 135/139/445 (RPC/SMB), 389 (LDAP), 464 (Kerberos change password), etc. [file:11]

```
<span style="display:none">[^10][^11][^2][^3][^4][^5][^6][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: Docs_11_Deplye_Samba_DC_OU_Archi.txt
[^2]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/788f1d0c-3b76-4cd3-b1f2-cd71061ec903/Docs_01_pfsense_HyperV.txt
[^3]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/a576a657-c07a-4a0b-a689-c0fffb7cf5e0/Docs_02_pfsense_HyperV.txt
[^4]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/65bdf4f2-0650-4a47-b8ec-c2c230d6aa97/Docs_03_pfsense_HyperV.txt
[^5]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/01dc9194-c9b7-4825-800a-72b89f50b900/Docs_04_Set_HyperV_Trunk.txt
[^6]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/acce42db-8b4e-4751-b912-0ecd9b251166/Docs_05_Set_pfSense_FW_Rules.txt
[^7]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/ad997a97-cde5-4ef7-9702-227a687193f0/Docs_06_Set_pfSense_FW_Rules_DMZ.txt
[^8]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/8f93caee-2b68-414c-8c3f-2573597ac0cf/Docs_07_Set_pfSense_FW_Rules_DMZ.txt
[^9]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/3cacd49b-ebdc-4667-b869-2e6fcaf1efd3/Docs_08_Set_Nginx_WebServer.txt
[^10]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/01b362f8-c648-4410-b079-64f688cb7773/Docs_09_Rename_dc_Server.txt
[^11]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/b94a99b2-5b6a-44eb-9a53-73e027d23bfc/Docs_10_Deplye_Samba_DC.txt```


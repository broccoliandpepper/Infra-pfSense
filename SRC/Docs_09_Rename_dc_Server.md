<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# on fait la même chose avec celui-ci

Voici une version Markdown prête pour GitHub pour ce document de renommage du serveur DC.[^1]

```markdown
# Renommer le serveur « samba » en « dc1 »

Ce document décrit les étapes pour renommer une machine Linux de `samba` vers `dc1`, en mettant à jour le hostname et les fichiers système associés. [file:9]

---

## 1. Changer le hostname (méthode recommandée)

Sur les distributions récentes (Ubuntu, Debian, CentOS, RHEL, Fedora), utiliser `hostnamectl`. [file:9]

```bash
sudo hostnamectl set-hostname dc1
```

Cette commande applique un hostname persistant à l’échelle du système. [file:9]

---

## 2. Vérifier /etc/hostname

Contrôler que le fichier `/etc/hostname` contient bien le nouveau nom. [file:9]

```bash
sudo nano /etc/hostname
```

Contenu attendu : [file:9]

```text
dc1
```

En général, `hostnamectl` met déjà ce fichier à jour, mais une vérification rapide est utile. [file:9]

---

## 3. Mettre à jour /etc/hosts

Éditer le fichier `/etc/hosts` pour remplacer l’ancien nom. [file:9]

```bash
sudo nano /etc/hosts
```

Rechercher une ligne du type : [file:9]

```text
127.0.1.1   samba
```

La remplacer par : [file:9]

```text
127.0.1.1   dc1
```

Cette modification évite des problèmes de résolution locale et avec certains services. [file:9]

---

## 4. Appliquer le changement

Pour que tous les services prennent le nouveau nom : [file:9]

- Ouvrir un **nouveau terminal** pour voir le prompt mis à jour, ou
- Redémarrer complètement la machine :

```bash
sudo reboot
```

Le changement effectué avec `hostnamectl` reste effectif après redémarrage. [file:9]

---

## 5. Cas particulier : contrôleur de domaine Samba AD

Si la machine est un contrôleur de domaine Samba (AD DC) déjà en production, le renommage est plus sensible. [file:9]

Points à prévoir : [file:9]

- Sauvegarde du domaine avec `samba-tool domain backup`.
- Restauration avec `--newservername` pour appliquer le nouveau nom.
- Mise à jour de `smb.conf` (champ `netbios name`) et des enregistrements DNS associés.

Dans ce cas, planifier l’opération (fenêtre de maintenance, backup complet) est fortement recommandé. [file:9]

```
<span style="display:none">[^2][^3][^4][^5][^6][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: Docs_09_Rename_dc_Server.txt
[^2]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/788f1d0c-3b76-4cd3-b1f2-cd71061ec903/Docs_01_pfsense_HyperV.txt
[^3]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/a576a657-c07a-4a0b-a689-c0fffb7cf5e0/Docs_02_pfsense_HyperV.txt
[^4]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/65bdf4f2-0650-4a47-b8ec-c2c230d6aa97/Docs_03_pfsense_HyperV.txt
[^5]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/01dc9194-c9b7-4825-800a-72b89f50b900/Docs_04_Set_HyperV_Trunk.txt
[^6]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/acce42db-8b4e-4751-b912-0ecd9b251166/Docs_05_Set_pfSense_FW_Rules.txt
[^7]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/ad997a97-cde5-4ef7-9702-227a687193f0/Docs_06_Set_pfSense_FW_Rules_DMZ.txt
[^8]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/8f93caee-2b68-414c-8c3f-2573597ac0cf/Docs_07_Set_pfSense_FW_Rules_DMZ.txt
[^9]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/3cacd49b-ebdc-4667-b869-2e6fcaf1efd3/Docs_08_Set_Nginx_WebServer.txt```


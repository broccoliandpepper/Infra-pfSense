<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# on fait la même chose avec celui-ci

Voici une version Markdown prête pour GitHub pour ce document d’installation Nginx.[^1]

```markdown
# Installation minimale d’un serveur Nginx dans la DMZ

Ce document décrit les étapes minimales pour installer Nginx sur un serveur Ubuntu en DMZ et vérifier l’accès à la page d’accueil par défaut. [file:8]

---

## 1. Installation de Nginx

Sur le serveur Ubuntu (via SSH) : [file:8]

```bash
sudo apt update
sudo apt install nginx -y
```

Ces commandes installent le paquet Nginx et démarrent automatiquement le service sur les versions récentes d’Ubuntu. [file:8]

Vérifier ensuite l’état du service : [file:8]

```bash
sudo systemctl status nginx
```

Le statut doit indiquer **active (running)**. [file:8]

---

## 2. Ouvrir le port HTTP (si UFW est activé)

Si le firewall UFW est utilisé sur ce serveur : [file:8]

```bash
sudo ufw allow 'Nginx HTTP'
sudo ufw status
```

Le profil `Nginx HTTP` ouvre le port 80/TCP en entrée. [file:8]

Dans une DMZ, il faut également s’assurer que les firewalls ou ACL intermédiaires autorisent le port 80/TCP depuis le réseau d’administration ou depuis Internet selon le besoin. [file:8]

---

## 3. Test local sur le serveur

Depuis le serveur Ubuntu : [file:8]

```bash
curl http://localhost
```

La commande doit retourner le HTML de la page par défaut de Nginx, typiquement un message de type « Welcome to nginx! » ou « Welcome to nginx on Ubuntu ». [file:8]

---

## 4. Test d’accès depuis un poste externe

Depuis un poste client (navigateur web) : [file:8]

- Ouvrir : `http://ADRESSE_IP_DU_SERVEUR`

Si la DMZ et les règles réseau sont correctes, la page d’accueil par défaut de Nginx doit s’afficher. [file:8]

En cas de problème : [file:8]

- Tester en ligne de commande depuis le poste :

```bash
curl http://ADRESSE_IP_DU_SERVEUR
```

- Si `curl` ne répond pas : probable blocage firewall ou routage.
- Si `curl` répond mais pas le navigateur : vérifier proxy ou DNS côté poste.

---

## 5. Commandes utiles pour gérer Nginx

Commandes de base via `systemctl` : [file:8]

```bash
sudo systemctl start nginx      # démarrer
sudo systemctl stop nginx       # arrêter
sudo systemctl restart nginx    # redémarrer
sudo systemctl reload nginx     # recharger la configuration
```

Ces commandes permettent de gérer le service Nginx sous Ubuntu. [file:8]

Un prochain pas possible est de créer un *server block* (VirtualHost) pour servir ton propre site plutôt que la page par défaut. [file:8]

```
<span style="display:none">[^2][^3][^4][^5][^6][^7][^8]</span>

<div align="center">⁂</div>

[^1]: Docs_08_Set_Nginx_WebServer.txt
[^2]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/788f1d0c-3b76-4cd3-b1f2-cd71061ec903/Docs_01_pfsense_HyperV.txt
[^3]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/a576a657-c07a-4a0b-a689-c0fffb7cf5e0/Docs_02_pfsense_HyperV.txt
[^4]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/65bdf4f2-0650-4a47-b8ec-c2c230d6aa97/Docs_03_pfsense_HyperV.txt
[^5]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/01dc9194-c9b7-4825-800a-72b89f50b900/Docs_04_Set_HyperV_Trunk.txt
[^6]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/acce42db-8b4e-4751-b912-0ecd9b251166/Docs_05_Set_pfSense_FW_Rules.txt
[^7]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/ad997a97-cde5-4ef7-9702-227a687193f0/Docs_06_Set_pfSense_FW_Rules_DMZ.txt
[^8]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/107197585/8f93caee-2b68-414c-8c3f-2573597ac0cf/Docs_07_Set_pfSense_FW_Rules_DMZ.txt```


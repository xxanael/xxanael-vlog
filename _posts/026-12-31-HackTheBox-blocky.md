---
title: "Hack The Box — Blocky : Writeup"
date: 2026-12-31 00:00:00 +0100
categories: [Box, HackTheBox]
tags: [linux, wordpress, wpscan, gobuster, ftp, ssh, enumeration, credentials, sudo, privilege-escalation, HackTheBox]
description: "Résolution de la machine Blocky sur Hack The Box : énumération d'un site WordPress, récupération d'identifiants dans un plugin personnalisé et élévation de privilèges via sudo."
image:
  path: /assets/img/htb/blocky/blocky-banner.png
  alt: Blocky Banner
---

# Hack The Box — Blocky

## Informations sur la machine

* **Cible** : `10.129.x.x`
* **Système d'exploitation** : Linux
* **Difficulté** : Easy

---

## 1. Reconnaissance avec Nmap

Comme d'habitude, je commence par lancer un scan avec Nmap afin d'identifier les services accessibles sur la machine.

**Résultat :**

![nmap resultat](/assets/img/htb/blocky/nmap-result.png)

Les résultats du scan révèlent que trois ports sont ouverts :

| Port | Service |
| ---- | ------- |
| 21   | FTP     |
| 22   | SSH     |
| 80   | HTTP    |

---

## 2. Énumération du serveur web

Je me rends ensuite sur la page web hébergée sur le port 80.

![page web](/assets/img/htb/blocky/web.png)

En inspectant le footer, je remarque une information intéressante : le site est propulsé par **WordPress**.

![wordpress footer](/assets/img/htb/blocky/wordpress-footer.png)

Sans plus tarder, je décide donc d'utiliser WPScan afin d'énumérer les différentes informations disponibles sur cette installation WordPress.

```bash
wpscan --url http://blocky.htb -e u
```

## Sortie du scan (sans la bannière)
 
```text
[+] URL: http://blocky.htb/ [10.129.165.148]
[+] Started: Thu Dec 31 01:06:47 2026
[+] Command Line: wpscan --url http://blocky.htb -e u
[+] Hostname: kali
 
Interesting Finding(s):
 
[+] Headers
 | Interesting Entry: Server: Apache/2.4.18 (Ubuntu)
 | Found By: Headers (Passive Detection)
 | Confidence: 100%
 
[+] XML-RPC seems to be enabled: http://blocky.htb/xmlrpc.php
 | Found By: Direct Access (Aggressive Detection)
 | Confidence: 100%
 | References:
 |  - http://codex.wordpress.org/XML-RPC_Pingback_API
 |  - https://www.rapid7.com/db/modules/auxiliary/scanner/http/wordpress_ghost_scanner/
 |  - https://www.rapid7.com/db/modules/auxiliary/dos/http/wordpress_xmlrpc_dos/
 |  - https://www.rapid7.com/db/modules/auxiliary/scanner/http/wordpress_xmlrpc_login/
 |  - https://www.rapid7.com/db/modules/auxiliary/scanner/http/wordpress_pingback_access/
 
[+] WordPress readme found: http://blocky.htb/readme.html
 | Found By: Direct Access (Aggressive Detection)
 | Confidence: 100%
 
[+] Upload directory has listing enabled: http://blocky.htb/wp-content/uploads/
 | Found By: Direct Access (Aggressive Detection)
 | Confidence: 100%
 
[+] The external WP-Cron seems to be enabled: http://blocky.htb/wp-cron.php
 | Found By: Direct Access (Aggressive Detection)
 | Confidence: 60%
 | References:
 |  - https://www.iplocation.net/defend-wordpress-from-ddos
 |  - https://github.com/wpscanteam/wpscan/issues/1299
 
[+] WordPress version 4.8 identified (Insecure, released on 2017-06-08).
 | Found By: Rss Generator (Passive Detection)
 |  - http://blocky.htb/index.php/feed/, <generator>https://wordpress.org/?v=4.8</generator>
 | Confirmed By: Rss Generator (Passive Detection)
 |  - http://blocky.htb/index.php/comments/feed/, <generator>https://wordpress.org/?v=4.8</generator>
 
[+] WordPress theme in use: twentyseventeen
 | Location: http://blocky.htb/wp-content/themes/twentyseventeen/
 | Last Updated: 2026-08-18 10:00pm GMT (4 months ago, per WordPress.org)
 | Active Installs: 300,000 (per WordPress.org)
 | Readme: http://blocky.htb/wp-content/themes/twentyseventeen/README.txt
 | [!] The version is out of date, the latest version is 4.1
 | Style URL: http://blocky.htb/wp-content/themes/twentyseventeen/style.css?ver=4.8
 | Style Name: Twenty Seventeen
 | Style URI: https://wordpress.org/themes/twentyseventeen/
 | Description: Twenty Seventeen brings your site to life with header video and immersive featured images. With a fo...
 | Author: the WordPress team
 | Author URI: https://wordpress.org/
 |
 | Found By: Css Style In Homepage (Passive Detection)
 |
 | Version: 1.3 (80% confidence)
 | Found By: Style (Passive Detection)
 |  - http://blocky.htb/wp-content/themes/twentyseventeen/style.css?ver=4.8, Match: 'Version: 1.3'
 
[+] Enumerating Users (via Passive and Aggressive Methods)
 
[+] notch
 | Found By: Author Posts - Author Pattern (Passive Detection)
 
[+] Notch
 | Found By: Rss Generator (Passive Detection)
 Brute Forcing Author IDs - Time: 00:00:03 (10 / 10) 100.00% Time: 00:00:03
[i] 2 user(s) Identified.
[!] No WPScan API Token given, as a result vulnerability data has not been output.
[!] You can get a free API token with 25 daily requests by registering at https://wpscan.com/register
[+] Finished: Thu Dec 31 01:07:52 2026
[+] Requests Done: 57
[+] Cached Requests: 7
[+] Most response codes received: 404: 29, 200: 24, 500: 2, 302: 1, 301: 1
[+] Data Sent: 14.818 KB
[+] Data Received: 460.483 KB
[+] Memory used: 210.723 MB
[+] Elapsed time: 00:01:04
```

WPScan est un outil particulièrement pratique pour l'énumération des sites WordPress. Il permet notamment d'identifier certaines informations sur l'installation, les utilisateurs et les composants présents.

Après quelques secondes, je découvre plusieurs informations intéressantes, notamment la version de WordPress utilisée, qui est la **4.8**, ainsi que le nom d'utilisateur du propriétaire du blog : `notch`.

On remarque également que XML-RPC est activé et que le répertoire des uploads autorise le listing de son contenu.

À ce stade, on pourrait envisager de rechercher une vulnérabilité correspondant à cette ancienne version de WordPress. Cependant, je décide de poursuivre l'énumération afin d'obtenir davantage d'informations sur le serveur.

Je lance donc Gobuster pour découvrir d'éventuels répertoires cachés :

```bash
gobuster dir -u http://blocky.htb \
-w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt \
-t 50 -x php,txt,bak
```

![gobuster](/assets/img/htb/blocky/gobuster.png)

Parmi les résultats obtenus, je remarque notamment le répertoire `/plugins`.

Mes recherches m'avaient déjà permis de constater que les plugins constituent une source fréquente de vulnérabilités sur WordPress. Je décide donc d'aller jeter un coup d'œil à ce répertoire.

En me rendant sur `http://blocky.htb/plugins/`, je découvre deux plugins personnalisés dont le contenu est directement accessible.

![plugins directory](/assets/img/htb/blocky/plugins.png)

Je décide de les télécharger sur ma machine à l'aide de `wget`, puis d'analyser leur contenu.

En inspectant le premier plugin, je tombe sur une classe contenant ce qui ressemble fortement à des identifiants :

```text
Username: root
Password: 8YsqfCTnvxAUeduzjNSXe22
```

Le mot de passe semble être stocké directement en clair dans le code source du plugin.

![plugin credentials](/assets/img/htb/blocky/plugin-credentials.png)

Une information plutôt intéressante, surtout sachant que le port SSH est également ouvert !

---

## 3. Exploitation et obtention du flag user

Je décide donc de tester les identifiants récupérés sur le service SSH.

Dans un premier temps, j'essaie de me connecter avec l'utilisateur `root`, mais cela ne fonctionne pas.

![ssh root](/assets/img/htb/blocky/ssh-root.png)

Je tente alors ma chance avec l'utilisateur `notch`, identifié précédemment lors de l'énumération WordPress, en utilisant le mot de passe récupéré dans le plugin :

```bash
ssh notch@blocky.htb
```

Et cette fois-ci, bingo ! L'authentification fonctionne et j'obtiens un accès à la machine en tant que `notch`.

![ssh notch](/assets/img/htb/blocky/ssh-notch.png)

Je me déplace ensuite dans le répertoire personnel de l'utilisateur `notch`, où je récupère le premier flag.

**Flag user :**

```text
30**************************b536
```

---

## 4. Élévation de privilèges

Maintenant que j'ai accès à la machine, je lance un `sudo -l` afin de vérifier les commandes que l'utilisateur `notch` est autorisé à exécuter avec des privilèges élevés.

![sudo -l](/assets/img/htb/blocky/sudo-l.png)

Le résultat est particulièrement intéressant : `notch` dispose de permissions sudo lui permettant d'exécuter des commandes avec les privilèges de root.

Cela signifie qu'il peut notamment lancer un shell root directement depuis sa session actuelle.

Je n'ai donc pas besoin de chercher bien loin pour obtenir les privilèges nécessaires.

Il me suffit de lancer :

```bash
sudo su
```

Je renseigne ensuite le mot de passe de `notch` et me voilà connecté en tant que `root` !

![root shell](/assets/img/htb/blocky/root-shell.png)

Je me déplace finalement dans le répertoire personnel de root afin de récupérer le dernier flag.

**Flag root :**

```text
09**************************ddd1
```

---

La compromission complète de la machine est désormais terminée.

GG !

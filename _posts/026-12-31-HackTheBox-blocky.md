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

WPScan est un outil particulièrement pratique pour l'énumération des sites WordPress. Il permet notamment d'identifier certaines informations sur l'installation, les utilisateurs et les composants présents.

Après quelques secondes, je découvre plusieurs informations intéressantes, notamment la version de WordPress utilisée, qui est la **4.8**, ainsi que le nom d'utilisateur du propriétaire du blog : `notch`.

![wpscan](/assets/img/htb/blocky/wpscan.png)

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

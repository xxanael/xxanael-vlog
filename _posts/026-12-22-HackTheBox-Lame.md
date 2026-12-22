---
title: "Hack The Box — Lame : Writeup"
date: 2026-12-22 00:00:00 +0100
categories: [Box, HackTheBox]
tags: [linux, ftp, vsftpd, samba, cve-2007-2447, metasploit, rce, reverse-shell, HackTheBox]
description: "Résolution de la machine Lame sur Hack The Box : exploitation d'une porte dérobée dans vsftpd 2.3.4, puis exploitation de la CVE-2007-2447 sur Samba pour obtenir un accès root."
image:
  path: /assets/img/htb/lame/lame-banner.png
  alt: Lame Banner
---

# Hack The Box — Lame

## Informations sur la machine

* **Cible** : `10.129.x.x`
* **Système d'exploitation** : Linux
* **Difficulté** : Easy

---

## 1. Reconnaissance avec Nmap

Comme toujours, je commence par une phase d'énumération avec Nmap afin de trouver les ports et les services accessibles.

**Résultat :**

![nmap resultat](/assets/img/htb/lame/nmap-result.png)

À la sortie, on constate que quatre ports sont ouverts :

| Port | Service |
| ---- | ------- |
| 21   | FTP     |
| 22   | SSH     |
| 139  | NetBIOS |
| 445  | NetBIOS |

---

## 2. Première tentative d'exploitation : vsftpd

Pas de page web à exploiter cette fois-ci, dommage.

Parmi les services découverts, on remarque notamment le port 21, qui abrite une version de **vsftpd 2.3.4**. Une porte dérobée existait dans cette version.

Pour tenter de l'exploiter, je décide d'utiliser Metasploit.

Fun fact : j'adore les ASCII art de Metasploit :)

![metasploit](/assets/img/htb/lame/metasploit.png)

Je configure le payload et je lance l'exploitation. Mais malheureusement, cela ne fonctionne pas.

![vsftpd failed](/assets/img/htb/lame/fail.png)

---

## 3. Exploitation de Samba avec Metasploit

En me tournant vers d'autres possibilités, je remarque le port 445 qui abrite une ancienne version de Samba.

Cette version est vulnérable à la **CVE-2007-2447**, une faille d'injection de commandes à distance permettant l'exécution de commandes arbitraires via des métacaractères shell.

Je lance donc à nouveau Metasploit, qui dispose d'un module prêt à l'emploi.

Voici les différentes étapes que j'ai suivies afin de configurer le module avant de lancer l'exploitation :

![samba resultat](/assets/img/htb/lame/samba.png)

---

## 4. Obtention du shell root

L'exploitation fonctionne ! Nous obtenons un reverse shell. En exécutant la commande `id`, je constate que nous sommes directement connectés en tant que `root`. Hehe !

![id resultat](/assets/img/htb/lame/id.png)

Je me déplace ensuite dans le répertoire de l'un des utilisateurs et je trouve le flag user.

![user flag](/assets/img/htb/lame/user.png)

**Flag user :**

```text
a0**************************a947
```

Puis, en me déplaçant vers le répertoire de root, je trouve le dernier flag.

![root flag](/assets/img/htb/lame/root.png)

**Flag root :**

```text
45**************************10f8
```

---

La compromission complète de la machine est désormais terminée.

C'était plutôt simple pour une fois, lol !

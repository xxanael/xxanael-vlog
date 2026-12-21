---
title: "TryHackMe — Simple CTF : Writeup"
date: 2026-12-21 00:00:00 +0100
categories: [Room, TryHackMe]
tags: [nmap, gobuster, ftp, ssh, cms-made-simple, sql-injection, cve-2019-9053, sudo-privesc, vim, linux, TryHackMe]
description: "Résolution de la room Simple CTF sur TryHackMe : reconnaissance avec Nmap, découverte d'un CMS vulnérable, exploitation d'une injection SQL aveugle et élévation de privilèges via Vim."
image:
  path: /assets/img/tryhackme/Simple-CTF/simple-ctf-banner.png
  alt: Simple CTF Banner
---

# TryHackMe — Simple CTF

Pour cette room, j'avais envie de quelque chose d'assez accessible, histoire de m'amuser un peu et de mettre en pratique quelques notions déjà acquises.

C'est donc dans cet état d'esprit que je lance mon premier scan Nmap sur la machine cible. Mais même sur une machine Easy, quelques mauvaises configurations et vulnérabilités peuvent nous réserver de bonnes surprises !

## Informations sur la machine

* **Cible** : `Machine_IP`
* **Système d'exploitation** : Linux

## 1. Reconnaissance avec Nmap

Comme à notre habitude, nous commençons par effectuer un scan Nmap afin d'identifier les ports ouverts ainsi que les services disponibles sur la machine cible.

![nmap resultat](/assets/img/tryhackme/Simple-CTF/nmap_resultat.png)

À la suite de ce scan, nous découvrons trois ports ouverts :

| Port | Service |
| ---- | ------- |
| 21 | FTP |
| 80 | HTTP |
| 2222 | SSH |

Le port 80 étant ouvert, nous disposons d'une première piste d'investigation : le serveur web. Nous allons donc commencer par explorer ce dernier.

## 2. Découverte du site Web

En examinant les informations retournées par Nmap, nous remarquons notamment la présence d'un fichier `robots.txt`.

Sans trop tarder, nous nous rendons à l'adresse suivante :

```text
http://Machine_IP/robots.txt
```

![robots txt](/assets/img/tryhackme/Simple-CTF/robots_txt.png)

Malheureusement, cette première découverte ne nous apporte pas grand-chose. Nous décidons donc de poursuivre notre investigation en passant à la phase de découverte de contenu.

## 3. Énumération des répertoires avec Gobuster

Afin de découvrir d'éventuels répertoires et fichiers non référencés sur le site, nous lançons un scan avec Gobuster.

![gobuster](/assets/img/tryhackme/Simple-CTF/gobuster.png)

Le résultat de notre scan nous révèle un répertoire particulièrement intéressant : `/simple/`.

Nous nous rendons donc à l'adresse suivante :

```text
http://Machine_IP/simple/
```

![simple cms](/assets/img/tryhackme/Simple-CTF/simple_cms.png)

Nous arrivons sur une nouvelle page web. En examinant notamment le pied de page, nous découvrons une information intéressante : le site est propulsé par **CMS Made Simple**, dans sa version `2.2.8`.

![cms version](/assets/img/tryhackme/Simple-CTF/cms_version.png)

Cette information va rapidement devenir notre principal point d'entrée.

## 4. Exploitation de CMS Made Simple — CVE-2019-9053

Après quelques recherches sur ExploitDB, nous découvrons une vulnérabilité associée à cette version du CMS : **CVE-2019-9053**.

Il s'agit d'une vulnérabilité critique d'injection SQL aveugle basée sur le temps (*Time-Based Blind SQL Injection*).

En d'autres termes, cette vulnérabilité permet notamment de récupérer des informations sensibles dans la base de données en observant les délais de réponse du serveur.

Nous téléchargeons donc le script d'exploitation sur notre machine Kali. Cependant, celui-ci n'étant pas directement compatible avec Python 3, nous devons effectuer quelques modifications pour l'adapter.

Une fois les modifications terminées, nous lançons l'exploitation avec la commande suivante :

```bash
python3 exploit3.py -u http://Machine_IP/simple -c -w /usr/share/wordlists/rockyou.txt
```

Et bingo ! Le script parvient à récupérer des identifiants :

```text
mitch:secret
```

![sql injection exploit](/assets/img/tryhackme/Simple-CTF/sql_injection_exploit.png)

Nous disposons désormais de credentials valides que nous allons pouvoir utiliser pour tenter une connexion SSH.

## 5. Accès SSH et récupération du flag utilisateur

Petit détail à ne pas oublier : le service SSH n'écoute pas sur son port habituel, mais sur le port `2222`.

Nous devons donc le préciser lors de notre connexion :

```bash
ssh mitch@Machine_IP -p 2222
```

La connexion fonctionne ! Nous obtenons ainsi un accès à la machine en tant qu'utilisateur `mitch`.

Nous commençons alors à explorer le système de fichiers afin de localiser le flag utilisateur.

Dans le répertoire courant de l'utilisateur, nous découvrons le fichier contenant le premier flag.

**Flag user :**

```text
G*** ***, k*** !
```

Nous avons maintenant un accès utilisateur à la machine. Il ne nous reste plus qu'à identifier un moyen d'obtenir les privilèges root.

## 6. Énumération des privilèges sudo

Pour identifier les commandes que notre utilisateur est autorisé à exécuter avec des privilèges élevés, nous lançons :

```bash
sudo -l
```

![sudo l](/assets/img/tryhackme/Simple-CTF/sudo_l.png)

Le résultat nous révèle une configuration particulièrement intéressante : l'utilisateur `mitch` est autorisé à exécuter **Vim avec les privilèges sudo, sans avoir besoin de saisir de mot de passe**.

Il s'agit d'une mauvaise configuration que nous allons pouvoir exploiter pour obtenir un accès privilégié.

## 7. Exploitation de Vim et élévation de privilèges

Pour comprendre comment exploiter cette configuration, nous pouvons nous appuyer sur [GTFOBins](https://gtfobins.org/), une ressource qui répertorie différentes techniques d'exploitation de binaires Unix dans un contexte d'élévation de privilèges.

En recherchant `vim`, nous découvrons qu'il est possible d'utiliser certaines fonctionnalités de cet éditeur de texte pour exécuter des commandes système.

Nous allons donc exploiter cette possibilité en lançant :

```bash
sudo vim -c ':!/bin/bash'
```
Cette commande nous permet de lancer un shell Bash depuis Vim, tout en conservant les privilèges root accordés à Vim par sudo.

Et voilà ! Nous obtenons désormais un shell avec les privilèges les plus élevés de la machine.

## 8. Récupération du flag root

Il ne nous reste plus qu'à nous déplacer dans le répertoire personnel de root afin de récupérer le dernier flag.

![root flag](/assets/img/tryhackme/Simple-CTF/root_flag.png)

**Flag root :**

```text
W3ll d0n3. You made it!
```

La compromission complète de la machine est désormais terminée !



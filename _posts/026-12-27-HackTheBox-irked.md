---
title: "Hack The Box — Irked : Writeup"
date: 2026-12-27 00:00:00 +0100
categories: [Box, HackTheBox]
tags: [linux, irc, unrealircd, cve-2010-2075, rce, steganography, steghide, suid, privilege-escalation, irked, HackTheBox]
description: "Résolution de la machine Irked sur Hack The Box : exploitation d'un backdoor dans UnrealIRCd (CVE-2010-2075), extraction d'un mot de passe caché via steghide, puis élévation de privilèges via un binaire SUID détourné."
image:
  path: /assets/img/htb/irked/irked-banner.png
  alt: Irked Banner
---

# Hack The Box — Irked

## Informations sur la machine

* **Cible** : `10.129.x.x`
* **Système d'exploitation** : Linux
* **Difficulté** : Easy

---

## 1. Reconnaissance avec Nmap

Comme d'habitude on passe à l'énumération des ports avec nmap.

Je lance le scan avec les options `-sC -sV -p- -T4` afin de scanner tout les ports et leur service.

**Résultat :**

![nmap resultat](/assets/img/htb/irked/nmap-result.png)

Voici les ports ouverts :

| Port  | Service |
| ----- | ------- |
| 22    | ssh     |
| 80    | http    |
| 111   | rpcbind |
| 6697  | irc     |
| 8067  | irc     |
| 65534 | irc     |

---

## 2. Énumération du serveur web

Au port 80 il y a une page web. En nous rendant vers l'url `http://10.129.x.x` on découvre juste une image sur ce site suivi d'une petite note : **IRC is almost working!**

![page web](/assets/img/htb/irked/web.png)

---

## 3. Exploitation d'UnrealIRCd

On va s'attarder particulièrement au port 8067 qui fait tourner un logiciel **UnrealIRCd**, qui permet de créer et gérer un serveur de discussion en ligne (IRC).

Quand on fait des recherches on découvre que la version 3.2.8.1 de ce logiciel détient un cheval de troie permettant l'exécution arbitraire de commande à distance (RCE). Le CVE associé à cette vulnérabilité est le **CVE-2010-2075**.

Dans mes investigations j'ai trouvé un PoC sur GitHub.

J'ouvre un listener avec `nc -lnvp` sur le port 4444 et je lance le script.

![exploit irc 1](/assets/img/htb/irked/exploit-irc_script.png)

![exploit irc 2](/assets/img/htb/irked/exploit-irc.png)

J'obtiens un shell et je suis connecté en tant que `ircd`.

Je stabilise ensuite mon shell en suivant les étapes suivantes :

1. Sur la cible, je spawn un bash interactif :
   `python3 -c 'import pty; pty.spawn("/bin/bash")'`
2. J'exporte le type de terminal :
   `export TERM=xterm-256color`
3. Je mets le processus en arrière-plan avec `Ctrl + Z`.
4. Côté attaquant, je désactive l'écho local et repasse le processus au premier plan :
   `stty raw -echo; fg`

---

## 4. Mouvement latéral vers djmardov

Lorsqu'on se déplace dans `/home` on voit qu'il y a deux utilisateurs présents sur la machine.

![home users](/assets/img/htb/irked/home-users.png)

On en déduit qu'on devra sûrement effectuer une escalade de privilège horizontale.

Puisque dans le répertoire de `ircd` on ne trouve rien d'exploitable, on se rend dans celui de `djmardov` et tout de suite on constate qu'il y a bien plus d'informations.

Dans le répertoire `Documents/` on découvre un fichier caché `.backup` dans lequel il y avait un mot de passe à utiliser.

Après avoir tourné en rond, j'ai fini par me rappeler de l'image qu'on avait trouvée sur le site.

Je télécharge l'image sur ma machine avec `wget` et j'utilise `steghide` afin d'extraire le fichier `pass.txt` dans lequel se trouve le mot de passe de l'utilisateur `djmardov`.

![steghide extraction](/assets/img/htb/irked/steghide.png)

Par la suite je me connecte à l'utilisateur `djmardov` par SSH.

![ssh djmardov](/assets/img/htb/irked/ssh-djmardov.png)

Et dans son répertoire personnel je trouve le flag user.

**Flag user :**

```text
9c**************************d532
```

---

## 5. Élévation de privilèges via viewuser

Avec la commande `find / -perm -4000 -type f 2>/dev/null` j'ai tenté de trouver les binaires SUID et je tombe sur un bon nombre.

![binaires suid](/assets/img/htb/irked/suid-binaries.png)

Dont le `/usr/bin/viewuser`.

Lorsqu'on essaie de lancer le binaire on constate qu'il permet de lister les utilisateurs connectés. Puis on constate : `/tmp/listusers: not found`.

![viewuser error](/assets/img/htb/irked/viewuser-error.png)

En lançant un `strings` sur le binaire on constate notamment `/tmp/listusers`.

![strings viewuser](/assets/img/htb/irked/strings-viewuser.png)

Lorsqu'on fait un `ls -la` dans `/tmp` on voit que ce fichier n'existe effectivement pas. Puisque le binaire est un SUID et qu'il appartient au root, alors cela veut dire qu'il s'exécute en tant que root.

![ls tmp](/assets/img/htb/irked/ls-tmp.png)

Je décide donc de créer le fichier `listusers` contenant la commande `/bin/bash` avec `nano` et je change les permissions afin que le binaire puisse l'exécuter sans difficulté.

![création listusers](/assets/img/htb/irked/create-listusers.png)

Puis je lance le binaire et j'obtiens un shell root.

![root shell](/assets/img/htb/irked/root-shell.png)

Puis en me déplaçant vers le répertoire du root je trouve le flag root.

**Flag root :**

```text
4d**************************bf45
```

---

La compromission complète de la machine est désormais terminée.

Une machine intéressante, avec un backdoor connu sur UnrealIRCd pour l'accès initial, une petite touche de stéganographie pour pivoter vers `djmardov`, et une élévation de privilèges classique via un binaire SUID qui référence un fichier manquant.

GG !

---
title: "Hack The Box — Networked : Writeup"
date: 2026-12-22 00:00:00 +0100
categories: [Box, HackTheBox]
tags: [linux, web, nmap, gobuster, php, file-upload, reverse-shell, command-injection, cron, sudo, privesc, HackTheBox]
description: "Résolution de la machine Networked sur Hack The Box : exploitation d'un upload PHP, injection de commandes via une tâche cron et élévation de privilèges à travers un script réseau exécuté avec sudo."
image:
  path: /assets/img/htb/networked/networked-banner.png
  alt: Networked Banner
---

# Hack The Box — Networked

## Informations sur la machine

* **Cible** : `10.129.156.48`
* **Système d'exploitation** : Linux
* **Difficulté** : Easy

## 1. Reconnaissance avec Nmap

Comme d'habitude, la première étape consiste à identifier les services accessibles sur la machine cible afin de déterminer les différentes surfaces d'attaque disponibles.

J'utilise Nmap avec les options `-sC` (scripts par défaut) et `-sV` (détection de version).

```bash
nmap -sC -sV 10.129.156.48
```

**Résultat :**

![nmap resultat](/assets/img/htb/networked/nmap-result.png)

Le scan révèle deux ports ouverts :

| Port | Service |
| ---- | ------- |
| 22   | ssh     |
| 80   | http    |

Le port 80 héberge un serveur web. Je vais donc commencer par explorer cette surface d'attaque.

---

## 2. Découverte de contenu Web

Je me rends sur la page web à l'adresse :

`http://10.129.156.48/`

Je tombe alors sur la page suivante :

![home page](/assets/img/htb/networked/home-page.png)

Puisque l'analyse du code source ne m'apporte aucune information particulièrement intéressante, je décide de passer à une phase de **content discovery** afin de rechercher d'éventuels fichiers ou répertoires accessibles sur le serveur.

---

## 3. Énumération avec Gobuster

J'utilise Gobuster afin de rechercher des répertoires et des fichiers potentiellement intéressants.

**Résultat :**

![gobuster resultat](/assets/img/htb/networked/gobuster-result.png)

Le scan permet notamment d'identifier plusieurs répertoires, dont `/backup`.

Je décide alors de me rendre à l'adresse suivante :

`http://10.129.156.48/backup/`

![backup](/assets/img/htb/networked/backup.png)

On découvre ainsi une sauvegarde du serveur contenant plusieurs fichiers sources.

Je télécharge cette sauvegarde sur ma machine et procède à son extraction afin d'analyser le code.

![files](/assets/img/htb/networked/files.png)

Après extraction, nous obtenons quatre fichiers intéressants :

- **index.php** : une page classique ne présentant rien de particulièrement intéressant.
- **lib.php** : contient notamment les fonctions de traitement des noms de fichiers et de vérification de leur type.
- **upload.php** : gère le téléversement des fichiers et effectue plusieurs vérifications, notamment sur le type MIME, la taille et l'extension.
- **photos.php** : permet d'afficher la galerie des images téléversées.

L'analyse de ces fichiers va me permettre de mieux comprendre le fonctionnement du mécanisme d'upload et de rechercher un éventuel contournement.

---

## 4. Analyse et exploitation de l'upload

En examinant `upload.php` et `lib.php`, je remarque plusieurs restrictions appliquées aux fichiers envoyés par les utilisateurs.

Le serveur vérifie notamment :

- Que le type MIME commence par `image/`.
- Que la taille du fichier dépasse 60 000 octets.
- Que l'extension appartient à la liste autorisée : `.jpg`, `.png`, `.gif` ou `.jpeg`.

Le fichier `lib.php` effectue également un traitement particulier du nom des fichiers avant de vérifier leur type.

J'effectue alors plusieurs tests, notamment en modifiant les *magic bytes* de fichiers PHP et PNG et en essayant différentes extensions.

Cependant, ces premières tentatives ne donnent pas le résultat attendu.

Je décide donc d'utiliser une véritable image afin de conserver un type MIME valide.

![exploitation](/assets/img/htb/networked/exploitation.png)

Dans un premier temps, je renomme mon image en `test_good.php.jpg`, puis j'utilise la commande suivante :

```bash
echo "<?php phpinfo();?>" >> test_good.php.jpg
```

Cette opération me permet d'ajouter du contenu à l'image sans modifier son extension.

Une fois le fichier téléversé, je me rends dans le répertoire `/uploads` et constate que le code PHP présent dans le fichier peut être interprété par le serveur.

![test resultat](/assets/img/htb/networked/test-result.png)

Le contournement fonctionne. Je peux donc passer à l'étape suivante : obtenir un reverse shell.

---

## 5. Obtention d'un premier reverse shell

Après avoir confirmé que le code PHP est bien interprété, je prépare un payload permettant d'établir une connexion inverse vers ma machine d'attaque.

J'ajoute le payload à mon fichier image, en prenant soin de renseigner mon adresse IP et le port d'écoute.

Je lance ensuite un listener sur ma machine afin d'attendre la connexion entrante.

L'exploitation fonctionne et je parviens à obtenir un reverse shell sur la machine cible.

Je prends le temps de stabiliser cette connexion avant de poursuivre l'énumération.

**Identification de l'utilisateur :**

```bash
id
```

On constate que nous sommes connectés avec un compte disposant de privilèges limités.

Je dispose désormais d'un premier accès à la machine. Je vais donc poursuivre l'énumération afin de rechercher une possibilité d'escalade de privilèges.

---

## 6. Découverte de la tâche cron et analyse de check_attack.php

En énumérant la machine, je remarque la présence d'un script nommé `check_attack.php` dans le répertoire personnel de l'utilisateur `guly`.

Après quelques recherches, je découvre que ce script est exécuté automatiquement toutes les trois minutes grâce à une tâche cron.

**Résultat :**

![cron](/assets/img/htb/networked/cron.png)

Je décide alors d'analyser son fonctionnement.

Le script parcourt le répertoire `uploads`, détecte les fichiers dont le nom ne commence pas par une adresse IP valide, puis tente de les supprimer à l'aide de commandes système et d'envoyer un e-mail à l'utilisateur `guly`.

C'est notamment l'utilisation de la fonction `exec()` qui attire mon attention.

En effet, le nom du fichier est directement intégré dans une commande système sans être correctement échappé.

Cette mauvaise gestion des entrées utilisateur ouvre la voie à une injection de commandes.

Je décide donc d'exploiter ce comportement en créant un fichier dont le nom contient une commande malveillante.

![touch](/assets/img/htb/networked/touch.png)

Lorsque le script traite ce fichier, la commande injectée est interprétée par le shell.

Cela me permet d'obtenir un nouveau reverse shell, cette fois-ci avec les privilèges de l'utilisateur `guly`.

Je peux alors accéder à son répertoire personnel et récupérer le premier flag.

**Flag utilisateur :**

```text
b3**************************62bb
```

---

## 7. Énumération des privilèges avec sudo

Maintenant que nous sommes connectés en tant que `guly`, je poursuis l'énumération afin d'identifier les commandes que cet utilisateur est autorisé à exécuter avec des privilèges élevés.

Pour cela, j'utilise :

```bash
sudo -l
```

**Résultat :**

```text
User guly may run the following commands on networked:
    (root) NOPASSWD: /usr/local/sbin/changename.sh
```

Cette sortie indique que l'utilisateur `guly` peut exécuter le script `changename.sh` avec les privilèges de root, sans avoir besoin de fournir de mot de passe.

Il s'agit donc d'une nouvelle piste pour poursuivre l'exploitation.

---

8. Analyse du script changename.sh

Le script `changename.sh` demande plusieurs valeurs utilisateur (NAME, PROXY_METHOD, BROWSER_ONLY et BOOTPROTO), qu'il valide à l'aide d'une expression régulière :

regexp="^[a-zA-Z0-9_\ /-]+$"

Cependant, les valeurs saisies sont directement ajoutées au fichier de configuration ifcfg-guly, qui sera ensuite interprété lors de l'exécution de ifup.

Cette validation insuffisante permet donc d'injecter des commandes et d'obtenir une exécution avec les privilèges de root.

---

## 9. Exploitation de changename.sh et obtention d'un shell root

Après avoir identifié cette faiblesse, je décide d'exécuter le script avec les privilèges de root.

Je le lance avec :

```bash
sudo /usr/local/sbin/changename.sh
```

Je renseigne ensuite les valeurs nécessaires à l'exploitation.

![privesc](/assets/img/htb/networked/privesc.png)

L'une des entrées permet de provoquer l'exécution de `/bin/bash` lors du traitement du fichier de configuration.

L'exploitation fonctionne et je parviens finalement à obtenir un shell avec les privilèges de root.

L'élévation de privilèges est réussie !

---

## 10. Récupération du flag root

Maintenant que je dispose des privilèges de root, je peux accéder au répertoire personnel de cet utilisateur.

Je me rends dans `/root` et affiche le contenu du fichier `root.txt`.

**Flag root :**

```text
3c**************************fd3c
```

La compromission complète de la machine est désormais terminée.

---

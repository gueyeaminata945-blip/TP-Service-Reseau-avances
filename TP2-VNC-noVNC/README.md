# TP : Configuration et utilisation de VNC et noVNC

**Cours :** Services Réseaux Avancés, L3 GLSI, DGI-ESP 2026-2027
**Enseignant :** Dr GUEYE
**Environnement :** Machine virtuelle Ubuntu 26.04.1 LTS sous VirtualBox, client Windows

---

## Objectif

Mettre en place un accès au bureau d'une machine Linux à distance, d'abord avec un client VNC natif, puis depuis un simple navigateur grâce à noVNC, en chiffrant le trafic avec un tunnel SSH.

L'idée générale : le serveur VNC est une vitre sur laquelle on projette le bureau, le client VNC est la fenêtre qui permet de regarder à travers, et le tunnel SSH est un tuyau opaque qui empêche les curieux de voir ce qui passe.

---

## Partie 1 : Installation et configuration du serveur VNC

### 1. Mise à jour et installation

La machine est d'abord mise à jour. On installe ensuite le serveur TigerVNC, l'environnement de bureau léger XFCE, ainsi que les paquets `dbus-x11` et `xinit`, nécessaires au démarrage de la session graphique.

L'installation de TigerVNC est vérifiée : le programme `vncserver` est bien présent dans `/usr/bin/vncserver`.

### 2. Premier lancement

Un mot de passe VNC est d'abord défini avec `vncpasswd`. Il est limité à 8 caractères, et le programme propose ensuite un mot de passe en lecture seule, refusé ici.

![Définition du mot de passe VNC](images/WhatsApp%20Image%202026-11-21%20at%2013.35.24.jpeg)

Le premier essai de démarrage sur l'écran `:1` échoue avec le message `A X11 server is already running for display :1`. L'écran `:1` est déjà occupé par la session graphique d'Ubuntu. C'est comme une place de parking déjà prise : on en choisit une autre. L'écran `:2` est libre. Il correspond au port **5902** (5900 plus le numéro d'écran).

Le serveur est donc lancé sur l'écran `:2`.

![Lancement du serveur VNC sur l'écran :2](images/Capture%20d%27%C3%A9cran%202026-11-27%20151225.jpg)

La liste des sessions confirme qu'il tourne.

![Liste des sessions VNC](images/Capture%20d%27%C3%A9cran%202026-11-27%20151239.jpg)

Le port 5902 est bien en écoute :

![Port 5902 en écoute](images/WhatsApp%20Image%202026-11-21%20at%2013.54.20.jpeg)

Le serveur écoute sur `127.0.0.1` : il n'est joignable que depuis la machine elle-même, ce qui justifie l'usage d'un tunnel SSH ou d'un proxy pour y accéder à distance.

### 3. Problème rencontré : écran noir

Le client se connectait, mais n'affichait qu'un écran noir. Le journal de session, situé dans `~/.config/tigervnc/`, confirmait la situation : la connexion était acceptée, mais l'image envoyée était une seule couleur unie. Le serveur fonctionnait, mais aucun bureau n'était lancé dedans. C'est une salle de cinéma avec un projecteur allumé et aucun film.

Un test avec un simple terminal `xterm` à la place du bureau a prouvé que le serveur était sain : le terminal s'affichait bien dans VNC. Seul XFCE posait problème.

### 4. Cause et correction

Lancer XFCE à la main dans l'écran VNC a révélé la cause. Les messages `Wayland detected without layer-shell support` et `Your compositor must support the zwlr_layer_shell_v1 protocol` montrent que XFCE héritait des variables de la session Ubuntu, qui tourne en Wayland. VNC ne fonctionne qu'avec X11. C'est comme brancher une fiche européenne dans une prise américaine : le courant est présent, mais la fiche ne correspond pas.

Sur cette version, le fichier de configuration se trouve dans `~/.config/tigervnc/xstartup` et non dans `~/.vnc/xstartup` comme indiqué dans le sujet. Le fichier a été modifié de la façon suivante :

- les variables liées à Wayland et à l'ancienne session sont supprimées ;
- la session est forcée en X11, avec XFCE comme bureau ;
- XFCE est lancé avec `exec` et `dbus-launch`, au lieu de `startxfce4 &` utilisé dans le sujet, car la session VNC se ferme dès que le script se termine.

Le fichier est ensuite rendu exécutable, la session est arrêtée puis relancée.

![Édition de xstartup, chmod et relance de la session](images/WhatsApp%20Image%202026-11-21%20at%2015.42.43.jpeg)

### 5. Résultat

Le bureau XFCE s'affiche dans la fenêtre VNC, avec un terminal ouvert à l'intérieur.

![Bureau XFCE avec un terminal dans VNC](images/WhatsApp%20Image%202026-11-21%20at%2014.13.36.jpeg)

---

## Partie 2 : Connexion depuis une machine cliente

### 1. Réseau de la machine virtuelle

Dans VirtualBox, la carte réseau de la VM est placée en **Accès par pont**, afin qu'elle ait une adresse IP sur le même réseau que le client. L'adresse est attribuée automatiquement par le réseau et a changé entre deux séances (`192.168.1.39`, puis `192.168.1.73`). Les captures montrent l'adresse relevée au moment de chaque manipulation.

### 2. Client VNC

Sur Windows, le client utilisé est RealVNC Viewer (ou TigerVNC Viewer). L'adresse saisie est celle de la VM suivie du numéro d'écran `:2`. Le mot de passe défini avec `vncpasswd` est demandé, puis le bureau du serveur apparaît.

![Bureau XFCE affiché dans le client VNC](images/WhatsApp%20Image%202026-11-21%20at%2014.10.19.jpeg)

### 3. Test

Un terminal et le gestionnaire de fichiers sont ouverts dans le bureau distant pour vérifier que les interactions fonctionnent.

---

## Partie 3 : Sécurisation avec un tunnel SSH

### 1. Serveur SSH

Le serveur OpenSSH est installé sur la VM et activé au démarrage.

### 2. Création du tunnel

Depuis le client Windows (PowerShell), un tunnel est ouvert avec `ssh -L`. Il relie le port 5902 du client au port 5902 du serveur, en utilisant l'adresse de la VM et le compte `aminata`. Le terminal reste ouvert. Dans le client VNC, la connexion se fait ensuite sur `localhost:5902` au lieu de l'adresse de la VM.

Le tunnel est un tuyau opaque entre le client et le serveur : tout ce qui y passe est chiffré par SSH.

![Tunnel SSH pour VNC](images/Capture%20d%27%C3%A9cran%202026-11-27%20151510.jpg)

RealVNC affiche l'avertissement « Unencrypted connection » : il ne voit pas le chiffrement du tunnel SSH situé en dessous. Cet avertissement est normal.

### 3. Vérification du chiffrement

Le journal d'authentification du serveur (`/var/log/auth.log`) est consulté. Les lignes `Accepted publickey for aminata ... ssh2` et `session opened for user aminata` prouvent que la connexion est passée par SSH.

![Journal d'authentification SSH affiché dans le navigateur](images/WhatsApp%20Image%202026-11-21%20at%2015.54.57.jpeg)

---

## Partie 4 : noVNC (accès par navigateur)

### 1. Installation de noVNC et websockify

Les paquets `git` et `python3-pip` sont installés. Le dépôt noVNC est cloné dans `/opt`.

![Clonage de noVNC](images/WhatsApp%20Image%202026-11-21%20at%2015.53.21.jpeg)

![Contenu du dossier noVNC](images/WhatsApp%20Image%202026-11-21%20at%2015.53.28.jpeg)

Websockify est ensuite installé avec pip. L'option `--break-system-packages` est nécessaire sur Ubuntu récent, qui protège les paquets Python du système.

![Installation de websockify](images/WhatsApp%20Image%202026-11-21%20at%2015.26.18.jpeg)

### 2. Lancement du proxy

Le serveur VNC écoute sur le port 5902, donc le script `novnc_proxy` du dossier `/opt/noVNC/utils` est lancé avec cette cible. Le proxy écoute sur le port **6080** et affiche l'adresse à ouvrir dans le navigateur.

![Lancement de novnc_proxy](images/Capture%20d%27%C3%A9cran%202026-11-27%20151119.png.jpg)

### 3. Accès direct

Dans le navigateur, on ouvre la page `vnc.html` du serveur sur le port 6080, on clique sur **Connecter**, puis on saisit le mot de passe VNC.

![Page d'accueil noVNC](images/WhatsApp%20Image%202026-11-21%20at%2015.47.32.jpeg)

### 4. Accès sécurisé par tunnel SSH

Un tunnel SSH relie le port 6080 du client au port 6080 du serveur. Le navigateur ouvre alors `http://localhost:6080/vnc.html`, et tout le trafic passe par le tunnel chiffré.

![Tunnel SSH pour noVNC](images/WhatsApp%20Image%202026-11-21%20at%2015.47.19.jpeg)

Le bureau s'affiche dans le navigateur, avec un terminal ouvert dans la session distante.

![Bureau affiché dans le navigateur](images/WhatsApp%20Image%202026-11-21%20at%2015.54.57.jpeg)

---

## Partie 5 : Démarrage automatique au redémarrage

Pour que VNC et noVNC démarrent seuls, deux services systemd sont créés :

- un service pour le serveur VNC, lancé pour l'utilisateur `aminata` sur l'écran `:2` ;
- un service pour le proxy noVNC, qui démarre après le serveur VNC et pointe vers le port 5902, avec redémarrage automatique en cas d'échec.

Les deux services sont activés, la machine est redémarrée, puis leur état est vérifié : ils doivent être en `active (running)`.

---

## Questions de réflexion

### Quelle est l'utilité de websockify dans l'architecture de noVNC ?

Un navigateur ne sait parler qu'en HTTP et en WebSocket, alors qu'un serveur VNC parle le protocole RFB sur une connexion TCP brute. Websockify joue le rôle d'interprète entre deux personnes qui ne parlent pas la même langue : il traduit les WebSockets du navigateur en TCP pour le serveur VNC, et inversement.

### Quelles sont les différences entre noVNC et les autres clients VNC standards ?

noVNC est un client écrit en HTML5 et JavaScript qui s'exécute dans le navigateur, sans installation, et qui a besoin de websockify pour joindre le serveur. Un client standard (RealVNC Viewer, TigerVNC Viewer) est un programme natif à installer, qui se connecte directement au serveur en RFB.

### Quels sont les avantages et inconvénients de noVNC par rapport à une application VNC native ?

**Avantages :**
- Fonctionne sur tout appareil disposant d'un navigateur, sans rien installer.
- Traverse facilement les pare-feux, car il passe par un seul port web (6080).
- Multiplateforme par nature.

**Inconvénients :**
- Un peu moins performant qu'un client natif.
- Ajoute un composant supplémentaire à installer et à maintenir (websockify).
- Sans HTTPS ni tunnel SSH, le trafic circule en clair.

---

## Conclusion

Le TP a permis de mettre en place un accès distant au bureau Linux avec VNC, puis avec noVNC depuis un navigateur, en chiffrant les échanges grâce à un tunnel SSH. Sur Ubuntu 26.04, deux adaptations ont été nécessaires par rapport au sujet : utiliser l'écran `:2` car `:1` était occupé, et forcer X11 dans `xstartup` car la session graphique par défaut est Wayland.

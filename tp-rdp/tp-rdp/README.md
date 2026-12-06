# TP : Configuration et utilisation de Remote Desktop Protocol (RDP)

| | |
|---|---|
| **Établissement** | École Supérieure Polytechnique (ESP), UCAD, Dakar |
| **Filière** | L3 GLSI : Services Réseaux Avancés |
| **Enseignant** | Dr GUEYE |
| **Année universitaire** | 2025-2026 |
| **Étudiante** | Aminata |

---

## Sommaire

1. [Objectif](#1-objectif)
2. [Environnement de travail](#2-environnement-de-travail)
3. [Partie 1 : Activer le Bureau à distance sur Windows](#3-partie-1--activer-le-bureau-à-distance-sur-le-serveur-windows)
4. [Partie 2 : Connexion avec le client Windows (mstsc)](#4-partie-2--connexion-avec-le-client-windows-mstsc)
5. [Partie 3 : Connexion avec un client Linux (Remmina)](#5-partie-3--connexion-avec-un-client-linux-remmina)
6. [Partie 4 : Serveur RDP de VirtualBox (VRDE)](#6-partie-4--serveur-rdp-de-virtualbox-vrde)
7. [Complément : serveur xrdp et accès par tunnel SSH](#7-complément--serveur-xrdp-et-accès-par-tunnel-ssh)
8. [Problèmes rencontrés et solutions](#8-problèmes-rencontrés-et-solutions)
9. [Sécurité](#9-sécurité)
10. [Conclusion](#10-conclusion)

---

## 1. Objectif

Configurer et utiliser le protocole RDP (Remote Desktop Protocol, port TCP 3389) pour accéder à un ordinateur à distance de manière sécurisée, avec un client Windows et un client Linux.

---

## 2. Environnement de travail

Le TP est réalisé sur une **seule machine physique** qui héberge une machine virtuelle. Pour le réseau, la VM se comporte comme un second poste.

| Élément | Valeur |
|---|---|
| Machine physique (serveur RDP Windows) | Windows 11 Professionnel, nom `DESKTOP-N4JNQIG`, IP `192.168.1.9` |
| Comptes utilisés | `HP` (administrateur), `tprdp` (utilisateur du Bureau à distance) |
| Machine virtuelle | Ubuntu sous VirtualBox, IP `192.168.1.73`, carte réseau en accès par pont |
| Client Windows | `mstsc` (Connexion Bureau à distance) |
| Client Linux | Remmina |
| Serveur RDP de VirtualBox | VRDE, port `3390` |
| Serveur RDP sous Ubuntu | xrdp, port `3389` (dans la VM) |

---

## 3. Partie 1 : Activer le Bureau à distance sur le serveur Windows

### 3.1 Vérification de la version de Windows

Le serveur RDP exige l'édition **Pro, Entreprise ou Éducation** : la version Famille ne peut pas servir de serveur RDP. La machine utilisée est sous **Windows 11 Professionnel**, version 26H2.

![Informations sur Windows : édition Windows 11 Professionnel](images/01_edition_windows.jpeg)

*Figure 1 : Édition de Windows (Paramètres > Système > À propos de).*

![Fenêtre À propos de Windows](images/02_a_propos_windows.jpeg)

*Figure 2 : Fenêtre « À propos de Windows » (Windows 11 Professionnel, version 26H2).*

### 3.2 Activation du Bureau à distance

*Paramètres > Système > Bureau à distance* : l'interrupteur est placé sur **Activé**. Le nom du PC (`DESKTOP-N4JNQIG`) est relevé pour la connexion, ainsi que son adresse IP (`192.168.1.9`).

![Bureau à distance activé](images/03_bureau_distance_active.jpeg)

*Figure 3 : Bureau à distance activé, avec le nom du PC et l'accès aux utilisateurs du Bureau à distance.*

![Résultat de la commande ipconfig](images/04_ipconfig_serveur.jpeg)

*Figure 4 : Résultat de `ipconfig` : adresse IPv4 `192.168.1.9` de la carte Wi-Fi du serveur Windows.*

### 3.3 Autorisation des utilisateurs

Par défaut, seuls les administrateurs peuvent se connecter. Le compte `HP` est administrateur et a déjà accès. Le compte `tprdp` est ajouté via **Utilisateurs du Bureau à distance > Ajouter**. Chaque compte utilisé en RDP doit avoir un mot de passe.

![Utilisateurs du Bureau à distance](images/05_utilisateurs_bureau_distance.jpeg)

*Figure 5 : Utilisateurs autorisés à se connecter à distance (HP et tprdp).*

### 3.4 Vérification du pare-feu

*Panneau de configuration > Pare-feu Windows Defender > Autoriser une application ou fonctionnalité* : la règle **Bureau à distance** est cochée pour les réseaux **privé** et **public**.

![Règle Bureau à distance dans le pare-feu](images/06_pare_feu_bureau_distance.jpeg)

*Figure 6 : « Bureau à distance » autorisé dans le pare-feu Windows (réseaux privé et public).*

---

## 4. Partie 2 : Connexion avec le client Windows (mstsc)

Le client `mstsc` est lancé avec `Win + R`, puis `mstsc`. Dans le champ **Ordinateur**, on saisit l'adresse et le port du serveur RDP, puis on saisit un compte autorisé.

> **Remarque :** un seul poste Windows étant disponible (et Windows refusant qu'un PC se connecte en RDP à lui-même), la connexion avec `mstsc` est réalisée vers le **serveur RDP de la machine virtuelle Ubuntu** (VRDE, voir la partie 4).

### 4.1 Options de connexion

Le bouton **Afficher les options** donne accès à plusieurs onglets.

**Affichage** : résolution de la session et profondeur de couleur (ici 1280 par 800 pixels, qualité optimale 32 bits).

![Onglet Affichage de mstsc](images/07_mstsc_affichage.jpeg)

*Figure 7 : Onglet « Affichage » : résolution et profondeur de couleur.*

**Ressources locales** : partage du son, du clavier, des imprimantes et du presse-papiers (cochés ici). Le bouton **Autres** permet aussi de partager des lecteurs locaux, utile pour transférer des fichiers.

![Onglet Ressources locales de mstsc](images/08_mstsc_ressources_locales.jpeg)

*Figure 8 : Onglet « Ressources locales » : imprimantes et presse-papiers partagés.*

**Expérience** : choix de la qualité de connexion selon la bande passante (ici, détection automatique).

![Onglet Expérience de mstsc](images/09_mstsc_experience.jpeg)

*Figure 9 : Onglet « Expérience » : qualité de la connexion.*

### 4.2 Prise de contrôle à distance

Une fois connecté à `127.0.0.1:3390`, le bureau Ubuntu de la VM s'affiche dans la fenêtre « Connexion Bureau à distance ». Les applications, les fichiers et le terminal sont utilisables comme sur la machine locale.

![Bureau Ubuntu affiché dans mstsc](images/10_mstsc_vers_vm.jpeg)

*Figure 10 : Connexion `mstsc` vers `127.0.0.1:3390` : le bureau Ubuntu de la VM est affiché.*

---

## 5. Partie 3 : Connexion avec un client Linux (Remmina)

### 5.1 Installation

Sur la VM Ubuntu :

```bash
sudo apt update
sudo apt install remmina remmina-plugin-rdp
```

![Installation de Remmina](images/11_installation_remmina.jpeg)

*Figure 11 : Installation de Remmina et du plugin RDP (déjà à la version la plus récente).*

### 5.2 Configuration de la connexion

Nouvelle connexion dans Remmina avec les paramètres suivants :

| Paramètre | Valeur |
|---|---|
| Protocole | RDP : Remote Desktop Protocol |
| Serveur | `192.168.1.9` |
| Nom d'utilisateur | `tprdp` (ou `hp`) |
| Mot de passe | mot de passe du compte |
| Domaine | `desktop-n4jnqig` |

Remmina est lancé avec un fichier Kerberos minimal, qui évite une attente d'environ une minute (voir la section 8) :

```bash
cat > ~/krb5-vide.conf << 'EOF'
[libdefaults]
    dns_lookup_kdc = false
    dns_lookup_realm = false
EOF

KRB5_CONFIG=~/krb5-vide.conf remmina
```

### 5.3 Authentification

Le serveur Windows répond, et Remmina affiche la fenêtre de saisie des paramètres d'authentification (nom d'utilisateur, mot de passe, domaine). Les identifiants du compte autorisé y sont saisis.

![Fenêtre d'authentification de Remmina](images/12_remmina_authentification.jpeg)

*Figure 12 : Remmina connecté à `192.168.1.9` : saisie des paramètres d'authentification.*

Windows 11 Pro n'autorise qu'**une seule session interactive à la fois**. Quand la session distante s'ouvre, l'écran physique du PC est verrouillé. Déverrouiller le PC ferme la session distante.

Si un utilisateur est déjà connecté sur le PC, Windows affiche le message ci-dessous : répondre **Oui** déconnecte la session locale.

![Message : un autre utilisateur est connecté](images/13_remmina_autre_utilisateur.png)

*Figure 13 : « Un autre utilisateur est actuellement connecté. Si vous continuez, il sera déconnecté. »*

---

## 6. Partie 4 : Serveur RDP de VirtualBox (VRDE)

VirtualBox peut offrir un accès distant aux machines virtuelles via RDP, grâce au serveur **VRDE**.

### 6.1 Configuration du serveur

*Configuration de la VM > Affichage > Bureau à distance* : le serveur est activé, avec le port RDP, la méthode de sécurité TLS et l'authentification « Aucune ».

![Configuration VRDE avec le port 3389](images/14_vrde_port_3389.jpeg)

*Figure 14 : Configuration du serveur VRDE avec le port par défaut `3389`.*

Le port `3389` étant déjà utilisé par le Bureau à distance de Windows, le port du VRDE est changé en **`3390`**.

| Paramètre | Valeur |
|---|---|
| Activer le serveur | coché |
| Port du serveur | `3390` |
| Méthode de sécurité | TLS |
| Méthode d'authentification | Aucune |
| Délai d'authentification | 5000 |

![Configuration VRDE avec le port 3390](images/15_vrde_port_3390.jpeg)

*Figure 15 : Configuration du serveur VRDE avec le port `3390`.*

### 6.2 Test de bon fonctionnement

La VM est démarrée (le serveur VRDE n'existe que pendant son exécution), puis `mstsc` se connecte sur `127.0.0.1:3390`. Le résultat est visible sur la figure 10 : le bureau Ubuntu s'affiche dans la fenêtre « Connexion Bureau à distance ».

---

## 7. Complément : serveur xrdp et accès par tunnel SSH

En plus du VRDE, un serveur RDP est installé **dans** Ubuntu avec **xrdp** : il ouvre une session Linux distincte, alors que le VRDE partage l'écran de la VM.

### 7.1 Installation et configuration de xrdp

```bash
sudo apt install xrdp
sudo nano /etc/xrdp/xrdp.ini
sudo systemctl restart xrdp
sudo systemctl status xrdp
```

![Installation de xrdp](images/16_installation_xrdp.jpeg)

*Figure 16 : Installation du paquet `xrdp`.*

Le service est actif (`active (running)`) et écoute sur le port `3389` de la VM.

![Configuration et état du service xrdp](images/17_xrdp_configuration_status.jpeg)

*Figure 17 : Édition de `xrdp.ini`, redémarrage et état du service xrdp.*

### 7.2 Accès sécurisé par un tunnel SSH

Pour ne pas exposer le port RDP sur le réseau, la connexion passe par un **tunnel SSH**. Depuis le PC Windows, le port local `13389` est redirigé vers le port `3389` de la VM :

```bash
ssh -L 13389:localhost:3389 aminata@192.168.1.73
```

Tant que cette session SSH reste ouverte, `mstsc` se connecte à `localhost:13389` : le trafic RDP circule chiffré dans le tunnel SSH.

![Tunnel SSH vers la VM](images/18_tunnel_ssh.png)

*Figure 18 : Création du tunnel SSH `-L 13389:localhost:3389` vers la VM Ubuntu.*

La fenêtre de connexion de xrdp s'affiche alors : on choisit la session (Xorg), puis on saisit le nom d'utilisateur et le mot de passe du compte Ubuntu.

![Écran de connexion xrdp](images/19_xrdp_connexion.jpeg)

*Figure 19 : Écran de connexion xrdp, atteint à travers le tunnel SSH.*

---

## 8. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| Longue attente (environ 1 minute) à la connexion depuis Remmina, puis échec de la liaison | Le client cherche d'abord un serveur Kerberos (`Cannot find KDC`), absent car le PC n'est pas dans un domaine | Fichier `krb5-vide.conf` (voir 5.2), ou option `/auth-pkg-list:'!kerberos'` avec FreeRDP |
| Session distante fermée juste après son ouverture | Une seule session interactive par compte sous Windows 11 Pro : une connexion locale coupe la session distante | Ne pas utiliser le PC pendant le test, ou utiliser un compte dédié (`tprdp`) |
| L'écran physique se verrouille à la connexion | Le client (la VM) tourne sur la même machine que le serveur | Comportement normal de Windows ; déverrouiller le PC ferme la session distante |
| `mstsc` : « ne peut pas se connecter à l'ordinateur distant » | VM éteinte, ou port non indiqué (`3389` par défaut) | Démarrer la VM et saisir `127.0.0.1:3390` |
| Le VRDE ne peut pas écouter sur le port 3389 | Port déjà occupé par le Bureau à distance de Windows | Utiliser le port `3390` pour le VRDE |
| `Unsupported command line syntax` avec FreeRDP | Espace après les deux-points dans l'option (`/auth-pkg-list: '!kerberos'`) | Écrire l'option collée à sa valeur |

---

## 9. Sécurité

- **NLA (Network Level Authentication)** : l'utilisateur s'authentifie avant l'ouverture de la session, ce qui limite l'exposition du serveur. Elle ne doit être désactivée qu'à titre de test sur un réseau local.
- **Mot de passe obligatoire** : Windows refuse les connexions RDP pour un compte sans mot de passe.
- **Authentification du VRDE** : la méthode « Aucune » utilisée pour le test n'exige aucun identifiant. Les méthodes `External` ou `Guest` sont plus adaptées à un usage réel.
- **Tunnel SSH** : encapsuler RDP dans SSH chiffre le trafic et évite d'exposer le port `3389` sur le réseau.
- **Pare-feu** : seuls les ports nécessaires sont ouverts (3389 pour Windows, 3390 pour le VRDE).
- **Exposition** : un port RDP ne doit pas être exposé directement sur Internet ; un VPN ou un tunnel SSH est préférable.

---

## 10. Conclusion

Le TP a permis d'activer et de vérifier un serveur RDP sous Windows 11 Pro, d'utiliser le client `mstsc` (options d'affichage, de ressources locales et d'expérience) pour accéder à une machine virtuelle via le serveur RDP de VirtualBox, d'installer Remmina comme client Linux, et de mettre en place un accès sécurisé par tunnel SSH vers un serveur xrdp. Les difficultés rencontrées (recherche Kerberos, session unique de Windows 11 Pro, conflit de port) ont fait mieux comprendre le déroulement d'une connexion RDP : joignabilité du port, négociation de sécurité, authentification, puis ouverture de la session.

---

## Structure du dépôt

```
.
├── README.md
└── images/
    ├── 01_edition_windows.jpeg
    ├── 02_a_propos_windows.jpeg
    ├── 03_bureau_distance_active.jpeg
    ├── 04_ipconfig_serveur.jpeg
    ├── 05_utilisateurs_bureau_distance.jpeg
    ├── 06_pare_feu_bureau_distance.jpeg
    ├── 07_mstsc_affichage.jpeg
    ├── 08_mstsc_ressources_locales.jpeg
    ├── 09_mstsc_experience.jpeg
    ├── 10_mstsc_vers_vm.jpeg
    ├── 11_installation_remmina.jpeg
    ├── 12_remmina_authentification.jpeg
    ├── 13_remmina_autre_utilisateur.png
    ├── 14_vrde_port_3389.jpeg
    ├── 15_vrde_port_3390.jpeg
    ├── 16_installation_xrdp.jpeg
    ├── 17_xrdp_configuration_status.jpeg
    ├── 18_tunnel_ssh.png
    └── 19_xrdp_connexion.jpeg
```

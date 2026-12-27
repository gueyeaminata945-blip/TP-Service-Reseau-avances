# TP : Partage de ressources en environnement hétérogène, SMB/CIFS et Samba

| | |
|---|---|
| **Établissement** | École Supérieure Polytechnique (ESP), UCAD, Dakar |
| **Filière** | Licence 3 GLSI |
| **Matière** | Services Réseaux Avancé |
| **Enseignant** | Dr Kéba GUEYE |
| **Année universitaire** | 2026-2027 |
| **Étudiante** | Aminata |
| **Date de réalisation** | 26 décembre 2026 |

---

## Sommaire

1. [Objectifs](#1-objectifs)
2. [Environnement et maquette](#2-environnement-et-maquette)
3. [Rappel théorique : le protocole SMB](#3-rappel-théorique--le-protocole-smb)
4. [Partie 1 : Préparation de Windows et de la VM](#4-partie-1--préparation-de-windows-et-de-la-vm)
5. [Partie 2 : Création du partage Windows](#5-partie-2--création-du-partage-windows)
6. [Partie 3 : Groupe et utilisateurs locaux Windows](#6-partie-3--groupe-et-utilisateurs-locaux-windows)
7. [Partie 4 : Accès au partage Windows depuis Linux](#7-partie-4--accès-au-partage-windows-depuis-linux)
8. [Partie 5 : Permissions de partage et permissions NTFS](#8-partie-5--permissions-de-partage-et-permissions-ntfs)
9. [Partie 6 : Montage sécurisé avec mount.cifs](#9-partie-6--montage-sécurisé-avec-mountcifs)
10. [Partie 7 : Partager un dossier Linux vers Windows avec Samba](#10-partie-7--partager-un-dossier-linux-vers-windows-avec-samba)
11. [Réponses aux questions du sujet](#11-réponses-aux-questions-du-sujet)
12. [Constats de sécurité](#12-constats-de-sécurité)
13. [Difficultés rencontrées](#13-difficultés-rencontrées)
14. [Conclusion](#14-conclusion)

---

## 1. Objectifs

- Expliquer le rôle de SMB, la différence entre SMB1/CIFS, SMB2 et SMB3, et les ports utilisés.
- Configurer un poste Windows 11 comme serveur de fichiers : profil réseau, pare-feu, vérification de SMBv1, partage, permissions de partage et NTFS.
- Gérer les utilisateurs et groupes locaux Windows en PowerShell.
- Accéder à un partage Windows depuis Linux (`smbclient`, `mount.cifs`) avec des identifiants protégés.
- Publier un partage Linux vers Windows avec Samba.
- Observer les protections de sécurité des deux côtés (signature, chiffrement, moindre privilège).

---

## 2. Environnement et maquette

Le TP est réalisé sur une **seule machine physique** (Windows 11) qui héberge une machine virtuelle Ubuntu en **accès par pont** : la VM reçoit une adresse de la box dans le même sous-réseau que le PC, et les deux machines communiquent directement.

| Machine | Système | Interface | Adresse (DHCP) | Rôle |
|---|---|---|---|---|
| **PC-WIN** (`DESKTOP-N4JNQIG`) | Windows 11 Professionnel | Wi-Fi | `192.168.1.27` | Serveur SMB (parties 2 à 6), client (partie 7) |
| **VM** (`aminata-VirtualBox`) | Ubuntu, VirtualBox, accès par pont | `enp0s3` | `192.168.1.46` | Client CIFS (parties 4 à 6), serveur Samba (partie 7) |

Les adresses viennent du DHCP de la box : elles ont changé entre deux séances (le PC était en `192.168.1.9` lors d'un TP précédent). Elles sont donc relevées au début de chaque séance.

| Élément | Côté Windows | Côté Linux / Samba |
|---|---|---|
| Groupe | `GRP_Etudiants` | `glsi` |
| Utilisateurs | `Aminata`, `Ibra` (comptes locaux) | `Khouma` (compte Linux et compte Samba) |
| Dossier partagé | `C:\Partages\Projets` (partage `Projets`) | `/srv/samba/partage` (partage `partage`) |

---

## 3. Rappel théorique : le protocole SMB

**SMB** (Server Message Block) est le protocole de partage de fichiers et d'imprimantes de Windows : un client envoie des requêtes (ouvrir, lire, écrire), un serveur les exécute et répond. **CIFS** désigne la version historique SMB 1.0, aujourd'hui abandonnée parce que vulnérable (EternalBlue, WannaCry). Le terme survit dans les outils Linux (`mount -t cifs`, `cifs-utils`).

**Transport.** SMB moderne circule directement sur **TCP 445**. L'ancien mode passe par NetBIOS : 137/UDP, 138/UDP et **139/TCP**, à éviter et à filtrer.

**Dialectes.**

| Version | Apparue avec | Apports | Statut |
|---|---|---|---|
| SMB 1.0 / CIFS | Windows NT / 2000 | Protocole historique, très bavard | À désactiver partout |
| SMB 2.0 / 2.1 | Vista / Windows 7 | Moins de commandes, meilleures performances | Acceptable |
| SMB 3.0 / 3.0.2 | Windows 8 / Server 2012 | Chiffrement AES, multicanal | Recommandé |
| SMB 3.1.1 | Windows 10 / Server 2016 | Intégrité de pré-authentification | Cible du TP |

**Déroulé d'une session.** Au `NEGOTIATE`, le client propose ses dialectes et le serveur retient le plus élevé qu'ils ont en commun.

| Étape | Rôle | Contrôle |
|---|---|---|
| Connexion TCP | Ouverture de la connexion vers le port 445 | Réseau, pare-feu |
| `NEGOTIATE` | Choix du dialecte, annonce des capacités | |
| `SESSION_SETUP` | **Authentification** (NTLMv2 en groupe de travail) | Compte et mot de passe |
| `TREE_CONNECT` | Connexion à un partage `\\serveur\partage` | **Permissions de partage** |
| `CREATE` | Ouverture d'un fichier ou d'un dossier | **Permissions NTFS** |
| `READ` / `WRITE` | Lecture et écriture | |

**Deux niveaux de permissions.** L'accès effectif à travers le réseau est l'intersection des permissions de partage et des permissions NTFS : la plus restrictive s'applique toujours. Côté Samba, les équivalents sont `valid users` / `read only` (partage) et les droits Unix du dossier (NTFS).

**Signature et chiffrement.** La **signature** garantit l'intégrité des messages, le **chiffrement** (SMB 3) garantit leur confidentialité. Ce sont deux protections distinctes.

---

## 4. Partie 1 : Préparation de Windows et de la VM

### 4.1 Vérifications sur Windows

PowerShell en administrateur :

```powershell
ipconfig
Get-NetConnectionProfile | Select-Object InterfaceAlias, NetworkCategory
Get-Service LanmanServer
Get-NetTCPConnection -LocalPort 445 -State Listen
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol, EnableSMB2Protocol
```

![Préparation de Windows](images/01_preparation_windows.jpeg)

*Figure 1 : Adresse du PC, profil réseau, service Serveur, port 445 et protocoles SMB.*

Résultats :

- La carte Wi-Fi a l'adresse `192.168.1.27/24`, passerelle `192.168.1.1`.
- Le profil du Wi-Fi est **`Private`** : le partage de fichiers n'est autorisé que sur un réseau privé. Un profil `Public` bloquerait les connexions.
- Le service `LanmanServer` est **`Running`** et le port **445** est en **`Listen`**.
- `EnableSMB1Protocol` vaut **`False`** et `EnableSMB2Protocol` vaut **`True`** : SMBv1 est désactivé. `EnableSMB2Protocol` couvre SMB 2 **et** SMB 3.

Les adresses IPv6 globales de la carte Wi-Fi sont masquées sur la capture.

### 4.2 Outils côté Linux

```bash
sudo apt update && sudo apt install -y cifs-utils smbclient netcat-openbsd nmap
```

![Installation des outils](images/02_installation_outils_linux.jpeg)

*Figure 2 : Outils clients SMB sur la VM (`cifs-utils`, `smbclient`, `netcat-openbsd`, `nmap`).*

Le test de la première étape du protocole, la connexion TCP vers le port 445, réussit : `nc -zv 192.168.1.27 445` répond `succeeded`. Le réseau, le profil privé, la règle de pare-feu `SMB-In` et le service sont donc corrects.

---

## 5. Partie 2 : Création du partage Windows

Un **partage** est un dossier publié sous un nom : les clients demandent `\\PC\Projets` et non `C:\Partages\Projets`. Il a **sa propre liste de permissions**, distincte de celle du dossier (NTFS).

```powershell
New-Item -Path "C:\Partages\Projets" -ItemType Directory
New-SmbShare -Name "Projets" -Path "C:\Partages\Projets" -Description "Partage TP L3 GLSI" -FullAccess "$env:COMPUTERNAME\$env:USERNAME" -FolderEnumerationMode AccessBased
```

![Création du dossier et du partage](images/03_creation_partage_projets.jpeg)

*Figure 3 : Création du dossier `C:\Partages\Projets` et du partage `Projets`.*

L'option `-FolderEnumerationMode AccessBased` n'affiche à chaque utilisateur que les fichiers et dossiers auxquels il a accès.

```powershell
Get-SmbShare
Get-SmbShareAccess -Name "Projets"
icacls "C:\Partages\Projets"
```

![Inventaire des partages et droits initiaux](images/04_inventaire_partages_icacls_initial.jpeg)

*Figure 4 : Partages existants, permissions de partage et droits NTFS initiaux du dossier.*

Observations :

- `Get-SmbShare` liste `Projets` à côté des partages administratifs `ADMIN$`, `C$` et `IPC$`.
- `Get-SmbShareAccess` : seul le compte `DESKTOP-N4JNQIG\HP` a accès, en `Full`.
- `icacls` montre le niveau NTFS, qui est **autre chose**. Le dossier a **hérité** de `C:\` des droits trop larges : `Utilisateurs authentifiés` en modification (`(I)(M)`). Le niveau NTFS ne restreint donc rien pour l'instant.

---

## 6. Partie 3 : Groupe et utilisateurs locaux Windows

On donne les droits à un **groupe**, pas à des personnes. Pour une connexion réseau, les comptes doivent être des **comptes locaux avec mot de passe** : un compte Microsoft ou un mot de passe vide échoue avec `NT_STATUS_LOGON_FAILURE`.

```powershell
New-LocalGroup -Name "GRP_Etudiants" -Description "Etudiants L3 GLSI - acces au partage Projets"
```

![Création du groupe](images/05_creation_groupe.jpeg)

*Figure 5 : Création du groupe `GRP_Etudiants`.*

Les mots de passe sont saisis **de façon masquée** (`-AsSecureString`), pour ne pas rester visibles dans l'historique PowerShell :

```powershell
$password = Read-Host "Mot de passe" -AsSecureString
New-LocalUser -Name "Aminata" -Password $password -FullName "Etudiant L3 GLSI" -Description "Compte TP SMB"
$password = Read-Host "Mot de passe" -AsSecureString
New-LocalUser -Name "Ibra" -Password $password -FullName "Etudiant L3 GLSI" -Description "Compte TP SMB"
```

![Création des utilisateurs](images/06_creation_utilisateurs.jpeg)

*Figure 6 : Création des comptes `Aminata` et `Ibra` avec saisie masquée du mot de passe.*

```powershell
Add-LocalGroupMember -Group "GRP_Etudiants" -Member "Aminata","Ibra"
Get-LocalGroupMember -Group "GRP_Etudiants"
```

![Membres du groupe](images/07_membres_du_groupe.jpeg)

*Figure 7 : Les deux comptes sont membres du groupe (source `Local`).*

Le préfixe `DESKTOP-N4JNQIG\` devant les comptes est important : pour un compte local, le « domaine » est le **nom de l'ordinateur**. Côté Linux, il faut le donner avec l'option `-W`.

Permission **de partage** accordée au groupe, au niveau `Change` (lire, écrire, supprimer) :

```powershell
Grant-SmbShareAccess -Name "Projets" -AccountName "$env:COMPUTERNAME\GRP_Etudiants" -AccessRight Change -Force
Get-SmbShareAccess -Name "Projets"
```

![Permission de partage du groupe](images/08_permissions_partage_groupe.jpeg)

*Figure 8 : `HP` en `Full` et `GRP_Etudiants` en `Change` sur le partage.*

```powershell
net user Aminata
net user Ibra
```

![Propriétés des comptes](images/09_net_user.jpeg)

*Figure 9 : Les comptes sont actifs et appartiennent au groupe local `GRP_Etudiants`. (La commande `net user bra` est une faute de frappe : le compte s'appelle `Ibra`.)*

---

## 7. Partie 4 : Accès au partage Windows depuis Linux

### 7.1 Observer le serveur : ports, dialectes et signature

Le scan complet des ports montre que le serveur écoute sur **445** (`microsoft-ds`) **et sur 139** (`netbios-ssn`) : le port 139 est l'ancien transport NetBIOS, inutile avec SMB moderne.

```bash
nmap -Pn -p 139,445 192.168.1.27
nmap -Pn -p 445 --script smb-protocols,smb2-security-mode 192.168.1.27
```

![Dialectes et signature](images/10_nmap_dialectes_signature.jpeg)

*Figure 10 : Dialectes `2.0.2`, `2.1`, `3.0`, `3.0.2`, `3.1.1` ; signature « enabled and required ».*

- Aucun dialecte SMB 1 n'est annoncé : cela confirme, côté réseau, que SMBv1 est désactivé.
- La **signature est obligatoire** : le serveur refuse toute session qui ne signe pas ses messages.

### 7.2 S'authentifier et lister les partages

```bash
smbclient -L //192.168.1.27 -U Aminata -W DESKTOP-N4JNQIG
```

![Liste des partages](images/11_smbclient_liste_partages.jpeg)

*Figure 11 : `smbclient -L` liste `ADMIN$`, `C$`, `IPC$` et `Projets`.*

`smbclient -L` se connecte au partage `IPC$` pour demander la liste : même pour lister, il faut s'authentifier. Le message « SMB1 disabled -- no workgroup available » est normal.

### 7.3 Première écriture

```bash
echo "Rapport depuis linux" > rapport.txt
smbclient //192.168.1.27/Projets -U Aminata -W DESKTOP-N4JNQIG -m SMB3
```

![Première écriture dans le partage](images/12_smbclient_premiere_ecriture.jpeg)

*Figure 12 : `ls`, puis `put rapport.txt` : l'écriture réussit.*

L'écriture réussit alors qu'aucun droit NTFS n'a été donné au groupe : c'est l'héritage de `C:\` (`Utilisateurs authentifiés : Modification`, figure 4) qui laisse passer. Le niveau NTFS est trop large, et seul le partage protège. C'est ce qu'on corrige dans la partie suivante.

---

## 8. Partie 5 : Permissions de partage et permissions NTFS

### 8.1 Resserrer le NTFS : lecture seule pour le groupe

```powershell
Get-ChildItem C:\Partages\Projets
(Get-Acl C:\Partages\Projets\rapport.txt).Owner
Remove-Item C:\Partages\Projets\rapport.txt
icacls "C:\Partages\Projets" /inheritance:d
icacls "C:\Partages\Projets" /remove:g "*S-1-5-11"
icacls "C:\Partages\Projets" /remove:g "*S-1-5-32-545"
icacls "C:\Partages\Projets" /grant "DESKTOP-N4JNQIG\GRP_Etudiants:(OI)(CI)R"
icacls "C:\Partages\Projets"
```

![NTFS : héritage coupé et lecture seule](images/13_ntfs_heritage_lecture_seule.jpeg)

*Figure 13 : Propriétaire du fichier, coupure de l'héritage, retrait des droits trop larges et lecture seule pour le groupe.*

- Le **propriétaire** de `rapport.txt` est `DESKTOP-N4JNQIG\Aminata` : un fichier créé à distance appartient au compte authentifié en SMB.
- `/inheritance:d` détache le dossier de `C:\` en **copiant** les droits hérités, qu'on peut alors retirer un par un.
- `/remove:g` retire `Utilisateurs authentifiés` (`S-1-5-11`) et `Utilisateurs` (`S-1-5-32-545`), désignés par leur identifiant (SID), qui ne dépend pas de la langue de Windows.
- Il ne reste que Administrateurs et Système en contrôle total, et le groupe en lecture : c'est le **moindre privilège**.

### 8.2 Écriture refusée : le partage laisse entrer, le NTFS refuse

```bash
smbclient //192.168.1.27/Projets -U Aminata -W DESKTOP-N4JNQIG -m SMB3
```

![Écriture refusée](images/14_ecriture_refusee.jpeg)

*Figure 14 : `ls` fonctionne, mais `put rapport.txt` échoue avec `NT_STATUS_ACCESS_DENIED opening remote file \rapport.txt`.*

### 8.3 Modification pour le groupe : l'écriture réussit

```powershell
icacls "C:\Partages\Projets" /grant:r "DESKTOP-N4JNQIG\GRP_Etudiants:(OI)(CI)M"
```

![NTFS : modification pour le groupe](images/15_ntfs_modification.jpeg)

*Figure 15 : `/grant:r` remplace la lecture par la modification (`M`) pour le groupe.*

![Écriture réussie](images/16_ecriture_reussie.jpeg)

*Figure 16 : `put rapport.txt` réussit, le fichier de 21 octets apparaît dans le partage.*

![Fichier côté Windows](images/17_fichier_cote_windows.jpeg)

*Figure 17 : Le fichier est bien arrivé sur le disque Windows (`Get-ChildItem`).*

Avec le second compte, sur un autre fichier :

![Écriture avec le compte Ibra](images/18_ecriture_ibra.jpeg)

*Figure 18 : `Ibra` dépose `rapport_ibra.txt` : le droit vient du **groupe**, pas d'un compte particulier.*

### 8.4 Tableau récapitulatif

| Situation | Partage | NTFS | Étape qui échoue | Résultat |
|---|---|---|---|---|
| NTFS hérité de `C:\` (trop large) | `Change` | modification pour tous | aucune | écriture réussie (figure 12) |
| Groupe en lecture seule | `Change` | `R` | `CREATE` | `NT_STATUS_ACCESS_DENIED` (figure 14) |
| Groupe en modification | `Change` | `M` | aucune | écriture réussie (figures 16 et 18) |

Les droits d'un utilisateur sont lus dans son jeton de sécurité **au moment de la connexion** : retirer un compte d'un groupe n'agit qu'à sa prochaine connexion.

---

## 9. Partie 6 : Montage sécurisé avec mount.cifs

`smbclient` fonctionne en espace utilisateur (programme interactif). `mount -t cifs` utilise le **module noyau `cifs.ko`** : le partage devient un dossier du système de fichiers, utilisable par n'importe quel programme.

### 9.1 Fichier d'identifiants

Un mot de passe écrit dans la commande serait visible dans l'historique du shell, dans la liste des processus et, s'il était dans `/etc/fstab`, par tous les utilisateurs. On le place donc dans un fichier lisible par `root` seul :

```bash
sudo mkdir -p /mnt/partage_win
sudo nano /root/.smbcred-win
sudo chown root:root /root/.smbcred-win
sudo chmod 600 /root/.smbcred-win
sudo ls -l /root/.smbcred-win
```

Le fichier contient `username=Aminata`, `password=<mot_de_passe>` et `domain=DESKTOP-N4JNQIG`.

![Fichier d'identifiants protégé](images/19_fichier_identifiants.jpeg)

*Figure 19 : Fichier en `-rw-------` (`600`), propriétaire `root`.*

### 9.2 Montage

```bash
sudo mount -t cifs //192.168.1.27/Projets /mnt/partage_win -o credentials=/root/.smbcred-win,vers=3.1.1,uid=$(id -u),gid=$(id -g),file_mode=0664,dir_mode=0775
```

![Commande de montage](images/20_commande_montage.jpeg)

*Figure 20 : Commande de montage (une seule ligne, sans `\`), le mot de passe `sudo` est demandé.*

| Option | Rôle |
|---|---|
| `credentials=` | Fichier d'identifiants |
| `vers=3.1.1` | **Impose** ce dialecte : le montage échoue plutôt que de retomber sur une version plus faible |
| `uid=`, `gid=` | Utilisateur Linux auquel les fichiers *apparaissent* appartenir |
| `file_mode`, `dir_mode` | Droits Unix *affichés* |

### 9.3 Vérification

```bash
mount | grep cifs
df -hT /mnt/partage_win
ls -l /mnt/partage_win
echo "Ajout" >> /mnt/partage_win/rapport.txt
```

![Vérification du montage](images/21_montage_verification.jpeg)

*Figure 21 : Montage en `vers=3.1.1`, compte `Aminata`, domaine `DESKTOP-N4JNQIG` ; le mot de passe n'apparaît pas.*

```powershell
Get-SmbSession | Select-Object ClientComputerName, ClientUserName, Dialect, NumOpens
Get-Content C:\Partages\Projets\rapport.txt
```

![Session SMB côté Windows](images/22_get_smbsession.jpeg)

*Figure 22 : Côté serveur, le client `192.168.1.46` est authentifié en `Aminata`, dialecte 3.1.1 ; le fichier contient l'ajout fait depuis Linux.*

À retenir :

- Le propriétaire et les droits affichés côté Linux sont **cosmétiques** : `rapport_ibra.txt`, créé par le compte Windows `Ibra`, apparaît comme appartenant à l'utilisateur Linux (figure 21). Ce qui autorise réellement une action, c'est l'identité Windows utilisée pour monter (`Aminata`) et les droits NTFS correspondants.
- Toute personne qui peut lire le point de montage agit sur Windows avec les droits d'`Aminata` : on monte avec un compte au droit minimal.
- `_netdev` et `nofail` seraient nécessaires pour un montage automatique dans `/etc/fstab`, et l'adresse DHCP du PC (qui change) rendrait la ligne fragile : une réservation DHCP dans la box est la solution propre.

---

## 10. Partie 7 : Partager un dossier Linux vers Windows avec Samba

**Samba** est l'implémentation libre de SMB pour Linux. Le démon `smbd` joue pour Linux le rôle de `LanmanServer` pour Windows : il écoute sur le port 445.

### 10.1 Installation

```bash
sudo apt install -y samba
smbd -V
```

![Installation de Samba](images/23_installation_samba.jpeg)

*Figure 23 : Installation du paquet `samba`.*

![Version de Samba](images/24_version_samba.jpeg)

*Figure 24 : Samba version 4.23.6.*

### 10.2 Groupe et utilisateur Samba

Samba utilise **sa propre base de mots de passe** (`tdbsam`) : l'utilisateur doit exister comme compte Linux (propriété des fichiers) **et** comme compte Samba (authentification NTLM).

```bash
sudo groupadd glsi
sudo useradd -M -s /usr/sbin/nologin -G glsi Khouma
sudo smbpasswd -a Khouma
sudo pdbedit -L
```

![Utilisateur Samba](images/25_utilisateur_samba.jpeg)

*Figure 25 : Le compte `Khouma` apparaît dans la base Samba (`pdbedit -L`). La première tentative `snbpasswd` est une faute de frappe (« command not found »), corrigée ensuite.*

Le compte n'a pas de dossier personnel (`-M`) ni de shell (`nologin`) : c'est un compte de service qui sert seulement à s'authentifier en SMB.

### 10.3 Dossier de partage avec bit setgid

```bash
sudo mkdir -p /srv/samba/partage
sudo chown root:glsi /srv/samba/partage
sudo chmod 2770 /srv/samba/partage
ls -ld /srv/samba/partage
```

![Dossier de partage](images/26_dossier_setgid.jpeg)

*Figure 26 : `drwxrws--- root glsi` : le `s` du groupe est le **bit setgid**, les autres utilisateurs n'ont aucun droit.*

### 10.4 Configuration de Samba

`/etc/samba/smb.conf` :

```ini
[global]
   workgroup = WORKGROUP
   server string = Serveur Samba L3 GLSI
   server role = standalone server
   security = user
   map to guest = Never
   server min protocol = SMB2_10
   log file = /var/log/samba/log.%m
   max log size = 1000
   load printers = no
   printcap name = /dev/null
   disable spoolss = yes

[partage]
   comment = Partage Linux pour postes Windows
   path = /srv/samba/partage
   browseable = yes
   read only = no
   valid users = @glsi
   force group = glsi
   create mask = 0660
   directory mask = 2770
```

| Paramètre | Rôle |
|---|---|
| `security = user` | Authentification par nom d'utilisateur et mot de passe Samba |
| `map to guest = Never` | Aucune connexion invité, même pour un utilisateur inconnu |
| `server min protocol = SMB2_10` | Refuse SMB1 et SMB 2.0.2 |
| `valid users = @glsi` | Seuls les membres du groupe `glsi` peuvent se connecter (permission de partage) |
| `force group = glsi` | Les fichiers créés appartiennent au groupe `glsi` |
| `create mask` / `directory mask` | Droits maximaux des fichiers et dossiers créés |

### 10.5 Vérification et démarrage

```bash
testparm -s
sudo systemctl restart smbd
sudo systemctl enable smbd
sudo systemctl status smbd --no-pager
sudo ss -tlnp | grep smbd
```

![Vérification de la configuration](images/27_testparm.jpeg)

*Figure 27 : `testparm` : « Loaded services file OK ». L'avertissement sur le nom NetBIOS est sans conséquence : le nom d'hôte `aminata-VirtualBox` dépasse les 15 caractères du vieux transport NetBIOS.*

![Service smbd](images/28_service_smbd.jpeg)

*Figure 28 : `smbd` est `active (running)`, « ready to serve connections ».*

![Ports de Samba](images/29_ports_samba.jpeg)

*Figure 29 : Samba écoute sur les ports **445** et **139**, en IPv4 et en IPv6.*

### 10.6 Test en local sur la VM

```bash
smbclient -L //localhost -U Khouma
echo "Deposer depuis Linux" > /tmp/test-linux.txt
smbclient //localhost/partage -U Khouma -c "put /tmp/test-linux.txt test-linux.txt; ls"
```

![Test local de Samba](images/30_test_local_samba.jpeg)

*Figure 30 : Le partage `partage` est listé, et `test-linux.txt` (21 octets) est déposé.*

Le second nom (`test-linux.txt`) après le chemin local indique le nom du fichier **dans le partage** : sans lui, `smbclient` chercherait à créer `\tmp\test-linux.txt`, chemin qui n'existe pas dans le partage.

### 10.7 Accès depuis Windows

```powershell
Test-NetConnection 192.168.1.46 -Port 445
net use * /delete /y
net use S: "\\192.168.1.46\partage" /user:Khouma *
Set-Content -Path S:\depuis-windows.txt -Value "Cree depuis Windows"
Get-ChildItem S:\
Get-SmbConnection | Format-Table ServerName, ShareName, Dialect, Signed, Encrypted
```

![Accès depuis Windows](images/31_acces_depuis_windows.jpeg)

*Figure 31 : Port 445 joignable, lecteur `S:` monté, fichier créé depuis Windows, connexion en dialecte 3.1.1, `Signed True`, `Encrypted False`.*

- `net use * /delete /y` évite l'erreur 1219 : Windows garde **une seule identité par serveur**.
- `Signed True` : les messages sont signés. `Encrypted False` : le contenu circule **en clair** (signé seulement). C'est la différence entre intégrité et confidentialité.

### 10.8 Vérification côté Linux

```bash
sudo ls -l /srv/samba/partage
sudo smbstatus
```

![Fichiers et sessions Samba](images/32_ls_et_smbstatus.jpeg)

*Figure 32 : Les fichiers appartiennent à `Khouma` et au groupe `glsi` ; `smbstatus` montre le client `192.168.1.27`, `SMB3_11`, signature `AES-128-CMAC`, sans chiffrement.*

---

## 11. Réponses aux questions du sujet

### Q1. Pourquoi un même poste peut-il être à la fois client et serveur SMB ? Quels composants jouent chaque rôle ?

SMB décrit un échange de demandes et de réponses : il définit un **rôle** (celui qui demande, celui qui répond), pas un type de machine. Le client initie la connexion vers le port 445, le serveur écoute sur ce port et répond. Ce sont deux composants logiciels distincts, qui peuvent donc tourner en même temps sur la même machine.

| | Rôle client | Rôle serveur |
|---|---|---|
| **Windows** | service *Station de travail* (`LanmanWorkstation`) | service *Serveur* (`LanmanServer`) |
| **Linux** | module noyau `cifs.ko` (utilisé par `mount -t cifs`) et outil `smbclient` | démon `smbd` (Samba) |

Dans ce TP, le PC a été serveur du partage `Projets` puis client du partage Samba de la VM, et la VM a joué les deux rôles en sens inverse. `smbclient` fonctionne en espace utilisateur, `cifs.ko` fait partie du noyau.

### Q2. Que montre `Get-SmbShareAccess -Name Projets` ? Pourquoi `-FolderEnumerationMode AccessBased` améliore-t-il la confidentialité ?

La commande montre, pour chaque compte, le **type** (`Allow` ou `Deny`) et le **droit** (`Read`, `Change` ou `Full`) des permissions **de partage**, qui ne s'appliquent qu'aux accès par le réseau et ne disent rien du NTFS. Ici : `HP` en `Full` et `GRP_Etudiants` en `Change` (figure 8).

Sans `AccessBased`, un utilisateur voit les noms de **tous** les fichiers et dossiers du partage, même ceux qu'il ne peut pas ouvrir. Or un nom est déjà une information : voir un dossier nommé par exemple « Salaires » ou « Direction » révèle son existence. Avec `AccessBased`, chaque utilisateur ne voit que ce à quoi il a accès, ce qui protège la confidentialité des noms.

### Q3. La connexion réussit mais l'écriture est refusée, alors que le partage accorde « Modifier » au groupe. Quel est le second niveau de permission qui bloque ?

C'est le niveau des permissions **NTFS** du dossier. Le partage donne `Change` au groupe : la connexion au partage (`TREE_CONNECT`) est acceptée, ce qui explique que `ls` fonctionne. Mais lors de l'ouverture du fichier en écriture (`CREATE`), Windows vérifie les droits NTFS, qui n'accordent alors que la lecture : l'accès est refusé.

L'accès effectif est l'**intersection** des deux niveaux : `Change` ∩ lecture = **lecture**. La permission la plus restrictive s'applique toujours. C'est ce qu'on observe à la figure 14 (`NT_STATUS_ACCESS_DENIED opening remote file \rapport.txt` avec le NTFS en `R`), puis à la figure 16 (écriture réussie après `M`).

### Q4. Pourquoi `depuis-windows.txt` appartient-il au groupe `glsi` et non au groupe principal de `Khouma` ? Que se passerait-il sans `force group` ni bit setgid si un second utilisateur voulait le modifier ?

Deux mécanismes agissent ensemble :

- le **bit setgid** du dossier (`2770`, le `s` de `drwxrws---`) fait hériter aux nouveaux fichiers le **groupe du dossier** (`glsi`) ;
- `force group = glsi` fait agir `smbd` avec ce groupe pour toutes les opérations sur le partage.

Sans eux, le fichier prendrait le **groupe principal de son créateur**, c'est-à-dire un groupe privé `Khouma`. Avec `create mask = 0660`, seuls `Khouma` (propriétaire) et ce groupe privé pourraient écrire. Un second utilisateur, même membre de `glsi`, serait dans la catégorie « autres », qui n'a aucun droit : sa modification échouerait avec `NT_STATUS_ACCESS_DENIED`. Tous les membres pourraient entrer dans le partage, mais chacun ne pourrait modifier que ses propres fichiers.

---

## 12. Constats de sécurité

Observations faites pendant le TP, en lien avec le tableau des menaces du sujet :

| Menace | Constat dans ce TP | Figure |
|---|---|---|
| Exploitation de SMBv1 | SMBv1 est désactivé (`EnableSMB1Protocol False`) et aucun dialecte SMB1 n'est annoncé par le scan | 1, 10 |
| Partage trop permissif | Le NTFS hérité de `C:\` donnait la modification à tous les comptes authentifiés ; l'héritage a été coupé et les droits n'ont été donnés qu'à un **groupe** | 4, 13, 15 |
| Identifiants en clair | Mots de passe saisis de façon masquée ; fichier d'identifiants en `600`, propriétaire `root` | 6, 19 |
| Accès invité / anonyme | `map to guest = Never` et `valid users = @glsi` côté Samba | 27 |
| Interception et altération | **Signature obligatoire** côté Windows (« enabled and required ») ; messages signés (`Signed True`, `AES-128-CMAC`) ; le **chiffrement n'est pas activé** (`Encrypted False`) | 10, 31, 32 |
| Exposition des ports | Le **port 139** (NetBIOS) est ouvert sur Windows et sur Samba : il serait à filtrer, car SMB moderne n'utilise que le 445 | 29 |

---

## 13. Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| L'adresse du PC a changé entre deux séances | Attribution par DHCP | Relever les adresses à chaque séance ; réservation DHCP dans la box pour un montage permanent |
| `nmap` : « Failed to resolve "445" » | Espace après la virgule dans `-p 139, 445` | Écrire `-p 139,445` sans espace |
| `mount: mauvaise utilisation` | Nom de dossier avec un tiret (`partage-win`) au lieu du tiret bas, et `\` laissé en milieu de ligne | Taper la commande sur une seule ligne, avec `/mnt/partage_win` |
| `ls: ... Aucun fichier ou répertoire de ce type` | Chemin relatif (`srv/samba/partage`) au lieu du chemin absolu | Écrire `/srv/samba/partage` |
| `Permission non accordée` sur `/srv/samba/partage` | Droits `drwxrws---` : seuls `root` et le groupe `glsi` ont accès | Utiliser `sudo` |
| `sudo: 'snbpasswd': command not found` | Faute de frappe sur `smbpasswd` | Corriger la commande |
| `ssh: Could not resolve hostname` | Syntaxe inversée (`adresse@utilisateur`) | Écrire `utilisateur@adresse` |
| La VM a plusieurs interfaces dans le même sous-réseau | Plusieurs cartes en accès par pont | Désigner `enp0s3` comme adresse de la VM |

---

## 14. Conclusion

Ce TP a permis de mettre en place le partage de fichiers dans les deux sens entre Windows 11 et Linux. Côté Windows, un partage a été créé et restreint à un groupe grâce aux **deux niveaux de permissions** (partage et NTFS), dont les effets ont été observés à chaque étape du protocole : l'entrée dans le partage au `TREE_CONNECT`, l'ouverture des fichiers au `CREATE`. Côté Linux, le montage `mount.cifs` avec un fichier d'identifiants protégé et le serveur Samba, avec son groupe, son bit setgid et sa propre base de mots de passe, ont montré que les mêmes notions existent sous un autre nom.

Les mesures confirment un socle correct (SMBv1 désactivé, SMB 3.1.1 négocié, signature des messages) et deux points à améliorer : le port NetBIOS 139 resté ouvert, et l'absence de chiffrement du contenu.

---

## Structure du dépôt

```
.
├── README.md
└── images/
    ├── 01_preparation_windows.jpeg
    ├── 02_installation_outils_linux.jpeg
    ├── ...
    └── 32_ls_et_smbstatus.jpeg
```

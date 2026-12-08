# TP : Serveur DHCP avec ISC Kea, baux stockés dans MariaDB

**Cours :** Services Réseaux Avancés, L3 GLSI, DGI-ESP 2026-2027
**Environnement :** deux machines virtuelles sous VirtualBox reliées par un réseau interne
**Serveur :** Ubuntu 26.04.1 LTS, Kea 3.0.3, MariaDB
**Client :** Debian 13 (trixie)

---

## Objectif

Installer un serveur DHCP avec Kea, lui faire distribuer des adresses à un client, réserver une adresse fixe pour une machine précise grâce à son adresse MAC, stocker les baux dans une base MySQL (MariaDB) et les interroger par l'API REST.

Un serveur DHCP fonctionne comme un guichet d'accueil dans un hôtel : à son arrivée, un client sans chambre demande à la cantonade « qui peut me loger ? », le guichet lui propose une chambre, le client l'accepte, puis le guichet confirme et note le numéro dans son registre. Ce registre, ce sont les baux, et ici il est tenu dans une base de données.

## Plan d'adressage

| Élément | Valeur |
|---|---|
| Réseau | 192.168.10.0/24, réseau interne VirtualBox `intnet` |
| Serveur DHCP | 192.168.10.1 (interface `enp0s3`) |
| Plage distribuée | 192.168.10.100 à 192.168.10.200 |
| Réservation | MAC `08:00:27:50:de:18` vers 192.168.10.50 |
| Passerelle annoncée | 192.168.10.1 |
| DNS annoncés | 1.1.1.1 et 8.8.8.8 |
| Domaine | glsi.local |
| Durée du bail | 3600 secondes |

L'adresse réservée, 192.168.10.50, est volontairement en dehors de la plage : aucun autre client ne peut la recevoir par hasard.

---

## Partie 1 : Installation de Kea

Les paquets `kea-dhcp4-server` et `kea-admin` sont installés avec leurs dépendances (`kea-common`, la bibliothèque cliente MySQL, etc.).

![Installation de Kea](images/01-installation-kea.jpeg)

---

## Partie 2 : Base de données MariaDB

### 1. Base et utilisateur

Une base `kea` et un utilisateur `kea` ayant tous les droits sur cette base sont créés dans MariaDB. La commande `SHOW DATABASES` confirme la présence de la base.

![Base kea créée](images/02-base-kea.jpeg)

### 2. Création des tables de Kea

L'outil `kea-admin db-init` prépare la structure de la base. Ici, il signale que la base contient déjà toutes les tables de Kea (`dhcp4_…`, `dhcp6_…`, ainsi que les tables de baux), ce qui montre que le schéma est bien en place.

![Initialisation du schéma](images/03-db-init.jpeg)

La commande `kea-admin db-version` renvoie la version du schéma, **30.0**, preuve que la base est exploitable par Kea.

![Version du schéma](images/04-db-version.jpeg)

### 3. Écoute de MariaDB

Dans `/etc/mysql/mariadb.conf.d/50-server.cnf`, la ligne `bind-address` est réglée sur `0.0.0.0` pour que MariaDB écoute sur toutes les interfaces.

![Paramètre bind-address](images/05-bind-address.jpeg)

MariaDB est ensuite redémarré. systemd affiche un avertissement indiquant que le fichier de service a changé sur le disque : ce n'est pas une erreur, il suffit de lui demander de recharger sa configuration.

![Redémarrage de MariaDB](images/06-restart-mariadb.jpeg)

Le port 3306 est bien en écoute.

![Port 3306 en écoute](images/07-port-3306.jpeg)

---

## Partie 3 : Configuration du serveur Kea

Le fichier `/etc/kea/kea-dhcp4.conf` est rédigé au format JSON. Il contient :

- l'interface d'écoute `enp0s3` ;
- la bibliothèque `libdhcp_mysql.so`, indispensable avec Kea 3.0 pour utiliser MySQL comme backend de baux ;
- la base de baux MySQL (base `kea`, utilisateur `kea`, hôte `127.0.0.1`, port 3306) ;
- les durées : bail de 3600 s, renouvellement à 900 s, rebind à 1800 s ;
- le sous-réseau 192.168.10.0/24 avec sa plage, la passerelle, les DNS et le domaine.

Comme le fichier contient le mot de passe de la base, ses droits sont restreints : propriétaire `root`, groupe `_kea`, accès en lecture seule pour le groupe et aucun accès pour les autres.

### Validation de la syntaxe

La commande `kea-dhcp4 -t` vérifie le fichier sans démarrer le serveur. Le résultat ne contient aucune erreur : le sous-réseau 192.168.10.0/24 est chargé, Kea écoute sur `enp0s3` et la bibliothèque MySQL se charge correctement.

![Test de la configuration](images/08-test-configuration.jpeg)

### Démarrage

Le service est activé au démarrage puis relancé. La première tentative échoue à cause d'une faute de frappe dans le nom du service, corrigée ensuite. Le service est alors `active`.

![Démarrage de Kea](images/09-demarrage-kea.jpeg)

Le journal confirme que Kea ouvre la base MySQL (le mot de passe y est masqué par des étoiles) puis démarre : `DHCP4_STARTED`, version 3.0.3.

![Journal : base MySQL et démarrage](images/10-journal-mysql.jpeg)

---

## Partie 4 : Réservation et API de contrôle

La configuration est complétée par :

- une **réservation** : le client dont la MAC est `08:00:27:50:de:18` reçoit toujours 192.168.10.50 ;
- un **socket de contrôle** (`/run/kea/kea4-ctrl-socket`) ;
- la bibliothèque `libdhcp_lease_cmds.so`, qui fournit les commandes sur les baux, comme `lease4-get-all`.

Le nouveau fichier est de nouveau testé : aucune erreur, et les deux bibliothèques (`libdhcp_mysql.so` et `libdhcp_lease_cmds.so`) se chargent sans problème.

![Test avec réservation et bibliothèque d'API](images/11-test-reservation-api.jpeg)

---

## Partie 5 : Cycle DORA

Le client est branché sur le même réseau interne `intnet` que le serveur. On libère d'abord son adresse, puis on relance une demande avec `dhclient`.

Le cycle DORA se déroule en quatre messages :

1. **Discover** : le client, sans adresse, cherche un serveur en diffusion générale.
2. **Offer** : le serveur propose une adresse.
3. **Request** : le client accepte l'offre.
4. **Ack** : le serveur confirme le bail.

### Côté client

Le client affiche les quatre étapes et obtient **192.168.10.50**, l'adresse réservée (hors de la plage 100 à 200), avec un renouvellement dans 821 secondes.

![Côté client avec dhclient](images/14-client-dhclient.jpeg)

### Côté serveur : journal de Kea

Le journal de Kea montre la demande du client identifié par sa MAC `08:00:27:50:de:18`, puis l'offre de l'adresse 192.168.10.50.

![Journal de Kea pendant le cycle DORA](images/12-journal-dora.jpeg)

### Côté réseau : tcpdump

Sur le serveur, `tcpdump` sur l'interface `enp0s3`, filtré sur les ports 67 et 68, montre les requêtes DHCP du client et les réponses du serveur 192.168.10.1.

![Capture avec tcpdump](images/15-tcpdump.jpeg)

### Côté réseau : Wireshark

Avec le filtre `bootp`, Wireshark affiche la séquence complète : le **Release** de l'ancienne adresse, puis **Discover**, **Offer**, **Request** et **ACK**. Le Discover part de `0.0.0.0` vers `255.255.255.255`, tandis que l'Offer et l'ACK viennent du serveur 192.168.10.1 vers 192.168.10.50.

![Cycle DORA dans Wireshark](images/16-wireshark-dora.jpeg)

Le détail du paquet Offer prouve la réservation : l'adresse proposée (`Your (client) IP address`) est 192.168.10.50 et l'adresse MAC du client est `08:00:27:50:de:18`. Wireshark remplace le début `08:00:27` par le nom du fabricant, `PCSSystemtec`, qui désigne la carte virtuelle de VirtualBox.

![Détail de l'Offer](images/17-wireshark-offer.jpeg)

---

## Partie 6 : Baux stockés dans MariaDB

Une requête SQL sur la table `lease4` de la base `kea` affiche le bail créé : adresse 192.168.10.50, MAC `08002750DE18`, nom de machine `amina` et date d'expiration. Les baux sont donc bien enregistrés dans la base de données et non en mémoire.

![Bail dans la base MariaDB](images/13-bail-mariadb.jpeg)

---

## Partie 7 : API REST

L'agent de contrôle `kea-ctrl-agent` est installé. Il reçoit les requêtes HTTP sur le port 8000 de la machine locale, et les transmet à Kea par le socket de contrôle. Il est protégé par l'utilisateur `kea-api`, dont le mot de passe est enregistré dans `/etc/kea/kea-api-password`. Le service est `active (running)`. Le journal signale que cet agent est déclaré obsolète dans Kea 3.0 : c'est un simple avertissement, il fonctionne normalement.

![Agent de contrôle actif](images/18-kea-ctrl-agent.jpeg)

La commande `lease4-get-all` est envoyée en HTTP avec `curl`. La réponse contient `"result": 0` et le texte `1 IPv4 lease(s) found.`, avec les détails du bail : adresse 192.168.10.50, MAC `08:00:27:50:de:18`, nom `amina`, sous-réseau 1 et durée de 3600 s.

![Réponse de l'API lease4-get-all](images/19-api-lease4.jpeg)

---

## Problèmes rencontrés et solutions

**Avertissement au redémarrage de MariaDB.** systemd signalait que le fichier de service avait changé. Il suffit de lui demander de recharger sa configuration, puis de relancer le service.

**Le client ne recevait aucune offre.** Les Discover arrivaient bien sur le serveur (visibles dans Wireshark), mais Kea ne répondait pas. Kea n'écoute que sur une interface qui possède une adresse du sous-réseau. L'adresse 192.168.10.1/24 avait été ajoutée à la main sur `enp0s3` et disparaît à chaque redémarrage. Après l'avoir remise, puis redémarré Kea, le cycle DORA a fonctionné.

**Isolation du réseau.** Un serveur DHCP répond à toute machine de son réseau. Pour ne pas perturber les autres appareils du réseau domestique, les deux machines sont placées sur un réseau interne VirtualBox, fermé sur l'extérieur.

**Accès au serveur sans Internet.** Le réseau interne coupe l'accès à Internet et à SSH. Une seconde carte réseau en mode réseau privé hôte a permis de se connecter en SSH depuis Windows, et une carte NAT temporaire a servi à installer les paquets manquants (Wireshark, `kea-ctrl-agent`, et `isc-dhcp-client` sur le client).

**Bibliothèques de Kea 3.0.** Avec cette version, le stockage MySQL et les commandes sur les baux demandent de charger explicitement `libdhcp_mysql.so` et `libdhcp_lease_cmds.so` dans la configuration.

---

## Conclusion

Le serveur Kea distribue des adresses sur le réseau 192.168.10.0/24, réserve 192.168.10.50 à la machine de MAC `08:00:27:50:de:18`, stocke ses baux dans MariaDB et expose son état par une API REST. Le cycle DORA a été observé côté client, dans le journal du serveur, avec tcpdump et avec Wireshark, et le client réservé reçoit bien l'adresse fixée.

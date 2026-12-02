# Compte rendu du TP : Accès noVNC pour le contrôle à distance via un navigateur web

| | |
|---|---|
| **Établissement** | DGI-ESP / UCAD |
| **Classe** | L3 GLSI |
| **Module** | Services Réseaux Avancés |
| **Année** | 2026-2027 |
| **Professeur** | Dr. Kéba GUEYE |
| **Réalisé par** | Khady Diaw |

> Les captures d'écran se trouvent dans ce dépôt, numérotées dans l'ordre des étapes du TP.

## Sommaire

1. [Introduction](#introduction)
2. [Définitions](#définitions)
3. [Environnement de travail](#environnement-de-travail)
4. [Étape 1 : installation du serveur VNC et de noVNC](#étape-1--installation-du-serveur-vnc-et-de-novnc)
5. [Étape 2 : configuration du serveur VNC](#étape-2--configuration-du-serveur-vnc)
6. [Étape 3 : lancer noVNC et configurer le service web](#étape-3--lancer-novnc-et-configurer-le-service-web)
7. [Étape 5 : sécuriser la connexion avec un tunnel SSH](#étape-5--sécuriser-la-connexion-avec-un-tunnel-ssh)
8. [Étape 6 : tests et vérification](#étape-6--tests-et-vérification)
9. [Questions de réflexion](#questions-de-réflexion)
10. [Adaptations par rapport à l'énoncé](#adaptations-par-rapport-à-lénoncé)
11. [Conclusion](#conclusion)

---

## Introduction

Dans le TP précédent, l'accès au bureau Linux nécessitait d'installer un **client VNC** (TigerVNC Viewer) sur la machine cliente. **noVNC** supprime ce besoin : c'est un client VNC écrit en **JavaScript**, qui fonctionne **dans un navigateur web**. Il suffit d'ouvrir une page web pour afficher et contrôler le bureau distant, depuis n'importe quel appareil équipé d'un navigateur.

Un navigateur ne peut pas parler directement au serveur VNC. noVNC s'appuie donc sur **Websockify**, un intermédiaire installé sur le serveur, qui fait le lien entre le navigateur et le serveur VNC.

L'objectif du TP est d'installer noVNC et Websockify, d'accéder au bureau de la machine Linux depuis un navigateur, de sécuriser cet accès avec un tunnel SSH, puis de vérifier le comportement du service après un redémarrage.

## Définitions

| Terme | Définition |
|---|---|
| **noVNC** | Client VNC en HTML et JavaScript, qui s'exécute dans un navigateur web, sans installation |
| **Websockify** | Proxy qui convertit les WebSockets du navigateur en connexion TCP vers le serveur VNC. Il sert aussi les pages web de noVNC |
| **WebSocket** | Protocole du web qui garde une connexion ouverte dans les deux sens entre le navigateur et un serveur, pour échanger des données en continu |
| **Proxy** | Programme intermédiaire qui reçoit des connexions et les retransmet vers une autre destination |
| **RFB** | *Remote Framebuffer*, le protocole utilisé par VNC pour transmettre l'image de l'écran |
| **Serveur VNC** | Programme qui partage un bureau graphique (ici TigerVNC, sur l'écran virtuel `:2`) |
| **git clone** | Commande qui télécharge une copie complète d'un dépôt Git (ici, le code de noVNC sur GitHub) |
| **pip / apt** | `pip` installe des paquets Python ; `apt` installe les paquets fournis et maintenus par Ubuntu |
| **HTTP / HTTPS** | Protocole du web, sans chiffrement (HTTP) ou chiffré par un certificat TLS (HTTPS) |
| **Tunnel SSH** | Redirection d'un port à travers une connexion SSH : le trafic voyage à l'intérieur de SSH, donc chiffré |
| **Service systemd** | Programme déclaré auprès de `systemd`, le gestionnaire de démarrage de Linux, pour être lancé automatiquement au démarrage |

## Environnement de travail

| Rôle | Machine | Utilisateur | Adresse IP |
|---|---|---|---|
| Serveur (VNC, Websockify, noVNC) | VM Ubuntu 24.04 (VirtualBox, accès par pont) | `khadyja` | 192.168.1.10 |
| Client | Windows 11 Professionnel, navigateur Google Chrome | — | 192.168.1.67 |

| Logiciel | Version |
|---|---|
| TigerVNC Server | 1.13.1 |
| XFCE | 4.18 |
| noVNC | 1.7.0 |
| Websockify | 0.10.0 |

---

## Étape 1 : installation du serveur VNC et de noVNC

### 1. Mise à jour du système

```bash
sudo apt update && sudo apt upgrade -y
```

`apt update` récupère la liste à jour des paquets, puis `apt upgrade` installe les nouvelles versions ; `-y` répond « oui » automatiquement. Cette mise à jour a notamment installé un nouveau noyau Linux, pris en compte au redémarrage de l'étape 6.

### 2. Installation du serveur VNC

```bash
sudo apt install tigervnc-standalone-server -y
```

TigerVNC était déjà installé et configuré avec XFCE lors du TP VNC : la commande confirme simplement qu'il est présent.

### 3. Installation de noVNC

```bash
sudo apt install git -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
cd /opt/noVNC
```

| Commande | Rôle |
|---|---|
| `sudo apt install git -y` | Installe **Git**, l'outil qui permet de télécharger le code de noVNC depuis GitHub |
| `cd /opt` | Se place dans `/opt`, le dossier prévu pour les logiciels ajoutés à la main |
| `sudo git clone …` | Télécharge le dépôt noVNC dans `/opt/noVNC` (`sudo` est nécessaire car `/opt` appartient à l'administrateur) |
| `cd /opt/noVNC` | Entre dans le dossier téléchargé |

La commande `ls` montre le contenu du dossier, en particulier :
- `vnc.html` : la page web du client noVNC ;
- `utils` : le dossier qui contient le script de lancement `novnc_proxy` ;
- `app` et `core` : le code JavaScript du client VNC.

### 4. Installation de Websockify

L'énoncé propose :

```bash
sudo apt install python3-pip -y
sudo pip3 install websockify
```

`python3-pip` installe `pip`, le gestionnaire de paquets Python. Cependant, sur Ubuntu 24.04, `sudo pip3 install` est **bloqué** (erreur `externally-managed-environment`) : Ubuntu protège le Python du système, car des paquets installés par `pip` pourraient remplacer ceux dont dépendent les outils d'Ubuntu. La méthode recommandée est d'installer la version de Websockify **empaquetée par Ubuntu** :

```bash
sudo apt install websockify -y
```

Websockify est alors installé dans `/usr/bin/websockify`, et `noVNC` le détecte automatiquement.

---

## Étape 2 : configuration du serveur VNC

### 1. Lancer une session VNC

```bash
vncserver :2
vncserver -list
```

J'utilise l'écran `:2` (port **5902**), comme dans le TP VNC, car l'écran `:1` est déjà occupé par la session graphique d'Ubuntu. Le mot de passe VNC a été défini lors du TP VNC. `vncserver -list` confirme qu'une session tourne sur l'écran 2, port 5902.

### 2. Configurer le fichier xstartup

Le fichier `~/.vnc/xstartup` choisit le bureau lancé dans l'écran VNC. Il a été configuré lors du TP VNC, avec une version adaptée à TigerVNC 1.13 et à Ubuntu 24.04 (le fichier de l'énoncé, avec `startxfce4 &`, ne démarre pas la session XFCE dans cet environnement) :

```bash
#!/bin/bash
xrdb $HOME/.Xresources
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
unset WAYLAND_DISPLAY
export XDG_SESSION_TYPE=x11
export GDK_BACKEND=x11
exec dbus-launch --exit-with-session startxfce4
```

| Ligne | Rôle |
|---|---|
| `unset SESSION_MANAGER`, `unset DBUS_SESSION_BUS_ADDRESS` | Effacent les variables héritées de la session GNOME, pour que XFCE crée sa propre session |
| `unset WAYLAND_DISPLAY`, `export XDG_SESSION_TYPE=x11`, `export GDK_BACKEND=x11` | Obligent les programmes à s'afficher en **X11** (le système d'affichage de l'écran VNC) et non en Wayland (celui de GNOME) |
| `exec dbus-launch --exit-with-session startxfce4` | Lance XFCE avec son propre bus D-Bus ; sans `&`, le script reste actif tant que le bureau est ouvert |

Je l'ai vérifié avec `cat ~/.vnc/xstartup`, et `ls -l` confirme qu'il est **exécutable** (`-rwxrwxr-x`), comme le demande `chmod +x ~/.vnc/xstartup`.

### 3. Redémarrer la session VNC

```bash
vncserver -kill :2
vncserver :2
ss -tlnp | grep 5902
```

Le serveur est arrêté puis relancé. Contrairement à la connexion directe du TP VNC, je **n'utilise pas** l'option `-localhost no` : le serveur écoute uniquement sur **127.0.0.1:5902**. En effet, avec noVNC, c'est Websockify, installé **sur la même machine**, qui se connecte au serveur VNC par `localhost`. Le serveur VNC n'a donc pas besoin d'être accessible depuis le réseau, ce qui est plus sûr.

---

## Étape 3 : lancer noVNC et configurer le service web

### 1. Lancer Websockify pour le tunneling

```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902
```

- `./utils/novnc_proxy` : script de lancement de noVNC, qui démarre Websockify ;
- `--vnc localhost:5902` : adresse du serveur VNC à joindre (port 5902 au lieu du 5901 de l'énoncé).

Le terminal affiche :

| Message | Signification |
|---|---|
| `Using installed websockify at /usr/bin/websockify` | noVNC utilise le Websockify installé avec `apt` |
| `Listen on :6080` | Websockify attend les navigateurs sur le port **6080** |
| `Web server. Web root: /opt/noVNC` | Il sert aussi les pages web du dossier noVNC |
| `proxying from :6080 to localhost:5902` | Il relaie le port 6080 vers le serveur VNC |
| `No SSL/TLS support (no cert file)` | Aucun certificat : l'accès se fait en **HTTP**, sans chiffrement |

La commande reste au premier plan : le terminal doit rester ouvert tant que noVNC est utilisé, et `Ctrl + C` l'arrête.

### 2. Accéder à noVNC via le navigateur

Dans Chrome, sur Windows :

```
http://192.168.1.10:6080/vnc.html
```

La page de noVNC s'affiche. Chrome indique **« Non sécurisé »**, et noVNC affiche un bandeau rappelant que la connexion n'utilise pas HTTPS : c'est la conséquence de l'absence de certificat. Après un clic sur **Connect** et la saisie du mot de passe VNC, le **bureau XFCE** de la VM s'affiche dans l'onglet du navigateur, sans aucun logiciel installé sur Windows.

Le menu latéral de noVNC propose plusieurs réglages, notamment :
- **Mode de mise à l'échelle → Mise à l'échelle locale** : adapte le bureau à la taille de la fenêtre ;
- **Mode partagé** : permet à plusieurs utilisateurs d'afficher la même session ;
- **Afficher uniquement** : affiche le bureau sans permettre de le contrôler.

---

## Étape 5 : sécuriser la connexion avec un tunnel SSH

*(L'énoncé ne contient pas d'étape 4.)*

### 1. Création du tunnel

Sur Windows, dans le Terminal :

```powershell
ssh -L 6080:localhost:6080 khadyja@192.168.1.10
```

| Élément | Signification |
|---|---|
| `-L` | Redirection de port **locale** |
| `6080` (premier) | Port ouvert sur **Windows** : l'entrée du tunnel |
| `localhost:6080` | Destination vue **depuis le serveur** : Websockify |
| `khadyja@192.168.1.10` | Compte et adresse du serveur SSH |

La fenêtre doit rester ouverte pendant toute l'utilisation du tunnel.

### 2. Accès à noVNC par le tunnel

```
http://localhost:6080/vnc.html
```

`localhost` désigne cette fois **Windows lui-même**. Le trajet devient : Chrome → port 6080 de Windows → **tunnel SSH chiffré** → port 6080 de la VM → Websockify → serveur VNC (port 5902). Le bureau XFCE s'affiche de nouveau dans le navigateur.

### 3. Vérification

Le terminal de `novnc_proxy` enregistre l'adresse de chaque navigateur connecté :

| Adresse | Connexion | Conclusion |
|---|---|---|
| `192.168.1.67` | Accès direct de l'étape 3 | Arrivée depuis le réseau, en **clair** (`Plain non-SSL (ws://)`) |
| `127.0.0.1` | Accès par le tunnel | Transmise par le serveur SSH local : le trajet sur le réseau était **chiffré** par SSH |

Dans les deux cas, Websockify transmet la connexion au serveur VNC (`connecting to: localhost:5902`).

---

## Étape 6 : tests et vérification

### 1. Connexion VNC

Depuis le navigateur, j'ai testé l'utilisation du bureau distant : ouverture du menu **Applications**, d'un terminal (la commande `hostname` affiche `khadyja-VirtualBox`) et du gestionnaire de fichiers. Le clavier et la souris fonctionnent normalement.

### 2. Stabilité du service

J'ai redémarré la machine (`sudo reboot`), puis vérifié :

```bash
vncserver -list
ss -tlnp | grep -E "5902|6080"
```

- `vncserver -list` n'affiche plus qu'une entrée marquée **stale** (« périmée ») : c'est le fichier laissé par l'ancien serveur, dont le processus n'existe plus ;
- `ss` n'affiche **aucun** port 5902 ni 6080 en écoute.

**Conclusion :** ni le serveur VNC ni noVNC ne redémarrent automatiquement, car ils ont été lancés **manuellement** depuis un terminal. Pour un démarrage automatique, il faudrait les déclarer comme **services systemd** (comme le sont `ssh` ou `xrdp`), ou les lancer au démarrage par une tâche `cron` `@reboot`.

---

## Questions de réflexion

### 1. Quelle est l'utilité de Websockify dans l'architecture de noVNC ?

Pour des raisons de sécurité, un navigateur ne peut pas ouvrir de connexion TCP brute vers un port quelconque : il ne communique qu'avec les protocoles du web, comme HTTP et les **WebSockets**. Le serveur VNC, lui, ne parle que **RFB sur TCP**. Les deux ne peuvent donc pas communiquer directement.

Websockify joue le rôle de **traducteur (proxy)** :

```
Navigateur (noVNC) ⇄ WebSocket ⇄ Websockify ⇄ TCP (RFB) ⇄ Serveur VNC
                       port 6080                 port 5902
```

Il reçoit les données VNC emballées dans des WebSockets, les transmet en TCP au serveur VNC, et fait l'inverse pour les réponses. Il joue aussi le rôle de **serveur web**, en envoyant au navigateur la page `vnc.html` et le code JavaScript de noVNC. Sans Websockify, noVNC ne pourrait pas joindre le serveur VNC.

### 2. Quelles sont les différences entre noVNC et les autres clients VNC standards ?

| | Client VNC standard (TigerVNC Viewer) | noVNC |
|---|---|---|
| Installation sur le client | Logiciel à installer | Aucune : un navigateur suffit |
| Nature | Programme du système | Page web en JavaScript |
| Protocole | RFB directement sur TCP | RFB encapsulé dans des WebSockets |
| Connexion | Directe au serveur VNC (port 5902) | Par Websockify (port 6080) |
| Côté serveur | Serveur VNC seul | Serveur VNC + Websockify |
| Adresse saisie | `192.168.1.10:2` | `http://192.168.1.10:6080/vnc.html` |
| Appareils | Ceux pour lesquels le logiciel existe | Tout appareil avec un navigateur |

### 3. Quels sont les avantages et les inconvénients de noVNC par rapport à une application VNC native ?

**Avantages :**
- **aucune installation** sur le poste client, utile sur un poste où l'on n'a pas les droits d'administrateur ;
- **multiplateforme** : fonctionne sur Windows, Linux, macOS, téléphone ou tablette, dès qu'il y a un navigateur ;
- **accès simple à partager** : une adresse web suffit ;
- **passe plus facilement les pare-feux**, puisqu'il utilise un protocole web (et peut être placé derrière un serveur web en HTTPS) ;
- **mise à jour centralisée** : le client est sur le serveur, il n'y a rien à mettre à jour chez les utilisateurs.

**Inconvénients :**
- **un composant de plus** sur le serveur (Websockify), à installer, lancer et maintenir ;
- **performances un peu inférieures** : le traitement en JavaScript et l'encapsulation en WebSockets ajoutent du travail, ce qui peut rendre l'affichage moins fluide ;
- **pas de chiffrement par défaut** : sans certificat, l'accès se fait en HTTP, comme on l'a vu ; il faut configurer HTTPS ou utiliser un tunnel SSH ;
- **fonctionnalités plus limitées** qu'un client natif (transfert de fichiers, plusieurs écrans) ;
- **raccourcis clavier interceptés par le navigateur** : des combinaisons comme `Ctrl + W` ou `Ctrl + T` agissent sur le navigateur et non sur le bureau distant ;
- **surface d'attaque plus grande** : un service web exposé sur le réseau doit être protégé.

---

## Adaptations par rapport à l'énoncé

| Énoncé | Ce que j'ai fait | Raison |
|---|---|---|
| Écran `:1`, port 5901 | Écran `:2`, port 5902 (et `--vnc localhost:5902`) | L'écran `:1` est occupé par la session graphique d'Ubuntu |
| `sudo pip3 install websockify` | `sudo apt install websockify` | Ubuntu 24.04 bloque `pip` sur le Python du système (`externally-managed-environment`) |
| `xstartup` avec `startxfce4 &` | `xstartup` adapté (voir étape 2) | Avec TigerVNC 1.13 et GNOME sous Wayland, la session XFCE ne démarrait pas |

## Conclusion

Ce TP m'a permis de mettre en place un accès au bureau Linux **depuis un simple navigateur**, sans installer de client VNC. J'ai compris que noVNC repose sur deux éléments : un **client web** en JavaScript, et **Websockify**, qui traduit les WebSockets du navigateur en connexion TCP vers le serveur VNC.

Le serveur VNC n'écoutant qu'en local, seul Websockify y accède, et le tunnel SSH ajoute le chiffrement qui manque à l'accès HTTP par défaut. Les journaux de Websockify permettent de vérifier que la connexion passe bien par le tunnel. Enfin, le test de redémarrage montre que ces services, lancés à la main, devraient être configurés comme services systemd pour un usage réel.

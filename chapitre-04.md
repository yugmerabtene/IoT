# Chapitre 4 — Présentation du Raspberry Pi et architecture matérielle

> **Cours : De l'électronique au robot mobile**
> **Rôle :** électronique-engineer (matériel, schémas, sécurité électrique)
> **Tandem :** software-engineer (section 4.3, installation OS / SSH / administration, voir `fiche-preparation.md`)

---

## 4.1 Vue d'ensemble de la carte

Le Raspberry Pi est un **ordinateur à carte unique** (SBC : *Single Board Computer*). Contrairement à un microcontrôleur (chapitre 3, section 3.2), il intègre un système d'exploitation complet (Linux) sur un processeur appliquant une architecture de type **microprocesseur** (MPU) avec gestion mémoire (MMU) et caches.

### 4.1.1 Le SoC (System on Chip)

Le cœur de la carte est un **SoC** Broadcom qui intègre sur une seule puce :

- un **processeur CPU ARM** (cœurs Cortex-A selon le modèle) exécutant le système d'exploitation et les applications ;
- un **processeur graphique GPU** (VideoCore) chargé de l'affichage, du décodage vidéo matériel et de l'accélération graphique ;
- des contrôleurs de mémoire, des interfaces de stockage, des contrôleurs USB, Ethernet et sans fil ;
- des contrôleurs d'entrées-sorties dont les broches GPIO (détaillées au chapitre 5).

Selon le modèle de Raspberry Pi, le SoC évolue (par exemple BCM2711 sur Raspberry Pi 4, BCM2712 sur Raspberry Pi 5), ce qui modifie les performances du CPU, du GPU et des interfaces disponibles.

### 4.1.2 La mémoire vive (RAM)

La **RAM** est de type **LPDDR** (mémoire vive basse consommation pour mobile), soudée directement sur le SoC ou sur la carte. Sa capacité varie selon le modèle :

| Modèle représentatif | Capacité RAM | Type |
| :--- | :--- | :--- |
| Entrée de gamme | 1 Go à 2 Go | LPDDR2 / LPDDR4 |
| Milieu de gamme | 4 Go | LPDDR4 |
| Haut de gamme | 8 Go | LPDDR4 / LPDDR4X |

La RAM stocke le noyau du système, les processus en cours et les données manipulées par les applications. Elle est volatile : son contenu est perdu à l'extinction.

### 4.1.3 Le stockage

Le système d'exploitation et les données sont stockés sur un support externe à la carte :

- **carte microSD** : support de stockage standard sur tous les modèles de Raspberry Pi ;
- **NVMe (PCIe)** : disponible sur les modèles récents (Raspberry Pi 5 via connecteur PCIe / HAT, et sur certains modules Compute Module), offrant des débits supérieurs à la microSD.

Le stockage est non volatile : le système et les fichiers sont conservés après arrêt de la carte. La fiabilité du stockage est un point critique : une carte microSD de qualité et une extinction propre du système préservent l'intégrité du système de fichiers.

### 4.1.4 L'alimentation

Le Raspberry Pi se connecte à une source **5 V CC** (courant continu), typiquement via un connecteur USB-C (modèles récents) ou micro-USB (anciens modèles). Des régulateurs intégrés sur la carte dérivent plusieurs rails internes :

- **5 V** : alimentation des périphériques USB et broches d'alimentation ;
- **3,3 V** : alimentation des broches de logique et des périphériques basse tension ;
- **1,8 V** et autres rails : alimentation interne du SoC et de la RAM.

La source d'alimentation doit fournir un courant suffisant (de 2,5 A à 5 A selon le modèle et les périphériques connectés) pour éviter les redémarrages intempestifs et la corruption du stockage.

### Schéma Mermaid — Architecture matérielle globale

```mermaid
block-beta
  columns 3
  source["Alimentation<br/>5 V CC<br/>(USB-C)"]
  rego["Régulateurs intégrés<br/>5 V / 3,3 V / 1,8 V"]
  soc["SoC Broadcom<br/>CPU ARM + GPU<br/>VideoCore"]
  ram["RAM LPDDR<br/>mémoire vive"]
  stockage["Stockage<br/>microSD / NVMe"]
  eth["Ethernet<br/>RJ45"]
  usb["USB<br/>2.0 / 3.0"]
  wifi["Wi-Fi + Bluetooth<br/>module sans fil"]
  video["Vidéo<br/>HDMI / composite"]
  gpio["GPIO<br/>(détail chapitre 5)"]

  source --> rego
  rego --> soc
  rego --> usb
  rego --> gpio
  soc --> ram
  soc --> stockage
  soc --> eth
  soc --> usb
  soc --> wifi
  soc --> video
  soc --> gpio

  style source fill:#e1f5e1,stroke:#2e7d32,stroke-width:2px
  style soc fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
  style rego fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
  style stockage fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
```

---

## 4.2 Connectivité et interfaces

Le Raspberry Pi intègre plusieurs interfaces de communication et de connexion, matérielles et logicielles. Ces interfaces le distinguent d'un microcontrôleur et justifient son rôle de supervision, de mise en réseau et de traitement dans un robot mobile (architecture hybride avec un MCU, chapitre 12).

### 4.2.1 Wi-Fi

Le module Wi-Fi intégré (souvent associé au Bluetooth sur une même puce sans fil) relie le Raspberry Pi à un réseau local sans fil (normes 802.11 b/g/n/ac, et ax selon le modèle).

- **Usages :** accès réseau, SSH à distance, télémétrie, mises à jour, communication avec une station de pilotage ou un serveur.
- **Limites :** portée limitée (quelques dizaines de mètres en intérieur), sensibilité aux interférences (autres réseaux Wi-Fi, micro-ondes), consommation électrique, latence variable. Le Wi-Fi ne convient pas aux fonctions temps réel critique (contrôle moteur d'urgence).

### 4.2.2 Bluetooth

Le module Bluetooth intégré (Bluetooth classique et Bluetooth Low Energy - BLE) permet de connecter des périphériques sans fil à courte portée.

- **Usages :** claviers, souris, manettes, capteurs BLE, télécommandes, liaison avec un smartphone.
- **Limites :** portée courte (typiquement jusqu'à quelques dizaines de mètres en champ libre), débit modeste, consommation à gérer sur batterie. Le Bluetooth n'est pas un bus de terrain industriel pour le contrôle temps réel.

### 4.2.3 Ethernet

L'interface Ethernet (connecteur RJ45, 10/100/1000 Mbit/s selon le modèle) offre une liaison filaire stable et à haut débit.

- **Usages :** réseau local fiable, transfert de gros volumes (images, logs), accès SSH stable, liaison vers un commutateur ou un routeur.
- **Limites :** nécessite un câble physique, moins adaptée à un robot mobile en déplacement (sauf liaison fixe ou dock).

### 4.2.4 USB

Les ports USB (USB 2.0 et USB 3.0 selon le modèle) connectent des périphériques externes : claviers, souris, clés de stockage, webcams, adaptateurs série, modules radio, etc.

- **Usages :** périphériques d'entrée/sortie, stockage additionnel, acquisition vidéo, liaison avec un MCU par USB-série.
- **Limites :** consommation électrique des périphériques (le port USB peut ne pas fournir assez de courant à certains dispositifs gourmands), partage de la bande passante, risque de courts-circuits si un périphérique est défectueux.

### 4.2.5 Vidéo

La sortie vidéo s'appuie sur le GPU VideoCore intégré au SoC.

- **Interfaces :** HDMI (micro-HDMI sur les modèles récents) pour un écran ou un moniteur, sortie composite sur certains modèles.
- **Usages :** affichage du bureau, débogage visuel, vision par ordinateur via une caméra (module caméra CSI sur certains modèles, ou webcam USB).
- **Limites :** la vidéo consomme des ressources GPU et de la bande passante ; l'affichage n'est pas requis en fonctionnement embarqué « headless » (sans écran).

### Schéma Mermaid — Connectivité et interfaces

```mermaid
flowchart LR
  subgraph Pi["Raspberry Pi (SoC ARM + GPU)"]
    direction TB
    soc["SoC<br/>CPU ARM + GPU"]
    wifi["Wi-Fi<br/>802.11"]
    bt["Bluetooth<br/>BLE + classique"]
    eth["Ethernet<br/>RJ45"]
    usb["USB<br/>2.0 / 3.0"]
    hdmi["Vidéo<br/>HDMI"]
  end

  subgraph Externe["Environnement extérieur"]
    box["Réseau local / Internet"]
    periph["Périphériques USB<br/>(clavier, disque, webcam)"]
    ecran["Écran / moniteur"]
    tel["Téléphonie / capteurs BLE"]
    robot["Station de pilotage<br/>du robot"]
  end

  soc --- wifi
  soc --- bt
  soc --- eth
  soc --- usb
  soc --- hdmi

  wifi --- box
  bt --- tel
  eth --- box
  usb --- periph
  hdmi --- ecran
  box --- robot

  style Pi fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
  style Externe fill:#fff9c4,stroke:#f9a825,stroke-width:2px
```

### Schéma Mermaid — Flux d'alimentation et rails de tension

```mermaid
flowchart TB
  src["Source externe<br/>5 V CC<br/>connecteur USB-C"] --> reg["Régulateurs<br/>carte Raspberry Pi"]
  reg --> r5["Rail 5 V<br/>USB + broches d'alim."]
  reg --> r33["Rail 3,3 V<br/>logique + GPIO"]
  reg --> r18["Rail 1,8 V<br/>SoC et RAM interne"]
  r5 --> usb_p["Périphériques USB"]
  r33 --> gpio_p["Broches de logique<br/>(3,3 V strict)"]
  r18 --> soc_int["SoC interne<br/>CPU + GPU + RAM"]
  style reg fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
  style r33 fill:#ffebee,stroke:#c62828,stroke-width:2px
```

---

## 4.3 Préparation système — introduction et alignement tandem

> Cette section est introduite ici pour cohérence avec le tandem `software-engineer`. Le détail de l'installation du système d'exploitation, de l'accès terminal/SSH, des vérifications matérielles et des bonnes pratiques d'administration est traité dans le livrable **`fiche-preparation.md`** (section 4.3), rédigé par `software-engineer`.

Le passage de la carte matérielle à un système exploitable nécessite :

1. l'installation d'un système d'exploitation (Raspberry Pi OS ou équivalent) sur le support de stockage (microSD ou NVMe) ;
2. la configuration du premier démarrage et l'activation des services réseau (Wi-Fi / Ethernet) ;
3. l'accès au terminal en local ou à distance via SSH ;
4. les vérifications matérielles (détection du SoC, de la RAM, des interfaces) ;
5. les bonnes pratiques d'administration (mises à jour, gestion des utilisateurs, sauvegardes, extinction propre).

Aucun code embarqué ni aucun montage électronique n'est présenté dans ce chapitre : la programmation des broches et les premiers montages sont réservés aux chapitres 5 et 6.

---

## Conclusion du chapitre 4

Le Raspberry Pi est un ordinateur complet (SoC, RAM, stockage, alimentation, connectivité) qui apporte au robot mobile la puissance de calcul, le réseau (Wi-Fi, Bluetooth, Ethernet, USB, vidéo) et une pile logicielle riche. Il complète un microcontrôleur dédié au temps réel bas niveau. Le prochain chapitre (chapitre 5) détaille les broches GPIO et leurs limites électriques, avant les premiers montages pratiques (chapitre 6).

---

*Document produit par `electronique-engineer` en tandem avec `software-engineer`.*
*Référence : sommaire.md sections 4.1 à 4.3 ; convention : schémas Mermaid uniquement.*

---

# Fiche de sécurité — Raspberry Pi

> **Cours : De l'électronique au robot mobile**
> **Rôle :** électronique-engineer (sécurité électrique)
> **Tandem :** software-engineer (section 4.3, installation OS / SSH / administration, voir `fiche-preparation.md`)
> **Périmètre :** théorie matérielle et sécurité uniquement. Aucun détail de brochage GPIO (chapitre 5), aucun montage pratique (chapitre 6), aucun code embarqué.

---

## 1. Objet et champ d'application

Cette fiche recense les consignes de sécurité spécifiques au Raspberry Pi, carte complète (SoC, RAM, stockage, connectivité) alimentée en **5 V CC** et dont les broches de logique fonctionnent en **3,3 V strict**. Elle s'applique à toute manipulation de la carte, avant et pendant les travaux pratiques du cours.

Elle complète les règles générales du chapitre 1 (grandeurs électriques, loi d'Ohm, masse commune, utilisation du multimètre) et du chapitre 2 (composants, protection).

---

## 2. Niveaux logiques — 3,3 V strict

Les broches de logique du Raspberry Pi (GPIO et fonctions alternatives UART, I2C, SPI, PWM) supportent un niveau haut de **3,3 V** maximal.

| Règle | Valeur limite | Consigne |
| :--- | :--- | :--- |
| Niveau haut logique | 3,3 V | Ne jamais appliquer plus de 3,3 V sur une entrée logique. |
| Niveau bas logique | 0 V (masse GND) | Référence de masse commune avec le périphérique. |
| Tension interdite | 5 V sur une entrée 3,3 V | Risque de destruction immédiate du SoC. |

**Consignes :**
- Avant tout raccordement d'un capteur ou d'un actionneur, vérifier que sa tension de alimentation et ses niveaux de sortie sont compatibles avec **3,3 V strict**.
- Si un périphérique fonctionne en 5 V, utiliser un adaptateur de niveau (diviseur de tension ou traducteur de niveau logique) entre le périphérique et le Raspberry Pi. Le détail du câblage est traité au chapitre 5 (GPIO) et au chapitre 6 (montages).
- Ne jamais connecter directement une sortie 5 V d'un capteur ou d'un MCU sur une entrée du Raspberry Pi.
- Vérifier les tensions au multimètre en continu (DC), en parallèle, avant toute mise sous tension du système complet.

---

## 3. Alimentation électrique

Le Raspberry Pi est alimenté par une source externe de **5 V CC**, typiquement via le connecteur USB-C (modèles récents) ou micro-USB (anciens modèles).

### 3.1 Consignes d'alimentation

- Utiliser une source d'alimentation stabilisée de **5 V** capable de fournir le courant nominal du modèle utilisé (de 2,5 A à 5 A selon le modèle et les périphériques connectés).
- Ne pas alimenter la carte par une source de tension supérieure à **5 V** (risque de destruction des régulateurs et du SoC).
- Ne pas alimenter le Raspberry Pi par les broches 5 V de l'en-tête d'alimentation sans connaître exactement les limites de courant et sans protection adaptée (détail réservé au chapitre 5).
- Débrancher toujours l'alimentation avant de modifier un câblage, d'insérer ou de retirer un périphérique, ou d'intervenir sur la carte.
- S'assurer que la masse (GND) du Raspberry Pi est commune avec celle des périphériques connectés, pour éviter les différences de potentiel et les courants de parasite.

### 3.2 Alimentation des périphériques USB

Les ports USB du Raspberry Pi fournissent du **5 V** aux périphériques connectés. Le courant disponible est limité et partagé entre les ports.

- Ne pas connecter de périphérique gourmand (disque dur externe sans alimentation propre, moteur, ensemble de capteurs actifs) directement sur un port USB sans alimentation dédiée.
- En cas de doute, mesurer la consommation au multimètre en série (courant DC) avant connexion définitive.

---

## 4. Protection des broches et prévention des surtensions

### 4.1 Chocs électrostatiques (ESD)

Le SoC et les circuits intégrés sont sensibles aux décharges électrostatiques.

- Se décharger avant de manipuler la carte (toucher une masse reliée à la terre, utiliser un bracelet antistatique si disponible).
- Manipuler la carte par les bords, éviter de toucher les broches et les composants directement.
- Conserver la carte dans son emballage antistatique lorsqu'elle n'est pas utilisée.

### 4.2 Courts-circuits et polarités inversées

- Vérifier l'absence de court-circuit entre l'alimentation et la masse avant la première mise sous tension (continuité au multimètre, circuit hors tension).
- Respecter la polarité des connecteurs d'alimentation et des périphériques.
- Ne pas poser la carte sur une surface conductrice (métal, emballage conducteur) sous tension.

### 4.3 Surtensions transitoires

- Éviter les branchements/débranchements « à chaud » sur l'alimentation et les interfaces lorsque c'est possible.
- Utiliser des câbles en bon état, sans brins effilochés ni connecteurs détériorés.
- Protéger les entrées logiques contre les tensions induites par des charges inductives (relais, moteurs, électrovannes) : une diode de roue libre doit être placée en parallèle de toute charge inductive commandée par un circuit externe (détail électrique aux chapitres 2 et 9).

---

## 5. Mise sous tension et extinction

- Toujours éteindre proprement le système d'exploitation avant de couper l'alimentation (commande d'arrêt du système, voir `fiche-preparation.md` de `software-engineer`), afin d'éviter la corruption du système de fichiers sur la carte microSD ou le stockage NVMe.
- Ne jamais débrancher brutalement l'alimentation pendant un accès en écriture au stockage (mise à jour, copie de fichiers, logs).
- Après une extinction, attendre quelques secondes avant de rebrancher l'alimentation pour laisser les condensateurs de découplage se décharger.

---

## 6. Check-list de sécurité avant mise sous tension

```
☐ Source d'alimentation : 5 V CC stabilisée, courant adapté au modèle
☐ Aucun court-circuit entre alimentation et masse (multimètre, hors tension)
☐ Niveaux logiques des entrées : 3,3 V strict (pas de 5 V direct)
☐ Masse commune établie entre Raspberry Pi et tous les périphériques
☐ Aucun objet conducteur sur la carte (vis, pince, bijou)
☐ Manipulation après décharge électrostatique de l'opérateur
☐ Périphériques USB : consommation compatible avec les ports du Raspberry Pi
☐ Arrêt du système prévu avant toute coupure d'alimentation
```

---

## 7. En cas d'incident

- En cas de fumée, d'odeur de brûlé ou de composant chaud : couper immédiatement l'alimentation, débrancher la source, ne pas toucher aux composants chauds, laisser refroidir, puis inspecter la carte.
- Un Raspberry Pi ayant subi une surtension (5 V appliqué sur une entrée 3,3 V, inversion de polarité, alimentation trop élevée) doit être considéré comme potentiellement endommagé : ne pas le réutiliser sans test approfondi et validation par l'encadrant.
- Tout incident électrique doit être signalé et consigné dans le carnet de laboratoire.

---

*Document produit par `electronique-engineer` en tandem avec `software-engineer`.*
*Référence : sommaire.md section 4.2 (connectivité) et chapitre 1 (sécurité électrique) ; convention : espaces insécables U+00A0 entre valeur et unité, virgule décimale.*

---

# Chapitre 4 — Fiche de préparation : installation du système et administration

*Raspberry Pi — section 4.3 du cours « De l'électronique au robot mobile »*

---

## 1. Objet de cette fiche

Cette fiche pratique détaille la préparation logicielle et système d'un Raspberry Pi avant toute utilisation dans le cadre du cours. Elle couvre exclusivement l'installation du système d'exploitation, l'accès au terminal et à distance (SSH), les vérifications matérielles de premier démarrage et les bonnes pratiques d'administration.

Elle ne traite pas :
- du détail des broches GPIO (chapitre 5),
- des premiers montages pratiques (chapitre 6),
- de la programmation ou du firmware de microcontrôleur (chapitre 7),
- des consignes de sécurité électrique (fiche de sécurité, produite en tandem par `electronique-engineer`).

---

## 2. Installation du système d'exploitation

### 2.1 Choix de l'image système

Le Raspberry Pi est un ordinateur monocarte qui exécute un système d'exploitation complet (noyau Linux, espace utilisateur). L'image officielle recommandée est **Raspberry Pi OS**, basée sur Debian.

Deux variantes existent :

- **Raspberry Pi OS Lite** : sans interface graphique, accès en ligne de commande uniquement. Adaptée aux usages embarqués, aux robots et aux installations sans écran (mode *headless*).
- **Raspberry Pi OS Desktop** : avec environnement graphique. Adaptée à l'apprentissage, au développement avec écran et clavier directement connectés, et aux traitements légers avec interface.

Pour les modèles récents (Raspberry Pi 3, 4 et 5), privilégier les images **64-bit** (architecture ARM 64 bits). Les images 32-bit restent possibles sur les modèles plus anciens.

Le système s'installe sur une **carte microSD** (tous les modèles) ou, sur les modèles équipés d'un connecteur PCIe (notamment Raspberry Pi 5), sur un périphérique de stockage **NVMe** via un adaptateur adapté.

### 2.2 Matériel nécessaire

- Une carte Raspberry Pi (modèle adapté au projet).
- Une carte microSD d'au moins 8 Go (16 Go ou plus recommandé), classe 10 pour de bonnes performances, ou un adaptateur NVMe selon le modèle.
- Un lecteur de carte microSD.
- Une alimentation adaptée au modèle de Raspberry Pi (tension 5 V, courant suffisant selon la fiche technique du constructeur).
- Un câble Ethernet ou un réseau Wi-Fi disponible.
- Un écran (HDMI) et un clavier USB pour l'installation avec écran (optionnel en mode *headless*).

### 2.3 Inscription de l'image sur le stockage

L'outil recommandé est **Raspberry Pi Imager**, disponible sur Windows, macOS et Linux. La procédure est la suivante :

1. Télécharger et installer Raspberry Pi Imager sur l'ordinateur de préparation.
2. Insérer la carte microSD dans le lecteur.
3. Choisir l'image système (Raspberry Pi OS Lite ou Desktop).
4. Choisir le périphérique de stockage cible (la carte microSD).
5. Lancer l'inscription (écriture/flash de l'image sur le stockage).
6. Éjecter le stockage en toute sécurité avant de le retirer.

**Configuration avancée (recommandée)** : au moment de l'inscription, Raspberry Pi Imager permet de préconfigurer le système avant le premier démarrage :
- nom d'utilisateur et mot de passe,
- localisation (clavier français, fuseau horaire Europe/Paris),
- activation du service SSH,
- configuration du réseau Wi-Fi (nom du réseau SSID et mot de passe).

---

## 3. Accès terminal et accès distant (SSH)

### 3.1 Accès local (écran et clavier)

Si une variante avec interface graphique a été choisie, le Raspberry Pi démarre sur le bureau et un terminal peut être ouvert directement. Avec la variante Lite, le système présente une invite de connexion en ligne de commande après le branchement d'un écran et d'un clavier.

### 3.2 Activation et usage de SSH

**SSH** (*Secure Shell*) est le protocole permettant d'accéder au terminal du Raspberry Pi à distance, depuis un autre ordinateur du même réseau, sans écran ni clavier connectés au Raspberry Pi.

L'activation de SSH peut se faire de deux façons :

- lors de l'inscription de l'image, via l'option de configuration avancée de Raspberry Pi Imager ;
- sur un stockage déjà inscrit, en créant un fichier vide nommé `ssh` (sans extension) sur la partition de démarrage (*boot*) de la carte microSD.

Pour se connecter à distance, depuis un terminal sur l'ordinateur :

```
ssh utilisateur@adresse-ip
```

ou, si le service de résolution de noms local est actif :

```
ssh utilisateur@raspberrypi.local
```

Lors de la première connexion, l'ordinateur affiche l'empreinte de l'hôte distant ; il faut l'accepter pour établir la connexion. Un mot de passe est ensuite demandé.

### 3.3 Sécurisation des premiers accès

Après la première connexion, il est recommandé de :

- changer immédiatement le mot de passe par défaut du compte utilisateur ;
- vérifier et, si nécessaire, modifier le nom d'hôte du Raspberry Pi ;
- vérifier la localisation (clavier, fuseau horaire Europe/Paris) ;
- mettre à jour la liste des paquets et les paquets installés ;
- activer ou confirmer l'activation de SSH uniquement si un accès à distance est réellement nécessaire.

---

## 4. Vérifications matérielles au premier démarrage

Une fois le système démarré et le terminal accessible, vérifier que le matériel est correctement reconnu par le système d'exploitation.

| Élément à vérifier | Commande d'administration | Ce qu'elle confirme |
|---|---|---|
| Modèle de la carte | `cat /proc/device-tree/model` | Le modèle exact de Raspberry Pi est identifié |
| Processeur | `lscpu` | Architecture ARM et nombre de cœurs du processeur |
| Mémoire vive (RAM) | `free -h` | Quantité de mémoire vive disponible |
| Stockage | `lsblk` et `df -h` | Carte microSD ou NVMe détectée, espace disponible |
| Interfaces USB | `lsusb` | Périphériques USB détectés |
| Réseau | `ip a` ou `hostname -I` | Adresses IP attribuées (Ethernet ou Wi-Fi) |
| Température du SoC | `vcgencmd measure_temp` | Température du processeur (en degrés Celsius) |
| Tension du SoC | `vcgencmd measure_volts` | Tension d'alimentation du cœur du processeur |
| Journal de démarrage | `dmesg` ou `journalctl -b` | Messages du noyau au démarrage, erreurs éventuelles |

Ces commandes sont des commandes d'administration système ; elles ne constituent pas des scripts de programmation et ne relèvent pas du firmware d'un microcontrôleur.

---

## 5. Bonnes pratiques d'administration du système

- **Mises à jour** : maintenir le système à jour régulièrement (mise à jour de la liste des paquets puis mise à jour des paquets installés) pour bénéficier des correctifs de sécurité et des améliorations.
- **Privilèges** : utiliser `sudo` pour les commandes administratives et éviter de travailler en permanence sous le compte super-utilisateur (`root`).
- **Mots de passe** : choisir des mots de passe robustes et ne jamais conserver les mots de passe par défaut.
- **Extinction propre** : toujours éteindre le système avant de couper l'alimentation (`sudo poweroff` ou `sudo shutdown -h now`) afin d'éviter la corruption de la carte microSD.
- **Sauvegarde** : réaliser régulièrement une image de sauvegarde de la carte microSD pour pouvoir restaurer le système en cas de panne ou d'erreur de manipulation.
- **Journaux** : consulter les journaux système (`journalctl`, répertoire `/var/log`) pour diagnostiquer les dysfonctionnements.
- **Services** : gérer les services du système avec `systemctl` ; désactiver les services inutiles pour limiter la surface d'exposition et la consommation de ressources.
- **Périphériques** : ne pas brancher ni débrancher de périphériques sur les broches d'entrée/sortie sous tension ; les règles détaillées sur les broches GPIO et les niveaux 3,3 V relèvent du chapitre 5 et de la fiche de sécurité.

---

## 6. Schéma de préparation du système

Le diagramme ci-dessous résume le flux de préparation, de l'image système à l'administration courante.

```mermaid
flowchart TD
    A[Télécharger Raspberry Pi OS] --> B[Inscrire l'image sur microSD ou NVMe]
    B --> C{Configuration avancée ?}
    C -->|Oui| D[Définir utilisateur, mot de passe, localisation, activer SSH, Wi-Fi]
    C -->|Non| E[Premier démarrage avec écran/clavier]
    D --> E
    E --> F[Connexion terminal local ou SSH distant]
    F --> G[Sécuriser : mot de passe, hostname, mises à jour]
    G --> H[Vérifications matérielles : modèle, CPU, RAM, stockage, réseau, température]
    H --> I[Administration courante : mises à jour, sauvegardes, journaux, services]
```

---

## 7. Alignement tandem et renvois

- **Contenu matériel et sécurité électrique** (alimentation, niveaux logiques 3,3 V, protection des broches) : produit par `electronique-engineer` dans le fichier `fiche-securite.md` du même chapitre.
- **Détail des broches GPIO** (numérotation physique vs BCM, rails 5 V / 3,3 V, modes d'entrée/sortie) : chapitre 5 du cours.
- **Premiers montages pratiques et programmation** : chapitres 6 et 7, hors périmètre de cette fiche.

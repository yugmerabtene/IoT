# Chapitre 3 — Microprocesseur, microcontrôleur et ordinateur système

## Introduction

Ce chapitre introduit les trois grandes familles de composants de calcul que l'on rencontre en électronique embarquée et en robotique : le **microprocesseur (MPU)**, le **microcontrôleur (MCU)** et l'**ordinateur à carte unique (SBC)**. L'objectif est de comprendre, pour chacun, son architecture matérielle, sa pile logicielle associée et le rôle qu'il peut tenir dans un robot.

Ce chapitre est purement théorique et architectural. Il ne contient **aucun code embarqué**, aucun détail de programmation MCU, aucun détail des broches GPIO du Raspberry Pi et aucun détail des bus I2C, SPI ou UART. Ces sujets sont reportés aux chapitres 4, 5, 7, 8, 11 et 12.

---

## 3.1 Microprocesseur (MPU)

### 3.1.1 Définition

Un **microprocesseur (MPU)** est un circuit intégré qui concentre le cœur de calcul d'un ordinateur. Contrairement au microcontrôleur, le MPU ne contient généralement pas de mémoire ni de périphériques d'entrées/sorties sur la même puce : il s'appuie sur des composants externes (mémoire vive, stockage, circuits d'entrées/sorties, alimentation) pour former un système complet.

### 3.1.2 Cœur de calcul

Le cœur de calcul d'un MPU comprend :

- l'**unité arithmétique et logique (UAL)** qui exécute les opérations mathématiques et logiques ;
- le **banc de registres** qui stocke temporairement les données manipulées ;
- l'**unité de contrôle** qui décode les instructions et pilote les flux de données ;
- l'**horloge** qui cadence l'exécution (par exemple plusieurs gigahertz sur un ordinateur de bureau).

### 3.1.3 Gestion mémoire et MMU

Un MPU exécute presque toujours un système d'exploitation complet (Linux, Windows, macOS). Pour isoler les programmes les uns des autres et gérer la mémoire de manière dynamique, il s'appuie sur une **unité de gestion de la mémoire (MMU)**.

La MMU traduit les adresses virtuelles utilisées par les programmes en adresses physiques réelles dans la mémoire vive. Elle assure aussi la protection entre les processus et la gestion de la mémoire vive (RAM) et du stockage (espace d'échange ou *swap*).

### 3.1.4 Mémoires cache

Comme la mémoire vive est plus lente que le cœur de calcul, un MPU intègre plusieurs niveaux de **mémoires cache** :

- **Cache L1** : très rapide, petite capacité, intégré au cœur ;
- **Cache L2** : plus grande capacité, légèrement plus lent ;
- **Cache L3** (sur les modèles récents) : partagé entre plusieurs cœurs.

Ces caches réduisent le temps d'attente pour accéder aux données et instructions fréquemment utilisées.

### 3.1.5 Schéma architectural d'un MPU

```mermaid
graph TD
    subgraph MPU["Microprocesseur (MPU)"]
        UC[Unité de contrôle]
        UAL[Unité arithmétique et logique]
        REG[Banc de registres]
        CLK[Horloge]
        L1[Cache L1]
        L2[Cache L2]
        L3[Cache L3]
        MMU[Unité de gestion mémoire - MMU]
    end

    UC --> UAL
    UC --> REG
    UAL --> REG
    REG --> L1
    L1 --> L2
    L2 --> L3
    L3 --> MMU
    MMU --> RAM["Mémoire vive RAM (externe)"]
    MMU --> STOCK["Stockage (externe)"]
    MMU --> BUS["Bus système externe"]

    style MPU fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style MMU fill:#fff9c4,stroke:#fbc02d,stroke-width:2px
```

### 3.1.6 Exécution d'un système d'exploitation complet

Grâce à sa MMU, ses caches et sa fréquence élevée, un MPU peut exécuter un système d'exploitation complet avec gestion multitâche, mémoire virtuelle, pilotes de périphériques et espace utilisateur. C'est le composant que l'on trouve dans un ordinateur de bureau, un serveur ou un smartphone.

---

## 3.2 Microcontrôleur (MCU)

### 3.2.1 Définition

Un **microcontrôleur (MCU)** est un circuit intégré qui intègre sur une seule puce le processeur, la mémoire et les principaux périphériques d'entrées/sorties. Il est conçu pour piloter un système dédié, souvent autonome, avec une consommation électrique faible et un démarrage quasi immédiat.

### 3.2.2 Intégration CPU, mémoire et périphériques

À l'intérieur d'un MCU, on trouve :

- un **cœur CPU** (souvent plus simple et moins rapide que celui d'un MPU) ;
- de la **mémoire Flash** qui stocke le programme (firmware) de manière non volatile ;
- de la **mémoire SRAM** qui stocke les variables et les données durant l'exécution ;
- des **périphériques d'entrées/sorties** : GPIO, convertisseur analogique-numérique (ADC), timers, watchdog, bus de communication série.

### 3.2.3 Périphériques principaux

Les périphériques intégrés typiques d'un MCU sont :

- **GPIO** : broches configurables en entrée ou en sortie pour lire des boutons ou commander des LED et des relais ;
- **ADC** : conversion de tensions analogiques (capteurs) en valeurs numériques ;
- **Timers** : génération de signaux périodiques, mesure de durées, pilotage de signaux modulés en largeur d'impulsion ;
- **Bus de communication série** : interfaces de communication avec d'autres circuits (capteurs, afficheurs, autres microcontrôleurs).

### 3.2.4 Déterminisme et basse consommation

Deux caractéristiques distinguent le MCU dans un robot :

- le **déterminisme** : sans système d'exploitation multitâche complexe, le MCU exécute son programme de manière prévisible, avec un temps de réponse constant et connu à l'avance ;
- la **basse consommation** : il peut fonctionner sur pile ou accumulateur pendant de longues périodes, et intègre souvent des modes veille très économes en énergie.

### 3.2.5 Schéma architectural d'un MCU

```mermaid
graph TD
    subgraph MCU["Microcontrôleur (MCU) — tout intégré sur une puce"]
        CPU[Cœur CPU]
        FLASH[Mémoire Flash — programme firmware]
        SRAM[Mémoire SRAM — données variables]
        GPIO[Entrées/sorties GPIO]
        ADC[Convertisseur analogique-numérique]
        TIM[Timers et modulation largeur d'impulsion]
        WDG[Watchdog]
        BUS[Bus de communication série]
    end

    CPU --> FLASH
    CPU --> SRAM
    CPU --> GPIO
    CPU --> ADC
    CPU --> TIM
    CPU --> WDG
    CPU --> BUS

    style MCU fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style FLASH fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style SRAM fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
```

---

## 3.3 Système / ordinateur complet (SBC)

### 3.3.1 Définition

Un **ordinateur à carte unique (SBC, Single Board Computer)** est une carte complète qui assemble sur un seul support tous les éléments d'un ordinateur : calcul, mémoire, stockage, alimentation et entrées/sorties. Ce type de carte forme un ordinateur autonome et prêt à l'emploi.

Contrairement au MCU, le SBC ne se limite pas à une seule puce : c'est un assemblage de plusieurs circuits (SoC, mémoire vive, circuit d'alimentation, connectique) formant un système complet.

### 3.3.2 Assemblage matériel

Un SBC comporte typiquement :

- un **SoC (System on Chip)** qui regroupe le cœur de calcul, le processeur graphique et souvent un contrôleur mémoire ;
- de la **mémoire vive (RAM)** pour l'exécution des programmes ;
- un **stockage** (carte mémoire, eMMC ou NVMe selon le modèle) pour le système d'exploitation et les données ;
- un **circuit d'alimentation** qui convertit la tension d'entrée (par exemple 5 V) en tensions internes (1,8 V, 3,3 V) ;
- des **connecteurs d'entrées/sorties** : broches d'entrées/sorties génériques, ports USB, prise Ethernet, sortie vidéo (HDMI).

### 3.3.3 Pile logicielle

Un SBC exécute une pile logicielle complète, organisée en couches :

1. **Firmware** : code de bas niveau qui initialise le matériel au démarrage (amorçage, configuration des horloges, chargement du système) ;
2. **Noyau (noyau du système d'exploitation)** : cœur du système qui gère les processus, la mémoire, les pilotes et les périphériques ;
3. **Système d'exploitation (OS)** : ensemble des services système, bibliothèques et outils (par exemple Linux) ;
4. **Espace utilisateur** : applications et programmes lancés par l'utilisateur, isolés du matériel par le noyau.

### 3.3.4 Schéma architectural d'un SBC

```mermaid
graph TD
    subgraph SBC["Ordinateur à carte unique (SBC)"]
        SO[SoC — CPU + GPU + contrôleurs]
        RAM[Mémoire vive RAM]
        STOCK[Stockage carte mémoire / eMMC / NVMe]
        ALIM[Circuit d'alimentation]
        GPIO[Broches d'entrées/sorties génériques]
        USB[Ports USB]
        ETH[Réseau Ethernet]
        VID[Sortie vidéo HDMI]
    end

    SO --> RAM
    SO --> STOCK
    SO --> GPIO
    SO --> USB
    SO --> ETH
    SO --> VID
    ALIM --> SO
    ALIM --> RAM
    ALIM --> STOCK

    style SBC fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style SO fill:#e1f5fe,stroke:#01579b,stroke-width:2px
```

---

## 3.4 Rôles dans un robot

### 3.4.1 Pourquoi deux cerveaux ?

Dans un robot, on confie généralement deux types de tâches à deux composants différents :

- le **temps réel bas niveau** au microcontrôleur (MCU) ;
- la **supervision, le réseau et la vision** à l'ordinateur à carte unique (SBC), par exemple un Raspberry Pi.

Cette séparation repose sur des contraintes matérielles et logicielles complémentaires.

### 3.4.2 Rôle du microcontrôleur : temps réel bas niveau

Le MCU est chargé des tâches qui exigent une réaction rapide et prévisible :

- lecture des capteurs de proximité et des codeurs de roue ;
- commande des moteurs et génération de signaux de modulation de largeur d'impulsion pour la vitesse et le sens de rotation ;
- détection des fins de course et des boutons d'arrêt d'urgence ;
- gestion des interruptions matérielles avec un temps de réponse déterministe.

Grâce à l'absence de système d'exploitation multitâche lourd, le MCU garantit un comportement constant et prévisible, cycle après cycle.

### 3.4.3 Rôle du SBC (Raspberry Pi) : supervision, réseau, vision

Le SBC, par exemple un **Raspberry Pi**, est chargé des tâches qui exigent de la puissance de calcul et de la connectivité :

- exécution du système d'exploitation et gestion du réseau (Wi-Fi, Ethernet) ;
- supervision du robot à distance et centralisation des journaux (logs) ;
- traitement d'image et vision par ordinateur (détection d'obstacles, reconnaissance de parcours) ;
- interface de pilotage (page web, application mobile) et prise de décisions de haut niveau.

Le Raspberry Pi n'est mentionné ici que comme exemple de SBC ; ses broches d'entrées/sorties et ses bus de communication sont détaillés aux chapitres 4, 5 et 11.

### 3.4.4 Justification technique

Un système d'exploitation complet tel que Linux n'est pas temps réel : l'ordonnanceur peut interrompre un programme à tout moment pour traiter une autre tâche, et la gestion de la mémoire virtuelle introduit des délais imprévisibles. Le MCU, lui, exécute son programme de manière linéaire et prévisible, sans latence imprévue.

Associer un MCU pour le bas niveau et un SBC pour la supervision permet donc de combiner :

- le **déterminisme et la réactivité** du microcontrôleur pour la sécurité et le contrôle moteur ;
- la **puissance et la connectivité** de l'ordinateur à carte unique pour l'intelligence de haut niveau et la communication.

### 3.4.5 Schéma de répartition des rôles dans un robot

```mermaid
graph TD
    subgraph MCU["Microcontrôleur — temps réel bas niveau"]
        CAPT[Lecture capteurs]
        MOTEUR[Commande moteurs]
        INT[Interruptions et sécurité]
    end

    subgraph SBC["SBC / Raspberry Pi — supervision, réseau, vision"]
        OS[Système d'exploitation]
        RESEAU[Réseau Wi-Fi / Ethernet]
        VISION[Traitement d'image et vision]
        SUPERV[Supervision et logs]
    end

    MCU <==>|Échanges de données| SBC

    style MCU fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style SBC fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
```

---

## Retenir

- **MPU** : cœur de calcul seul, nécessite mémoire et périphériques externes, exécute un OS complet via sa MMU.
- **MCU** : processeur, mémoire (Flash, SRAM) et périphériques intégrés sur une seule puce ; déterministe et économe en énergie.
- **SBC** : carte d'ordinateur complète (calcul, mémoire, stockage, alimentation, E/S) avec pile logicielle firmware → noyau → OS → espace utilisateur.
- **Dans un robot** : le MCU assure le temps réel bas niveau (capteurs, moteurs, sécurité) ; le SBC (ex. Raspberry Pi) assure la supervision, le réseau et la vision.

---

# Fiche comparatif — MPU / MCU / SBC

Ce tableau compare les trois familles de composants de calcul abordées au chapitre 3. Il est purement théorique et architectural ; aucun code embarqué n'est présenté ici.

## Caractéristiques principales

| Critère | Microprocesseur (MPU) | Microcontrôleur (MCU) | Ordinateur à carte unique (SBC) |
|:--------|:----------------------|:----------------------|:--------------------------------|
| **Nature** | Cœur de calcul seul | Système complet sur une puce | Carte d'ordinateur complète |
| **Mémoire** | Externe (RAM, stockage) | Intégrée : Flash + SRAM | Intégrée sur la carte : RAM + stockage |
| **Périphériques** | Externes | Intégrés : GPIO, ADC, timers, bus série | Intégrés sur la carte : entrées/sorties, USB, Ethernet, vidéo |
| **Système d'exploitation** | OS complet (Linux, Windows, macOS) | Généralement aucun ou système temps réel léger | OS complet (ex. Linux) |
| **Gestion mémoire** | MMU avec mémoire virtuelle | Adressage direct, pas de MMU | MMU avec mémoire virtuelle |
| **Caches** | L1, L2, souvent L3 | Rare ou absent | Présent via le SoC |
| **Fréquence typique** | Plusieurs gigahertz | Quelques mégahertz à quelques centaines de mégahertz | Quelques centaines de mégahertz à plusieurs gigahertz |
| **Démarrage** | Lent (chargement de l'OS) | Quasi immédiat | Lent (chargement de l'OS) |
| **Consommation** | Élevée | Très faible | Modérée à élevée |
| **Déterminisme** | Faible (OS multitâche) | Élevé (exécution prévisible) | Faible (OS multitâche) |
| **Coût unitaire** | Élevé | Faible | Modéré |
| **Alimentation** | Tensions multiples complexes | Souvent une seule tension (3,3 V ou 5 V) | 5 V typique sur carte |

## Avantages et inconvénients

### Microprocesseur (MPU)

**Avantages :**
- Puissance de calcul très élevée ;
- Exécution d'un système d'exploitation complet avec multitâche ;
- Large écosystème de logiciels et de bibliothèques.

**Inconvénients :**
- Nécessite de nombreux composants externes (mémoire, stockage, alimentation) ;
- Consommation électrique élevée ;
- Pas de déterminisme garanti (OS multitâche) ;
- Démarrage relativement lent.

### Microcontrôleur (MCU)

**Avantages :**
- Tout intégré sur une puce, montage simplifié ;
- Consommation très faible, adapté à l'alimentation sur pile ou accumulateur ;
- Démarrage immédiat et exécution déterministe ;
- Coût réduit.

**Inconvénients :**
- Puissance de calcul limitée ;
- Mémoire et capacités de stockage réduites ;
- Pas de système d'exploitation complet (généralement).

### Ordinateur à carte unique (SBC)

**Avantages :**
- Ordinateur complet prêt à l'emploi sur une seule carte ;
- Exécution d'un système d'exploitation complet (ex. Linux) ;
- Connectique riche : USB, Ethernet, Wi-Fi, vidéo, entrées/sorties génériques ;
- Idéal pour la supervision, le réseau et le traitement d'image.

**Inconvénients :**
- Consommation plus élevée qu'un MCU ;
- Pas de déterminisme temps réel strict (OS multitâche) ;
- Démarrage plus lent qu'un MCU ;
- Plus encombrant et plus coûteux qu'un MCU seul.

## Cas d'usage concrets

| Composant | Exemple concret | Cas d'usage en électronique et robotique |
|:----------|:----------------|:-----------------------------------------|
| **MPU** | Processeur de type Intel Core ou ARM Cortex-A | Ordinateur de bureau, serveur, smartphone ; ordinateur de bord puissant pour calculs lourds |
| **MCU** | Carte de type Arduino (AVR) ou STM32 (ARM Cortex-M) | Commande de moteurs, lecture de capteurs, boutons d'arrêt d'urgence, carte de contrôle temps réel |
| **SBC** | Carte à processeur ARM avec stockage microSD et connectique réseau | Supervision du robot, interface web, connexion Wi-Fi, traitement d'image, gestion des journaux |

## Tableau synthétique de décision

| Besoin | Composant recommandé |
|:-------|:---------------------|
| Contrôle moteur réactif et déterministe | MCU |
| Lecture rapide de capteurs et interruptions | MCU |
| Alimentation sur pile avec longue autonomie | MCU |
| Système d'exploitation complet et multitâche | MPU ou SBC |
| Connexion réseau (Wi-Fi / Ethernet) | SBC |
| Traitement d'image et vision | SBC |
| Interface de supervision à distance | SBC |
| Calcul intensif local | MPU |

---

# Fiche — Répartition des rôles MCU vs SBC dans un robot

Cette fiche explique pourquoi un robot mobile associe généralement un **microcontrôleur (MCU)** et un **ordinateur à carte unique (SBC)**, par exemple un **Raspberry Pi**, et comment leurs rôles se complètent. Elle s'inscrit dans la section 3.4 du chapitre 3 et reste purement architecturale : aucun détail de brochage, de bus ou de programmation n'est présenté ici.

## Pourquoi deux cerveaux ?

Un robot doit remplir simultanément deux types de missions aux exigences opposées :

1. **Réagir immédiatement** à son environnement (éviter un obstacle, arrêter un moteur sur appui d'un bouton de sécurité) : cela demande du **déterminisme** et une **réponse rapide et prévisible**.
2. **Traiter de l'information complexe** (communiquer en réseau, analyser une image, afficher une interface de supervision) : cela demande de la **puissance de calcul** et une **connectivité riche**.

Un seul composant ne remplit pas ces deux missions de manière optimale. C'est pourquoi on sépare les rôles entre un MCU et un SBC.

## Rôle du microcontrôleur (MCU) — temps réel bas niveau

Le MCU est le « cerveau réflexe » du robot. Il est chargé de toutes les tâches qui exigent une réaction rapide, constante et prévisible :

- lecture des capteurs de proximité et des codeurs de roue ;
- commande des moteurs et génération de signaux de modulation de largeur d'impulsion pour la vitesse et le sens de rotation ;
- détection des fins de course et des boutons d'arrêt d'urgence ;
- gestion des interruptions matérielles avec un temps de réponse déterministe ;
- surveillance locale (tension batterie, watchdog, réveil depuis une veille).

### Justification technique

Le MCU exécute son programme sans système d'exploitation multitâche complexe. Son exécution est **linéaire et déterministe** : le temps de réponse à un événement (interruption de capteur, front sur un bouton) est connu et constant. Il n'y a pas de latence imprévue liée à l'ordonnancement de tâches ni à la gestion de la mémoire virtuelle. Cette prévisibilité est indispensable pour la sécurité et le contrôle moteur du robot.

## Rôle du SBC (Raspberry Pi) — supervision, réseau, vision

Le SBC, par exemple un **Raspberry Pi**, est le « cerveau conscient » du robot. Il est chargé des tâches qui exigent de la puissance de calcul et de la connectivité :

- exécution du système d'exploitation et gestion du réseau (Wi-Fi, Ethernet) ;
- supervision du robot à distance et centralisation des journaux (logs) ;
- traitement d'image et vision par ordinateur (détection d'obstacles, reconnaissance de parcours) ;
- interface de pilotage (page web, application mobile) et prise de décisions de haut niveau.

Le Raspberry Pi n'est mentionné ici que comme exemple de SBC dans le cadre de la section 3.4 ; ses broches d'entrées/sorties et ses bus de communication sont détaillés aux chapitres 4, 5 et 11.

### Justification technique

Le SBC dispose d'un système d'exploitation complet avec pile logicielle firmware → noyau → OS → espace utilisateur. Cette richesse logicielle permet d'exécuter des applications réseau, des interfaces graphiques et des algorithmes de vision, mais introduit des délais imprévisibles (ordonnancement, interruptions masquées, mémoire virtuelle). Le SBC n'est donc pas adapté au contrôle moteur temps réel, où une réponse tardive peut provoquer une collision.

## Synthèse de la répartition

| Domaine | MCU (temps réel bas niveau) | SBC / Raspberry Pi (supervision, réseau, vision) |
|:--------|:----------------------------|:-------------------------------------------------|
| Contrôle moteur | ✅ Commande directe, modulation de largeur d'impulsion | ❌ Pas assez déterministe |
| Lecture capteurs rapides | ✅ Interruptions, réponse constante | ❌ Latence imprévisible |
| Sécurité et arrêt d'urgence | ✅ Réaction immédiate | ⚠️ Déclenchement via le MCU |
| Réseau (Wi-Fi, Ethernet) | ❌ Peu ou pas de connectique | ✅ Natif sur le SBC |
| Traitement d'image / vision | ❌ Puissance insuffisante | ✅ SoC et système d'exploitation adaptés |
| Supervision à distance | ❌ Pas d'interface réseau | ✅ Interface web, journaux, tableau de bord |
| Décision de haut niveau | ❌ Mémoire et calcul limités | ✅ Système d'exploitation complet et applications |

## Schéma de répartition des rôles

```mermaid
graph LR
    subgraph MCU["MCU — Temps réel bas niveau"]
        C1[Capteurs rapides]
        C2[Commande moteurs]
        C3[Sécurité / arrêt d'urgence]
    end

    subgraph SBC["SBC — Ex. Raspberry Pi — Supervision, réseau, vision"]
        S1[Réseau Wi-Fi / Ethernet]
        S2[Vision et traitement d'image]
        S3[Supervision et logs]
        S4[Décision de haut niveau]
    end

    MCU <==>|Données capteurs et ordres| SBC

    style MCU fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style SBC fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
```

## Limites à respecter

- Le MCU ne doit pas être chargé de tâches lourdes (traitement d'image, pile réseau complète) qui compromettraient son déterminisme.
- Le SBC ne doit pas être chargé du contrôle moteur temps réel, car son système d'exploitation ne garantit pas un délai de réponse constant.
- Les deux composants échangent des données de manière coordonnée : le MCU remonte l'état des capteurs et reçoit les ordres de déplacement ; le SBC prend les décisions de haut niveau et les traduit en consignes pour le MCU.

Les détails de la liaison physique et logicielle entre le MCU et le SBC sont abordés au chapitre 12 (architecture hybride).

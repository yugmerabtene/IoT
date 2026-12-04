# Chapitre 5 — Les broches GPIO du Raspberry Pi en détail

> **Cours : De l’électronique au robot mobile**
> **Rôle :** électronique-engineer (matériel, schémas, sécurité électrique)
> **Tandem :** software-engineer (fonctions alternatives UART / I2C / SPI / PWM, limites Linux — théorie uniquement, aucun code déployé)
> **Statut :** théorie GPIO + brochage uniquement (aucun montage pratique, aucun programmation déployée sur le Pi, aucun contrôle moteur)

---

## Introduction

Le Raspberry Pi est un **ordinateur à carte unique** (SBC) qui expose, via son connecteur d’entrées-sorties, un ensemble de broches **GPIO** (*General Purpose Input/Output*). Ces broches permettent de lire l’état de capteurs numériques et de commander des charges simples (LED, relais via transistor, etc.).

Ce chapitre a pour objet de maîtriser le **repérage matériel** des broches, leurs **modes d’utilisation** (entrée / sortie), leurs **fonctions alternatives** (bus et PWM) ainsi que les **limites et règles de sécurité** liées à l’environnement Linux.

Il ne contient **aucun montage pratique** (reporté au chapitre 6), **aucun code déployé sur le Raspberry Pi** et **aucun contrôle moteur** (reporté au chapitre 8). Il s’agit d’un support théorique de brochage et de sécurité électrique.

---

## 5.1 Repérage et brochage

### 5.1.1 Le connecteur GPIO 40 broches

Sur les modèles récents de Raspberry Pi (à partir du modèle B+), le connecteur d’entrées-sorties est un connecteur mâle de **40 broches** (2 rangées de 20, pas de 2,54 mm). Les broches sont **numérotées physiquement de 1 à 40** : la broche 1 se situe en haut à gauche (vue du connecteur face à soi), les impaires dans la colonne de gauche et les paires dans la colonne de droite.

Deux systèmes de numérotation coexistent et doivent être distingués sans ambiguïté :

- **Numérotation physique** (1 à 40) : position mécanique sur le connecteur. Utilisée pour le câblage.
- **Numérotation BCM** (Broadcom) : numérotation interne du SoC, utilisée par la majorité des bibliothèques logicielles. Une broche physique ne porte pas le même numéro en BCM (par exemple, la broche physique 8 est la broche BCM 14).

### 5.1.2 Rails d’alimentation et broches de masse

Le connecteur distribue trois rails principaux :

- **5 V** : broches physiques 2 et 4. Alimentation des périphériques USB et broches 5 V. Ce rail est directement relié à l’alimentation de la carte (attention, non régulé à 3,3 V).
- **3,3 V** : broches physiques 1 et 17. Alimentation de la logique des GPIO et des périphériques basse tension. **C’est la référence des niveaux logiques des GPIO.**
- **GND** (masse) : broches physiques 6, 9, 14, 20, 25, 30, 34 et 39. Référence de potentiel 0 V. Toutes les broches GND sont reliées entre elles sur la carte.

### 5.1.3 Schéma de brochage 40 broches (colorié par fonction)

Le schéma ci-dessous représente le connecteur 40 broches, colorié par fonction. Les GPIO à usage libre sont en vert, les alimentations en rouge/orange, les masses en gris, et les bus fonctionnels (UART, I2C, SPI, PWM) conservent la couleur GPIO avec leur fonction indiquée.

```mermaid
graph TD
    classDef gpio fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    classDef v5 fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    classDef v33 fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#e65100
    classDef gnd fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    classDef id fill:#cfd8dc,stroke:#607d8b,stroke-width:2px,color:#37474f

    subgraph Connecteur["Connecteur GPIO 40 broches (vue face, rangées impaires à gauche / paires à droite)"]
        direction TB
        subgraph Imp["Broches impaires (1, 3, ..., 39)"]
            p1["1<br/><b>3V3</b>"]:::v33
            p3["3<br/><b>GPIO2</b><br/>I2C1 SDA"]:::gpio
            p5["5<br/><b>GPIO3</b><br/>I2C1 SCL"]:::gpio
            p7["7<br/><b>GPIO4</b><br/>GPCLK0"]:::gpio
            p9["9<br/><b>GND</b>"]:::gnd
            p11["11<br/><b>GPIO17</b>"]:::gpio
            p13["13<br/><b>GPIO27</b>"]:::gpio
            p15["15<br/><b>GPIO22</b>"]:::gpio
            p17["17<br/><b>3V3</b>"]:::v33
            p19["19<br/><b>GPIO10</b><br/>SPI0 MOSI"]:::gpio
            p21["21<br/><b>GPIO9</b><br/>SPI0 MISO"]:::gpio
            p23["23<br/><b>GPIO11</b><br/>SPI0 SCLK"]:::gpio
            p25["25<br/><b>GND</b>"]:::gnd
            p27["27<br/><b>GPIO0</b><br/>ID_SD"]:::id
            p29["29<br/><b>GPIO5</b>"]:::gpio
            p31["31<br/><b>GPIO6</b>"]:::gpio
            p33["33<br/><b>GPIO13</b><br/>PWM1"]:::gpio
            p35["35<br/><b>GPIO19</b>"]:::gpio
            p37["37<br/><b>GPIO26</b>"]:::gpio
            p39["39<br/><b>GND</b>"]:::gnd
        end
        subgraph Pair["Broches paires (2, 4, ..., 40)"]
            p2["2<br/><b>5V</b>"]:::v5
            p4["4<br/><b>5V</b>"]:::v5
            p6["6<br/><b>GND</b>"]:::gnd
            p8["8<br/><b>GPIO14</b><br/>UART0 TXD"]:::gpio
            p10["10<br/><b>GPIO15</b><br/>UART0 RXD"]:::gpio
            p12["12<br/><b>GPIO18</b><br/>PWM0"]:::gpio
            p14["14<br/><b>GND</b>"]:::gnd
            p16["16<br/><b>GPIO23</b>"]:::gpio
            p18["18<br/><b>GPIO24</b>"]:::gpio
            p20["20<br/><b>GND</b>"]:::gnd
            p22["22<br/><b>GPIO25</b>"]:::gpio
            p24["24<br/><b>GPIO8</b><br/>SPI0 CE0"]:::gpio
            p26["26<br/><b>GPIO7</b><br/>SPI0 CE1"]:::gpio
            p28["28<br/><b>GPIO1</b><br/>ID_SC"]:::id
            p30["30<br/><b>GND</b>"]:::gnd
            p32["32<br/><b>GPIO12</b><br/>PWM0"]:::gpio
            p34["34<br/><b>GND</b>"]:::gnd
            p36["36<br/><b>GPIO16</b>"]:::gpio
            p38["38<br/><b>GPIO20</b>"]:::gpio
            p40["40<br/><b>GPIO21</b>"]:::gpio
        end
    end
```

### 5.1.4 Tableau de correspondance physique ↔ BCM

Le tableau ci-dessous donne la correspondance complète pour les 40 broches. Seules les broches marquées **GPIO** sont utilisables comme entrées/sorties numériques ; les broches **5 V**, **3,3 V** et **GND** sont des alimentations ; les broches **ID_SD / ID_SC** (27 et 28) sont réservées à l’EEPROM d’identification de la carte HAT et ne doivent pas être utilisées comme GPIO simples.

| Phys. | BCM | Nom | Fonction principale | Fonction alternative(s) | Catégorie |
|:-----:|:---:|:----|:--------------------|:------------------------|:----------|
| 1 | — | 3V3 | Alimentation 3,3 V | — | Alimentation |
| 2 | — | 5V | Alimentation 5 V | — | Alimentation |
| 3 | 2 | GPIO2 | Entrée/Sortie numérique | I2C1 SDA | GPIO (bus I2C) |
| 4 | — | 5V | Alimentation 5 V | — | Alimentation |
| 5 | 3 | GPIO3 | Entrée/Sortie numérique | I2C1 SCL | GPIO (bus I2C) |
| 6 | — | GND | Masse 0 V | — | Masse |
| 7 | 4 | GPIO4 | Entrée/Sortie numérique | GPCLK0 | GPIO |
| 8 | 14 | GPIO14 | Entrée/Sortie numérique | UART0 TXD | GPIO (bus UART) |
| 9 | — | GND | Masse 0 V | — | Masse |
| 10 | 15 | GPIO15 | Entrée/Sortie numérique | UART0 RXD | GPIO (bus UART) |
| 11 | 17 | GPIO17 | Entrée/Sortie numérique | — | GPIO |
| 12 | 18 | GPIO18 | Entrée/Sortie numérique | PWM0 | GPIO (PWM) |
| 13 | 27 | GPIO27 | Entrée/Sortie numérique | — | GPIO |
| 14 | — | GND | Masse 0 V | — | Masse |
| 15 | 22 | GPIO22 | Entrée/Sortie numérique | — | GPIO |
| 16 | 23 | GPIO23 | Entrée/Sortie numérique | — | GPIO |
| 17 | — | 3V3 | Alimentation 3,3 V | — | Alimentation |
| 18 | 24 | GPIO24 | Entrée/Sortie numérique | — | GPIO |
| 19 | 10 | GPIO10 | Entrée/Sortie numérique | SPI0 MOSI | GPIO (bus SPI) |
| 20 | — | GND | Masse 0 V | — | Masse |
| 21 | 9 | GPIO9 | Entrée/Sortie numérique | SPI0 MISO | GPIO (bus SPI) |
| 22 | 25 | GPIO25 | Entrée/Sortie numérique | — | GPIO |
| 23 | 11 | GPIO11 | Entrée/Sortie numérique | SPI0 SCLK | GPIO (bus SPI) |
| 24 | 8 | GPIO8 | Entrée/Sortie numérique | SPI0 CE0_N | GPIO (bus SPI) |
| 25 | — | GND | Masse 0 V | — | Masse |
| 26 | 7 | GPIO7 | Entrée/Sortie numérique | SPI0 CE1_N | GPIO (bus SPI) |
| 27 | 0 | GPIO0 | Réservé EEPROM HAT | ID_SD | Réservé (ID) |
| 28 | 1 | GPIO1 | Réservé EEPROM HAT | ID_SC | Réservé (ID) |
| 29 | 5 | GPIO5 | Entrée/Sortie numérique | — | GPIO |
| 30 | — | GND | Masse 0 V | — | Masse |
| 31 | 6 | GPIO6 | Entrée/Sortie numérique | — | GPIO |
| 32 | 12 | GPIO12 | Entrée/Sortie numérique | PWM0 | GPIO (PWM) |
| 33 | 13 | GPIO13 | Entrée/Sortie numérique | PWM1 | GPIO (PWM) |
| 34 | — | GND | Masse 0 V | — | Masse |
| 35 | 19 | GPIO19 | Entrée/Sortie numérique | — | GPIO |
| 36 | 16 | GPIO16 | Entrée/Sortie numérique | — | GPIO |
| 37 | 26 | GPIO26 | Entrée/Sortie numérique | — | GPIO |
| 38 | 20 | GPIO20 | Entrée/Sortie numérique | — | GPIO |
| 39 | — | GND | Masse 0 V | — | Masse |
| 40 | 21 | GPIO21 | Entrée/Sortie numérique | — | GPIO |
> **Note :** les fonctions alternatives PCM_CLK, PCM_FS et PCM_DIN (broches physiques 12, 32 et 33) existent sur le SoC, mais elles ne font pas partie du périmètre du sommaire 5.3 (UART, I2C, SPI, PWM). Elles sont donc retirées du tableau principal et ne sont pas utilisées dans les TP de ce cours.


**Règle de câblage fondamentale :** avant toute connexion, identifier la broche au multimètre (continuité vers un GND connu, tension au repos) et vérifier qu’on ne confond pas une broche **5 V** avec une broche **3,3 V** ou une broche **GPIO**. Appliquer 5 V sur une broche GPIO 3,3 V détruit le SoC.

---

## 5.2 Modes d’utilisation des GPIO

Une broche GPIO se configure dans l’un des deux modes fondamentaux suivants : **entrée** (`Input`) ou **sortie** (`Output`). Le mode est choisi par logiciel (théorie ; aucun déploiement dans ce chapitre).

### 5.2.1 Mode entrée (`Input`)

En mode entrée, la broche lit un niveau logique :

- **bas** (`0`, LOW) : tension proche de 0 V (GND) ;
- **haut** (`1`, HIGH) : tension proche de 3,3 V.

Une entrée non connectée (« en l’air ») est dite **flottante** : son potentiel est indéterminé et elle capte les parasites électromagnétiques, ce qui produit des lectures aléatoires. Il faut donc toujours fixer l’état de repos de l’entrée :

- **Pull-up interne** : une résistance de tirage vers 3,3 V est activée à l’intérieur du SoC. La broche lit `1` par défaut et passe à `0` lorsque l’interrupteur relie la broche au GND. Montage typique : bouton-poussoir entre la broche GPIO et le GND.
- **Pull-down interne** : une résistance de tirage vers le GND est activée. La broche lit `0` par défaut et passe à `1` lorsque l’interrupteur relie la broche à 3,3 V.
- **Aucune résistance (flottante)** : à éviter pour les entrées bouton/capteur tout-ou-rien.

**Schéma — Entrée avec pull-up interne (bouton vers GND) :**

```mermaid
graph LR
    classDef gpio fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef gnd fill:#eceff1,stroke:#455a64,stroke-width:2px

    GPIO["GPIO<br/>entrée<br/>(pull-up interne activé)"]:::gpio
    BP["Bouton-poussoir"]
    GND["GND<br/>0 V"]:::gnd

    GPIO --- BP --- GND
    style GPIO font-size:14px
```

**Schéma — Entrée avec pull-down interne (bouton vers 3,3 V) :**

```mermaid
graph LR
    classDef gpio fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef v33 fill:#fff3e0,stroke:#ef6c00,stroke-width:2px

    V33["3,3 V"]:::v33
    BP["Bouton-poussoir"]
    GPIO["GPIO<br/>entrée<br/>(pull-down interne activé)"]:::gpio

    V33 --- BP --- GPIO
    style GPIO font-size:14px
```

### 5.2.2 Mode sortie (`Output`)

En mode sortie, la broche impose un niveau logique :

- **bas** (`0`, LOW) : la broche est ramenée à 0 V (GND) par le SoC ;
- **haut** (`1`, HIGH) : la broche est ramenée à **3,3 V** par le SoC.

Une broche GPIO ne doit **jamais** être configurée en sortie et reliée directement à une source de tension extérieure (risque de court-circuit et de destruction du SoC).

### 5.2.3 Limites de courant des GPIO

Le SoC du Raspberry Pi limite le courant que chaque broche GPIO peut fournir ou absorber. À titre indicatif (à confirmer sur la fiche constructeur du modèle utilisé) :

- courant recommandé par broche GPIO : de l’ordre de **16 mA** maximum en continu ;
- courant total recommandé sur l’ensemble des broches GPIO : de l’ordre de **50 mA** ;
- le rail **3,3 V** peut alimenter des périphériques externes dans la limite de quelques centaines de mA selon le modèle et l’alimentation de la carte.

**Conséquence pratique :** une broche GPIO ne peut pas commander directement une charge puissante (moteur, relais haute puissance, ruban LED). Elle commande une LED faible puissance via une résistance de limitation, ou pilote un transistor/MOSFET qui assume la charge (chapitres 2, 6 et 8).

**Calcul de la résistance de limitation pour une LED (loi d’Ohm) :**

Une LED présente une chute de tension directe notée $U_{\text{LED}}$. Pour viser un courant $I$ depuis une sortie GPIO à $3,3\,\text{V}$, la résistance série $R$ s’en déduit par la loi d’Ohm :

$$U = R \cdot I$$

$$R = \frac{U_{\text{GPIO}} - U_{\text{LED}}}{I}$$

Exemple numérique avec une LED rouge ($U_{\text{LED}} \approx 2,0\,\text{V}$) et un courant visé $I = 10\,\text{mA} = 10 \times 10^{-3}\,\text{A}$ :

$$R = \frac{3,3 - 2,0}{10 \times 10^{-3}} = 130\,\Omega$$

On choisit une valeur normalisée supérieure ou égale, par exemple $150\,\Omega$ ou $220\,\Omega$, afin de ne pas dépasser le courant admissible de la broche ni celui de la LED.

**Formule de puissance dissipée (vérification) :**

$$P = U \cdot I = R \cdot I^{2} = \frac{U^{2}}{R}$$

---

## 5.3 Fonctions alternatives et bus

Une broche GPIO est **multiplexée** : selon la configuration logicielle, elle peut assumer sa fonction par défaut (entrée/sortie numérique) ou une **fonction alternative** rattachée à un périphérique intégré du SoC (UART, I2C, SPI, PWM). Une même broche ne peut exercer qu’une seule fonction à un instant donné.

### 5.3.1 UART (liaison série asynchrone)

L’**UART** (*Universal Asynchronous Receiver-Transmitter*) est une liaison série à deux fils (TX et RX) utilisée pour le débogage, la console système et la communication avec un microcontrôleur ou un module externe.

Sur le connecteur 40 broches :

- **TXD (émission)** : broche physique 8, BCM 14 (UART0 TXD) ;
- **RXD (réception)** : broche physique 10, BCM 15 (UART0 RXD) ;
- référence de masse : toute broche GND.

Niveau logique : **3,3 V strict**. Relier un périphérique 5 V sur une broche UART du Pi nécessite un adaptateur de niveau (shifteur) ou un diviseur de tension.

### 5.3.2 I2C (bus à deux fils)

L’**I2C** (*Inter-Integrated Circuit*) est un bus série à deux fils permettant de connecter plusieurs capteurs et périphériques sur un même couple de broches.

- **SDA (données)** : broche physique 3, BCM 2 (I2C1 SDA) ;
- **SCL (horloge)** : broche physique 5, BCM 3 (I2C1 SCL) ;
- chaque ligne nécessite une **résistance de pull-up vers 3,3 V** (typiquement $2,2\,\text{k}\Omega$ ou $4,7\,\text{k}\Omega$) si le périphérique n’en intègre pas déjà ;
- adressage sur 7 bits ; chaque périphérique possède une adresse propre sur le bus.

Niveau logique : **3,3 V strict**.

### 5.3.3 SPI (bus série rapide)

L’**SPI** (*Serial Peripheral Interface*) est un bus série synchrone rapide, maître/esclave, utilisé pour les afficheurs, capteurs haute vitesse et mémoires.

- **MOSI** (Maître vers Esclave) : broche physique 19, BCM 10 ;
- **MISO** (Esclave vers Maître) : broche physique 21, BCM 9 ;
- **SCLK** (horloge maître) : broche physique 23, BCM 11 ;
- **CE0** (sélection d’esclave 0) : broche physique 24, BCM 8 ;
- **CE1** (sélection d’esclave 1) : broche physique 26, BCM 7 ;
- référence de masse : toute broche GND.

Niveau logique : **3,3 V strict**.

### 5.3.4 PWM (modulation de largeur d’impulsion)

Le **PWM** (*Pulse Width Modulation*) génère un signal carré de période fixe dont le rapport cyclique (tonus) est variable. Il sert à faire varier la puissance moyenne délivrée à une charge (vitesse moteur, luminosité LED) ou à générer un signal de commande pour un servo.

Broches matérielles PWM courantes sur le connecteur 40 broches :

| Broche physique | BCM | Fonction PWM |
|:---------------:|:---:|:-------------|
| 12 | 18 | PWM0 |
| 32 | 12 | PWM0 |
| 33 | 13 | PWM1 |
| 35 | 19 | PWM1 (selon modèle) |

Le PWM matériel est généré par le SoC et est plus stable qu’un PWM obtenu par boucle logicielle. Néanmoins, sous Linux, il reste soumis aux contraintes du système d’exploitation (voir 5.4).

**Schéma — Multiplexage des fonctions d’une broche GPIO :**

```mermaid
graph LR
    classDef gpio fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef uart fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    classDef i2c fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef spi fill:#e8eaf6,stroke:#3f51b5,stroke-width:2px
    classDef pwm fill:#fce4ec,stroke:#ad1457,stroke-width:2px

    GPIO["GPIO<br/>(BCM, configuration logicielle)"]:::gpio
    GPIO -->|Défaut| EN["Entrée /<br/>Sortie numérique"]
    GPIO -->|Alternatif| UART["UART<br/>TX / RX"]:::uart
    GPIO -->|Alternatif| I2C["I2C<br/>SDA / SCL"]:::i2c
    GPIO -->|Alternatif| SPI["SPI<br/>MOSI / MISO /<br/>SCLK / CE"]:::spi
    GPIO -->|Alternatif| PWM["PWM<br/>(matériel)"]:::pwm

    style GPIO font-size:14px
```

---

## 5.4 Limites sous Linux et sécurité électrique

### 5.4.1 Absence de temps réel strict depuis l’espace utilisateur

Le Raspberry Pi exécute un **système d’exploitation complet (Linux)**. Contrairement à un microcontrôleur (chapitre 3, section 3.2), Linux est un système multitâche préemptif non déterministe :

- le noyau gère simultanément de nombreux processus, interruptions et pilotes ;
- la planification des tâches et les changements de contexte introduisent des latences variables et imprévisibles ;
- depuis un programme en **espace utilisateur** (script ou application), on ne peut garantir un délai de réponse constant ni un timing précis à la microseconde près.

**Conséquences pour le robot mobile :**

- un signal PWM ou une génération de front précis en espace utilisateur peut subir de la gigue (*jitter*) ;
- la détection rapide d’un obstacle ou d’un arrêt d’urgence par lecture répétée d’un GPIO (*polling*) n’est pas fiable en temps critique ;
- le contrôle moteur en boucle fermée rapide (encodeurs, asservissement) doit être confié à un **microcontrôleur** dédié, le Raspberry Pi réservant la supervision, le réseau et les traitements lourds (architecture hybride, chapitres 7, 8 et 12).

Le PWM matériel généré par le SoC est préférable à un PWM logiciel, mais il ne lève pas entièrement la contrainte de temps réel sous Linux.

### 5.4.2 Protection des broches 3,3 V et prévention des surtensions

Les GPIO du Raspberry Pi supportent exclusivement le niveau **3,3 V**. Toute tension supérieure appliquée sur une broche GPIO risque d’endommager définitivement le SoC.

**Règles de protection :**

- ne jamais appliquer plus de **3,3 V** sur une broche GPIO configurée en entrée ;
- pour interférer un capteur ou un bus 5 V (UART d’un périphérique externe, par exemple), utiliser un **diviseur de tension** ou un **circuit de conversion de niveau (shifteur 5 V ↔ 3,3 V)** ;
- en sortie, ne jamais relier une broche GPIO directement à une source de tension extérieure (court-circuit vers 5 V ou vers le GND) ;
- pour piloter une charge inductive (relais, électroaimant, moteur), placer systématiquement une **diode de roue libre** en parallèle de la charge, cathode vers le plus, afin de protéger le transistor de commande des tensions de rupture (chapitre 2, section 2.2) ;
- ajouter une **résistance de série** en entrée sur toute broche exposée à un signal extérieur, pour limiter le courant en cas de dépassement accidentel.

### 5.4.3 Câblage fiable et masse commune

Un câblage fiable est une condition de sécurité et de bon fonctionnement :

- **masse commune** : tous les circuits qui échangent des signaux doivent partager une référence GND commune ; sans masse commune, les niveaux logiques 0 et 1 n’ont pas de signification partagée ;
- séparer physiquement, autant que possible, les câbles d’**alimentation (5 V)** et les câbles de **signal (GPIO 3,3 V)** afin de limiter les couplages parasites ;
- utiliser des connecteurs et du câblage de section adaptée au courant transporté ; éviter les fils volants sous tension non isolés ;
- vérifier au multimètre, **avant mise sous tension**, l’absence de court-circuit entre 5 V et GND, entre 3,3 V et GND, et la présence des tensions attendues aux rails (chapitre 1, section 1.5) ;
- respecter la prévention des décharges électrostatiques (ESD) en touchant une masse reliée avant de manipuler la carte.

### 5.4.4 Mise en œuvre sécurisée (checklist avant alimentation)

1. Identifier chaque broche au schéma (physique ↔ BCM) et vérifier sa catégorie (5 V / 3,3 V / GND / GPIO / réservé).
2. Confirmer que tout signal envoyé vers une broche GPIO est cantonné à **3,3 V maximum**.
3. Vérifier les pull-up / pull-down des entrées pour éviter les états flottants.
4. Confirmer la présence d’une masse commune entre le Raspberry Pi et tout périphérique extérieur.
5. Mesurer les rails d’alimentation et vérifier l’absence de court-circuit au multimètre avant le premier démarrage.
6. Ne pas connecter ou déconnecter de périphérique sur le connecteur GPIO tant que le Raspberry Pi est sous tension.

---

## Conclusion du chapitre 5

Ce chapitre a permis de repérer les 40 broches du connecteur GPIO du Raspberry Pi, de distinguer la numérotation physique (1–40) de la numérotation BCM, d’identifier les rails 5 V, 3,3 V et les masses GND, et de comprendre les deux modes fondamentaux des GPIO (entrée avec pull-up / pull-down, sortie 3,3 V) ainsi que leurs limites de courant. Les fonctions alternatives UART, I2C, SPI et PWM ont été présentées avec leurs broches dédiées, et les limites imposées par Linux (absence de temps réel strict en espace utilisateur) ainsi que les règles de sécurité électrique (protection 3,3 V, câblage fiable, masse commune) ont été exposées.

Le prochain chapitre (chapitre 6) passera à la pratique : premiers montages sur Raspberry Pi, sorties numériques (LED via transistor), entrées numériques (bouton avec gestion du rebond) et premiers capteurs sur bus I2C et PWM, toujours sous le niveau **3,3 V strict**.

---

**Références croisées du cours :** chapitre 1 (grandeurs électriques, niveaux logiques 3,3 V / 5 V, multimètre), chapitre 2 (résistances, diviseur, transistors, diodes de roue libre), chapitre 3 (MPU / MCU / SBC), chapitre 4 (architecture matérielle du Raspberry Pi).

# Chapitre 6 — Premiers montages et pilotage sur Raspberry Pi

> **Cours : De l'électronique au robot mobile**
> **Rôle :** électronique-engineer (matériel, schémas de câblage, calculs de composants, sécurité électrique) + software-engineer (code Python, pilotage logiciel, adressage bus, configuration GPIO en logiciel)
> **Tandem obligatoire :** electronique-engineer et software-engineer travaillent en tandem sur ce chapitre.
> **Statut :** chapitre pratique — montages réels sur breadboard et scripts déployés sur le Raspberry Pi (niveau 3,3 V strict).

---

## Introduction

Ce chapitre est le premier chapitre pratique du cours. Il met en œuvre sur le Raspberry Pi les concepts théoriques des chapitres 1 à 5 :

- grandeurs électriques et loi d'Ohm (chapitre 1) ;
- résistances, transistors, diodes et LED (chapitre 2) ;
- microprocesseur / microcontrôleur / SBC (chapitre 3) ;
- architecture matérielle du Raspberry Pi, rails d'alimentation et préparation système (chapitre 4) ;
- brochage GPIO, numérotation physique vs BCM, limites 3,3 V, fonctions alternatives UART / I2C / SPI / PWM, sécurité électrique (chapitre 5).

Le périmètre couvre trois familles de montages :

1. **6.1 Sorties numériques** : commander une LED directement, puis une charge plus puissante via transistor (BJT ou MOSFET) avec diode de roue libre si la charge est inductive.
2. **6.2 Entrées numériques** : lire un bouton-poussoir ou un capteur tout-ou-rien, avec gestion de l'état de repos (pull-up / pull-down) et traitement du rebond.
3. **6.3 Premiers capteurs/actionneurs sur bus** : lecture d'un capteur simple sur bus I2C et génération d'un signal modulé PWM.

La partie **matériel** (câblage, schémas Mermaid, calculs de composants, sécurité électrique) est rédigée par `electronique-engineer`. La partie **logiciel** (scripts Python, configuration des GPIO, lecture des bus, anti-rebond) est rédigée par `software-engineer`. Aucun code Python n'est présent dans les sections matérielles, et aucun schéma de câblage matériel n'est présent dans les sections logicielles.

---

## Sécurité électrique — niveaux 3,3 V strict et masse commune

Les règles suivantes s'appliquent à **tous les montages de ce chapitre** :

- **Niveau logique des GPIO : 3,3 V strict.** Aucune broche GPIO ne doit recevoir plus de 3,3 V. Une tension de 5 V appliquée sur une broche GPIO détruit le SoC.
- **Masse commune obligatoire.** Tous les circuits échangeant des signaux (Raspberry Pi, capteurs, actionneurs, transistors) doivent partager une référence GND commune. Sans masse commune, les niveaux logiques 0 et 1 n'ont pas de signification partagée.
- **Pas de court-circuit GPIO.** Une broche configurée en sortie ne doit jamais être reliée directement au GND ni à une source de tension extérieure.
- **Courant par broche limité.** Le courant recommandé par broche GPIO est de l'ordre de 16 mA maximum en continu ; le courant total sur l'ensemble des GPIO est de l'ordre de 50 mA. Une charge puissante ne doit jamais être alimentée directement par une GPIO.
- **Diode de roue libre.** Toute charge inductive (relais, électroaimant, moteur) doit être protégée par une diode de roue libre placée en parallèle de la charge, cathode vers le potentiel le plus élevé.
- **Résistance de protection en entrée.** Toute broche GPIO exposée à un signal extérieur doit être protégée par une résistance de série limitant le courant en cas de dépassement accidentel.

### Checklist avant alimentation

Avant toute mise sous tension d'un montage du chapitre 6, vérifier :

1. Chaque broche est identifiée au schéma (physique ↔ BCM) et sa catégorie confirmée (5 V / 3,3 V / GND / GPIO / réservé).
2. Tout signal connecté à une broche GPIO est cantonné à **3,3 V maximum**.
3. Les entrées utilisent un pull-up ou un pull-down (interne ou externe) pour éviter l'état flottant.
4. Une masse commune relie le Raspberry Pi à chaque périphérique extérieur.
5. Au multimètre (chapitre 1, section 1.5), absence de court-circuit entre 5 V et GND, entre 3,3 V et GND, et présence des tensions attendues aux rails.
6. Aucun périphérique n'est connecté ou déconnecté sur le connecteur GPIO tant que le Raspberry Pi est sous tension (prévention ESD et courts-circuits).

---

## 6.1 Sorties numériques : commander une LED ou une charge via transistor

### Choix de broches GPIO (à valider avec le tandem)

| Fonction | Broche physique | BCM | Usage | Remarque |
|:--------:|:---------------:|:---:|:------|:---------|
| LED directe | 11 | 17 | Sortie numérique 3,3 V | GPIO libre, aucune fonction alternative critique |
| Commande transistor | 13 | 27 | Sortie numérique 3,3 V | Commande de base de BJT ou porte de MOSFET |
| (PWM, voir 6.3) | 12 | 18 | PWM0 | Réservé à la section 6.3 |
| (I2C, voir 6.3) | 3 et 5 | 2 et 3 | I2C1 SDA / SCL | Réservé à la section 6.3 |
| (Entrée, voir 6.2) | 7 | 4 | Entrée avec pull-up | Réservé à la section 6.2 |

---

### 6.1.1 Commande directe d'une LED

#### Matériel

- 1 × Raspberry Pi (GPIO accessible)
- 1 × LED (rouge, verte ou jaune, selon disponibilité)
- 1 × résistance de limitation $R_{\text{limit}}$ (valeur calculée ci-dessous, normalisée $150\,\Omega$ ou $220\,\Omega$)
- Fils de câblage, breadboard

#### Schéma de câblage (Mermaid)

```mermaid
graph LR
    classDef gpio fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    classDef gnd fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238

    Pi["Raspberry Pi<br/>GPIO17 (pin 11)<br/>sortie 3,3 V"]:::gpio
    R["R_limit<br/>limitation de courant"]
    LED["LED<br/>anode vers Pi, cathode vers GND<br/>chute directe U_LED"]
    GND["GND<br/>0 V"]:::gnd

    Pi --> R --> LED --> GND
    style Pi font-size:14px
    style LED font-size:14px
```

#### Calcul de la résistance de limitation

Une LED présente une chute de tension directe notée $U_{\text{LED}}$. Pour viser un courant de fonctionnement $I$ depuis une sortie GPIO à $3,3\,\text{V}$, la résistance série $R_{\text{limit}}$ s'en déduit par la loi d'Ohm :

$$R_{\text{limit}} = \frac{U_{\text{GPIO}} - U_{\text{LED}}}{I}$$

Exemple numérique avec une LED rouge ($U_{\text{LED}} \approx 2,0\,\text{V}$) et un courant visé $I = 10\,\text{mA} = 10 \times 10^{-3}\,\text{A}$ :

$$R_{\text{limit}} = \frac{3,3 - 2,0}{10 \times 10^{-3}} = 130\,\Omega$$

On choisit une valeur normalisée supérieure ou égale afin de ne pas dépasser le courant admissible de la broche ni celui de la LED, par exemple :

$$R_{\text{limit}} = 150\,\Omega \quad \text{ou} \quad 220\,\Omega$$

**Vérification de la puissance dissipée** (loi de Joule) :

$$P = U \cdot I = R \cdot I^{2} = \frac{U^{2}}{R}$$

Avec $R = 150\,\Omega$ et $I = 10\,\text{mA}$ : $P = 150 \times (10 \times 10^{-3})^{2} = 15\,\text{mW}$, bien en dessous de la puissance nominale d'une résistance classique ($250\,\text{mW}$ ou plus).

#### Règles de sécurité électrique

- La résistance de limitation est **obligatoire** ; relier une LED directement entre une GPIO 3,3 V et le GND détruirait la LED et/ou la broche GPIO.
- Respecter le sens de montage de la LED : anode vers la GPIO, cathode vers le GND (via la résistance).
- Courant visé inférieur à $16\,\text{mA}$ par broche (limite indicative du SoC).

#### Logiciel — script de pilotage de la LED

**Prérequis logiciels**

```bash
sudo apt update
sudo apt install python3-rpi.gpio
```

Vérifier que l'utilisateur appartient au groupe `gpio` (ou exécuter avec `sudo` si nécessaire).

**Adressage GPIO**

| Élément | Valeur |
|---------|--------|
| Broche utilisée | GPIO 17 (numérotation **BCM**) |
| Broche physique | 11 (connecteur 40 broches) |
| Niveau logique actif | `GPIO.HIGH` → **3,3 V** |
| Niveau logique inactif | `GPIO.LOW` → 0 V |
| Bibliothèque | `RPi.GPIO` |

**Schéma de flux logique (Mermaid)**

```mermaid
flowchart TD
    A[Démarrage du script] --> B[Initialisation RPi.GPIO]
    B --> C[Configurer GPIO17 en sortie, état initial bas]
    C --> D{Boucle infinie}
    D --> E[GPIO17 = HAUT 3,3 V : LED allumée]
    E --> F[Attente 1 s]
    F --> G[GPIO17 = BAS 0 V : LED éteinte]
    G --> H[Attente 1 s]
    H --> D
    D -.->|Ctrl+C / interruption| I[Bloc finally]
    I --> J[GPIO.cleanup() : toutes les broches en entrée]
    J --> K[Fin du script]
```

**Script Python complet et commenté**

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
chapitre_06_01_led.py
-------------------
Allumage / extinction d'une LED via une sortie GPIO du Raspberry Pi.

Bibliotheque : RPi.GPIO
Broche : GPIO17 (BCM) = broche physique 11.
Niveau logique : 3,3 V actif (HAUT), 0 V inactif (BAS).

Securite : ce script pilote uniquement une LED faible puissance directement
ou via un interrupteur de puissance (transistor) realise par
electronique-engineer. Aucune tension de 5 V n'est appliquee au GPIO.
"""

import RPi.GPIO as GPIO
import time
import sys

# --- Configuration des broches (BCM) ---
LED_GPIO = 17      # Numérotation BCM du Raspberry Pi
LED_PHYS = 11      # Broche physique sur le connecteur 40 broches

# --- Initialisation de la bibliothèque ---
GPIO.setwarnings(False)          # Désactive les avertissements de reconfiguration
GPIO.setmode(GPIO.BCM)           # Utilise la numérotation BCM (et non physique)

# Configuration de la broche en sortie, état initial bas (LED éteinte, 0 V)
GPIO.setup(LED_GPIO, GPIO.OUT, initial=GPIO.LOW)

def allumer_led():
    """Place la broche GPIO17 au niveau HAUT (3,3 V)."""
    GPIO.output(LED_GPIO, GPIO.HIGH)
    print(f"[GPIO{LED_GPIO}] LED ALLUMEE (niveau HAUT, 3,3 V)")

def eteindre_led():
    """Place la broche GPIO17 au niveau BAS (0 V)."""
    GPIO.output(LED_GPIO, GPIO.LOW)
    print(f"[GPIO{LED_GPIO}] LED ETEINTE (niveau BAS, 0 V)")

def main():
    print("=== TP 6.1 : Sortie numerique - pilotage LED ===")
    print(f"Broche utilisee : GPIO{LED_GPIO} (BCM) / broche physique {LED_PHYS}")
    print("Appuyez sur Ctrl+C pour arrêter le script proprement.\n")

    try:
        while True:
            allumer_led()
            time.sleep(1.0)          # LED allumee pendant 1 seconde
            eteindre_led()
            time.sleep(1.0)          # LED eteinte pendant 1 seconde
    except KeyboardInterrupt:
        print("\nArrêt demandé par l'utilisateur (Ctrl+C).")
    finally:
        # Nettoyage obligatoire : remet toutes les broches GPIO en entree.
        # Cela evite qu'une broche reste pilotee en sortie après l'arret du script.
        GPIO.cleanup()
        print("GPIO liberees (cleanup effectue). Script termine.")

if __name__ == "__main__":
    main()
```

**Explications pas-à-pas**

1. `GPIO.setmode(GPIO.BCM)` : choisit la numérotation **BCM** (broadcom), cohérente avec le chapitre 5 (tableau physique ↔ BCM).
2. `GPIO.setup(LED_GPIO, GPIO.OUT, initial=GPIO.LOW)` : configure la broche en **sortie** et l'initialise à 0 V pour éviter un allumage intempestif au démarrage.
3. `GPIO.output(LED_GPIO, GPIO.HIGH)` / `GPIO.LOW` : applique respectivement **3,3 V** ou **0 V** sur la broche.
4. `try / except KeyboardInterrupt / finally` : garantit l'exécution de `GPIO.cleanup()` même si l'utilisateur interrompt le programme. Sans cela, la broche resterait configurée en sortie et pourrait verrouiller le matériel.
5. `GPIO.cleanup()` : remet toutes les broches utilisées en **entrée** (état sûr, haute impedance). C'est la contrepartie logicielle de la mise en sécurité électrique préconisée au chapitre 5.

---

### 6.1.2 Commande d'une charge via transistor (BJT ou MOSFET)

Une broche GPIO ne peut pas commander directement une charge puissante (relais, électroaimant, petit moteur, ruban LED). Elle commande un **transistor en commutation** qui assume la puissance de la charge.

#### Matériel

- 1 × transistor BJT NPN (ex. BC547, 2N2222) ou MOSFET N-canal logique (seuil de porte compatible 3,3 V)
- 1 × résistance de base $R_{\text{base}}$ (valeur calculée ci-dessous)
- 1 × charge : relais 5 V, électroaimant, petit moteur DC ou ruban LED
- 1 × diode de roue libre (ex. 1N4007, 1N4148 pour faible courant)
- Alimentation de la charge : rail 5 V du Pi (petites charges uniquement) ou alimentation externe séparée
- Fils de câblage, breadboard

#### Schéma de câblage (Mermaid) — transistor BJT NPN en commutation

```mermaid
graph LR
    classDef gpio fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    classDef v5 fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    classDef gnd fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238

    Pi["Raspberry Pi<br/>GPIO27 (pin 13)<br/>sortie 3,3 V"]:::gpio
    RB["R_base<br/>≈ 1 kΩ à 10 kΩ"]
    Q["Transistor BJT NPN<br/>collecteur vers charge, émetteur vers GND"]
    LOAD["Charge (relais, électroaimant,<br/>petit moteur, etc.)"]
    D["Diode de roue libre<br/>en parallèle de la charge,<br/>cathode vers le +"]
    VCC["5 V rail Pi<br/>ou alimentation externe"]:::v5
    GND["GND commun<br/>0 V"]:::gnd

    Pi --> RB --> Q
    Q --> LOAD
    LOAD --> VCC
    VCC --> GND
    D -.->|cathode vers VCC,<br/>anode vers collecteur| LOAD
    style Pi font-size:14px
    style Q font-size:14px
```

> Si la commande se fait par un **MOSFET N-canal**, remplacer le BJT par le MOSFET : la porte est commandée par la GPIO via une résistance de porte ($R_{\text{gate}} \approx 100\,\Omega$ à $1\,\text{k}\Omega$), une résistance de tirage vers le GND ($10\,\text{k}\Omega$) évite l'allumage intempestif au démarrage.

#### Calcul de la résistance de base (transistor BJT)

Le transistor fonctionne en commutation (zone de saturation). Le courant de base $I_{\text{B}}$ doit être suffisant pour saturer le transistor :

$$I_{\text{B}} = \frac{I_{\text{charge}}}{\beta_{\text{forced}}}$$

où $\beta_{\text{forced}}$ est le gain en forçage (typiquement 10 à 20 pour garantir la saturation).

La résistance de base se calcule alors par la loi d'Ohm, en tenant compte de la chute de tension base-émetteur $U_{\text{BE}} \approx 0,7\,\text{V}$ :

$$R_{\text{base}} = \frac{U_{\text{GPIO}} - U_{\text{BE}}}{I_{\text{B}}} = \frac{3,3 - 0,7}{I_{\text{B}}}$$

Exemple numérique : une charge de $I_{\text{charge}} = 100\,\text{mA} = 0,1\,\text{A}$, avec $\beta_{\text{forced}} = 10$ :

$$I_{\text{B}} = \frac{0,1}{10} = 10\,\text{mA} = 10 \times 10^{-3}\,\text{A}$$

$$R_{\text{base}} = \frac{3,3 - 0,7}{10 \times 10^{-3}} = 260\,\Omega$$

On choisit une valeur normalisée proche, par exemple $270\,\Omega$ ou $330\,\Omega$, tout en vérifiant que le courant de base reste inférieur à la limite de la broche GPIO ($\approx 16\,\text{mA}$).

#### Diode de roue libre (charge inductive uniquement)

Si la charge est inductive (relais, électroaimant, moteur), sa désamorçage génère une haute tension de rupture susceptible de détruire le transistor. Une **diode de roue libre** est placée en parallèle de la charge, **cathode vers le potentiel le plus élevé** (alimentation de la charge), anode vers le collecteur du transistor.

- En repos (transistor fermé) : la diode est inverse-polarisée, elle ne conduit pas.
- À l'extinction (transistor ouvert) : le courant inductif se décharge dans la diode, limitant la surtension.

#### Règles de sécurité électrique

- **Diode de roue libre obligatoire** pour toute charge inductive. Oublier cette diode expose le transistor et le Raspberry Pi à des surtensions destructrices.
- Séparer physiquement les câbles d'alimentation (5 V) et les câbles de signal (GPIO 3,3 V) pour limiter les couplages parasites.
- Ne pas alimenter une charge puissante directement depuis le rail 5 V du Raspberry Pi si son courant dépasse quelques centaines de mA ; utiliser une alimentation externe avec masse commune reliée au GND du Pi.
- Vérifier que le courant de charge ne dépasse pas les capacités du transistor et de l'alimentation.

---

## 6.2 Entrées numériques : lire un bouton-poussoir ou un capteur tout-ou-rien

### 6.2.1 Principe et état de repos (pull-up / pull-down)

Une entrée GPIO non connectée est **flottante** : son potentiel est indéterminé et elle capte les parasites électromagnétiques, produisant des lectures aléatoires. Il faut donc fixer l'état de repos de l'entrée :

- **Pull-up interne activé** : la broche est tirée vers 3,3 V en repos (état logique `1`). Un bouton-poussoir relie la broche au GND lorsqu'il est appuyé, faisant passer l'état à `0`. C'est le montage recommandé car il utilise les résistances internes du SoC et ne nécessite aucun composant externe supplémentaire.
- **Pull-down interne activé** : la broche est tirée vers le GND en repos (état logique `0`). Un bouton relie la broche à 3,3 V lorsqu'il est appuyé (état `1`). Ce montage nécessite d'appliquer 3,3 V sur le bouton ; il est plus sensible aux erreurs de câblage (risque d'appliquer 5 V par erreur).
- **Aucune résistance (flottante)** : à proscrire pour les entrées bouton / capteur tout-ou-rien.

**Logique de lecture (pull-up recommandé) :**

| État du bouton | Broche GPIO | Niveau logique | Lecture logicielle |
|:--------------:|:-----------:|:--------------:|:------------------:|
| Repos (non appuyé) | relié à 3,3 V via pull-up interne | haut (3,3 V) | `1` |
| Appuyé | relié au GND par le bouton | bas (0 V) | `0` |

### 6.2.2 Schéma de câblage (bouton + pull-up interne)

#### Matériel

- 1 × Raspberry Pi (GPIO accessible)
- 1 × bouton-poussoir (ou capteur tout-ou-rien à contact sec)
- 1 × résistance de protection en série $R_{\text{prot}} \approx 1\,\text{k}\Omega$ (optionnelle mais recommandée)
- Fils de câblage, breadboard

#### Schéma de câblage (Mermaid)

```mermaid
graph LR
    classDef gpio fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    classDef gnd fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238

    Pi["Raspberry Pi<br/>GPIO4 (pin 7)<br/>entrée, pull-up interne activé"]:::gpio
    Rprot["R_prot<br/>≈ 1 kΩ<br/>protection de l'entrée"]
    BP["Bouton-poussoir<br/>normalement ouvert (NO)<br/>au repos : circuit ouvert"]
    GND["GND<br/>0 V"]:::gnd

    Pi --> Rprot --> BP --> GND
    style Pi font-size:14px
    style BP font-size:14px
```

> Le capteur tout-ou-rien (fin de course, capteur de contact, interrupteur de fin de course) se câble de la même manière : un contact sec entre la broche GPIO (via $R_{\text{prot}}$) et le GND.

#### Calcul de la résistance de protection en série

La résistance de protection limite le courant entrant dans la broche GPIO en cas de dysfonctionnement (par exemple si la broche est accidentellement configurée en sortie bas et reliée au GND via le bouton). Pour une tension maximale de $3,3\,\text{V}$ et un courant de sécurité visé de $1\,\text{mA}$ :

$$R_{\text{prot}} \geqslant \frac{U_{\text{GPIO}}}{I_{\text{max}}} = \frac{3,3}{1 \times 10^{-3}} = 3,3\,\text{k}\Omega$$

Une valeur de $1\,\text{k}\Omega$ à $10\,\text{k}\Omega$ est un bon compromis : elle limite suffisamment le courant sans dégrader la lecture de l'entrée. Le pull-up interne du Raspberry Pi est de l'ordre de $50\,\text{k}\Omega$ à $100\,\text{k}\Omega$ ; une résistance série de $1\,\text{k}\Omega$ est négligeable devant cette valeur et ne perturbe pas le niveau logique.

#### Gestion du rebond (approche matérielle et logicielle)

Les contacts mécaniques d'un bouton-poussoir rebondissent pendant quelques millisecondes à la fermeture et à l'ouverture, ce qui produit plusieurs fronts successifs détectables par une lecture rapide. Plusieurs niveaux de traitement existent :

- **Traitement logiciel** : temporisation d'attente après détection d'un front, ou échantillonnage répétitif avec confirmation sur plusieurs lectures consécutives (implémenté dans le script ci-dessous).
- **Filtrage matérielle optionnel** : un condensateur de découplage en parallèle sur la broche d'entrée (valeur typique $10\,\text{nF}$ à $100\,\text{nF}$) lisse les fronts rapides. Ce condensateur doit être placé au plus près de la broche GPIO et du GND.

Le calcul d'une constante de temps $RC$ pour un filtre matériel simple :

$$\tau = R \cdot C$$

avec $R = 1\,\text{k}\Omega$ et $C = 10\,\text{nF} = 10 \times 10^{-9}\,\text{F}$ :

$$\tau = 1 \times 10^{3} \times 10 \times 10^{-9} = 10 \times 10^{-6}\,\text{s} = 10\,\mu\text{s}$$

Ce filtre atténue les rebonds de très haute fréquence ; le rebond mécanique proprement dit (quelques ms) est préférablement traité en logiciel.

#### Règles de sécurité électrique / protection des entrées

- Ne jamais appliquer plus de $3,3\,\text{V}$ sur une broche GPIO configurée en entrée.
- Pour interférer un capteur ou un signal 5 V, utiliser un diviseur de tension ou un convertisseur de niveau (shifteur 5 V ↔ 3,3 V), comme présenté au chapitre 5, section 5.4.2.
- Ajouter une résistance de série en entrée sur toute broche exposée à un signal extérieur (limite le courant en cas de dépassement accidentel).
- Vérifier la continuité et l'absence de court-circuit avant mise sous tension (multimètre, chapitre 1, section 1.5).

#### Logiciel — script de lecture du bouton avec anti-rebond

**Prérequis logiciels**

```bash
sudo apt install python3-rpi.gpio
```

**Adressage GPIO**

| Élément | Valeur |
|---------|--------|
| Broche bouton | GPIO 4 (BCM), broche physique 7 |
| Configuration | Entrée avec **pull-up interne** activée (`GPIO.PUD_UP`) |
| État de repos (bouton relâché) | Niveau HAUT (1), raccordé à 3,3 V via pull-up |
| État actif (bouton appuyé) | Niveau BAS (0), bouton relie le GPIO à la masse GND |
| Niveau logique | 3,3 V strict (pas de 5 V sur le GPIO) |

> **Note électrique (électronique-engineer) :** avec un pull-up interne, le bouton doit connecter le GPIO à la **masse (GND)** lorsqu'il est appuyé. Aucune source externe de 5 V ne doit être reliée au GPIO.

**Schéma de flux logique (Mermaid)**

```mermaid
flowchart TD
    A[Démarrage du script] --> B[Initialisation RPi.GPIO]
    B --> C[Configurer GPIO4 en entree avec PUD_UP]
    C --> D[Lecture de l'etat precedent etat_precedent]
    D --> E{Boucle infinie}
    E --> F[Lecture de l'etat actuel etat_actuel]
    F --> G{etat_actuel != etat_precedent ?}
    G -->|Non| H[Attente courte pour eviter de saturer le CPU]
    H --> E
    G -->|Oui| I[Attente anti-rebond temporisee, ex. 50 ms]
    I --> J[Re-lecture etat_confirme]
    J --> K{etat_confirme == etat_actuel ?}
    K -->|Non| E[Rebond : on ignore et on relance la boucle]
    K -->|Oui| L{etat_confirme == BAS ?}
    L -->|Oui| M[Afficher : Bouton APPUYE (front descendant)]
    L -->|Non| N[Afficher : Bouton RELACHE (front montant)]
    M --> O[etat_precedent = etat_confirme]
    N --> O
    O --> E
    E -.->|Ctrl+C| P[finally : GPIO.cleanup()]
    P --> Q[Fin]
```

**Script Python complet et commenté**

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
chapitre_06_02_bouton.py
----------------------
Lecture d'un bouton-poussoir avec pull-up interne, detection de front
et anti-rebond logiciel par temporisation.

Bibliotheque : RPi.GPIO
Broche : GPIO4 (BCM) = broche physique 7.
Montage logique (a valider par electronique-engineer) :
  - Bouton relie entre GPIO4 et GND.
  - Pull-up interne active : repos = HAUT (1), appui = BAS (0).
"""

import RPi.GPIO as GPIO
import time
import sys

# --- Configuration des broches (BCM) ---
BTN_GPIO = 4            # Numérotation BCM du bouton
BTN_PHYS = 7            # Broche physique sur le connecteur 40 broches

# Parametre d'anti-rebond logiciel (temporisation)
DEBOUNCE_TEMPS_S = 0.050  # 50 ms d'attente après detection d'un front

# --- Initialisation ---
GPIO.setwarnings(False)
GPIO.setmode(GPIO.BCM)

# Entree avec resistance de pull-up interne (3,3 V au repos)
GPIO.setup(BTN_GPIO, GPIO.IN, pull_up_down=GPIO.PUD_UP)

# Lecture initiale pour connaitre l'etat de repos
etat_precedent = GPIO.input(BTN_GPIO)

def afficher_etat(etat):
    """Affiche un message lisible selon le niveau logique lu."""
    if etat == GPIO.LOW:
        print(f"[GPIO{BTN_GPIO}] Bouton APPUYE - niveau BAS (0 V) - front descendant detecte")
    else:
        print(f"[GPIO{BTN_GPIO}] Bouton RELACHE - niveau HAUT (3,3 V) - front montant detecte")

def main():
    print("=== TP 6.2 : Entree numerique - bouton avec anti-rebond ===")
    print(f"Broche utilisee : GPIO{BTN_GPIO} (BCM) / broche physique {BTN_PHYS}")
    print("Configuration : entree avec pull-up interne (PUD_UP).")
    print("Appuyez sur le bouton (relie le GPIO à la masse), puis sur Ctrl+C pour arrêter.\n")

    try:
        while True:
            # 1. Lecture courante de la broche
            etat_actuel = GPIO.input(BTN_GPIO)

            # 2. Détection de front : l'etat a-t-il change depuis la derniere lecture ?
            if etat_actuel != etat_precedent:
                # 3. Anti-rebond logiciel : attendre que le contact mécanique se stabilise
                time.sleep(DEBOUNCE_TEMPS_S)

                # 4. Re-lecture pour confirmer que l'etat est stable
                etat_confirme = GPIO.input(BTN_GPIO)

                if etat_confirme == etat_actuel:
                    # Changement confirmé : c'est un vrai front, pas un rebond
                    afficher_etat(etat_confirme)
                    etat_precedent = etat_confirme
                # Sinon : c'etait un rebond, on ignore et on garde etat_precedent inchangé

            # 5. Petite attente pour ne pas saturer le CPU (polling raisonnable sous Linux)
            time.sleep(0.01)

    except KeyboardInterrupt:
        print("\nArrêt demandé par l'utilisateur (Ctrl+C).")
    finally:
        GPIO.cleanup()
        print("GPIO liberees (cleanup effectue). Script termine.")

if __name__ == "__main__":
    main()
```

**Explications pas-à-pas**

1. `pull_up_down=GPIO.PUD_UP` : active la résistance de **pull-up interne** du Raspberry Pi. Au repos, le GPIO est tiré vers **3,3 V** (niveau HAUT = 1). Lorsque le bouton relie le GPIO à la masse, le niveau passe à **BAS (0)**.
2. Détection de front : on compare `etat_actuel` avec `etat_precedent`. Un changement indique un appui (descendant) ou un relâchement (montant).
3. Anti-rebond logiciel : les contacts mécaniques rebondissent pendant quelques millisecondes. Après avoir détecté un front, le script attend `DEBOUNCE_TEMPS_S` (50 ms) puis re-lit la broche. Si l'état est stable, l'événement est confirmé ; sinon, il est ignoré.
4. `time.sleep(0.01)` : évite que la boucle `while` ne consomme 100 % du CPU. Sous Linux (espace utilisateur), ce n'est pas du temps réel strict (voir chapitre 5, section 5.4), mais cela suffit pour un bouton humain.
5. `GPIO.cleanup()` : libère la broche en fin de programme.

---

## 6.3 Premiers capteurs/actionneurs sur bus : I2C et PWM

### Choix de broches (à valider avec le tandem)

| Fonction | Broche physique | BCM | Signal | Remarque |
|:--------:|:---------------:|:---:|:-------|:---------|
| I2C données | 3 | 2 | I2C1 SDA | avec pull-up vers 3,3 V |
| I2C horloge | 5 | 3 | I2C1 SCL | avec pull-up vers 3,3 V |
| PWM sortie | 12 | 18 | PWM0 | broche matérielle PWM du SoC |

---

### 6.3.1 Capteur sur bus I2C

#### Matériel

- 1 × Raspberry Pi (bus I2C1 activé en logiciel)
- 1 × capteur I2C simple (exemple : capteur de température, accéléromètre, convertisseur CAN-I2C, etc.)
- 2 × résistances de pull-up $R_{\text{pull-up}} \approx 4,7\,\text{k}\Omega$ (si le capteur n'en intègre pas déjà sur ses lignes SDA/SCL)
- Fils de câblage, breadboard

#### Schéma de câblage (Mermaid)

```mermaid
graph LR
    classDef gpio fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    classDef v33 fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#e65100
    classDef gnd fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238

    Pi["Raspberry Pi<br/>I2C1 maître<br/>SDA = GPIO2 (pin 3)<br/>SCL = GPIO3 (pin 5)"]:::gpio
    SDA["SDA (données)"]
    SCL["SCL (horloge)"]
    R1["R_pull-up<br/>≈ 4,7 kΩ vers 3,3 V"]
    R2["R_pull-up<br/>≈ 4,7 kΩ vers 3,3 V"]
    V33["3,3 V"]:::v33
    GND["GND<br/>0 V"]:::gnd
    Capteur["Capteur I2C<br/>esclave, adresse 7 bits<br/>(exemple : 0x48)"]

    Pi --> SDA --> Capteur
    Pi --> SCL --> Capteur
    V33 --> R1 --> SDA
    V33 --> R2 --> SCL
    Capteur --> GND
    Pi --> GND
    style Pi font-size:14px
    style Capteur font-size:14px
```

#### Calcul des résistances de pull-up I2C

Le bus I2C est en **câblage ouvert (open-drain)** : chaque périphérique tire les lignes vers le bas (GND) ; les lignes sont ramenées à l'état haut par des résistances de pull-up vers 3,3 V. Le choix de la valeur de ces résistances est un compromis entre :

1. **Vitesse de remontée du signal** : une résistance trop faible consomme trop de courant et ralentit le front montant à cause de la capacité du bus.
2. **Consommation** : une résistance trop faible augmente le courant continu lorsque les lignes sont basses.

Le courant maximal lorsque les deux lignes sont basses (situation la plus défavorable) s'évalue par :

$$I_{\text{pull-up}} = \frac{U_{\text{I2C}}}{R_{\text{pull-up}}}$$

Avec $R_{\text{pull-up}} = 4,7\,\text{k}\Omega$ et $U_{\text{I2C}} = 3,3\,\text{V}$ :

$$I_{\text{pull-up}} = \frac{3,3}{4,7 \times 10^{3}} \approx 0,7\,\text{mA}$$

Ce courant est négligeable et compatible avec les GPIO du Raspberry Pi.

**Règle pratique** : utiliser $4,7\,\text{k}\Omega$ pour un bus à faible vitesse et peu de périphériques ; $2,2\,\text{k}\Omega$ pour un bus plus long ou plus rapide ; $10\,\text{k}\Omega$ pour limiter la consommation. Plusieurs capteurs sur le même bus ne nécessitent pas de nouvelles résistances si le bus est déjà tiré vers le haut.

#### Adressage et masse commune

- Chaque périphérique I2C possède une **adresse sur 7 bits** (ex. $0\text{x}48$). Le logiciel adresse le capteur par cette adresse pour lire ses registres.
- **Masse commune** : le GND du capteur doit être relié au GND du Raspberry Pi. Sans masse commune, les niveaux logiques sur SDA et SCL n'ont pas de référence partagée et le bus ne fonctionne pas.

#### Règles de sécurité électrique

- Le bus I2C du Raspberry Pi fonctionne en **3,3 V strict**. Ne pas connecter un capteur I2C 5 V sans convertisseur de niveau.
- Vérifier l'adresse du capteur avant de l'adresser ; une adresse erronée ne détruit pas le matériel mais provoque des erreurs de lecture.
- Ne pas connecter ou déconnecter le capteur sur le bus I2C tant que le Raspberry Pi est sous tension.

#### Logiciel — lecture d'un capteur I2C

**Prérequis logiciels**

```bash
# Activer l'interface I2C (une seule fois)
sudo raspi-config   # Interfacing Options > I2C > Enable
# Puis redémarrer

# Installer les outils et la bibliothèque Python
sudo apt update
sudo apt install i2c-tools python3-smbus

# Vérifier la détection des périphériques sur le bus #1
i2cdetect -y 1
```

**Adressage GPIO / bus I2C**

| Élément | Valeur |
|---------|--------|
| Bus I2C | Bus #1 (`/dev/i2c-1`) |
| Broche SDA | GPIO 2 (BCM), broche physique 3 |
| Broche SCL | GPIO 3 (BCM), broche physique 5 |
| Niveaux logiques | 3,3 V (avec résistances de pull-up sur le bus) |
| Adresse 7 bits du capteur exemple | `0x48` |
| Registre de lecture exemple | `0x00` |

> **Note électrique (électronique-engineer) :** le bus I2C nécessite des résistances de pull-up vers 3,3 V sur SDA et SCL. L'adresse 7 bits `0x48` est donnée à titre d'exemple ; l'adresse réelle dépend du capteur choisi et peut être configurée par broche d'adressage.

**Schéma de flux logique (Mermaid)**

```mermaid
flowchart TD
    A[Démarrage du script] --> B[Ouvrir le bus I2C #1 avec smbus]
    B --> C[Envoyer condition START sur le bus]
    C --> D[Adresser le capteur : adresse 7 bits 0x48 + bit écriture]
    D --> E[Envoyer l'adresse du registre 0x00]
    E --> F[Envoyer condition REPEATED START]
    F --> G[R'adresser le capteur : adresse 0x48 + bit lecture]
    G --> H[Lire l'octet de donnée du registre]
    H --> I[Envoyer condition STOP]
    I --> J[Afficher la valeur lue]
    J --> K{Attendre 1 s et relire ?}
    K -->|Oui| C
    K -->|Non / Ctrl+C| L[Fermer le bus et quitter]
```

**Script Python complet et commenté**

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
chapitre_06_03_i2c.py
--------------------
Lecture d'un capteur simple sur le bus I2C du Raspberry Pi.

Bibliotheque : smbus (python3-smbus)
Bus I2C : bus #1 (/dev/i2c-1), broches physiques 3 (SDA, GPIO2) et 5 (SCL, GPIO3).
Adresse 7 bits du capteur exemple : 0x48.
Registre lu : 0x00.

Securite : niveaux logiques 3,3 V sur le bus I2C. Pas de 5 V sur les GPIO.
"""

import smbus
import time
import sys

# --- Configuration du bus I2C ---
I2C_BUS_NUM = 1              # Numero du bus I2C sur Raspberry Pi (broches physiques 3 et 5)
ADRESSE_CAPTEUR = 0x48       # Adresse sur 7 bits du capteur (exemple, a verifier avec i2cdetect)
REGISTRE_LECTURE = 0x00      # Registre de donnees a lire sur le capteur

# --- Ouverture du bus ---
bus = smbus.SMBus(I2C_BUS_NUM)

def lire_registre(adresse, registre):
    """Lit un octet depuis le registre d'un peripherique I2C."""
    try:
        valeur = bus.read_byte_data(adresse, registre)
        return valeur
    except IOError as e:
        print(f"Erreur I2C lors de la lecture de l'adresse 0x{adresse:02X}, registre 0x{registre:02X} : {e}")
        return None

def main():
    print("=== TP 6.3.1 : Capteur I2C - lecture de registre ===")
    print(f"Bus I2C : #{I2C_BUS_NUM} (SDA=GPIO2/phys.3, SCL=GPIO3/phys.5)")
    print(f"Adresse capteur : 0x{ADRESSE_CAPTEUR:02X} (7 bits)")
    print(f"Registre lu : 0x{REGISTRE_LECTURE:02X}")
    print("Appuyez sur Ctrl+C pour arrêter.\n")

    try:
        while True:
            valeur = lire_registre(ADRESSE_CAPTEUR, REGISTRE_LECTURE)
            if valeur is not None:
                print(f"Valeur lue sur le registre 0x{REGISTRE_LECTURE:02X} : {valeur} (0x{valeur:02X})")
            time.sleep(1.0)
    except KeyboardInterrupt:
        print("\nArrêt demandé par l'utilisateur (Ctrl+C).")
    finally:
        try:
            bus.close()
        except Exception:
            pass
        print("Bus I2C libere. Script termine.")

if __name__ == "__main__":
    main()
```

**Explications pas-à-pas**

1. `smbus.SMBus(1)` : ouvre le bus I2C #1 du Raspberry Pi (broches physiques 3 et 5).
2. Adressage 7 bits : `0x48` est l'adresse du périphérique sur le bus. Le bit de lecture/écriture est ajouté automatiquement par la bibliothèque (`read_byte_data`).
3. `bus.read_byte_data(adresse, registre)` : émet une séquence START, adresse + écriture, registre, REPEATED START, adresse + lecture, puis lit un octet avant d'émettre STOP.
4. Gestion d'erreur `IOError` : si le capteur n'est pas présent ou mal câblé, le bus lève une exception ; le script la rattrape pour ne pas planter.
5. Le scan `i2cdetect -y 1` doit être effectué avant le script pour confirmer que l'adresse `0x48` est bien visible sur le bus (tâche de validation matérielle avec `electronique-engineer`).

---

### 6.3.2 Signal modulé PWM (gradation de luminosité)

#### Matériel

- 1 × Raspberry Pi (PWM0 configuré en logiciel)
- 1 × LED (ou petite charge via transistor)
- 1 × résistance de limitation $R_{\text{série}} \approx 150\,\Omega$ à $220\,\Omega$ (selon le calcul de 6.1.1)
- Fils de câblage, breadboard

#### Schéma de câblage (Mermaid)

```mermaid
graph LR
    classDef gpio fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    classDef gnd fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238

    Pi["Raspberry Pi<br/>GPIO18 (pin 12)<br/>PWM0 matériel, sortie 3,3 V"]:::gpio
    R["R_série<br/>≈ 150 Ω à 220 Ω"]
    LED["LED<br/>gradation par variation du rapport cyclique"]
    GND["GND<br/>0 V"]:::gnd

    Pi --> R --> LED --> GND
    style Pi font-size:14px
    style LED font-size:14px
```

> Le même schéma peut commander, via un transistor (voir 6.1.2), une charge plus puissante (petit moteur DC, ruban LED) dont la vitesse ou la puissance moyenne varie avec le rapport cyclique du PWM.

#### Choix de la broche PWM

Le Raspberry Pi dispose de broches PWM matérielles générées par le SoC (plus stables qu'un PWM logiciel sous Linux). Pour ce chapitre, la broche retenue est :

- **GPIO18 (pin 12), fonction PWM0** — broche libre, sans conflit avec l'I2C ni l'entrée bouton retenus dans ce chapitre.

Le rapport cyclique (tonus) du PWM détermine la puissance moyenne délivrée à la charge. Le logiciel configure la fréquence et le rapport cyclique ; aucune modification matérielle n'est requise entre un éclairage faible et un éclairage fort.

#### Règles de sécurité électrique

- La sortie PWM du Raspberry Pi est en **3,3 V strict** ; ne pas appliquer de tension extérieure sur cette broche.
- Pour commander une charge de plus de quelques mA (moteur, ruban LED), intercaler un transistor ou un driver entre la GPIO PWM et la charge (voir 6.1.2).
- Pour une charge inductive pilotée en PWM, placer une diode de roue libre en parallèle de la charge (voir 6.1.2).

#### Logiciel — génération de signal PWM

**Prérequis logiciels**

```bash
sudo apt install python3-rpi.gpio
```

**Adressage GPIO / PWM**

| Élément | Valeur |
|---------|--------|
| Broche PWM | GPIO 18 (BCM), broche physique 12 (PWM matériel) |
| Fréquence | 1000 Hz (1 kHz) pour une variation de luminosité LED |
| Rapport cyclique | 0 % à 100 %, pas de 5 % |
| Bibliothèque | `RPi.GPIO` (`GPIO.PWM`) |
| Niveau logique | 3,3 V sur la broche pendant l'état haut |

> **Note électrique (électronique-engineer) :** pour une LED, une résistance de limitation de courant est obligatoire en série (voir chapitre 2, loi d'Ohm). Pour un servomoteur, l'alimentation puissance est séparée et seule la commande PWM est reliée au GPIO, avec masse commune.

**Schéma de flux logique (Mermaid)**

```mermaid
flowchart TD
    A[Démarrage du script] --> B[Initialiser RPi.GPIO en mode BCM]
    B --> C[Configurer GPIO18 en sortie]
    C --> D[Créer l'objet PWM sur GPIO18 à 1000 Hz]
    D --> E[Démarrer le PWM avec rapport cyclique 0 %]
    E --> F{Boucle de variation}
    F --> G[Rampe montante : 0 % -> 100 % par pas de 5 %]
    G --> H[Changer le rapport cyclique, attente 50 ms]
    H --> I{Rampe montante terminée ?}
    I -->|Non| G
    I -->|Oui| J[Rampe descendante : 100 % -> 0 % par pas de 5 %]
    J --> K[Changer le rapport cyclique, attente 50 ms]
    K --> L{Rampe descendante terminée ?}
    L -->|Non| J
    L -->|Oui| F
    F -.->|Ctrl+C| M[finally : arret PWM + GPIO.cleanup()]
    M --> N[Fin]
```

**Script Python complet et commenté**

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
chapitre_06_04_pwm.py
--------------------
Generation d'un signal PWM sur une sortie du Raspberry Pi
pour faire varier la luminosite d'une LED (ou commander un servomoteur).

Bibliotheque : RPi.GPIO (PWM materiel sur GPIO18).
Broche : GPIO18 (BCM) = broche physique 12.
Frequence : 1000 Hz. Rapport cyclique variable de 0 % a 100 %.

Securite : 3,3 V sur le GPIO. Une resistance de limitation de courant est
requise en serie avec la LED (montage realise par electronique-engineer).
"""

import RPi.GPIO as GPIO
import time
import sys

# --- Configuration du PWM ---
PWM_GPIO = 18              # Numérotation BCM (broche physique 12)
FREQUENCE_HZ = 1000        # Fréquence du signal PWM (1 kHz)
PAS = 5                    # Pas de variation du rapport cyclique (en pourcentage)
DELAI_S = 0.05             # Attente entre deux paliers (secondes)

# --- Initialisation ---
GPIO.setwarnings(False)
GPIO.setmode(GPIO.BCM)
GPIO.setup(PWM_GPIO, GPIO.OUT, initial=GPIO.LOW)

# Création de l'instance PWM sur la broche, à la fréquence donnée
pwm = GPIO.PWM(PWM_GPIO, FREQUENCE_HZ)
pwm.start(0)  # Rapport cyclique initial à 0 % (LED éteinte)

def rapport_cyclique_en_tension_haut(dc):
    """Renvoie la tension moyenne approximative durant l'état haut (pour info)."""
    # Niveau haut = 3,3 V. La tension moyenne sur la periode est :
    # U_moyenne = 3,3 V * (dc / 100)
    return 3.3 * (dc / 100.0)

def main():
    print("=== TP 6.3.2 : PWM - variation de luminosite LED ===")
    print(f"Broche PWM : GPIO{PWM_GPIO} (BCM) / broche physique 12")
    print(f"Frequence : {FREQUENCE_HZ} Hz")
    print("Appuyez sur Ctrl+C pour arrêter le script proprement.\n")

    try:
        while True:
            # Rampe montante : 0 % -> 100 %
            for dc in range(0, 101, PAS):
                pwm.ChangeDutyCycle(dc)
                print(f"Rapport cyclique : {dc:3d} %  (tension moyenne approx. {rapport_cyclique_en_tension_haut(dc):.2f} V)", end="\r")
                sys.stdout.flush()
                time.sleep(DELAI_S)
            print()  # retour à la ligne

            # Rampe descendante : 100 % -> 0 %
            for dc in range(100, -1, -PAS):
                pwm.ChangeDutyCycle(dc)
                print(f"Rapport cyclique : {dc:3d} %  (tension moyenne approx. {rapport_cyclique_en_tension_haut(dc):.2f} V)", end="\r")
                sys.stdout.flush()
                time.sleep(DELAI_S)
            print()

    except KeyboardInterrupt:
        print("\nArrêt demandé par l'utilisateur (Ctrl+C).")
    finally:
        pwm.stop()           # Arret du signal PWM
        GPIO.cleanup()       # Remise des broches en entree (securite)
        print("PWM arrete et GPIO liberees. Script termine.")

if __name__ == "__main__":
    main()
```

**Formule scientifique (rapport cyclique)**

Le rapport cyclique $DC$ d'un signal PWM se définit comme :

$$DC = \frac{t_{\text{haut}}}{T} \times 100\,\%$$

où $t_{\text{haut}}$ est la durée de l'état haut et $T$ la période du signal. La fréquence est $f = \dfrac{1}{T}$.

Avec un niveau logique haut de **3,3 V**, la tension moyenne appliquée à la charge est approximativement :

$$U_{\text{moyenne}} = 3,3\,\text{V} \times \frac{DC}{100}$$

---

## Conclusion du chapitre 6

### Synthèse des choix de câblage du chapitre 6

| Section | Fonction | Broche physique | BCM | Signal / usage | Composants clés |
|:--------|:---------|:---------------:|:---:|:---------------|:----------------|
| 6.1.1 | LED directe | 11 | 17 | Sortie 3,3 V | $R_{\text{limit}} \approx 150\,\Omega$ à $220\,\Omega$, LED |
| 6.1.2 | Charge via transistor | 13 | 27 | Sortie 3,3 V commande base | $R_{\text{base}}$, BJT NPN ou MOSFET, diode de roue libre |
| 6.2 | Bouton / capteur TOR | 7 | 4 | Entrée, pull-up interne | $R_{\text{prot}} \approx 1\,\text{k}\Omega$, bouton NO |
| 6.3.1 | Capteur I2C | 3 et 5 | 2 et 3 | I2C1 SDA / SCL | $2 \times R_{\text{pull-up}} \approx 4,7\,\text{k}\Omega$, capteur I2C |
| 6.3.2 | PWM (gradation) | 12 | 18 | PWM0 matériel | $R_{\text{série}} \approx 150\,\Omega$ à $220\,\Omega$, LED ou charge via transistor |

Toutes les broches sont choisies dans la gamme des GPIO à usage libre et respectent le niveau **3,3 V strict**. Le tableau ci-dessus est à valider avec le tandem `electronique-engineer` + `software-engineer` avant déploiement des scripts.

### Références croisées avec le cours

- **Chapitre 1** : grandeurs électriques (tension, intensité, résistance, puissance), loi d'Ohm ($U = R \cdot I$), puissance ($P = U \cdot I$), masse et masse commune, niveaux logiques 3,3 V vs 5 V, utilisation du multimètre pour vérifier les montages avant mise sous tension.
- **Chapitre 2** : résistances (code couleur, limitation de courant), transistors (BJT, MOSFET en commutation), LED (chute de tension directe $U_{\text{LED}}$), diodes (protection, diode de roue libre).
- **Chapitre 3** : distinction MPU / MCU / SBC ; pourquoi le temps réel bas niveau est confié au MCU et la supervision au Raspberry Pi.
- **Chapitre 4** : architecture matérielle du Raspberry Pi (SoC, rails d'alimentation 5 V / 3,3 V, GND), préparation du système (OS, accès SSH) nécessaire avant les montages pratiques.
- **Chapitre 5** : brochage GPIO (numérotation physique 1–40 vs BCM, tableau de correspondance), modes d'entrée/sortie avec pull-up / pull-down, limites de courant par broche, fonctions alternatives UART / I2C / SPI / PWM, limites sous Linux et sécurité électrique (protection 3,3 V, câblage fiable, checklist avant alimentation).

### Limites à garder en tête (espace utilisateur sous Linux)

Contrairement à un microcontrôleur (chapitres 7 à 8), les scripts Python s'exécutent sous Linux sans garantie de temps réel strict. Pour des réactions rapides (arrêt d'urgence, lecture de codeur), le temps réel bas niveau doit être confié à un MCU couplé au Raspberry Pi (architecture hybride, chapitre 12).

---

**Alignement tandem requis avant livraison finale :** valider avec `electronique-engineer` et `software-engineer` les 4 points du protocole de tandem — schémas de câblage, adressage GPIO/bus (physique vs BCM, I2C, PWM), contraintes physiques (alimentation, simulation vs réel), et sécurité électrique (diodes de roue libre, découplage, courants maximaux, niveaux 3,3 V strict).

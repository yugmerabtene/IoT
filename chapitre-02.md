# Chapitre 2 — Composants électroniques et TP sans carte programmable

**Cours « De l'électronique au robot mobile »** — Partie matériel  
**Auteur :** agent `electronique-engineer`  
**Périmètre :** sections 2.1 à 2.4 du sommaire uniquement.  
**Exclusions :** aucune carte programmable (Raspberry Pi, MCU, Arduino, ESP32…), aucun câblage GPIO, aucun bus I2C/SPI/UART/PWM, aucune alimentation batterie ni moteur (reportés aux chapitres ultérieurs).  
**Tandem :** ce document est cohérent avec les exercices TD produits par `software-engineer` (mêmes exemples numériques, voir référence ci-dessous).

---

## Introduction et périmètre

Ce chapitre fait le pont entre les grandeurs électriques du chapitre 1 (tension, intensité, résistance, puissance, loi d'Ohm) et les premiers montages concrets. Vous allez apprendre à identifier les composants électroniques de base, à comprendre leur rôle dans un circuit, et à les câbler sur une breadboard sans aucune carte programmable.

Toutes les tensions manipulées ici sont en **courant continu (DC) basse tension** (piles 1,5 V, blocs 9 V). Aucun secteur alternatif 230 V n'est manipulé.

### Référence numérique du chapitre (cohérence avec le chapitre 1)

Les exemples numériques ci-dessous sont repris identiquement dans les TD de `software-engineer`.

| Élément | Valeur | Utilisation |
|---------|--------|-------------|
| Bloc pile | 9 V | Source de référence des montages |
| Résistance R1 | 1 kΩ (1 000 Ω) | Pont diviseur, limitation de courant |
| Résistance R2 | 100 Ω | Exemple de surpuissance (à ne pas réaliser sous 9 V) |
| Résistance de protection LED | 330 Ω (calcul 350 Ω) | LED 20 mA sous 9 V → ≈ 21 mA |
| LED rouge (exemple) | Vf ≈ 2 V, I = 20 mA | Chute de tension directe |
| Condensateur C1 | 470 µF | Circuit RC (τ ≈ 0,5 s avec R = 1 kΩ) |
| Transistor BJT | NPN (type BC547) | Commutation d'une LED par bouton |

> **Rappel loi d'Ohm :** `U = R × I`, donc `I = U / R` et `R = U / I`.  
> **Rappel puissance :** `P = U × I`.

---

## 2.1 Composants passifs

Un composant **passif** ne peut pas amplifier un signal ni fournir de l'énergie : il consomme, stocke ou dissipe de l'énergie. Famille étudiée ici : résistances et condensateurs.

### 2.1.1 Résistances

#### Rôle et symbole

La résistance s'oppose au passage du courant. Elle sert à :
- limiter le courant (protéger une LED) ;
- diviser une tension (pont diviseur) ;
- établir un niveau de repos (pull-up / pull-down).

Symbole (schéma électrique) :

```
      ┌────/\/\/\────┐
  A ──│     R        │── B
      └──────────────┘
```

Unité : ohm (`Ω`). Multiples : `1 kΩ = 1 000 Ω`, `1 MΩ = 1 000 000 Ω`.

#### Code couleurs (anneaux)

Une résistance standard à 4 anneaux se lit de cette façon :

- anneaux 1 et 2 : deux chiffres significatifs ;
- anneau 3 : multiplicateur (puissance de 10) ;
- anneau 4 : tolérance (souvent or = ±5 %, argent = ±10 %).

Exemple : une résistance **rouge – noir – orange – or** = `20 × 10³ Ω = 20 kΩ ±5 %`.

Code des couleurs (chiffre / multiplicateur) :

| Couleur | Chiffre | Multiplicateur |
|---------|---------|----------------|
| Noir | 0 | × 1 Ω |
| Brun | 1 | × 10 Ω |
| Rouge | 2 | × 100 Ω |
| Orange | 3 | × 1 kΩ |
| Jaune | 4 | × 10 kΩ |
| Vert | 5 | × 100 kΩ |
| Bleu | 6 | × 1 MΩ |
| Violet | 7 | × 10 MΩ |
| Gris | 8 | — |
| Blanc | 9 | — |

> Conseil : ne fiez-vous pas uniquement à la couleur. Vérifiez toujours une résistance au multimètre (mode `Ω`, composant hors circuit) avant de la monter.

#### Limitation de courant — exemple numérique

Une LED rouge (Vf ≈ 2 V, I visé = 20 mA = 0,020 A) alimentée par une pile 9 V nécessite une résistance de protection en série :

```
R = (U_source − Vf) / I
R = (9 V − 2 V) / 0,020 A = 7 / 0,020 = 350 Ω
```

La valeur normalisée la plus proche est **330 Ω**. Avec cette valeur :

```
I = (9 V − 2 V) / 330 Ω ≈ 0,021 A = 21 mA
```

C'est proche du nominal 20 mA, sans dépasser dangereusement. Voir le TP 1 (guide breadboard) pour le câblage réel.

#### Pont diviseur

Deux résistances en série partagent la tension de la source proportionnellement à leurs valeurs.

Schéma :

```
  U_source (9 V)
     o
     |
    [R1]  (ex. 1 kΩ)
     |
     o─── U_mesure (tension au point milieu)
     |
    [R2]  (ex. 1 kΩ)
     |
    GND (0 V)
```

Formule :

```
U_mesure = U_source × R2 / (R1 + R2)
```

Exemple numérique avec `U_source = 9 V`, `R1 = 1 kΩ`, `R2 = 1 kΩ` :

```
U_mesure = 9 V × 1 kΩ / (1 kΩ + 1 kΩ) = 9 V × 0,5 = 4,5 V
```

Exemple avec `R1 = 1 kΩ`, `R2 = 100 Ω` :

```
U_mesure = 9 V × 100 Ω / (1 000 Ω + 100 Ω) = 9 V × 100 / 1 100 ≈ 0,82 V
```

Le pont diviseur est aussi le principe de lecture d'un capteur résistif (section 2.3.2).

#### Attention à la puissance dissipée

Une résistance dissipe `P = U × I`. Sous 9 V, une résistance de 100 Ω laisse passer `I = 9 V / 100 Ω = 90 mA`, soit `P = 9 V × 0,09 A = 810 mW`. Une résistance classique de lab est souvent limitée à 1/4 W (250 mW) : elle chaufferait fortement et pourrait brûler. C'est un exemple de danger, pas un montage à réaliser. Utilisez toujours des résistances dont la puissance nominale est confortablement supérieure à la puissance calculée (marge ×2 au minimum).

### 2.1.2 Condensateurs

#### Rôle et symbole

Un condensateur stocke de l'énergie électrique sous forme de champ électrique entre deux armatures. Il se charge et se décharge.

Symbole (non polarisé) :

```
  A ───| |─── B
```

Symbole (polarisé, électrolytique) : la patte la plus longue est le `+` (anode), la patte courte avec barre est le `–` (cathode) :

```
  A ───| |─── B   (＋ sur A, － sur B ; le trait indique la borne －)
```

Unité : farad (`F`). Multiples fréquents en lab : microfarad (`µF`), `1 µF = 0,000 001 F`.

#### Capacité et polarité

- **Non polarisé** (céramique, polyester) : peut être monté dans les deux sens. Petites valeurs (pF à quelques µF).
- **Polarisé** (électrolytique) : doit être monté dans le bon sens (`+` vers le potentiel le plus élevé). Inverser le condensateur peut le détruire, le faire chauffer, voire le faire éclater. Valeurs plus grandes (µF à milliers de µF).

> Règle d'or : sur un condensateur électrolytique, la borne `–` est marquée sur le corps (bande blanche ou traits noirs) et la patte `+` est la plus longue.

#### Découplage

Un condensateur placé en parallèle près d'une alimentation lisse les variations rapides de tension et filtre les parasites. C'est le **découplage**. Même si ce chapitre n'utilise pas de carte programmable, le principe est posé pour les chapitres suivants (Raspberry Pi, MCU).

#### Charge et décharge RC — constante de temps

Dans un circuit série résistance + condensateur alimenté par une tension constante, la tension aux bornes du condensateur varie de façon exponentielle.

Schéma de charge (interrupteur en position charge) :

```
  U_source
     o
     |
    [R]
     |
     o─── U_C (mesurée au condensateur)
     |
    [C]
     |
    GND
```

La **constante de temps** `τ` (tau) définit la vitesse de charge/décharge :

```
τ = R × C
```

Après un temps `τ`, le condensateur est chargé à environ 63 % de la tension finale. Après `5 τ`, il est considéré comme chargé à plus de 99 %.

Exemple numérique : `R = 1 kΩ`, `C = 470 µF` :

```
τ = 1 000 Ω × 0,000 470 F = 0,47 s ≈ 0,5 s
```

Le condensateur se charge à 63 % de 9 V (≈ 5,7 V) en environ 0,5 s. Ce temps est facile à observer au multimètre ou avec une LED sur breadboard (TP 3).

#### Précautions spécifiques aux condensateurs

- Un condensateur chargé peut conserver une tension dangereuse après déconnexion de la source. **Déchargez-le toujours avant de le manipuler** (voir fiche sécurité).
- Ne dépassez jamais la tension nominale inscrite sur le condensateur (ex. 16 V, 25 V, 50 V).
- Respectez la polarité sur les modèles électrolytiques.

---

## 2.2 Composants semi-conducteurs

Un composant **semi-conducteur** conduit le courant de façon contrôlée, souvent dans un seul sens ou selon une commande. Famille étudiée : diodes, LED et transistors.

### 2.2.1 Diodes

#### Rôle et symbole

La diode laisse passer le courant dans un seul sens (de l'anode `A` vers la cathode `K`) et le bloque dans l'autre sens. C'est une valve électronique.

Symbole :

```
  A ──▶|─── K
       │
    (trait = cathode K)
```

- Anode `A` : borne d'entrée du courant.
- Cathode `K` : borne de sortie (côté trait sur le composant).

Chute de tension directe d'une diode au silicium courante : environ **0,6 V à 0,7 V** lorsqu'elle conduit.

#### Utilisations

1. **Redressement** : transformer une alternance en continu (non utilisé directement dans ce chapitre DC, principe posé).
2. **Protection contre l'inversion de polarité** : une diode en série empêche le circuit de fonctionner si la pile est branchée à l'envers (protège les composants sensibles).
3. **Diode de roue libre** : placée en parallèle d'une charge inductive (relais, moteur, électroaimant), elle évite que la tension de rupture (pic de plusieurs dizaines de volts) ne détruise le composant qui commande la charge. Voir fiche sécurité.

Schéma de protection par diode de roue libre (sur une bobine/relais commandée par un interrupteur) :

```
  +U ──┬────────[ interrupteur ]──────[ bobine ]──── GND
       │                                │
       │                         [ diode de roue libre ]
       │                          (cathode vers +U, anode vers bobine)
       │                                │
      GND ──────────────────────────────┘
```

> La diode de roue libre est normalement bloquée (inverse). Quand le courant de la bobine est brusquement coupé, la bobine génère une tension inverse ; la diode s'ouvre alors et fait circuler le courant en boucle, dissipant l'énergie sans pic destructeur.

### 2.2.2 LED (diode électroluminescente)

#### Rôle et symbole

Une LED est une diode qui émet de la lumière lorsqu'elle est parcourue par un courant dans le sens conducteur.

Symbole :

```
  A ──▶|───┬─── K
           │
          (flèches de lumière)
```

#### Chute de tension directe (Vf)

Contrairement à une résistance, une LED conduite présente une **chute de tension à peu près constante** qui dépend de sa couleur :
- Rouge : Vf ≈ 2 V (référence du cours).
- Jaune/verte : Vf ≈ 2,1 V à 2,2 V.
- Blanche/bleue : Vf ≈ 3 V à 3,3 V.

#### Règle d'or : toujours une résistance de protection en série

Une LED branchée directement sur une source de 9 V absorberait un courant destructeur. On place toujours une résistance de calcul en série (voir exemple numérique section 2.1.1 : 9 V, Vf = 2 V, I = 20 mA → 330 Ω).

Polarité : patte longue = anode `+` ; patte courte = cathode `–` (côté plat/bague sur le boîtier).

### 2.2.3 Transistors en commutation

Un transistor agit comme un **interrupteur électronique** : une faible commande sur une entrée fait passer ou bloque un courant plus fort sur une sortie. Deux familles : le BJT (bipolaire) et le MOSFET (à effet de champ).

#### Transistor BJT (NPN)

Trois bornes : Base (`B`), Collecteur (`C`), Émetteur (`E`).

Symbole NPN :

```
        C ───╲
              ╲
        B ───▶│───╱   (flèche sur l'émetteur = NPN)
              ╱
        E ───╱
```

Commutation :
- **Coupure (interrupteur ouvert)** : pas de courant en base (`IB = 0`) → pas de courant collecteur-émetteur (`IC = 0`). La charge est éteinte.
- **Saturation (interrupteur fermé)** : courant en base suffisant → le transistor est pleinement passant, `V_CE ≈ 0,2 V`. La charge est alimentée.

Pour piloter une charge depuis un bouton ou un signal logique, on place une **résistance de base** pour limiter le courant de base.

Exemple numérique (bouton, 9 V, LED comme charge) :
- Charge : LED + 330 Ω sur le collecteur, IC ≈ 20 mA.
- Gain du transistor (β) ≈ 100 → courant de base nécessaire > IC/β ≈ 0,2 mA.
- Résistance de base `RB = (9 V − 0,7 V) / IB`. Avec `RB = 1 kΩ`, `IB ≈ 8,3 mA`, bien au-dessus du nécessaire → saturation assurée.

Schéma de commutation par bouton (détail câblage dans le TP 4) :

```
  +9 V ───┬────[ bouton ]────[ 1 kΩ ]─── Base (B)
          │                                  │
          │                            [ transistor NPN ]
          │                                  │
   [330 Ω]───[ LED ]─── Collecteur (C)       Émetteur (E) ─── GND
   (vers +9 V)                                     │
                                                   └──── GND
```

#### Transistor MOSFET (N-channel)

Trois bornes : Gate (`G`), Source (`S`), Drain (`D`). Le Gate est isolé : quasiment aucun courant ne circule en Gate (commande par tension, pas par courant).

Symbole simplifié :

```
        D ───╲
              ╲
        G ───▬│───╱
              ╱
        S ───╱
```

Commutation :
- Tension Gate-Source (`V_GS`) sous le seuil → transistor coupé (Drain-Source bloqué).
- `V_GS` au-dessus du seuil (typ. 2 V à 4 V pour un MOSFET logique) → transistor saturé, `R_DS(on)` très faible, courant passant.

Le MOSFET est adapté pour piloter des charges plus fortes qu'un BJT (plusieurs ampères selon le modèle), avec peu de puissance de commande. En début de lab, on l'utilise pour comprendre la commutation par tension ; le pilotage de moteurs réels est traité au chapitre 9.

#### Comparatif BJT vs MOSFET (commutation)

| Critère | BJT (NPN) | MOSFET (N-channel) |
|---------|-----------|---------------------|
| Commande | Courant en base (IB) | Tension Gate-Source (VGS) |
| Courant de commande | Non nul (quelques mA) | Quasiment nul |
| Chute en saturation | VCE ≈ 0,2 V | RDS(on) × I (souvent < 0,1 V) |
| Charge typique lab | LED, petit relais, buzzer | LED, relais, charges plus fortes |
| Sensibilité | Robuste | Gate sensible à l'électricité statique |

---

## 2.3 Capteurs et actionneurs simples

### 2.3.1 Boutons-poussoirs

#### Rôle et symbole

Un bouton-poussoir ouvre ou ferme un circuit mécanique. Deux types :
- **NA (normalement ouvert)** : circuit ouvert au repos, fermé quand on appuie (le plus courant en lab).
- **NF (normalement fermé)** : circuit fermé au repos, ouvert quand on appuie.

Symbole (bouton NA) :

```
  A ──o  o─── B   (au repos : ouvert ; appuyé : fermé)
```

#### Utilisation

Un bouton seul ne définit pas un niveau logique stable : quand il est ouvert, la borne connectée est "flottante" (tension indéfinie). On utilise donc une **résistance de pull-up** (vers +U) ou de **pull-down** (vers GND) pour définir l'état de repos.

Schéma bouton NA avec pull-down (lecture de l'état appuyé) :

```
  +U ──[ R_pullup ]─── o─── Signal
                       │
                    [ bouton ]
                       │
                      GND
```

Au repos (bouton relâché) : Signal tiré vers +U (niveau haut).  
Appuyé : Signal relié à GND (niveau bas).

> Le détail du rebond mécanique et de sa gestion logicielle est reporté aux chapitres avec carte programmable (GPIO, MCU). Ici, on observe simplement l'ouverture/fermeture au multimètre (continuité ou tension).

### 2.3.2 Capteurs résistifs

#### Rôle

Un capteur résistif est une résistance dont la valeur varie avec une grandeur physique :
- **LDR (photorésistance)** : résistance diminue quand la luminosité augmente.
- **Thermistance NTC** : résistance diminue quand la température augmente.

Ces composants sont passifs et non polarisés.

#### Lecture par pont diviseur

On place le capteur dans un pont diviseur avec une résistance fixe. La tension au point milieu varie avec la grandeur mesurée et peut être lue au multimètre (ou par un ADC sur une carte programmable, chapitre 10).

Exemple : LDR en haut, résistance fixe 1 kΩ en bas, source 9 V.

```
  +9 V
    |
  [LDR]  (résistance varie avec la lumière)
    |
    o─── U_signal (à mesurer au multimètre)
    |
  [1 kΩ]
    |
   GND
```

Dans l'obscurité, LDR haute résistance → U_signal élevé. À la lumière, LDR basse résistance → U_signal faible.

### 2.3.3 Charges légères et pilotage de puissance

#### Charges légères

Les charges qu'on peut piloter directement avec un transistor de lab (quelques dizaines à quelques centaines de mA) :
- LED (avec sa résistance de protection) ;
- petit buzzer piezo ;
- relais à faible consommation (bobine ~ 20 à 100 mA) — toujours avec une diode de roue libre.

#### Limites et pilotage de puissance

Un transistor BJT de type BC547 supporte typiquement jusqu'à 100 mA en collecteur (selon datasheet) ; au-delà, il chauffe. Pour piloter un moteur ou une charge de forte puissance (chapitre 9), on utilise :
- un MOSFET de puissance, ou
- un relais/interrupteur commandé par un petit transistor.

**Ne jamais brancher un moteur directement sur une broche de commande ou sur un petit transistor sans vérifier le courant.**

Schéma de pilotage d'une charge via transistor (principe) :

```
  +U_alim ───┬────[ charge ]───┬──── Collecteur
             │                 │
             │              [ transistor ]
             │                 Émetteur ── GND
             │
          [ commande via base/gate ]
             │
            GND (via résistance de commande)
```

La masse de l'alimentation de la charge et la masse de la commande doivent être communes (section 2.3 / fiche sécurité).

---

## 2.4 TP sur breadboard (sans carte programmable)

### Présentation des quatre montages

Tous ces montages se réalisent avec du matériel de base : breadboard, fils, piles/bloc 9 V, multimètre, résistances, condensateurs, LED, diodes, transistors, boutons. Aucune carte programmable n'est impliquée.

| N° | Montage | Objectif | Mesure principale |
|----|---------|----------|-------------------|
| TP 1 | LED protégée | Vérifier la limitation de courant et la chute de tension directe d'une LED | Courant dans la LED, tension aux bornes de la LED |
| TP 2 | Pont diviseur | Vérifier le partage de tension et la formule du diviseur | Tension au point milieu du diviseur |
| TP 3 | Circuit RC | Observer la charge et la décharge d'un condensateur | Évolution de U_C dans le temps |
| TP 4 | Commutation par transistor | Piloter une LED avec un bouton via un transistor | État ON/OFF de la LED selon le bouton |

Le détail pas-à-pas (matériel, schéma de câblage, mesures attendues) est dans `guide-breadboard.md`.

### Règles communes à tous les TP

1. **Aucune carte programmable** : uniquement composants discrets et sources de pile.
2. **Masse commune** : toutes les bornes GND des sources et composants sont reliées sur la breadboard.
3. **Coupez l'alimentation** (débranchez la pile) avant chaque modification de câblage.
4. **Vérifiez au multimètre** (continuité, résistance hors circuit) avant de mettre sous tension.
5. **Polarité** : respectez le sens des LED, diodes et condensateurs électrolytiques.
6. **Puissance** : ne réalisez pas le montage 100 Ω sous 9 V (surpuissance, section 2.1.1).

---

*Fin de la partie matériel du chapitre 2. Les exercices de calcul TD sont produits séparément par `software-engineer` sur la même référence numérique. La fiche de sécurité associée est `fiche-securite.md`.*

---

# Fiche récapitulative des composants — Chapitre 2

**Cours « De l'électronique au robot mobile »** — Partie matériel  
**Périmètre :** sections 2.1 à 2.3 du sommaire (composants passifs, semi-conducteurs, capteurs/actionneurs simples).  
**Usage :** fiche de référence rapide pendant les TP sur breadboard. Aucune carte programmable n'est impliquée.

Chaque fiche donne : **symbole**, **rôle**, **utilisation typique**, **précautions**.  
Les espaces insécables (U+00A0) sont utilisés entre les valeurs et les unités (ex. 9 V, 330 Ω).

---

## 1. Résistance

| Élément | Détail |
|---------|--------|
| **Symbole** | `──/\/\/\──` ou rectangle IEC `──[ R ]──` |
| **Rôle** | S'oppose au passage du courant ; limite le courant, divise une tension, définit un niveau de repos |
| **Unité** | ohm (`Ω`) ; `1 kΩ = 1 000 Ω`, `1 MΩ = 1 000 000 Ω` |
| **Utilisation** | Protection d'une LED (série), pont diviseur (deux résistances), pull-up/pull-down |
| **Exemple numérique** | LED rouge 9 V, Vf ≈ 2 V, I = 20 mA → R = (9 V − 2 V) / 0,020 A = 350 Ω → valeur normalisée **330 Ω** (I ≈ 21 mA) |
| **Code couleurs** | 4 anneaux : 2 chiffres, multiplicateur, tolérance (or ±5 %, argent ±10 %) |
| **Précautions** | - Vérifier la valeur au multimètre (mode `Ω`, composant hors circuit)<br>- Respecter la puissance nominale (≥ 1/4 W conseillé ; marge ×2 sur la puissance calculée `P = U × I`)<br>- Ne pas réaliser 100 Ω sous 9 V (810 mW > 250 mW, surchauffe) |

---

## 2. Condensateur

| Élément | Détail |
|---------|--------|
| **Symbole (non polarisé)** | `──| |──` |
| **Symbole (polarisé)** | `──| |──` avec `+` sur la patte la plus longue ; bande de marque = borne `–` |
| **Rôle** | Stocke de l'énergie (champ électrique) ; filtre, découple, temporise (charge/décharge RC) |
| **Unité** | farad (`F`) ; multiples : µF (`1 µF = 0,000 001 F`) |
| **Utilisation** | Découplage près d'une alimentation, circuit RC (τ = R × C), filtrage |
| **Exemple numérique** | R = 1 kΩ, C = 470 µF → τ = 1 000 Ω × 0,000 470 F ≈ 0,47 s (≈ 0,5 s pour 63 % de charge) |
| **Types** | Non polarisé (céramique, polyester ; petit, sans sens) ; électrolytique (polarisé, plus grande valeur) |
| **Précautions** | - **Respecter la polarité** sur les modèles électrolytiques (`+` vers le potentiel le plus élevé)<br>- Ne pas dépasser la tension nominale inscrite (16 V, 25 V, 50 V…)<br>- **Décharger avant manipulation** après déconnexion de la source (risque de décharge résiduelle)<br>- Un condensateur électrolytique inversé peut chauffer, fuir ou éclater |

---

## 3. Diode

| Élément | Détail |
|---------|--------|
| **Symbole** | `A ──▶|── K` (trait sur le boîtier = cathode `K`) |
| **Rôle** | Laisse passer le courant dans un seul sens (anode `A` → cathode `K`), le bloque dans l'autre |
| **Chute de tension directe** | Diode au silicium : environ 0,6 V à 0,7 V lorsqu'elle conduit |
| **Utilisation** | Redressement, protection contre l'inversion de polarité, diode de roue libre |
| **Diode de roue libre** | Placée en parallèle d'une charge inductive (relais, bobine, moteur) pour absorber le pic de tension à l'arrêt ; normalement bloquée, s'ouvre à la coupure du courant |
| **Précautions** | - Respecter le sens de montage (anode vers le potentiel le plus élevé pour conduire)<br>- La diode de roue libre : cathode vers le potentiel le plus élevé (`+U`), anode vers la charge<br>- Ne pas confondre avec une LED (une diode ordinaire n'émet pas de lumière) |

---

## 4. LED (diode électroluminescente)

| Élément | Détail |
|---------|--------|
| **Symbole** | `A ──▶|──┬── K` avec flèches de lumière |
| **Rôle** | Diode qui émet de la lumière quand elle est parcourue dans le sens conducteur |
| **Chute de tension directe (Vf)** | Rouge ≈ 2 V ; jaune/verte ≈ 2,1 V à 2,2 V ; blanche/bleue ≈ 3 V à 3,3 V (référence du cours : rouge, Vf ≈ 2 V) |
| **Courant nominal visé** | 20 mA = 0,020 A (exemple du cours) |
| **Utilisation** | Témoin de mise sous tension, indication d'état, montage protégé par une résistance en série |
| **Polarité** | Patte longue = anode `+` ; patte courte + bague/plat sur le boîtier = cathode `–` |
| **Précautions** | - **Toujours une résistance de protection en série** (jamais de LED directement sur une source)<br>- Respecter la polarité (inversée, la LED ne s'allume pas et peut bloquer le circuit)<br>- Choisir la résistance par `R = (U_source − Vf) / I` (ex. 9 V, 2 V, 20 mA → 330 Ω) |

---

## 5. Transistor BJT (bipolaire), type NPN

| Élément | Détail |
|---------|--------|
| **Symbole** | 3 bornes : Base `B`, Collecteur `C`, Émetteur `E` (flèche sur l'émetteur pour NPN) |
| **Rôle** | Interrupteur électronique commandé par un courant en base |
| **États** | Coupure (`IB = 0` → `IC = 0`, charge éteinte) / Saturation (base suffisante → `VCE ≈ 0,2 V`, charge allumée) |
| **Utilisation** | Piloter une LED, un petit buzzer, un relais depuis un bouton ou un signal logique |
| **Exemple numérique** | 9 V, LED + 330 Ω au collecteur (IC ≈ 20 mA), résistance de base 1 kΩ → IB ≈ 8,3 mA, saturation assurée |
| **Limite courante** | Type BC547 : jusqu'à ~100 mA en collecteur (vérifier datasheet) ; au-delà, échauffement |
| **Précautions** | - Toujours une résistance de base pour limiter IB<br>- Respecter le brochage (B, C, E) selon le boîtier (vérifier datasheet)<br>- Ne pas dépasser le courant maximal collecteur-émetteur<br>- Polarité : émetteur vers GND pour un NPN en commutation basse côté |

---

## 6. Transistor MOSFET (N-channel, logique)

| Élément | Détail |
|---------|--------|
| **Symbole** | 3 bornes : Gate `G`, Source `S`, Drain `D` |
| **Rôle** | Interrupteur électronique commandé par une tension Gate-Source (`VGS`) |
| **États** | Coupure (`VGS` sous le seuil) / Saturation (`VGS` au-dessus du seuil, typ. 2 V à 4 V logique) |
| **Utilisation** | Piloter des charges plus fortes qu'un BJT avec une commande quasi sans courant |
| **Particularité** | Gate isolé : quasi aucun courant de commande ; très sensible à l'électricité statique |
| **Précautions** | - Protéger le Gate contre l'électricité statique (manipuler avec précaution)<br>- S'assurer que `VGS` atteint le seuil pour saturer pleinement (sinon échauffement par `RDS(on)`)<br>- Vérifier le courant de drain maximal et la puissance dissipée |

---

## 7. Bouton-poussoir (NA)

| Élément | Détail |
|---------|--------|
| **Symbole** | `──o  o──` (ouvert au repos, fermé quand on appuie) |
| **Rôle** | Ouvrir ou fermer mécaniquement un circuit |
| **Type NA** | Normalement ouvert : circuit fermé seulement quand on appuie (le plus courant en lab) |
| **Utilisation** | Commande manuelle d'un montage, test de continuité, déclenchement de commutation |
| **Précautions** | - Un bouton ouvert laisse la borne connectée "flottante" ; utiliser une résistance de pull-up ou pull-down pour définir l'état de repos<br>- Rebond mécanique : plusieurs ouverts/fermés rapides à l'appui (gestion logicielle en chapitre avec carte programmable)<br>- Vérifier l'état ouvert/fermé au multimètre (continuité) avant montage |

---

## 8. Capteur résistif (LDR / thermistance)

| Élément | Détail |
|---------|--------|
| **Symbole** | Résistance avec flèche (variable) ou résistance standard selon le composant |
| **Rôle** | Résistance qui varie avec une grandeur physique (lumière, température) |
| **Exemples** | LDR : résistance diminue quand la luminosité augmente ; thermistance NTC : résistance diminue quand la température augmente |
| **Utilisation** | Placé dans un pont diviseur avec une résistance fixe ; la tension au point milieu varie avec la grandeur mesurée |
| **Exemple** | LDR + résistance 1 kΩ sous 9 V : obscurité → LDR haute R → tension milieu élevée ; lumière → LDR basse R → tension milieu faible |
| **Précautions** | - Non polarisé (peut être monté dans les deux sens)<br>- Protéger de l'humidité et des chocs thermiques (thermistance)<br>- La lecture se fait en tension (multimètre en parallèle) ou via un ADC sur carte programmable (chapitre 10) |

---

## 9. Petit relais (bobine) — mention

| Élément | Détail |
|---------|--------|
| **Rôle** | Interrupteur commandé électriquement ; isole la commande de la charge |
| **Utilisation** | Piloter une charge plus forte depuis un faible courant de commande |
| **Précautions** | - **Toujours une diode de roue libre en parallèle de la bobine** (cathode vers `+U`)<br>- Vérifier le courant de la bobine (quelques dizaines à ~100 mA) avant de la commander par un petit transistor<br>- Les contacts supportent des tensions/courants plus élevés que le transistor de commande |

---

*Fin de la fiche composants. Pour le câblage pratique, voir `guide-breadboard.md`. Pour les consignes de sécurité, voir `fiche-securite.md`.*

---

# Guide pratique — Câblage sur breadboard sans carte programmable

**Cours « De l'électronique au robot mobile »** — Chapitre 2, section 2.4  
**Auteur :** agent `electronique-engineer` (tandem avec `software-engineer` pour les exemples numériques)  
**Périmètre :** 4 montages TP sur breadboard, aucun microcontrôleur, aucune carte programmable (Raspberry Pi, MCU, Arduino, ESP32…).  
**Matériel commun :** breadboard, fils de liaison, bloc pile 9 V (ou plusieurs piles 1,5 V en série), multimètre, composants selon chaque TP.

---

## Rappels avant de commencer

1. **Aucune carte programmable** : uniquement des composants discrets et des sources de pile.
2. **Masse commune** : toutes les bornes `–` / GND des sources et composants sont reliées sur la breadboard (souvent un rail latéral entier dédié au GND).
3. **Coupez l'alimentation** (débranchez la pile) avant chaque modification de câblage.
4. **Vérifiez au multimètre** (continuité, résistance hors circuit) avant de mettre sous tension.
5. **Polarité** : respectez le sens des LED, diodes et condensateurs électrolytiques.
6. **Espaces insécables** entre valeur et unité (ex. 9 V, 330 Ω, 20 mA).

### La breadboard en bref

```
  Rail + (rouge) ─────────────────────────   (alimentation, tout le long)
  Rail – (bleu/noir) ──────────────────────   (GND, tout le long)

  Colonnes numérotées (1 … 30) : 5 trous reliés horizontalement par groupe de 5
  La rainure centrale sépare les deux côtés (pour circuits intégrés, non utilisés ici)

  Exemple d'un groupe de 5 trous (tous reliés entre eux) :
   o  o  o  o  o   ← reliés
  [ a  b  c  d  e ]
```

---

## TP 1 — LED protégée

### Objectif

Vérifier qu'une LED a besoin d'une résistance de protection en série, mesurer sa chute de tension directe (Vf) et le courant qui la traverse.

### Matériel

- Breadboard + fils
- Bloc pile 9 V
- 1 LED rouge
- 1 résistance 330 Ω (ou 390 Ω)
- 1 multimètre
- 1 résistance 1 kΩ (optionnelle, pour comparaison)

### Schéma de câblage (ASCII)

```
                    résistance 330 Ω
  +9 V ─────────────[ 330 Ω ]─────────────┐
                                          │
                                       [ LED ]
                                       (A) │ (K)   A = anode (+), K = cathode (–)
                                          │
  –9 V / GND ─────────────────────────────┘
                                          │
                                     Masse commune (rail GND)
```

Sur breadboard (vue simplification) :

```
  Rail +9 V      ┌───[ 330 Ω ]───┬───[ LED A→K ]───┐
  (rouge)        │               │                 │
                 │               │                 │
  Rail GND ──────┴───────────────┴─────────────────┴──── (tout le rail relié au – de la pile)
```

### Pas-à-pas

1. Débranchez la pile.
2. Sur le rail `+` de la breadboard, repérez le `+9 V`. Sur le rail `–`, repérez le GND.
3. Insérez la résistance 330 Ω entre le rail `+9 V` et une colonne libre (ex. colonne 5).
4. Insérez la LED : anode (patte longue) dans la colonne de la résistance, cathode (patte courte) dans une colonne libre (ex. colonne 7).
5. Reliez la cathode de la LED au rail GND.
6. **Avant mise sous tension** : vérifiez au multimètre (continuité) qu'il n'y a pas de court-circuit entre `+9 V` et GND. Vérifiez la résistance hors circuit (doit afficher ≈ 330 Ω).
7. Branchez la pile. La LED doit s'allumer faiblement à normalement.
8. Mesurez :
   - Tension aux bornes de la LED (multimètre en parallèle, mode `V⎓`) : attendu ≈ 2 V.
   - Courant dans la LED (multimètre en série, mode `mA⎓`, en ouvrant le circuit entre résistance et LED) : attendu ≈ 21 mA.
9. (Optionnel) Remplacez la 330 Ω par la 1 kΩ : la LED est plus faible, courant ≈ 7 mA. Cela illustre le rôle de la résistance.

### Mesures attendues (référence)

| Mesure | Valeur attendue |
|--------|-----------------|
| Tension aux bornes de la LED (Vf) | ≈ 2 V |
| Courant dans la LED (R = 330 Ω) | ≈ 21 mA |
| Tension aux bornes de la résistance | ≈ 7 V |

> Vérification : 2 V + 7 V = 9 V (loi des mailles), et 7 V / 330 Ω ≈ 21 mA.

---

## TP 2 — Pont diviseur

### Objectif

Vérifier le partage de tension entre deux résistances en série et valider la formule `U_mesure = U_source × R2 / (R1 + R2)`.

### Matériel

- Breadboard + fils
- Bloc pile 9 V
- 2 résistances 1 kΩ
- 1 résistance 100 Ω (pour le second cas)
- 1 multimètre

### Schéma de câblage (ASCII)

Cas A : R1 = 1 kΩ, R2 = 1 kΩ

```
  +9 V
    |
  [ R1 = 1 kΩ ]
    |
    o─── U_mesure (à mesurer au multimètre, sonde rouge ici, noire sur GND)
    |
  [ R2 = 1 kΩ ]
    |
   GND
```

Sur breadboard :

```
  Rail +9 V ──[ 1 kΩ ]──●──[ 1 kΩ ]── Rail GND
                        │
                      sonde rouge (V⎓)
                      sonde noire sur Rail GND
```

Cas B : R1 = 1 kΩ, R2 = 100 Ω

```
  +9 V
    |
  [ R1 = 1 kΩ ]
    |
    o─── U_mesure
    |
  [ R2 = 100 Ω ]
    |
   GND
```

### Pas-à-pas

1. Débranchez la pile.
2. Vérifiez chaque résistance au multimètre (hors circuit) : ≈ 1 000 Ω et ≈ 100 Ω.
3. Cas A : insérez R1 (1 kΩ) entre le rail `+9 V` et une colonne libre (point milieu). Insérez R2 (1 kΩ) entre ce point milieu et le rail GND.
4. **Avant mise sous tension** : vérifiez l'absence de court-circuit `+9 V` → GND.
5. Branchez la pile. Mesurez U_mesure au point milieu (multimètre en `V⎓`, en parallèle : sonde rouge sur le point milieu, sonde noire sur le rail GND).
6. Attendu Cas A : ≈ 4,5 V (la moitié de 9 V, car R1 = R2).
7. Débranchez, remplacez R2 par 100 Ω (Cas B). Rebranchez, mesurez à nouveau.
8. Attendu Cas B : ≈ 0,82 V.

### Mesures attendues (référence)

| Cas | R1 | R2 | U_mesure attendu (calcul) |
|-----|-----|-----|---------------------------|
| A | 1 kΩ | 1 kΩ | 9 V × 1k / (1k + 1k) = 4,5 V |
| B | 1 kΩ | 100 Ω | 9 V × 100 / (1 000 + 100) ≈ 0,82 V |

### Précaution

- Mesurez la tension **en parallèle** (sondes aux deux points), jamais en intercalant le multimètre en série sur le point milieu (ce modifierait le circuit).
- Les deux résistances dissipent peu de puissance ici (courant ≈ 9 mA dans le cas A), pas de risque de surchauffe.

---

## TP 3 — Circuit RC (charge et décharge)

### Objectif

Observer la charge et la décharge d'un condensateur et mesurer la constante de temps τ = R × C.

### Matériel

- Breadboard + fils
- Bloc pile 9 V
- 1 résistance 1 kΩ
- 1 condensateur électrolytique 470 µF (respecter la polarité !)
- 1 bouton-poussoir (ou un fil pour faire/rompre)
- 1 multimètre
- 1 LED (optionnel, pour visualiser la décharge)

### Schéma de câblage (ASCII)

Charge (bouton appuyé) :

```
  +9 V ──[ bouton ]───[ 1 kΩ ]───●─── GND  (via condensateur)
                                │
                            [ C = 470 µF ]
                                │
                               GND
                        U_C mesurée aux bornes de C
```

Plus clairement (condensateur entre le point milieu et GND) :

```
  +9 V ──[ bouton ]───[ 1 kΩ ]───●───────── GND
                                │
                            [ C ]
                            (470 µF, + vers le point milieu)
                                │
                               GND

  U_C = tension aux bornes de C (sonde rouge sur le point milieu, noire sur GND)
```

### Pas-à-pas

1. Débranchez la pile. **Vérifiez que le condensateur est déchargé** (voir fiche sécurité) avant de le manipuler.
2. Respectez la polarité : patte longue `+` vers le point milieu (côté résistance), patte courte `–` vers le rail GND. La bande sur le corps marque la borne `–`.
3. Insérez la résistance 1 kΩ entre le rail `+9 V` (via le bouton pour commander la charge) et une colonne libre.
4. Insérez le condensateur 470 µF entre ce même point et le rail GND (sens respecté).
5. **Avant mise sous tension** : vérifiez l'absence de court-circuit. Le condensateur électrolytique en court-circuit serait destructeur.
6. Branchez la pile. Le condensateur est déchargé (U_C = 0 V).
7. Appuyez sur le bouton : le condensateur se charge. Mesurez U_C au multimètre (mode `V⎓`) à t = 0, puis régulièrement.
8. Attendu : à t = τ ≈ 0,47 s, U_C ≈ 63 % de 9 V ≈ 5,7 V. À t = 5 τ (≈ 2,4 s), U_C > 99 % (≈ 9 V).
9. Relâchez le bouton (ou coupez l'alimentation) : le condensateur se décharge par la résistance vers GND. U_C retombe vers 0 V avec la même constante de temps.
10. (Optionnel) Placez une LED + résistance en parallèle du condensateur pour visualiser la décharge : la LED s'allume brièvement puis s'éteint.

### Mesures attendues (référence)

| Instant | Tension U_C attendue |
|---------|----------------------|
| t = 0 (début charge) | 0 V |
| t = τ ≈ 0,47 s | ≈ 63 % × 9 V ≈ 5,7 V |
| t = 2 τ ≈ 0,94 s | ≈ 86 % × 9 V ≈ 7,8 V |
| t = 5 τ ≈ 2,4 s | > 99 % × 9 V ≈ > 8,9 V |

### Précautions spécifiques

- **Polarité du condensateur électrolytique** : jamais inversé (risque de chauffe, fuite, éclatement).
- **Décharge avant manipulation** : un condensateur chargé garde sa tension après déconnexion. Déchargez-le avec une résistance avant de le toucher ou de le déplacer (fiche sécurité).
- Ne dépassez pas la tension nominale du condensateur (ici 9 V, utiliser un condensateur supportant ≥ 16 V).

---

## TP 4 — Commutation par transistor (NPN)

### Objectif

Piloter une LED (charge) avec un bouton-poussoir via un transistor NPN en commutation (interrupteur électronique).

### Matériel

- Breadboard + fils
- Bloc pile 9 V
- 1 transistor NPN (type BC547 ou équivalent — vérifier brochage B/C/E sur datasheet)
- 1 LED rouge
- 1 résistance 330 Ω (protection LED)
- 1 résistance 1 kΩ (résistance de base)
- 1 résistance 10 kΩ (pull-down de base, optionnel mais conseillé)
- 1 bouton-poussoir NA
- 1 diode de roue libre (optionnel ici, pas de charge inductive ; mentionnée pour le principe)
- 1 multimètre

### Schéma de câblage (ASCII)

```
  +9 V ─────────────┬───────────[ bouton ]────[ 1 kΩ ]─── Base (B)
                    │                                    │
                    │                                 [ Transistor NPN ]
                    │                                   B   C   E
  +9 V ─────[ 330 Ω ]───[ LED A→K ]─── Collecteur (C)   ┌───┬───┐
                    │                                   │   │   │
                   GND ──────────────────────────────── Émetteur (E) ─── GND
                    │                                       │
                    └───────────────────────────────────────┴──── GND (masse commune)
```

Version breadboard simplifiée :

```
  Rail +9 V ──┬────[ bouton ]────[ 1 kΩ ]─── Base (B)
              │                                    │
              │                             [ NPN B-C-E ]
              │                                    │
   [330 Ω]──[ LED ]── Collecteur (C)               Émetteur (E) ── Rail GND
   (depuis +9 V)                                     │
                                                     └──── Rail GND
```

Ajout du pull-down (conseillé) : une résistance 10 kΩ entre la Base et le rail GND, pour que le transistor soit bien coupé quand le bouton est relâché (évite le flottement de la base).

### Pas-à-pas

1. Débranchez la pile.
2. Identifiez les broches B, C, E du transistor sur sa datasheet (le brochage dépend du boîtier, ex. TO-92).
3. Insérez le transistor sur la breadboard (B, C, E sur 3 colonnes différentes de la rainure centrale).
4. Reliez l'Émetteur (E) au rail GND.
5. Reliez le Collecteur (C) à la cathode (patte courte) de la LED via la résistance 330 Ω qui remonte au rail `+9 V`. Soit : rail `+9 V` → 330 Ω → anode LED → cathode LED → Collecteur.
   - Vérifiez la polarité de la LED (anode vers +, cathode vers le transistor).
6. Reliez la Base (B) via la résistance 1 kΩ à une borne du bouton-poussoir. L'autre borne du bouton vers le rail `+9 V`.
   - Quand le bouton est appuyé, du courant circule dans la base → transistor saturé → LED allumée.
   - Quand relâché, sans pull-down, la base est flottante. Ajoutez la résistance 10 kΩ entre Base et GND pour définir l'état coupé (LED éteinte).
7. **Avant mise sous tension** : vérifiez au multimètre (continuité) qu'il n'y a pas de court-circuit entre `+9 V` et GND. Vérifiez les résistances hors circuit.
8. Branchez la pile.
   - Bouton relâché : LED éteinte (transistor coupé).
   - Bouton appuyé : LED allumée (transistor saturé, V_CE ≈ 0,2 V).
9. Mesurez (optionnel) :
   - Tension Collecteur-Émetteur bouton appuyé : ≈ 0,2 V (saturation).
   - Tension aux bornes de la LED bouton appuyé : ≈ 2 V.
   - Courant dans la LED bouton appuyé : ≈ 21 mA.

### Mesures attendues (référence)

| État du bouton | Transistor | LED | V_CE attendu |
|----------------|------------|-----|--------------|
| Relâché | Coupé | Éteinte | ≈ 9 V (C non relié à E) |
| Appuyé | Saturé | Allumée | ≈ 0,2 V |

### Précautions

- Vérifiez le brochage B/C/E avant d'insérer le transistor (une mauvaise insertion peut le détruire dès la mise sous tension).
- Ne jamais oublier la résistance de base (1 kΩ) : sans elle, le courant de base serait excessif et pourrait détruire le transistor.
- Ce montage pilote une LED (charge légère, ~20 mA). Pour une charge inductive (relais, moteur), ajouter impérativement une **diode de roue libre** en parallèle de la charge (voir fiche sécurité et chapitre 9).

---

## Check-list de fin de TP (avant remballage)

- [ ] Pile débranchée de tous les montages.
- [ ] Condensateurs déchargés (si utilisés).
- [ ] Composants retirés proprement de la breadboard (pas de pattes pliées).
- [ ] Matériel compté et rangé (résistances, condensateurs, LED, transistors, boutons).
- [ ] Aucune source laissée sous tension.

---

*Fin du guide breadboard. Les exercices de calcul associés (pont diviseur, charge RC, limitation de courant LED) sont produits séparément par `software-engineer` dans `td-exercices.md`, sur la même référence numérique.*

---

# Fiche de sécurité — Composants électroniques (Chapitre 2)

**Cours « De l'électronique au robot mobile »** — Partie matériel  
**Destinataire :** apprenants et encadrants du lab électronique  
**Périmètre :** composants du chapitre 2 (résistances, condensateurs, diodes, LED, transistors, boutons, capteurs résistifs), montages sur breadboard sans carte programmable, basse tension continue (piles 1,5 V, blocs 9 V).  
**Complément de :** la fiche de sécurité du chapitre 1 (niveaux 3,3 V vs 5 V, masse commune, multimètre, conduite en cas d'accident) qui reste pleinement applicable.

---

## 1. Esprit général

Tous les montages de ce chapitre sont en **basse tension continue** (9 V max dans les exemples de référence). Aucun secteur alternatif 230 V n'est manipulé. Cela ne dispense pas de respecter les consignes ci-dessous : une erreur de câblage, une inversion de polarité ou un court-circuit peut détruire un composant, le faire chauffer jusqu'à provoquer des brûlures, ou générer des dégagements de fumée.

**Conduite à tenir en cas d'anomalie** (odeur de brûlé, fumée, composant qui chauffe anormalement) :
1. Coupez immédiatement l'alimentation (débranchez la pile).
2. Éloignez-vous, ne touchez pas le composant chaud.
3. Prévenez l'encadrant.
4. Ne rebranchez qu'après avoir identifié et corrigé la cause.

---

## 2. Diodes de roue libre (protection des charges inductives)

### Pourquoi c'est un sujet de sécurité

Une charge inductive (bobine de relais, électroaimant, moteur) stocke de l'énergie dans son champ magnétique. Quand le courant qui l'alimente est brusquement coupé, elle génère une **tension de rupture inverse** (pic de plusieurs dizaines de volts) qui peut détruire le composant de commande (transistor, interrupteur, contact du bouton).

### Règle

> **Toute charge inductive commandée par un transistor ou un interrupteur doit être protégée par une diode de roue libre placée en parallèle de la charge.**

### Montage correct (diode de roue libre)

```
  +U ───────────┬───────────[ interrupteur / transistor ]───────[ bobine ]──── GND
                │                                                     │
                │                                               [ diode ]
                │                                              (cathode vers +U)
                │                                                     │
               GND ───────────────────────────────────────────────────┘
```

- La diode est **normalement bloquée** (cathode vers le potentiel le plus élevé `+U`, anode vers la bobine).
- À la coupure du courant, la bobine tente de maintenir le courant : la diode s'ouvre et fait circuler le courant en boucle (rouge libre), dissipant l'énergie progressivement sans pic destructeur.

### Erreur à oublier la diode de roue libre

```
  +U ──[ interrupteur ]──[ bobine ]── GND      (SANS diode de roue libre)
                                      ▲
                                      │
                              PIC DE TENSION à la coupure
                              → destruction du composant de commande
```

### Précautions

- Vérifiez le sens de la diode avant mise sous tension (cathode côté `+U`).
- Même une petite bobine de relais peut générer un pic destructeur : ne négligez jamais la diode de roue libre.
- Ce principe est posé au chapitre 2 et appliqué concrètement aux chapitres moteur (9) et actionneurs (6).

---

## 3. Décharge des condensateurs

### Pourquoi c'est un sujet de sécurité

Un condensateur chargé conserve sa tension après déconnexion de la source. Manipuler un condensateur chargé peut provoquer :
- une décharge soudaine à travers les doigts (picotement, brûlure locale) ;
- un court-circuit par un outil métallique (étincelle, soudure de l'outil au composant) ;
- la destruction d'un composant adjacent lors du rebranchement.

### Règle

> **Avant toute manipulation, mesure ou modification d'un montage contenant un condensateur, déchargez-le complètement.**

### Procédure de décharge sûre

1. Débranchez toutes les sources (piles).
2. Vérifiez au multimètre (mode `V⎓`) qu'aucune tension ne subsiste aux bornes du condensateur.
3. Si tension résiduelle, placez une résistance (ex. 1 kΩ à 10 kΩ) entre les bornes du condensateur jusqu'à ce que la tension retombe à 0 V.
4. Ne jamais court-circuiter directement un condensateur avec un fil ou un tournevis (étincelle violente).

### Précautions spécifiques aux condensateurs électrolytiques

- Respectez la polarité (`+` vers le potentiel le plus élevé). Un condensateur électrolytique inversé peut chauffer, fuir son électrolyte ou éclater.
- Ne dépassez jamais la tension nominale inscrite sur le boîtier (16 V, 25 V, 50 V…).
- Dans le TP 3 (circuit RC, 470 µF sous 9 V), utilisez un condensateur supportant au moins 16 V.

---

## 4. Niveaux logiques 3,3 V vs 5 V — prévention des surtensions

Ce chapitre est sans carte programmable, mais des composants à logique 3,3 V ou 5 V peuvent être présents (capteurs, afficheurs). Le risque reste le même que au chapitre 1.

### Règle d'or

> **Ne connectez jamais une sortie 5 V directement sur une entrée 3,3 V non tolérante.** La surtension de 5 V sur une entrée 3,3 V détériore définitivement le composant.

### Précautions

- Vérifiez la tension nominale de **chaque** composant avant de l'alimenter ou de le connecter.
- Ne dépassez jamais la tension nominale d'alimentation d'un composant.
- Pour interfacer du 5 V sur du 3,3 V, utilisez un adaptateur de niveau ou un pont diviseur (principe vu au chapitre 1 et 2.1).
- Alimentez toujours un circuit à sa tension nominale, ni plus, ni moins.

### Schéma de risque (à éviter)

```
  Sortie 5 V ─────────────────► Entrée 3,3 V non tolérante
   (dangereux)                                  ▲
                                                |
                                       SURTENSION : dommage irréversible
```

---

## 5. Masse commune

### Pourquoi c'est un sujet de sécurité et de bon fonctionnement

La masse (GND) est la référence 0 V. Si plusieurs sources ou modules sont utilisés sans masse commune :
- les mesures de tension sont incohérentes,
- les signaux ne sont pas interprétés correctement,
- des courants de parasites circulent par des chemins inattendus (risque de comportement erratique ou de dommages).

### Règle

> **Quand plusieurs sources ou modules sont utilisés ensemble, toutes leurs bornes GND doivent être reliées entre elles pour former une masse commune.**

### Schéma de masse commune (bonne pratique)

```
  Source A 9 V       Charge A        Source B 1,5 V       Charge B
   +──[ + ]───┐        (LED)           +──[ + ]───┐        (capteur)
   │          │       +─┐              │          │       +─┐
  [R]        [LED]     │              [R]      [capteur]   │
   │          │       │              │          │       │
   +──[ GND ]─┼───────┴──────────────+──[ GND ]─┴───────┴─
              Masse commune : toutes les GND reliées
```

### Erreur à éviter

Laisser une source avec sa GND flottante (non reliée aux autres GND) alors que ses signaux sont connectés à un autre circuit référencé sur une autre masse.

---

## 6. Précautions spécifiques par composant

### Résistances

- Vérifiez la valeur au multimètre (mode `Ω`, composant hors circuit) avant montage.
- Respectez la puissance nominale : `P = U × I`. Une résistance sous-dimensionnée chauffe fortement.
- **Ne réalisez pas le montage 100 Ω sous 9 V** (exemple de référence : 810 mW > 250 mW = 1/4 W). C'est un exemple de danger, pas un montage à réaliser.
- Ne court-circuitez jamais une pile directement (fil sans résistance) : courant très fort, chauffe rapide, risque d'éclatement de la pile.

### LED et diodes

- Une LED nécessite **toujours** une résistance de protection en série (`R = (U_source − Vf) / I`). Jamais de LED directement sur une source de 9 V.
- Respectez la polarité (patte longue = anode `+`). Inversée, la LED ne s'allume pas et peut bloquer le circuit.
- Une diode ordinaire n'émet pas de lumière : ne la confondez pas avec une LED.

### Condensateurs

- Voir section 3 ci-dessus (décharge, polarité, tension nominale).
- Un condensateur électrolytique inversé ou sur-tensionné peut éclater.

### Transistors (BJT, MOSFET)

- Vérifiez le brochage (B/C/E ou G/D/S) sur la datasheet avant insertion : une mauvaise insertion peut détruire le transistor dès la mise sous tension.
- Toujours une résistance de base pour un BJT (limite le courant de base).
- Ne dépassez pas le courant maximal collecteur-émetteur (BJT) ou drain-source (MOSFET).
- Le Gate d'un MOSFET est sensible à l'électricité statique : manipulez avec précaution.
- Pour une charge inductive, ajoutez une diode de roue libre (section 2).

### Boutons-poussoirs et capteurs résistifs

- Un bouton ouvert laisse une borne flottante : utilisez une résistance de pull-up ou pull-down pour définir l'état de repos.
- Vérifiez l'état ouvert/fermé au multimètre (continuité, circuit hors tension) avant montage.

---

## 7. Check-list avant mise sous tension (Chapitre 2)

Avant d'alimenter tout montage sur breadboard :

- [ ] Toutes les bornes GND des sources et composants sont reliées (masse commune).
- [ ] Aucune source 5 V n'est connectée directement sur une entrée 3,3 V non tolérante.
- [ ] Les tensions d'alimentation correspondent aux noms nominals des composants (9 V max dans les exemples de ce chapitre).
- [ ] La polarité est respectée : LED, diodes, condensateurs électrolytiques.
- [ ] Une résistance de protection est en série avec chaque LED.
- [ ] Une résistance de base limite le courant de base de tout transistor BJT.
- [ ] Toute charge inductive (relais, bobine) est protégée par une diode de roue libre.
- [ ] Aucun court-circuit évident entre `+` et GND (vérifié au multimètre en continuité, hors tension).
- [ ] Aucune résistance ne dépasse sa puissance nominale (vérification `P = U × I`).
- [ ] Les condensateurs chargés ont été déchargés avant manipulation.
- [ ] Le multimètre est sur le bon mode et le bon calibre ; sondes dans les prises appropriées.

Si une case n'est pas cochée : **ne pas mettre sous tension**, corriger le câblage d'abord.

---

## 8. Que faire en cas d'accident

| Situation | Conduite à tenir |
|-----------|------------------|
| Composant qui chauffe / odeur de brûlé | Couper immédiatement l'alimentation. Éloigner. Ne pas toucher. Prévenir l'encadrant. |
| Condensateur qui fuit ou gonfle | Couper l'alimentation. Ne pas toucher l'électrolyte. Ventiler. Prévenir l'encadrant. |
| Choc électrique (basse tension, rare) | Couper la source si possible sans se mettre en danger. Appeler les secours si nécessaire. |
| Début d'incendie (composant en feu) | Ne pas utiliser d'eau sur un équipement électrique. Extincteur adapté (poudre ou CO₂) si formé, sinon évacuer et alerter. |
| Multimètre aberrant / odeur de brûlé | Arrêter l'utilisation, débrancher les sondes, signaler au responsable du lab. |

---

*Fin de la fiche de sécurité du chapitre 2. Ce document complète la fiche de sécurité du chapitre 1 (niveaux 3,3 V vs 5 V, masse commune, multimètre, check-list générale) qui reste pleinement applicable.*

---

# Chapitre 2 — Exercices de calcul et corrigés détaillés

## Présentation

Ce document propose des exercices de calcul et leurs corrigés détaillés pour le Chapitre 2 « Composants électroniques et TP sans carte programmable » (sections 2.1 à 2.4 du sommaire).

**Périmètre :** aucun code embarqué, aucune carte programmable (Raspberry Pi, MCU, Arduino…). Tous les exercices sont des calculs de circuits passifs et semi-conducteurs simples, réalisables au multimètre et vérifiables sur breadboard lors des TP de la section 2.4.

**Valeurs de référence du cours** (cohérentes avec le Chapitre 1 et utilisées dans les sections 2.1 à 2.4) :
- Tension d'alimentation : E = 9 V
- Résistances de référence : 1 kΩ, 330 Ω, 100 Ω
- LED : chute de tension directe Vf ≈ 2 V ; courant nominal I = 20 mA (soit 0,020 A)
- Condensateur de référence : C = 470 µF

Ces valeurs sont reprises dans l'ensemble des exercices afin d'assurer la cohérence numérique du chapitre. Elles sont cohérentes avec les montages TP de la section 2.4 (LED protégée, pont diviseur, circuit RC) et peuvent être vérifiées au multimètre sur breadboard.

### Formules de référence (loi d'Ohm et puissance)

- Loi d'Ohm : U = R × I
- Puissance électrique : P = U × I = R × I² = U² / R
- Pont diviseur : U₂ = E × R₂ / (R₁ + R₂)
- Constante de temps RC : τ = R × C
- Charge d'un condensateur : U_C(t) = E × (1 − e^(−t/τ))
- Décharge d'un condensateur : U_C(t) = E × e^(−t/τ)
- Réactance capacitive : X_C = 1 / (2 × π × f × C)

---

## Exercice 1 — Code couleur des résistances (section 2.1)

### Énoncé

On considère des résistances à quatre anneaux (deux chiffres significatifs, un multiplicateur, une tolérance).

1. Une résistance est marquée par les anneaux : brun – noir – rouge – or.
   - Déterminer sa valeur nominale.
   - Déterminer sa tolérance.
   - Donner l'intervalle de valeurs réelles garanti.

2. Une résistance de 330 Ω ±5 % doit être repérée. Quelles sont les couleurs de ses quatre anneaux ?

3. Une résistance est marquée : rouge – rouge – brun – argent.
   - Déterminer sa valeur nominale et sa tolérance.
   - Donner l'intervalle de valeurs réelles.

### Corrigé détaillé

**Code de référence (anneaux à 4 positions) :**
- Chiffres : noir 0, brun 1, rouge 2, orange 3, jaune 4, vert 5, bleu 6, violet 7, gris 8, blanc 9.
- Multiplicateur : même code, puissance de 10.
- Tolérance : or ±5 %, argent ±10 %.

**Question 1 : brun – noir – rouge – or**
- 1er anneau brun = 1 ; 2ème anneau noir = 0 → chiffre significatif 10.
- 3ème anneau rouge = ×10² → 10 × 100 = 1000 Ω = 1 kΩ.
- 4ème anneau or = tolérance ±5 %.
- Valeur nominale : 1 kΩ.
- Borne inférieure : 1000 × (1 − 0,05) = 950 Ω.
- Borne supérieure : 1000 × (1 + 0,05) = 1050 Ω.
- Résultat : 1 kΩ ±5 %, soit entre 950 Ω et 1050 Ω.

**Question 2 : 330 Ω ±5 %**
- 330 Ω = 33 × 10¹ → chiffres 33 et multiplicateur ×10¹.
- 1er anneau : 3 = orange.
- 2ème anneau : 3 = orange.
- 3ème anneau (multiplicateur ×10¹) : brun.
- 4ème anneau (tolérance ±5 %) : or.
- Résultat : orange – orange – brun – or.

**Question 3 : rouge – rouge – brun – argent**
- 1er anneau rouge = 2 ; 2ème anneau rouge = 2 → chiffre 22.
- 3ème anneau brun = ×10¹ → 22 × 10 = 220 Ω.
- 4ème anneau argent = tolérance ±10 %.
- Valeur nominale : 220 Ω.
- Borne inférieure : 220 × 0,9 = 198 Ω.
- Borne supérieure : 220 × 1,1 = 242 Ω.
- Résultat : 220 Ω ±10 %, soit entre 198 Ω et 242 Ω.

---

## Exercice 2 — Limitation du courant d'une LED (sections 2.1 et 2.2)

### Énoncé

On alimente une LED rouge depuis une source de E = 9 V. La LED présente une chute de tension directe Vf ≈ 2 V et son courant nominal est I = 20 mA (soit 0,020 A).

1. Calculer la valeur de la résistance série R à placer entre la source et la LED pour limiter le courant à 20 mA.
2. Choisir une résistance normalisée adaptée (série E12) sans dépasser le courant nominal.
3. Calculer la puissance dissipée dans la résistance et en déduire la puissance nominale à choisir.
4. Vérifier le courant réel si l'on utilise une résistance de 330 Ω (valeur de référence du cours).

### Corrigé détaillé

**Principe :** la résistance et la LED sont en série sur la source de 9 V. La loi des mailles donne : E = U_R + Vf. La résistance doit donc absorber U_R = E − Vf.

**Question 1 : valeur théorique**
- U_R = 9 − 2 = 7 V.
- R = U_R / I = 7 / 0,020 = 350 Ω.

**Question 2 : choix normalisé**
- La valeur calculée est 350 Ω. Pour ne pas dépasser 20 mA, il faut choisir R ≥ 350 Ω.
- Dans la série E12, la valeur normalisée immédiatement supérieure est 390 Ω.
- Résultat : choisir une résistance de 390 Ω. Avec 390 Ω, le courant est I = 7 / 390 ≈ 0,0179 A ≈ 18 mA, légèrement en dessous de 20 mA, ce qui est sûr pour la LED.

**Question 3 : puissance dissipée**
- P = U_R × I = 7 × 0,020 = 0,14 W. (équivalent : P = R × I² = 350 × 0,020² = 0,14 W)
- La résistance doit avoir une puissance nominale strictement supérieure à 0,14 W avec une marge de sécurité.
- Une résistance de ⅛ W (0,125 W) est insuffisante (0,14 > 0,125). Une résistance de ¼ W (0,25 W) est adaptée.
- Résultat : choisir une résistance de ¼ W (0,25 W).

**Question 4 : cas de la résistance de 330 Ω**
- Avec R = 330 Ω, le courant est I = 7 / 330 ≈ 0,0212 A ≈ 21 mA.
- Ce courant est légèrement supérieur au nominal (20 mA) mais reste généralement admissible pour une LED standard de faible puissance. Il faut néanmoins surveiller la température de la LED. Pour respecter exactement le nominal, préférer 390 Ω.

---

## Exercice 3 — Pont diviseur de tension (section 2.1)

### Énoncé

Un pont diviseur est constitué de deux résistances R₁ (côté +9 V) et R₂ (côté masse) en série. La tension U₂ est prélevée entre le point milieu et la masse.

Formule : U₂ = E × R₂ / (R₁ + R₂), avec E = 9 V.

1. R₁ = 1 kΩ et R₂ = 1 kΩ. Calculer U₂. Cette tension est-elle compatible avec un composant logique 3,3 V ?
2. R₁ = 1 kΩ et R₂ = 330 Ω. Calculer U₂. Est-elle compatible avec un niveau logique 3,3 V ?
3. On souhaite obtenir U₂ = 3 V avec E = 9 V et R₁ = 1 kΩ. Calculer la valeur nécessaire de R₂. Proposer une valeur normalisée proche et la tension obtenue.

### Corrigé détaillé

**Question 1 : R₁ = 1 kΩ, R₂ = 1 kΩ**
- U₂ = 9 × 1000 / (1000 + 1000) = 9 × 1000 / 2000 = 4,5 V.
- Résultat : U₂ = 4,5 V.
- Compatibilité 3,3 V : non, 4,5 V > 3,3 V. Une telle tension pourrait détériorer un composant conçu pour du 3,3 V. (Repère utile pour les chapitres suivants sur les entrées logiques.)

**Question 2 : R₁ = 1 kΩ, R₂ = 330 Ω**
- U₂ = 9 × 330 / (1000 + 330) = 2970 / 1330 ≈ 2,233 V ≈ 2,2 V.
- Résultat : U₂ ≈ 2,2 V.
- Compatibilité 3,3 V : oui, 2,2 V < 3,3 V.

**Question 3 : calcul de R₂ pour U₂ = 3 V**
- 3 = 9 × R₂ / (1000 + R₂)
- 3 × (1000 + R₂) = 9 × R₂
- 3000 + 3 R₂ = 9 R₂
- 3000 = 6 R₂
- R₂ = 500 Ω.
- Vérification : U₂ = 9 × 500 / 1500 = 3 V.
- Valeur normalisée proche (série E12) : 470 Ω ou 510 Ω.
  - Avec R₂ = 470 Ω : U₂ = 9 × 470 / 1470 ≈ 2,88 V ≈ 2,9 V.
  - Avec R₂ = 510 Ω : U₂ = 9 × 510 / 1510 ≈ 3,04 V ≈ 3,0 V.
- Résultat : R₂ = 500 Ω théoriquement ; choisir 510 Ω pour se rapprocher le mieux de 3 V (ou 470 Ω pour rester en dessous).

**Complément — courant consommé par le diviseur :**
- Avec R₂ = 500 Ω, le courant total est I = E / (R₁ + R₂) = 9 / 1500 = 0,006 A = 6 mA.
- Puissance totale dissipée : P = E × I = 9 × 0,006 = 0,054 W, répartie entre les deux résistances. Ce courant est faible ; un diviseur ne convient pas pour alimenter une charge en puissance.

---

## Exercice 4 — Circuit RC : constante de temps, charge et décharge (section 2.1)

### Énoncé

On considère un circuit série composé d'une résistance R = 1 kΩ et d'un condensateur C = 470 µF (soit 470 × 10⁻⁶ F), branché sur une source E = 9 V.

1. Calculer la constante de temps τ = R × C.
2. Phase de charge : exprimer la tension Uc(t) aux bornes du condensateur et calculer sa valeur à t = τ, t = 2τ et t = 5τ.
3. Déterminer le temps nécessaire pour que le condensateur se charge à 95 % de E.
4. Phase de décharge : le condensateur, chargé à E = 9 V, se décharge à travers la même résistance R = 1 kΩ. Calculer Uc(t) à t = τ et à t = 5τ. Donner l'intensité de décharge initiale.

### Corrigé détaillé

**Données :** R = 1000 Ω, C = 470 × 10⁻⁶ F = 4,7 × 10⁻⁴ F, E = 9 V.

**Question 1 : constante de temps**
- τ = R × C = 1000 × 470 × 10⁻⁶ = 0,47 s = 470 ms.
- Résultat : τ = 0,47 s (470 ms).

**Question 2 : charge**
- Formule : Uc(t) = E × (1 − e^(−t/τ)).
- t = 0 : Uc = 0 V (condensateur déchargé).
- t = τ = 0,47 s : Uc = 9 × (1 − e⁻¹) = 9 × (1 − 0,3679) ≈ 9 × 0,6321 ≈ 5,69 V ≈ 5,7 V. C'est 63,2 % de E.
- t = 2τ = 0,94 s : Uc = 9 × (1 − e⁻²) = 9 × (1 − 0,1353) ≈ 9 × 0,8647 ≈ 7,78 V ≈ 7,8 V. C'est 86,5 % de E.
- t = 5τ = 2,35 s : Uc = 9 × (1 − e⁻⁵) = 9 × (1 − 0,0067) ≈ 9 × 0,9933 ≈ 8,94 V ≈ 9 V. C'est 99,3 % de E ; on considère le condensateur comme totalement chargé au bout de 5τ.

**Question 3 : temps de charge à 95 % de E**
- On cherche t tel que Uc = 0,95 × E.
- 0,95 = 1 − e^(−t/τ) → e^(−t/τ) = 0,05 → −t/τ = ln(0,05) ≈ −2,996 → t ≈ 2,996 τ ≈ 3 τ.
- t ≈ 3 × 0,47 = 1,41 s.
- Résultat : environ 1,41 s (≈3τ) pour atteindre 95 % de la tension finale.

**Question 4 : décharge**
- Formule : Uc(t) = E × e^(−t/τ), avec E = 9 V la tension initiale.
- t = τ = 0,47 s : Uc = 9 × e⁻¹ = 9 × 0,3679 ≈ 3,31 V ≈ 3,3 V. Le condensateur a conservé 36,8 % de sa tension initiale (il a perdu 63,2 %).
- t = 5τ = 2,35 s : Uc = 9 × e⁻⁵ = 9 × 0,0067 ≈ 0,06 V ≈ 0 V. Considéré comme déchargé.
- Intensité de décharge initiale (à t = 0) : I₀ = E / R = 9 / 1000 = 0,009 A = 9 mA.
- **Consigne de sécurité :** avant toute manipulation d'un circuit RC alimenté, décharger le condensateur (par une résistance de décharge) pour éviter une décharge inattendue.

---

## Exercice 5 — Condensateur de découplage (section 2.1)

### Énoncé

Un condensateur de découplage est placé en parallèle d'un circuit, entre l'alimentation et la masse, pour filtrer les variations rapides de courant (parasites hautes fréquences).

On utilise un condensateur de découplage C = 100 nF (soit 100 × 10⁻⁹ F).

1. Calculer sa réactance capacitive X_C à la fréquence f = 10 kHz.
2. Calculer X_C à la fréquence f = 100 kHz.
3. Interpréter ces résultats : le condensateur est-il plus efficace pour court-circuiter les parasites à basse ou à haute fréquence ? Où doit-on le placer physiquement ?

### Corrigé détaillé

**Formule :** X_C = 1 / (2 × π × f × C), avec C = 100 × 10⁻⁹ F.

**Question 1 : f = 10 kHz = 10⁴ Hz**
- X_C = 1 / (2 × π × 10⁴ × 100 × 10⁻⁹) = 1 / (2 × π × 10⁻³) = 1 / (6,283 × 10⁻³) ≈ 159 Ω.
- Résultat : X_C ≈ 159 Ω à 10 kHz.

**Question 2 : f = 100 kHz = 10⁵ Hz**
- X_C = 1 / (2 × π × 10⁵ × 100 × 10⁻⁹) = 1 / (2 × π × 10⁻²) = 1 / 0,06283 ≈ 15,9 Ω.
- Résultat : X_C ≈ 15,9 Ω à 100 kHz.

**Question 3 : interprétation**
- Lorsque la fréquence augmente, X_C diminue (X_C est inversement proportionnelle à f). Le condensateur se comporte donc comme un court-circuit de plus en plus efficace pour les signaux à haute fréquence.
- À basse fréquence (ou en continu), X_C est très élevée : le condensateur ne court-circuite pas le signal utile ni l'alimentation continue.
- Conclusion : le condensateur de découplage est plus efficace pour éliminer les parasites à haute fréquence.
- Placement physique : il doit être monté au plus près du composant à protéger, directement entre son alimentation et sa masse, afin de minimiser les inductances de câblage qui réduiraient son efficacité aux hautes fréquences.

---

## Récapitulatif des formules utilisées

| Grandeur | Formule | Section |
|---|---|---|
| Loi d'Ohm | U = R × I | 2.1 |
| Puissance électrique | P = U × I = R × I² | 2.1 |
| Pont diviseur | U₂ = E × R₂ / (R₁ + R₂) | 2.1 |
| Constante de temps RC | τ = R × C | 2.1 |
| Charge du condensateur | U_C(t) = E × (1 − e^(−t/τ)) | 2.1 |
| Décharge du condensateur | U_C(t) = E × e^(−t/τ) | 2.1 |
| Réactance capacitive | X_C = 1 / (2 × π × f × C) | 2.1 |

---

### Note sur la cohérence numérique

Tous les exercices utilisent les valeurs de référence du cours : E = 9 V, résistances 1 kΩ / 330 Ω / 100 Ω, LED Vf ≈ 2 V et I = 20 mA, C = 470 µF. Ils sont cohérents avec les montages TP de la section 2.4 et peuvent être vérifiés au multimètre sur breadboard sans aucune carte programmable.

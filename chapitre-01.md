# Chapitre 1 — Grandeurs électriques, sécurité et prise en main du multimètre

**Cours « De l'électronique au robot mobile »** — Partie matériel  
**Auteur :** agent `electronique-engineer`  
**Périmètre :** sections 1.1 à 1.5 du sommaire uniquement.  
**Exclusions :** aucun composant actif détaillé, aucun câblage breadboard au-delà des mesures de base, aucun microcontrôleur ni plateforme spécifique.

---

## Objectifs du chapitre

À l'issue de ce chapitre, vous devez être capable de :

1. Expliquer la différence entre tension (V), intensité (A), résistance (Ω) et puissance (W).
2. Appliquer la loi d'Ohm (`U = R × I`) et la formule de puissance (`P = U × I`) à un circuit simple.
3. Distinguer courant continu (DC) et alternatif (AC), et comprendre la référence de masse (GND) et la masse commune.
4. Expliquer les niveaux logiques `0` et `1`, la différence 3,3 V vs 5 V, et les risques de surtension.
5. Utiliser un multimètre en toute sécurité : continuité, tension DC en parallèle, résistance hors circuit, courant DC en série.

---

## 1.1 Grandeurs de base

L'électricité est le déplacement de charges électriques (électrons) à travers un conducteur. Quatre grandeurs suffisent à décrire la plupart des circuits simples du lab.

### 1.1.1 Tension (U) — mesurée en volts (V)

La tension est la « poussée » qui fait circuler les charges entre deux points. Elle se mesure toujours **entre deux points** d'un circuit.

- Symbole : `U`
- Unité : volt (`V`)
- Appareil : multimètre en mode tension (voltmètre), branché **en parallèle**.

Exemple : une pile AA/LR6 délivre environ **1,5 V** entre ses bornes `+` et `–`. Un bloc pile 9 V délivre environ **9 V**.

### 1.1.2 Intensité (I) — mesurée en ampères (A)

L'intensité est la quantité de charge qui traverse une section de conducteur par seconde.

- Symbole : `I`
- Unité : ampère (`A`). Multiples fréquents : mA (`1 mA = 0,001 A`), µA.
- Appareil : multimètre en mode courant (ampèremètre), branché **en série** (le courant doit traverser l'appareil).

### 1.1.3 Résistance (R) — mesurée en ohms (Ω)

La résistance est l'opposition d'un matériau au passage du courant.

- Symbole : `R`
- Unité : ohm (`Ω`). Multiples fréquents : kΩ (`1 kΩ = 1 000 Ω`), MΩ.
- Appareil : multimètre en mode ohmmètre, sur un composant **hors circuit** (débranché de toute source).

### 1.1.4 Puissance (P) — mesurée en watts (W)

La puissance est l'énergie consommée ou produite par seconde.

- Symbole : `P`
- Unité : watt (`W`). Multiples fréquents : mW (`1 mW = 0,001 W`).

> **Rappel :** puissance = tension × intensité (`P = U × I`).

### Tableau récapitulatif

| Grandeur | Symbole | Unité | Symbole unité | Appareil | Mode de branchement |
|----------|---------|-------|---------------|----------|---------------------|
| Tension | `U` | volt | `V` | Voltmètre | En parallèle |
| Intensité | `I` | ampère | `A` | Ampèremètre | En série |
| Résistance | `R` | ohm | `Ω` | Ohmmètre | Hors circuit |
| Puissance | `P` | watt | `W` | (calculée) | — |

---

## 1.2 Lois fondamentales

### 1.2.1 Loi d'Ohm

Dans un conducteur ohmique, la tension aux bornes est proportionnelle au courant qui le traverse :

```
U = R × I
```

Équivalences utiles :

```
I = U / R      R = U / I
```

### 1.2.2 Puissance électrique

```
P = U × I
```

En combinant avec la loi d'Ohm, on obtient d'autres formes :

```
P = R × I²        P = U² / R
```

### 1.2.3 Triangle mnémotechnique

```
        U
      -----
     |     |
     I     R
```

Pour trouver une grandeur, cachez-la : les deux restantes vous indiquent l'opération (côte à côte = multiplication ; l'une au-dessus de l'autre = division).

---

## 1.2.4 Exemples numériques de référence

Les exemples ci-dessous constituent la **référence numérique du chapitre**. Ils sont repris identiquement dans les TD (`software-engineer`) pour garantir la cohérence cours/exercices.

### Exemple A — Loi d'Ohm simple (pile 9 V + résistance 1 kΩ)

Circuit : une pile 9 V alimente une résistance de `R = 1 kΩ = 1 000 Ω`.

```
I = U / R = 9 V / 1 000 Ω = 0,009 A = 9 mA
P = U × I = 9 V × 0,009 A = 0,081 W = 81 mW
```

Résultat : le courant est de **9 mA** et la puissance dissipée dans la résistance est de **81 mW**.

### Exemple B — Résistance de 100 Ω sous 9 V (attention à la puissance)

Même pile 9 V, mais `R = 100 Ω` :

```
I = 9 V / 100 Ω = 0,09 A = 90 mA
P = 9 V × 0,09 A = 0,81 W = 810 mW
```

Une résistance classique de lab est souvent limitée à **1/4 W (250 mW)**. Ici, 810 mW dépasse largement cette limite : la résistance chauffe fortement, risque de brûler. **C'est un exemple de danger lié à la puissance, pas un montage à réaliser.**

### Exemple C — LED protégée (exemple numérique uniquement, détail au chapitre 2)

Une LED rouge a une chute de tension directe `V_LED ≈ 2 V` et un courant nominal visé de `I = 20 mA = 0,020 A`. Alimentée par une pile 9 V, il faut une résistance de protection en série :

```
R = (U_source − V_LED) / I
R = (9 V − 2 V) / 0,020 A = 7 / 0,020 = 350 Ω
```

La valeur normalisée la plus proche est **330 Ω** (ou 390 Ω). Avec `R = 330 Ω` :

```
I = (9 V − 2 V) / 330 Ω ≈ 0,021 A = 21 mA
```

> Note : la LED est citée ici uniquement comme exemple numérique. Son fonctionnement détaillé (diode, chute de tension directe) est traité au chapitre 2.

### Résumé de la référence numérique

| Élément | Valeur | Utilisation dans le chapitre |
|---------|--------|------------------------------|
| Pile AA/LR6 | 1,5 V | Exemple de source basse tension |
| Bloc pile 9 V | 9 V | Exemples loi d'Ohm et LED |
| Résistance R1 | 1 kΩ (1 000 Ω) | Loi d'Ohm simple, 9 mA, 81 mW |
| Résistance R2 | 100 Ω | Exemple de surpuissance (810 mW > 250 mW) |
| Résistance de protection LED | 330 Ω (calcul 350 Ω) | LED 20 mA sous 9 V → ~21 mA |
| LED rouge (exemple) | Vf ≈ 2 V, I = 20 mA | Exemple numérique seulement |

---

## 1.3 Alimentation et masse

### 1.3.1 Capacité d'une source vs consommation réelle

Une source (pile, batterie, bloc d'alimentation) est caractérisée par :
- sa **tension nominale** (par exemple 9 V) ;
- sa **capacité de courant maximal** (combien d'ampères elle peut délivrer sans s'effondrer).

La consommation réelle dépend de la charge connectée (loi d'Ohm). Une source de 9 V capable de fournir 1 A ne « force » pas 1 A dans une résistance de 1 kΩ : le courant restera de 9 mA. La source ne délivre que ce que le circuit demande, dans la limite de ses capacités.

### 1.3.2 Courant continu (DC) vs alternatif (AC)

| Caractéristique | DC (continu) | AC (alternatif) |
|-----------------|--------------|-----------------|
| Sens du courant | Unique, constant | Change de sens périodiquement |
| Tension typique lab | Pile 1,5 V, 9 V, 3,3 V, 5 V | Secteur 230 V, 50 Hz |
| Usage cours | Circuits électroniques basse tension | Secteur domestique (non manipulé en lab débutant) |

**En lab débutant, nous manipulons uniquement du courant continu basse tension (piles et blocs d'alimentation DC).** Le secteur alternatif 230 V n'est pas manipulé dans ce chapitre.

### 1.3.3 Référence de masse (GND)

La **masse** (ou `GND`, *Ground*) est la référence à 0 V d'un circuit. Toutes les tensions d'un circuit se mesurent par rapport à cette référence.

Sans masse commune définie, deux parties d'un circuit n'ont pas de référence de tension partagée : les mesures sont incohérentes et les signaux ne peuvent pas être interprétés.

### 1.3.4 Masse commune

Quand plusieurs sources ou plusieurs modules sont utilisés ensemble, **toutes leurs bornes GND doivent être reliées entre elles** pour former une masse commune.

Exemple de schéma de masse commune (deux sources sur un même circuit) :

```
  Pile A 9 V                 Pile B 1,5 V
   +----[ + ]----+             +----[ + ]----+
   |             |             |             |
  [R]           [charge]      [LED]        [capteur]
   |             |             |             |
   +----[ GND ]--+-------------+----[ GND ]--+
             Masse commune (toutes les GND reliées)
```

> Règle d'or : jamais de mesure de tension significative entre deux points qui n'ont pas une masse commune.

---

## 1.4 Niveaux logiques

En électronique numérique, une broche ou un signal prend deux états discrets appelés niveaux logiques.

### 1.4.1 Seuils 0 et 1

| Niveau logique | Nom | Interprétation | Plage de tension typique (3,3 V) |
|----------------|-----|----------------|----------------------------------|
| `0` | Bas (LOW) | Faux / éteint / actif bas | 0 V à 0,8 V |
| `1` | Haut (HIGH) | Vrai / allumé / actif haut | 2,4 V à 3,3 V |

Les plages exactes dépendent de la famille logique (TTL, CMOS 3,3 V, CMOS 5 V), mais l'idée est la même : une zone d'incertitude sépare les deux seuils pour éviter les erreurs d'interprétation.

### 1.4.2 Logique 3,3 V vs 5 V

Deux familles courantes coexistent :

- **Logique 3,3 V** : niveau haut nominal = 3,3 V. Courant dans les microcontrôleurs modernes et les cartes à logique 3,3 V.
- **Logique 5 V** : niveau haut nominal = 5 V. Courant dans de nombreux composants anciens ou cartes à logique 5 V (5 V).

### 1.4.3 Prévention des surtensions

**Appliquer une tension supérieure à celle supportée par une entrée détériore définitivement le composant.**

Risque classique : relier une sortie 5 V sur une entrée 3,3 V non tolérante. La broche 3,3 V reçoit 5 V → surtension → dommage irréversible.

Règles de prévention :
1. Vérifiez la tension nominale de chaque composant avant de le connecter.
2. Ne connectez jamais une source 5 V directement sur une entrée 3,3 V non tolérante.
3. Utilisez un pont diviseur ou un adaptateur de niveau lorsque vous devez interfacer du 5 V sur du 3,3 V (détail technique ultérieur, principe énoncé ici seulement).
4. Alimentez toujours un circuit à sa tension nominale, ni plus, ni moins.

Schéma de prévention (5 V vers 3,3 V, principe uniquement) :

```
  Sortie 5 V                         Entrée 3,3 V (cible)
      |                                   |
      |  [adaptation de niveau nécessaire] |
      |                                   |
  [NON : connexion directe interdite si non tolérante]
```

---

## 1.5 Utilisation du multimètre

Le multimètre est l'instrument de mesure de base du lab. Il combine voltmètre, ampèremètre, ohmmètre et testeur de continuité.

> **Règles d'or :**
> - Tension → en parallèle (sondes aux deux points).
> - Courant → en série (le circuit est coupé, le multimètre interposé).
> - Résistance → composant hors circuit, sans alimentation.
> - Continuité → circuit hors tension, bip si faible résistance.

### 1.5.1 Test de continuité

Vérifie qu'un chemin électrique est bon (fil, câble, soudure, bouton fermé).

- Mode : symbole diode ou onde avec bip (`•)))` ou `•|▷|–` selon les modèles).
- Branchement : sonde noire sur COM, sonde rouge sur VΩ.
- Circuit **hors tension**.
- Interprétation : bip = continuité (résistance très faible, souvent < 50 Ω) ; silence = circuit coupé.

Schéma de mesure de continuité sur un fil :

```
  Multimètre (continuité)      Fil à tester
  (COM) ──[●] noir ────────────────[ extrémité A ]
                                   |
  (VΩ) ──[●] rouge ────────────────[ extrémité B ]
                                     
  Résultat : bip = fil bon ; silence = fil coupé
```

### 1.5.2 Mesure de tension DC (en parallèle)

La tension se mesure **entre deux points**, sans couper le circuit.

- Mode : `V⎓` (tension continue).
- Branchement : sonde noire sur COM (masse/référence), sonde rouge sur le point à mesurer.
- Le multimètre est branché **en parallèle** avec le composant ou la source.

Schéma : mesure de la tension d'une pile 9 V.

```
  Pile 9 V
  + ──o─────────────────────o──  (borne +)
        |                 |
        |    sonde rouge  |
        +----[●]──────────+    Multimètre en mode V⎓ (en parallèle)
        |                 |
  – ──o─────────────────────o──  (borne – / GND)
        |    sonde noire  |
        +----[●]──────────+
        
  Lecture attendue : ≈ 9 V
```

Schéma : mesure de la tension aux bornes d'une résistance dans un circuit.

```
  Pile 9 V       Résistance 1 kΩ
   + o----/\/\/\----o  (tension aux bornes de R)
                    |
   – o--------------+
        ↑           ↑
      sonde       sonde
      noire       rouge
    (COM)        (VΩ)
    
  Branchement parallèle : les deux sondes touchent les deux extrémités de R.
  Lecture attendue ≈ 9 V (si R est seule sur la pile).
```

### 1.5.3 Mesure de résistance (hors circuit uniquement)

- Mode : `Ω`.
- Branchement : sonde noire COM, sonde rouge VΩ.
- **Le composant doit être hors circuit et sans alimentation.** Une tension présente dans le circuit fausse la mesure et peut endommager le multimètre.
- Interprétation : la valeur affichée est la résistance en Ω, kΩ ou MΩ selon le calibre.

Schéma :

```
  Résistance hors circuit (débranchée)
  
   o────[  R  ]────o
   ↑               ↑
 sonde           sonde
 noire           rouge
 (COM)          (VΩ)
  
  Mode Ω, calibre approprié. Lecture : valeur de R en Ω.
```

### 1.5.4 Mesure de courant DC (en série)

Le courant se mesure **en série** : le circuit doit être ouvert et le multimètre interposé pour que le courant le traverse.

- Mode : `A⎓` (courant continu), souvent avec une prise dédiée `10 A` ou `mA`.
- Branchement : sonde noire COM, sonde rouge sur la prise mA (ou 10 A pour les forts courants).
- Le multimètre devient un élément du circuit (il remplace temporairement un fil).

Schéma : mesure du courant dans une pile 9 V + résistance 1 kΩ.

```
  Pile 9 V         Multimètre (A⎓, série)      Résistance 1 kΩ
   + o─────────────[●] noir (COM)              /\/\/\----o
                         |                                       |
                         |    courant traverse le multimètre     |
                         +----[●] rouge (mA)────────────────────+
                                      (sonde rouge interposée)
   – o------------------------------------------------------------------------+
                                                                              |
                                                                            GND (masse commune)
   
  Principe : on ouvre le circuit entre la pile et la résistance, on interpose
  le multimètre. Le courant qui alimente la résistance passe par l'appareil.
  Lecture attendue avec R = 1 kΩ : ≈ 9 mA.
```

> **Attention :** ne mesurez jamais de courant en mode tension (en parallèle), et ne laissez pas le multimètre en mode courant connecté en parallèle sur une source : court-circuit direct.

---

*Fin de la partie matériel du chapitre 1. Les exercices TD sont produits séparément par `software-engineer` en s'appuyant sur la référence numérique ci-dessus.*

---

# Fiche de sécurité électrique — Laboratoire

**Cours « De l'électronique au robot mobile » — Chapitre 1**  
**Destinataire :** apprenants et encadrants du lab électronique  
**Périmètre :** montage et mesure basse tension continue (DC), niveaux logiques 3,3 V et 5 V, masse commune, prévention des surtensions.

---

## 1. Esprit général

Tous les montages de ce cours sont réalisés en **basse tension continue** (piles 1,5 V, blocs 9 V, alimentations de lab 3,3 V / 5 V). Aucun secteur alternatif 230 V n'est manipulé à ce stade. Cela ne dispense pas de respecter les consignes de sécurité ci-dessous.

Une erreur de câblage, une inversion de polarité ou une surtension peut :
- détruire un composant de façon irréversible,
- chauffer un composant jusqu'à provoquer des brûlures,
- générer des dégagements de fumée ou, rarement, un début d'incendie.

---

## 2. Consignes générales en lab

1. **Travaillez sur un plan dégagé et sec.** Éloignez les boissons et les objets métalliques lâches des montages sous tension.
2. **Ne travaillez jamais seul sur un montage alimenté** si vous débutez ; un encadrant doit pouvoir intervenir.
3. **Coupez l'alimentation (débranchez la pile) avant toute modification de câblage.**
4. **Ne touchez jamais deux points de potentiel différent en même temps** avec les mains nues ou un outil métallique.
5. **Débranchez les sources avant de ranger** le matériel.
6. **En cas d'odeur de brûlé, de fumée ou de composant qui chauffe anormalement :** coupez immédiatement l'alimentation, éloignez-vous, prévenez l'encadrant. Ne touchez pas le composant chaud.

---

## 3. Niveaux logiques 3,3 V vs 5 V — prévention des surtensions

C'est le risque le plus fréquent en électronique embarquée.

| Famille logique | Tension nominale (niveau haut `1`) | Usages typiques |
|-----------------|------------------------------------|-----------------|
| 3,3 V | 3,3 V | Microcontrôleurs modernes, cartes à logique 3,3 V |
| 5 V | 5 V | Certains composants anciens, composants à logique 5 V, capteurs 5 V |

### Règle d'or

> **Ne connectez jamais une sortie 5 V directement sur une entrée 3,3 V non tolérante.** La broche 3,3 V reçoit une surtension de 5 V → dommage définitif du composant.

### Précautions

- Vérifiez la tension nominale de **chaque** composant avant de l'alimenter ou de le connecter.
- Ne dépassez jamais la tension nominale d'alimentation d'un composant.
- Pour interfacer du 5 V sur du 3,3 V, utilisez un adaptateur de niveau ou un pont diviseur (principe abordé au chapitre 1, mise en œuvre ultérieure).
- Alimentez toujours un circuit à sa tension nominale, ni plus, ni moins.

### Schéma de risque (à éviter)

```
  Sortie 5 V  ─────────────────►  Entrée 3,3 V non tolérante
   (dangereux)                                  ▲
                                                |
                                       SURTENSION : dommage irréversible

  Solution : interposer un adaptateur de niveau 5 V → 3,3 V
```

---

## 4. Masse (GND) et masse commune

### Pourquoi c'est un sujet de sécurité

La masse est la référence 0 V d'un circuit. Si deux parties d'un montage n'ont pas de masse commune :
- les mesures de tension sont incohérentes,
- les signaux logiques ne sont pas interprétés correctement,
- des courants de parasites peuvent circuler par des chemins inattendus.

### Règle

> **Quand plusieurs sources ou plusieurs modules sont utilisés ensemble, toutes leurs bornes GND doivent être reliées entre elles pour former une masse commune.**

### Schéma de masse commune (bonne pratique)

```
  Source A         Charge A        Source B         Charge B
  9 V              (LED)            1,5 V          (capteur)
   +----[ + ]----+       +          +----[ + ]----+       +
   |             |       |          |             |       |
  [R]          [LED]    |         [R]          [capteur] |
   |             |       |          |             |       |
   +----[ GND ]--+-------+----------+----[ GND ]--+-------+
             Masse commune : toutes les GND reliées
```

### Erreur à éviter
Laisser une source avec sa GND flottante (non reliée aux autres GND) alors que ses signaux sont connectés à un autre circuit référencé sur une autre masse.

---

## 5. Courant, puissance et échauffement

Une résistance sous-dimensionnée peut chauffer fortement.

Exemple de référence (cours chapitre 1) :
- Pile 9 V + résistance 100 Ω → courant ≈ 90 mA, puissance ≈ 810 mW.
- Une résistance classique de 1/4 W (250 mW) est largement dépassée → risque de surchauffe et de brûlure.

### Précautions

- Vérifiez la puissance dissipée avec `P = U × I` avant de sous tension.
- Utilisez des résistances dont la puissance nominale est confortablement supérieure à la puissance calculée (marge de 2× au minimum).
- Ne touchez pas un composant qui vient d'être sous tension : attendez qu'il refroidisse.
- Ne court-circuitez jamais une pile directement (fil sans résistance) : courant très fort, chauffe rapide, risque d'éclatement de la pile.

---

## 6. Utilisation du multimètre en sécurité

- **Continuité et résistance :** circuit **hors tension** et **hors alimentation**.
- **Tension :** branchement **en parallèle**, jamais en interposant l'appareil dans le circuit.
- **Courant :** branchement **en série** uniquement. Jamais en parallèle sur une source (court-circuit direct).
- **Calibre :** commencez par le plus grand calibre et descendez si nécessaire.
- **Sondes :** insérez-les dans les prises adaptées (COM, VΩ, mA, 10 A) avant de mesurer.
- Ne laissez pas une sonde dans la prise `mA` quand vous mesurez une tension.

---

## 7. Que faire en cas d'accident

| Situation | Conduite à tenir |
|-----------|------------------|
| Composant qui chauffe / odeur de brûlé | Couper immédiatement l'alimentation. Éloigner. Prévenir l'encadrant. Ne pas toucher. |
| Courant traversant le corps (choc) | Couper la source si possible sans se mettre en danger. Appeler les secours. |
| Début d'incendie (composant en feu) | Ne pas utiliser d'eau sur un équipement électrique. Utiliser un extincteur adapté (poudre ou CO₂) si formé, sinon évacuer et alerter. |
| Multimètre qui affiche de façon aberrante ou qui sent le brûlé | Arrêter l'utilisation, débrancher les sondes, signaler au responsable du lab. |

---

## 8. Check-list avant mise sous tension

Avant d'alimenter tout montage, vérifier :

- [ ] Toutes les bornes GND des sources et modules sont reliées (masse commune).
- [ ] Aucune sortie 5 V n'est connectée directement sur une entrée 3,3 V non tolérante.
- [ ] Les tensions d'alimentation correspondent aux noms nominals des composants.
- [ ] Aucune résistance ne dépasse sa puissance nominale (vérification `P = U × I`).
- [ ] Aucun court-circuit évident (fil nu touchant une autre patte, borne + en contact direct avec GND sans résistance).
- [ ] Le multimètre est sur le bon mode et le bon calibre pour la mesure prévue.
- [ ] Les sondes sont bien enfoncées dans les prises appropriées.

Si une case n'est pas cochée : **ne pas mettre sous tension**, corriger le câblage d'abord.

---

*Fin de la fiche de sécurité du chapitre 1. Ce document complète le cours et le guide multimètre. Les valeurs de référence (3,3 V vs 5 V, pile 9 V, résistance 100 Ω) sont cohérentes avec le cours et les TD.*

---

# Guide pratique — Utilisation du multimètre

**Cours « De l'électronique au robot mobile » — Chapitre 1**  
**Destinataire :** apprenants débutants en électronique embarquée  
**Périmètre :** continuité, tension DC, résistance hors circuit, courant DC.  
**Référence numérique :** valeurs cohérentes avec le cours et les TD (`software-engineer`).

---

## 1. Présentation rapide

Le multimètre est l'instrument de mesure de base du laboratoire. Il regroupe plusieurs fonctions :

| Fonction | Symbole courant | Mesure | Mode de branchement |
|----------|-----------------|--------|---------------------|
| Continuité | `•)))` ou bip | Basse résistance / bon chemin | Hors tension, point à point |
| Tension continue | `V⎓` | Volts (V) | **En parallèle** |
| Courant continu | `A⎓` ou `mA⎓` | Ampères (A) | **En série** |
| Résistance | `Ω` | Ohms (Ω) | **Hors circuit**, sans alimentation |

Prises du multimètre (selon modèles) :
- **COM** : sonde noire, toujours la référence (masse).
- **VΩ** : sonde rouge pour tension, résistance et continuité.
- **mA** : sonde rouge pour les petits courants (jusqu'à quelques centaines de mA).
- **10 A** : sonde rouge pour les forts courants (au-delà de la prise mA).

> Insérez toujours les sondes dans les prises adaptées à la mesure avant de choisir le mode sur le sélecteur.

---

## 2. Règles de sécurité avant toute mesure

1. **Circuit hors tension** pour la continuité et la résistance.
2. **Ne mesurez jamais de courant en mode tension** (en parallèle) : court-circuit direct.
3. **Ne laissez jamais le multimètre en mode courant connecté en parallèle** sur une source.
4. **Vérifiez le calibre** (plage de mesure) avant de connecter. Commencez par le plus grand calibre et descendez si nécessaire.
5. **Respectez les tensions maximales** supportées par le multimètre (souvent 600 V en continu, mais vérifiez sur votre appareil).
6. **Une seule sonde à la fois** sur des points de potentiel différent si vous manipulez des tensions élevées (non applicable au lab basse tension, mais bonne habitude).

---

## 3. Test de continuité

### Quand l'utiliser
Vérifier qu'un fil, un câble, une soudure ou un bouton-poussoir fermé laisse passer le courant.

### Branchement
- Sélecteur : mode continuité (symbole diode avec ondes sonores `•)))`).
- Sonde noire → prise **COM**.
- Sonde rouge → prise **VΩ**.
- Circuit **hors tension** (pas de pile branchée).

### Procédure
1. Touchez les deux sondes ensemble : le multimètre doit biper (test de l'appareil).
2. Placez une sonde à chaque extrémité de l'élément à tester.
3. Interprétation :
   - **Bip** = continuité bonne (résistance très faible, typiquement < 50 Ω).
   - **Silence** = circuit coupé, fil cassé, soudure manquante, ou bouton ouvert.

### Exemple
```
  Multimètre (continuité)        Fil électrique
  (COM) ──[●] noir ─────────────[ extrémité A ]
                                       |
  (VΩ) ──[●] rouge ────────────────[ extrémité B ]
                                     
  Résultat : bip = fil bon ; silence = fil coupé
```

---

## 4. Mesure de tension continue (DC)

### Quand l'utiliser
Connaître la tension d'une pile, d'une source ou aux bornes d'un composant sous tension.

### Branchement
- Sélecteur : mode `V⎓` (tension continue).
- Sonde noire → prise **COM** (référence / masse).
- Sonde rouge → prise **VΩ**.
- Le multimètre est branché **en parallèle** avec l'élément mesuré.

### Procédure
1. Laissez le circuit sous tension (pile branchée).
2. Placez la sonde noire sur le point de référence (GND / borne `–` de la source).
3. Placez la sonde rouge sur le point dont vous voulez connaître la tension par rapport à la référence.
4. Lisez la valeur en volts (V) ou millivolts (mV) selon le calibre.

### Schéma — Mesure d'une pile 9 V
```
  Pile 9 V
   + o─────────────────────o
        |                 |
        |    sonde rouge  |
        +----[●]──────────+    Multimètre en mode V⎓ (en parallèle)
        |                 |
   – o─────────────────────o
        |    sonde noire  |
        +----[●]──────────+
        
  Lecture attendue : ≈ 9 V
```

### Schéma — Tension aux bornes d'une résistance dans un circuit
```
  Pile 9 V        Résistance
   + o----/\/\/\----o
                     |
    – o--------------+
         ↑           ↑
       sonde       sonde
       noire       rouge
     (COM)        (VΩ)
     
  Branchement parallèle : les sondes touchent les deux extrémités de R.
```

### Erreur fréquente
Ne mesurez pas la tension en coupant le circuit et en interposant le multimètre : c'est le mode courant, pas le mode tension.

---

## 5. Mesure de résistance (ohmmètre)

### Quand l'utiliser
Lire la valeur d'une résistance, vérifier un composant.

### Branchement
- Sélecteur : mode `Ω`.
- Sonde noire → prise **COM**.
- Sonde rouge → prise **VΩ**.

### Règle critique : hors circuit et hors tension
- Le composant doit être **débranché du circuit** (pas de pile, pas d'alimentation).
- Toute tension présente dans le circuit fausse la mesure et peut **endommager le multimètre**.

### Procédure
1. Retirez la résistance du circuit (ou dessoudez une extrémité).
2. Touchez une sonde à chaque extrémité de la résistance.
3. Lisez la valeur (Ω, kΩ ou MΩ selon le calibre).

### Schéma
```
  Résistance hors circuit
  
   o────[  R  ]────o
   ↑               ↑
 sonde           sonde
 noire           rouge
 (COM)          (VΩ)
  
  Mode Ω, calibre approprié.
```

### Exemple de référence
- Résistance 1 kΩ → lecture ≈ 1 000 Ω (ou 1 kΩ).
- Résistance 330 Ω → lecture ≈ 330 Ω.

---

## 6. Mesure de courant continu (DC)

### Quand l'utiliser
Connaître le courant qui traverse un composant ou un circuit.

### Branchement
- Sélecteur : mode `A⎓` ou `mA⎓` (courant continu).
- Sonde noire → prise **COM**.
- Sonde rouge → prise **mA** (petits courants) ou **10 A** (forts courants).
- Le multimètre est branché **en série** : il remplace temporairement un fil du circuit.

### Règle critique
Le courant doit **traverser** le multimètre. Vous devez ouvrir le circuit et interposer l'appareil entre les deux extrémités ouvertes.

### Procédure
1. Coupez le circuit (débranchez la pile) pour l'ouvrir en toute sécurité.
2. Interposez le multimètre : une sonde d'un côté de la coupure, l'autre sonde de l'autre côté.
3. Rebranchez la source.
4. Lisez le courant (A ou mA).
5. Une fois la mesure terminée, remettez le circuit en état initial et repartez le multimètre en mode tension (évitez d'oublier une sonde dans la prise mA).

### Schéma — Pile 9 V + résistance 1 kΩ (référence cours)
```
  Pile 9 V         Multimètre (mA⎓, en série)     Résistance 1 kΩ
   + o─────────────[●] noir (COM)                 /\/\/\----o
                          |                                       |
                          |    le courant traverse le multimètre  |
                          +----[●] rouge (mA)────────────────────+
                                       (circuit ouvert ici, refermé par l'appareil)
    – o------------------------------------------------------------------------+
                                                                              |
                                                                            GND
   
  Lecture attendue (R = 1 kΩ) : ≈ 9 mA.
```

### Erreur fréquente
Mesurer le courant en mode tension (en parallèle sur une source) = court-circuit direct à travers le multimètre. Risque de griller le fusible interne ou l'appareil.

---

## 7. Tableau récapitulatif des branchement

| Mesure | Mode sélecteur | Sonde noire | Sonde rouge | Branchement | État du circuit |
|--------|----------------|-------------|-------------|-------------|-----------------|
| Continuité | `•)))` | COM | VΩ | Point à point | **Hors tension** |
| Tension DC | `V⎓` | COM (référence) | VΩ (point mesuré) | **En parallèle** | Sous tension |
| Résistance | `Ω` | COM | VΩ | Aux deux extrémités | **Hors tension, hors circuit** |
| Courant DC | `A⎓` / `mA⎓` | COM | mA ou 10 A | **En série** (circuit coupé) | Sous tension (après intercalation) |

---

## 8. Fiche de dépannage rapide

| Symptôme | Cause probable | Action |
|----------|----------------|--------|
| Aucun affichage | Pile du multimètre usée | Remplacer la pile du multimètre |
| `OL` ou `1` | Calibre trop petit | Passer au calibre supérieur |
| Valeur instable | Contact mauvais / sonde mal enfoncée | Vérifier les connexions |
| Bip continu en continuité | Sondes touchées ensemble ou court-circuit | Écarter les sondes |
| Lecture absente en courant | Fusible interne grillé ou mauvais mode | Vérifier le fusible, utiliser mode `mA⎓` |

---

*Fin du guide multimètre. Ce document complète le cours du chapitre 1 et la fiche de sécurité. Les valeurs de référence (pile 9 V, résistance 1 kΩ, LED 330 Ω) sont cohérentes avec le cours et les TD.*

---

# Chapitre 1 — Travaux dirigés : grandeurs électriques et mesures

**Cours de référence :** « De l'électronique au robot mobile », chapitre 1 (sections 1.1 à 1.5 du sommaire), partie matériel rédigée par `electronique-engineer`.  
**Périmètre :** théorie électrique pure et prise en main du multimètre. Aucun code embarqué, aucun microcontrôleur, aucune plateforme spécifique dans ce document.  
**Cohérence :** les valeurs numériques utilisées ici sont identiques à la référence numérique du cours (tableau récapitulatif section 1.2.4 et exemples 1.2.4).

---

## Consignes générales

1. Tous les calculs s'effectuent dans le **Système international (SI)** : volts (V), ampères (A), ohms (Ω), watts (W).
2. **Convertir les unités avant de calculer** : milliampères (mA) → ampères (A), kilo-ohms (kΩ) → ohms (Ω), milliwatts (mW) → watts (W), etc.
3. Conserver **trois chiffres significatifs** dans les résultats intermédiaires et finaux.
4. Indiquer systématiquement l'unité de chaque résultat.
5. Les valeurs de référence ci-dessous sont communes à l'ensemble des exercices ; elles sont tirées directement du cours théorique pour garantir la cohérence cours/exercices.

---

## Valeurs de référence du chapitre 1 (identiques au cours)

| # | Circuit | Tension U | Résistance R | Intensité I | Puissance P | Remarque |
|---|---------|-----------|--------------|-------------|-------------|----------|
| 1 | Pile + résistance | 9 V | 1 kΩ (1 000 Ω) | 9 mA | 81 mW | Loi d'Ohm de base |
| 2 | Pile + résistance | 9 V | 100 Ω | 90 mA | 810 mW | Dépasse 1/4 W → risque de chauffe |
| 3 | Pile + LED protégée | 9 V | 330 Ω | ≈ 21 mA | — | LED Vf ≈ 2 V (exemple numérique seulement) |
| 4 | Pile basse tension | 1,5 V | 1 kΩ | 1,5 mA | 2,25 mW | Source faible |
| 5 | Diviseur 5 V | 5 V | 10 kΩ + 10 kΩ | — | — | Point milieu ≈ 2,5 V |

**Vérifications rapides** (U = R·I et P = U·I) :
- #1 : 1 000 Ω × 0,009 A = 9 V ; 9 V × 0,009 A = 0,081 W = 81 mW. ✓
- #2 : 100 Ω × 0,090 A = 9 V ; 9 V × 0,090 A = 0,810 W = 810 mW. ✓
- #4 : 1 000 Ω × 0,0015 A = 1,5 V ; 1,5 V × 0,0015 A = 0,00225 W = 2,25 mW. ✓

---

## Rappel des formules (détaillées dans la fiche de validation)

- Loi d'Ohm : **U = R × I**, donc **I = U ÷ R** et **R = U ÷ I**
- Puissance électrique : **P = U × I**, donc **U = P ÷ I** et **I = P ÷ U**
- Puissance sous d'autres formes : **P = U² ÷ R** et **P = I² × R**

---

## Énoncés des exercices

### Exercice 1 — Intensité dans un circuit (loi d'Ohm, forme I = U ÷ R)

Une pile de **9 V** alimente une résistance de **1 kΩ**.

Calculer l'intensité du courant qui traverse la résistance. Exprimer le résultat en ampères (A), puis en milliampères (mA).

### Exercice 2 — Résistance d'une charge (loi d'Ohm, forme R = U ÷ I)

Une pile de **9 V** alimente un circuit dans lequel le courant mesuré est de **9 mA**.

Calculer la résistance de la charge. Exprimer le résultat en ohms (Ω), puis en kilo-ohms (kΩ).

### Exercice 3 — Tension aux bornes d'une résistance (loi d'Ohm, forme U = R × I)

Un courant de **1,5 mA** traverse une résistance de **1 kΩ**.

Calculer la tension aux bornes de cette résistance. Exprimer le résultat en volts (V).

### Exercice 4 — Puissance consommée (P = U × I)

Une pile de **9 V** alimente une résistance de **1 kΩ** (courant = 9 mA, voir exercice 1).

Calculer la puissance électrique dissipée dans la résistance. Exprimer le résultat en watts (W), puis en milliwatts (mW).

### Exercice 5 — Puissance sous d'autres formes (P = U² ÷ R et P = I² × R)

Reprendre le circuit de l'exercice 1 (U = 9 V, R = 1 kΩ, I = 9 mA).

1. Calculer la puissance avec la formule **P = U² ÷ R**.
2. Calculer la puissance avec la formule **P = I² × R**.
3. Vérifier que les trois méthodes (P = U × I, P = U² ÷ R, P = I² × R) donnent le même résultat.

### Exercice 6 — Résistance de protection d'une LED (exemple numérique, chapitre 2 détaillé ultérieurement)

Une LED rouge a une chute de tension directe **Vf ≈ 2 V** et un courant nominal visé de **I = 20 mA = 0,020 A**. Elle est alimentée par une pile de **9 V**. Il faut placer une résistance de protection en série.

1. Calculer la valeur théorique de la résistance de protection avec **R = (U_source − Vf) ÷ I**.
2. La valeur normalisée la plus proche est **330 Ω**. Avec R = 330 Ω, calculer le courant réel : **I = (9 V − 2 V) ÷ 330 Ω**.
3. Comparer le courant obtenu (≈ 21 mA) avec le courant visé (20 mA) et conclure.

> Note : la LED est citée ici uniquement comme exemple numérique d'application de la loi d'Ohm. Son fonctionnement détaillé (diode, chute de tension directe) est traité au chapitre 2.

### Exercice 7 — Autonomie théorique d'une pile (capacité vs consommation)

Une pile bloc de **9 V** est annoncée pour une capacité de **500 mAh** (milliampère-heure). Elle alimente une résistance de **1 kΩ** (courant = 9 mA, voir exercice 1).

> Précision : cet exercice illustre la notion de capacité vs consommation réelle abordée en section 1.3 du cours. La valeur de 500 mAh est un exemple illustratif ; elle n'est pas listée comme une grandeur de référence officielle des sections 1.1 à 1.5.

1. Estimer l'autonomie théorique de la pile avec cette charge (en heures).
2. Expliquer, en une phrase, pourquoi l'autonomie réelle sera inférieure à cette estimation.

### Exercice 8 — Courant continu (DC) vs courant alternatif (AC)

Répondre par « Vrai » ou « Faux » et justifier brièvement chaque affirmation :

1. Une pile de 9 V délivre un courant continu.
2. La prise de courant domestique délivre un courant alternatif.
3. Dans un courant continu, l'intensité change de sens périodiquement.
4. La tension d'une pile reste constante tant qu'elle n'est pas déchargée.

### Exercice 9 — Niveaux logiques et prévention des surtensions (3,3 V vs 5 V)

Une broche logique conçue pour être pilotée en **3,3 V** est accidentellement reliée à une source de **5 V** par l'intermédiaire d'une résistance de **1 kΩ**.

1. Calculer le courant qui circule dans la broche avec 5 V appliqués.
2. Calculer le courant qui circulerait si la broche était correctement alimentée en 3,3 V (même résistance).
3. Comparer les deux courants et conclure sur le risque pour le composant (surtension).

### Exercice 10 — Masse (GND) et masse commune

Deux circuits distincts (circuit A : capteur alimenté par une pile 9 V ; circuit B : capteur alimenté par une pile 1,5 V) doivent échanger un signal de tension.

1. Expliquer pourquoi les deux circuits doivent partager une **masse commune** (connexion entre leurs GND) pour que le signal soit correctement interprété.
2. Que se passe-t-il si seules les signaux sont reliés, sans liaison entre les deux masses ?

### Exercice 11 — Utilisation du multimètre (branchement des sondes)

Pour chacune des mesures suivantes, indiquer :
- la grandeur mesurée,
- le mode de branchement du multimètre (en **série** ou en **parallèle**) par rapport au composant,
- si le circuit doit être sous tension ou hors circuit.

1. Mesurer la tension d'une pile de 9 V.
2. Vérifier qu'un fil électrique n'est pas coupé (continuité).
3. Mesurer la résistance d'une résistance de 1 kΩ.
4. Mesurer le courant qui traverse une résistance de 1 kΩ alimentée par 9 V (≈ 9 mA).

---

## Corrigés détaillés

### Corrigé de l'exercice 1 — Intensité (I = U ÷ R)

**Données :** U = 9 V ; R = 1 kΩ = 1 000 Ω.

**Formule :** I = U ÷ R.

**Calcul :**
I = 9 ÷ 1 000 = 0,009 A

**Conversion :** 0,009 A × 1 000 = 9 mA.

**Résultat :** **I = 0,009 A = 9 mA.**

---

### Corrigé de l'exercice 2 — Résistance (R = U ÷ I)

**Données :** U = 9 V ; I = 9 mA = 0,009 A (conversion obligatoire avant le calcul).

**Formule :** R = U ÷ I.

**Calcul :**
R = 9 ÷ 0,009 = 1 000 Ω

**Conversion :** 1 000 Ω = 1 kΩ.

**Résultat :** **R = 1 000 Ω = 1 kΩ.**

---

### Corrigé de l'exercice 3 — Tension (U = R × I)

**Données :** R = 1 kΩ = 1 000 Ω ; I = 1,5 mA = 0,0015 A (conversion obligatoire).

**Formule :** U = R × I.

**Calcul :**
U = 1 000 × 0,0015 = 1,5 V

**Résultat :** **U = 1,5 V.**

Interprétation : cette valeur correspond à la tension nominale d'une pile AA/LR6 (exemple de source basse tension du cours).

---

### Corrigé de l'exercice 4 — Puissance (P = U × I)

**Données :** U = 9 V ; I = 9 mA = 0,009 A.

**Formule :** P = U × I.

**Calcul :**
P = 9 × 0,009 = 0,081 W

**Conversion :** 0,081 W × 1 000 = 81 mW.

**Résultat :** **P = 0,081 W = 81 mW.**

---

### Corrigé de l'exercice 5 — Puissance sous plusieurs formes

Données : U = 9 V ; R = 1 000 Ω ; I = 0,009 A.

1. **P = U² ÷ R**
   P = 9² ÷ 1 000 = 81 ÷ 1 000 = 0,081 W = 81 mW.

2. **P = I² × R**
   P = 0,009² × 1 000 = 0,000 081 × 1 000 = 0,081 W = 81 mW.

3. **Vérification :**
   - P = U × I → 0,081 W
   - P = U² ÷ R → 0,081 W
   - P = I² × R → 0,081 W

**Conclusion :** les trois formes sont équivalentes et donnent toutes **P = 0,081 W = 81 mW**. Ce résultat est cohérent avec l'exercice 1 et l'exercice 4, qui décrivent le même circuit.

---

### Corrigé de l'exercice 6 — Résistance de protection d'une LED

**Données :** U_source = 9 V ; Vf (LED) ≈ 2 V ; I visé = 20 mA = 0,020 A.

1. **Valeur théorique de la résistance :**
   R = (U_source − Vf) ÷ I = (9 − 2) ÷ 0,020 = 7 ÷ 0,020 = 350 Ω.

   **Résultat :** R théorique = **350 Ω**.

2. **Valeur normalisée 330 Ω — courant réel :**
   I = (9 − 2) ÷ 330 = 7 ÷ 330 ≈ 0,021 2 A ≈ **21 mA**.

3. **Comparaison et conclusion :**
   Le courant réel (≈ 21 mA) est très proche du courant visé (20 mA). La résistance normalisée de 330 Ω est donc un choix adapté : elle protège la LED tout en lui fournissant un courant proche de sa valeur nominale. Un courant légèrement supérieur à 20 mA reste acceptable pour la plupart des LED rouges classiques (détail au chapitre 2).

---

### Corrigé de l'exercice 7 — Autonomie d'une pile

**Données :** capacité C = 500 mAh ; courant consommé I = 9 mA.

1. **Autonomie théorique :**
   Autonomie = capacité ÷ courant = 500 mAh ÷ 9 mA ≈ 55,6 h.

   **Résultat :** environ **56 heures** (arrondi à deux chiffres significatifs).

2. **Pourquoi l'autonomie réelle est inférieure :**
   Une pile perd de l'énergie par résistance interne, son voltage chute en fin de vie, et la capacité nominale est mesurée dans des conditions idéales (température, courant de décharge faible). Une décharge à 9 mA réduit la capacité utilisable par rapport à la valeur nominale.

---

### Corrigé de l'exercice 8 — DC vs AC

1. **Vrai.** Une pile délivre une tension constante dans le temps : le courant circule toujours dans le même sens (continu).
2. **Vrai.** La prise domestique fournit une tension alternative (en France, environ 230 V efficace à 50 Hz), dont le sens s'inverse 50 fois par seconde.
3. **Faux.** Dans un courant continu, le sens de circulation est constant. C'est dans l'alternatif que le sens change périodiquement.
4. **Vrai (idéalement).** Tant qu'elle est chargée et dans ses limites d'utilisation, une pile maintient une tension approximativement constante (9 V pour une pile bloc neuve, qui diminue à la décharge).

---

### Corrigé de l'exercice 9 — Niveaux logiques et surtension (3,3 V vs 5 V)

**Données :** R = 1 kΩ = 1 000 Ω.

1. **Avec 5 V appliqués :**
   I = U ÷ R = 5 ÷ 1 000 = 0,005 A = **5 mA**.

2. **Avec 3,3 V (niveau correct) :**
   I = U ÷ R = 3,3 ÷ 1 000 = 0,0033 A = **3,3 mA**.

3. **Comparaison :**
   - Le courant passe de 3,3 mA à 5 mA, soit une augmentation de 1,7 mA.
   - Le rapport est de 5 ÷ 3,3 ≈ 1,52 : le courant est environ **1,5 fois plus élevé** que prévu.
   - La tension excédentaire appliquée au composant est de 5 V − 3,3 V = **1,7 V**.

**Conclusion :** appliquer 5 V sur un composant prévu pour 3,3 V constitue une surtension. Même avec une résistance de limitation, le courant et la tension dépassent les spécifications du composant, ce qui peut provoquer une dégradation progressive ou une destruction immédiate de la broche logique. C'est pourquoi il faut respecter strictement les niveaux 3,3 V vs 5 V et utiliser un adaptateur de niveau (diviseur de tension ou composant dédié) lorsqu'on relie des circuits de tensions différentes.

---

### Corrigé de l'exercice 10 — Masse et masse commune

1. **Nécessité de la masse commune :** une tension est toujours mesurée **entre deux points** (un signal et une référence). Si les deux circuits n'ont pas leur masse (GND) reliée, ils n'ont pas de référence de potentiel commune. Le signal émis par un circuit n'a alors aucune signification référencée pour l'autre, qui peut lire une valeur imprévisible ou fluctuante. Relier les masses établit une référence commune de 0 V pour les deux circuits.

2. **Sans liaison de masse :** seuls les signaux sont reliés. Le retour du courant n'a pas de chemin commun défini. Résultat : mesures erronées, bruit important, potentiels « flottants », et risques de dégradations par courants de parade dans les masses non reliées.

---

### Corrigé de l'exercice 11 — Branchement du multimètre

| N° | Mesure | Mode de branchement | État du circuit | Commentaire |
|----|--------|---------------------|-----------------|-------------|
| 1 | Tension d'une pile 9 V | **Parallèle** (sondes aux bornes de la pile) | Sous tension | Voltmètre, très haute impédance, il ne perturbe presque pas le circuit. |
| 2 | Continuité d'un fil | **Parallèle** (sondes aux deux extrémités du fil) | **Hors tension** (débranché) | Le test de continuité envoie un petit courant propre au multimètre ; jamais sous tension extérieure. |
| 3 | Résistance de 1 kΩ | **Parallèle** (sondes aux bornes de la résistance) | **Hors circuit** (résistance retirée du montage) | Le multimètre injecte son propre courant pour mesurer R ; tout autre courant fausserait la mesure et pourrait endommager l'appareil. |
| 4 | Courant dans 1 kΩ sous 9 V | **Série** (multimètre inséré dans le chemin du courant) | Sous tension (en fonctionnement) | Ampèremètre, très basse impédance ; il doit faire partie du circuit pour que le courant le traverse. Lecture attendue : ≈ 9 mA. |

**Règles à retenir :**
- Tension → **parallèle**, circuit sous tension.
- Courant → **série**, circuit sous tension (multimètre en ligne).
- Résistance et continuité → **hors circuit**, **hors tension**.

---

# Fiche de validation des calculs — Chapitre 1

**Cours de référence :** « De l'électronique au robot mobile », chapitre 1 (sections 1.1 à 1.5).  
**Usage :** fiche mémoire à consulter avant et après chaque exercice pour vérifier la cohérence des formules, des unités et des conversions. Aucun code embarqué, aucun microcontrôleur, aucune plateforme spécifique dans ce document.

---

## 1. Grandeurs de base : symboles et unités

| Grandeur | Symbole | Unité | Symbole de l'unité | Instrument de mesure |
|----------|---------|-------|--------------------|----------------------|
| Tension (différence de potentiel) | U | volt | V | Voltmètre (multimètre en mode tension) |
| Intensité (courant électrique) | I | ampère | A | Ampèremètre (multimètre en mode courant) |
| Résistance | R | ohm | Ω | Ohmmètre (multimètre en mode résistance) |
| Puissance électrique | P | watt | W | Calcul (P = U × I) ou wattmètre |

**Règle typographique :** en français, on écrit un espace insécable entre la valeur numérique et l'unité (exemple : `9 V`, `1 kΩ`, `9 mA`, `81 mW`). La virgule est le séparateur décimal en français (exemple : `3,3 V`, non `3.3 V`).

---

## 2. Lois fondamentales

### 2.1 Loi d'Ohm

Loi principale :

**U = R × I**

Formes dérivées (algébriquement équivalentes) :

- **I = U ÷ R**  (chercher l'intensité)
- **R = U ÷ I**  (chercher la résistance)

### 2.2 Puissance électrique

Loi principale :

**P = U × I**

Formes dérivées (en combinant avec la loi d'Ohm) :

- **P = U² ÷ R**
- **P = I² × R**

Autres formes dérivées (chercher U ou I à partir de P) :

- **U = P ÷ I**
- **I = P ÷ U**

---

## 3. Préfixes SI et conversions obligatoires

Avant tout calcul, toutes les grandeurs doivent être exprimées en unités de base (V, A, Ω, W). Les préfixes courants dans ce chapitre :

| Préfixe | Symbole | Facteur | Multiplication pour passer à l'unité de base |
|---------|---------|---------|----------------------------------------------|
| milli | m | 10⁻³ = 0,001 | diviser par 1 000 (ex. : 20 mA → 0,020 A) |
| kilo | k | 10³ = 1 000 | multiplier par 1 000 (ex. : 1 kΩ → 1 000 Ω) |
| méga | M | 10⁶ = 1 000 000 | multiplier par 1 000 000 |
| micro | µ | 10⁻⁶ = 0,000 001 | diviser par 1 000 000 |

### Tableau de conversions les plus utiles (chapitre 1)

| De | Vers | Opération | Exemple |
|----|------|-----------|---------|
| mA | A | ÷ 1 000 | 20 mA = 0,020 A ; 9 mA = 0,009 A ; 10 mA = 0,010 A ; 5 mA = 0,005 A |
| A | mA | × 1 000 | 0,020 A = 20 mA |
| kΩ | Ω | × 1 000 | 1 kΩ = 1 000 Ω ; 330 Ω = 0,33 kΩ |
| Ω | kΩ | ÷ 1 000 | 1 000 Ω = 1 kΩ ; 250 Ω = 0,25 kΩ |
| mW | W | ÷ 1 000 | 100 mW = 0,100 W ; 33 mW = 0,033 W ; 81 mW = 0,081 W ; 25 mW = 0,025 W |
| W | mW | × 1 000 | 0,1 W = 100 mW |
| mV | V | ÷ 1 000 | 3 300 mV = 3,3 V ; 5 000 mV = 5 V |

**Règle d'or :** jamais de mélange d'unités dans une même formule (ex. : ne jamais calculer `5 V ÷ 1 kΩ` directement sans convertir le kΩ en Ω, car le résultat serait erroné de 1 000 fois).

---

## 4. Procédure de calcul type

1. **Identifier** la grandeur recherchée (U, I, R ou P).
2. **Lister** les données connues et convertir chacune en unité de base (V, A, Ω, W).
3. **Choisir** la formule adaptée parmi les lois d'Ohm et de puissance.
4. **Calculer** en conservant au moins trois chiffres significatifs.
5. **Reconvertir** le résultat dans l'unité demandée (mA, kΩ, mW, etc.) si nécessaire.
6. **Vérifier** l'ordre de grandeur et l'unité du résultat (voir section 5).

**Exemple appliqué :** U = 9 V, R = 1 kΩ = 1 000 Ω, chercher I.
- Données en unité de base : U = 9 V, R = 1 000 Ω.
- Formule : I = U ÷ R = 9 ÷ 1 000 = 0,009 A.
- Reconversion : 0,009 A = 9 mA.
- Résultat final : **I = 9 mA**. Puissance associée : P = U × I = 9 × 0,009 = 0,081 W = 81 mW.

---

## 5. Contrôle de cohérence et ordres de grandeur

Après chaque résultat, se poser les questions suivantes :

| Question | Attendu | Si non → action |
|----------|---------|-----------------|
| L'unité est-elle correcte ? | V, A, Ω ou W (ou dérivés mA, kΩ, mW) | Vérifier les conversions et la formule. |
| L'ordre de grandeur est-il plausible ? | Électronique faible puissance : courant de mA, résistance de Ω à kΩ, puissance de mW à W | Une intensité de 50 A pour une petite résistance est incohérente ; revoir les unités. |
| Le résultat respecte-t-il la loi d'Ohm ? | U = R × I (et dérivées) | Recalculer avec une autre forme de la formule pour confirmer. |
| La puissance est-elle positive ? | P ≥ 0 | Une puissance négative indique une erreur de signe ou de donnée. |

**Ordre de grandeur de référence (chapitre 1) :**
- Tension logique : 3,3 V ou 5 V.
- Courant de LED protégée : quelques mA à quelques dizaines de mA (typ. 10–20 mA).
- Résistance de protection LED : quelques centaines d'Ω (typ. 220–330 Ω).
- Puissance d'une petite LED : quelques dizaines de mW (typ. 25–100 mW).

---

## 6. Exemple de contrôle pas à pas (corrigé modèle)

**Énoncé :** Une résistance de 330 Ω est traversée par un courant de 10 mA. Quelle est la tension à ses bornes ? Quelle est la puissance dissipée ?

**Étape 1 — Conversion des données :**
- R = 330 Ω (déjà en unité de base).
- I = 10 mA = 0,010 A.

**Étape 2 — Tension (loi d'Ohm) :**
- U = R × I = 330 × 0,010 = 3,3 V.
- Contrôle : 3,3 V est une tension logique standard. Cohérent. ✓

**Étape 3 — Puissance :**
- Méthode A : P = U × I = 3,3 × 0,010 = 0,033 W = 33 mW.
- Méthode B (vérification) : P = I² × R = 0,010² × 330 = 0,0001 × 330 = 0,033 W = 33 mW.

**Résultat final :** U = 3,3 V ; P = 33 mW. Les deux méthodes s'accordent. ✓

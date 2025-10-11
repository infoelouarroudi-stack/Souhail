# Préparation Séance de Soutien - 3ème Collège
**Date:** Samedi 11 octobre 2025  
**Élève:** 3ème année collège

---

## 📚 DEVOIR 1 : TECHNOLOGIE - Diagrammes SysML
**Donné le:** Vendredi 26 septembre par M. Perrin F.  
**À rendre pour:** Jeudi 16 octobre

### Introduction au SysML

SysML (System Modeling Language) est un langage graphique qui permet de représenter des systèmes techniques à travers 9 diagrammes différents. Pour ce projet du **Robot Pousseur**, nous allons compléter 4 diagrammes principaux.

---

### 📋 Diagramme A - Diagramme d'Exigence

**Objectif:** Définir ce que le pare-chocs du robot doit faire (cahier des charges fonctionnel).

#### Exigences principales à noter:

1. **Pousser les jantes efficacement**
   - Niveau: Largeur adaptée aux jantes (15-20 cm)
   - Niveau: Forme arrondie pour guider les jantes
   - Niveau: Surface de contact suffisante

2. **Ne pas endommager les jantes**
   - Niveau: Matériau souple (PLA ou ABS)
   - Niveau: Pas d'arêtes vives
   - Niveau: Surface lisse

3. **Résister aux chocs répétés**
   - Niveau: Épaisseur minimum 3-4 mm
   - Niveau: Résistance mécanique élevée
   - Niveau: Pas de déformation après 100 chocs

4. **Être léger**
   - Niveau: Masse maximale 50g
   - Niveau: Ne pas surcharger le robot
   - Niveau: Ne pas déséquilibrer le châssis

5. **S'adapter au châssis du robot**
   - Niveau: Système de fixation compatible
   - Niveau: Facilement démontable
   - Niveau: Alignement correct avec les roues

#### Composants qui satisfont ces exigences:

| Composant | Satisfait l'exigence |
|-----------|---------------------|
| Imprimante 3D / Charlyrobot | Fabrication par élèves de 3ème |
| Logiciel Charlygraal / Solidworks | Conception par élèves de 3ème |
| Plastique (PLA/ABS) | Matériau adapté, léger, résistant |

**Note pédagogique:** Demander à l'élève de tracer les flèches "satisfy" entre les composants et les exigences.

---

### 👥 Diagramme B - Diagramme des Cas d'Utilisation

**Objectif:** Montrer qui utilise le système et quelles sont ses fonctions.

#### Acteurs:
- **Utilisateur** (personne qui programme et lance le robot)
- **Robot pousseur** (système principal)

#### Fonctions principales du système:

1. **Être programmé**
   - L'utilisateur programme le robot via ordinateur
   - Upload du code sur la carte de commande

2. **S'alimenter en énergie**
   - Connexion de la batterie
   - Recharge électrique

3. **Se déplacer dans le circuit**
   - Avancer en ligne droite
   - Tourner à gauche
   - Tourner à droite
   - Reculer si nécessaire
   - Ajuster la trajectoire en continu

4. **Rester dans le circuit**
   - Détecter les lignes noires (bords)
   - Manœuvrer si ligne détectée
   - S'arrêter avant de sortir
   - Tourner pour éviter les bords
   - Corriger sa trajectoire automatiquement

5. **Sortir les jantes du circuit**
   - Détecter les jantes (capteur ultrason)
   - Pousser les jantes avec le pare-chocs
   - Continuer à pousser jusqu'à la sortie du circuit

**Note pédagogique:** Faire dessiner à l'élève le bonhomme (utilisateur) à gauche, le système au centre, et les ovales (fonctions) reliées par des flèches.

---

### 🔄 Diagramme C - Diagramme d'Activité

**Objectif:** Décrire les actions du robot dans l'ordre (algorithme de fonctionnement).

#### Séquence complète du robot pousseur:

```
[DÉBUT]
    ↓
[Attendre action interrupteur]
    ↓
<Interrupteur actionné?> ----NON---→ [Retour à l'attente]
    ↓ OUI
[Initialisation - 5 secondes]
    • Activer musique (buzzer)
    • Allumer voyants lumineux
    • Temporisation 5 secondes
    ↓
[Avancer] ← ─────────┐
    ↓                │
[Analyser capteurs]  │
    ↓                │
┌───┴────────────────┴────┐
│                         │
<Capteur AVANT détecte    <Capteur DROIT détecte    <Capteur GAUCHE détecte    <Capteur ULTRASON
 ligne noire?>             ligne noire?>             ligne noire?>              détecte jante?>
    ↓ OUI                     ↓ OUI                     ↓ OUI                      ↓ OUI
[Reculer]                 [Tourner à gauche]        [Tourner à droite]         [Pousser la jante]
    ↓                         ↓                         ↓                          ↓
[Tourner 180°]            [Continuer]               [Continuer]                [Continuer à avancer]
    ↓                         ↓                         ↓                          ↓
    └─────────────────────────┴─────────────────────────┴──────────────────────────┘
                                        ↓
                              [Retour à "Avancer"]
```

#### Explications détaillées:

**Étape 1: Démarrage**
- Le robot est en veille
- Il attend que l'utilisateur appuie sur l'interrupteur

**Étape 2: Initialisation (5 secondes)**
- Le buzzer émet un son pour prévenir
- Les voyants lumineux s'allument
- Pause de 5 secondes avant le démarrage

**Étape 3: Déplacement principal**
- Les moteurs démarrent
- Le robot avance en ligne droite

**Étape 4: Détection et réaction (boucle continue)**

*Capteur avant (ligne noire):*
- Détecte le bord avant du circuit
- Action: Reculer puis faire demi-tour (180°)

*Capteur droit (ligne noire):*
- Détecte le bord droit du circuit
- Action: Tourner à gauche pour rester dans le circuit

*Capteur gauche (ligne noire):*
- Détecte le bord gauche du circuit
- Action: Tourner à droite pour rester dans le circuit

*Capteur ultrason (obstacle):*
- Détecte une jante à proximité
- Action: Continuer d'avancer pour la pousser

**Étape 5: Répétition**
- Retour à l'étape 3 (boucle infinie)
- Le robot continue jusqu'à ce qu'on l'éteigne

**Note pédagogique:** Faire dessiner chaque étape dans des rectangles/losanges. Les losanges = questions/conditions, les rectangles = actions.

---

### 🔧 Diagramme D - Diagramme des Blocs Internes

**Objectif:** Montrer tous les composants du robot et comment ils sont reliés (énergie, information, matière).

#### Liste complète des composants:

**Blocs déjà présents:**
- Utilisateur
- Châssis
- Pare-chocs
- Jantes
- Circuit
- Carte de commande
- Capteur Ultrason

**Blocs à ajouter:**
- Alimentation (batterie)
- Interrupteur
- Circuit de puissance
- Moteurs (×2)
- Réducteurs (×2)
- Roues (×2)
- Détecteur de lignes
- Buzzer
- Voyant

---

#### Flux à tracer:

### 🔴 Flux d'Énergie (flèches ROUGES - trait plein)

**Format:** EE = Énergie Électrique | EM = Énergie Mécanique

1. **Chaîne d'alimentation électrique:**
   ```
   Batterie --EE--> Carte de commande
   Carte de commande --EE--> Circuit de puissance
   Circuit de puissance --EE--> Moteurs (×2)
   Carte de commande --EE--> Buzzer
   Carte de commande --EE--> Voyant
   ```

2. **Chaîne de transmission mécanique:**
   ```
   Moteurs --EM--> Réducteurs (×2)
   Réducteurs --EM--> Roues (×2)
   Roues --EM--> Châssis (déplacement)
   ```

3. **Action de l'utilisateur:**
   ```
   Utilisateur --EM--> Interrupteur (appui manuel)
   ```

---

### 🟢 Flux d'Information (flèches VERTES - trait pointillé)

**Format:** I/O = numérique (Input/Output)

1. **Capteurs → Carte de commande:**
   ```
   Interrupteur --I/O--> Carte de commande
   Détecteur de lignes --I/O--> Carte de commande
   Capteur Ultrason --I/O--> Carte de commande
   ```

2. **Carte de commande → Actionneurs:**
   ```
   Carte de commande --I/O--> Circuit de puissance
   ```

3. **Environnement → Capteurs:**
   ```
   Circuit (ligne noire) --détection--> Détecteur de lignes
   Jantes (distance) --détection--> Capteur Ultrason
   ```

---

### ⚫ Interactions Matière (flèches NOIRES - trait plein)

```
Pare-chocs <--contact--> Jantes (pousser)
Roues <--friction--> Circuit (déplacement)
Châssis <--fixation--> Pare-chocs
Châssis <--support--> Tous les composants
```

---

#### Schéma récapitulatif du diagramme D:

```
┌─────────────────────────────────────────────────────────────┐
│                         UTILISATEUR                         │
│                              │ EM (action)                   │
└──────────────────────────────┼─────────────────────────────┘
                               ↓
                        [Interrupteur]
                               │ I/O
                               ↓
    ┌──────────────────────────────────────────────────┐
    │              CARTE DE COMMANDE                   │
    │  (reçoit info → traite → envoie commandes)      │
    └──────────────────────────────────────────────────┘
           ↑ I/O         ↑ I/O           ↑ I/O
           │             │               │
    [Détecteur]   [Capteur        ┌─────┴──────┐
    [de lignes]   Ultrason]       │   EE       │
           ↑             ↑         ↓            ↓
    [Circuit]      [Jantes]   [Buzzer]    [Voyant]


    [Batterie] --EE--> [Carte de commande] --EE--> [Circuit de puissance]
                                                            │ EE
                                                            ↓
                                                    [Moteurs (×2)]
                                                            │ EM
                                                            ↓
                                                    [Réducteurs (×2)]
                                                            │ EM
                                                            ↓
                                                      [Roues (×2)]
                                                            │ EM
                                                            ↓
                                                       [Châssis]
                                                            │ fixation
                                                            ↓
                                                      [Pare-chocs]
                                                            │ contact
                                                            ↓
                                                        [Jantes]
```

---

### ✅ Points clés à vérifier avec l'élève:

- [ ] Tous les composants sont placés dans le diagramme
- [ ] Les flux d'énergie sont en rouge (trait plein)
- [ ] Les flux d'information sont en vert (trait pointillé)
- [ ] Les interactions matière sont en noir
- [ ] Les flèches vont dans le bon sens (de la source vers la destination)
- [ ] Les types de flux sont bien notés (EE, EM, I/O)

---

## 🔬 DEVOIR 2 : PHYSIQUE-CHIMIE - L'Atome
**Donné le:** Mercredi 8 octobre par Mme Billoud I.  
**À rendre pour:** Vendredi 7 novembre

---

### 📖 Partie 1: Apprendre la Carte d'Identité de l'Atome

#### Structure de l'atome:

```
        Électrons (charge -)
              • •
           •       •
        •     ⊕     •  ← Orbitent autour du noyau
           •       •
              • •

            [NOYAU]
        Protons (charge +)
        Neutrons (charge neutre)
```

#### Définitions à connaître:

**L'atome:**
- Plus petite partie d'un élément chimique
- Composé d'un noyau et d'électrons
- Taille: environ 10⁻¹⁰ mètres (0,0000000001 m)
- Masse: environ 10⁻²⁷ kg

**Le noyau:**
- Au centre de l'atome
- Contient les protons et les neutrons
- Très petit mais contient presque toute la masse
- Charge positive (à cause des protons)

**Les protons:**
- Particules chargées positivement (+)
- Dans le noyau
- Masse: 1,67 × 10⁻²⁷ kg
- Le nombre de protons = numéro atomique (Z)

**Les neutrons:**
- Particules sans charge (neutres)
- Dans le noyau
- Masse: 1,67 × 10⁻²⁷ kg (≈ masse du proton)
- Nombre de neutrons = A - Z

**Les électrons:**
- Particules chargées négativement (-)
- Tournent autour du noyau sur des couches
- Masse: 9,11 × 10⁻³¹ kg (environ 2000 fois plus léger qu'un proton)
- Un atome neutre a autant d'électrons que de protons

---

#### Carte d'identité type:

**EXEMPLE 1: Atome d'HYDROGÈNE (H)**

| Propriété | Valeur | Explication |
|-----------|--------|-------------|
| **Symbole** | H | Abréviation de l'élément |
| **Nom** | Hydrogène | Nom complet |
| **Numéro atomique (Z)** | 1 | Nombre de protons |
| **Nombre de masse (A)** | 1 | Protons + neutrons |
| **Nombre de protons** | 1 | = numéro atomique |
| **Nombre de neutrons** | 0 | = A - Z = 1 - 1 = 0 |
| **Nombre d'électrons** | 1 | = nombre de protons (atome neutre) |
| **Répartition électronique** | (1) | 1 électron sur la 1ère couche |

**EXEMPLE 2: Atome de CARBONE (C)**

| Propriété | Valeur | Explication |
|-----------|--------|-------------|
| **Symbole** | C | Abréviation de l'élément |
| **Nom** | Carbone | Nom complet |
| **Numéro atomique (Z)** | 6 | Nombre de protons |
| **Nombre de masse (A)** | 12 | Protons + neutrons |
| **Nombre de protons** | 6 | = numéro atomique |
| **Nombre de neutrons** | 6 | = A - Z = 12 - 6 = 6 |
| **Nombre d'électrons** | 6 | = nombre de protons (atome neutre) |
| **Répartition électronique** | (2, 4) | 2 sur la 1ère couche, 4 sur la 2ème |

**EXEMPLE 3: Atome d'OXYGÈNE (O)**

| Propriété | Valeur | Explication |
|-----------|--------|-------------|
| **Symbole** | O | Abréviation de l'élément |
| **Nom** | Oxygène | Nom complet |
| **Numéro atomique (Z)** | 8 | Nombre de protons |
| **Nombre de masse (A)** | 16 | Protons + neutrons |
| **Nombre de protons** | 8 | = numéro atomique |
| **Nombre de neutrons** | 8 | = A - Z = 16 - 8 = 8 |
| **Nombre d'électrons** | 8 | = nombre de protons (atome neutre) |
| **Répartition électronique** | (2, 6) | 2 sur la 1ère couche, 6 sur la 2ème |

---

#### Règles de répartition des électrons sur les couches:

**Couche K (1ère couche):** Maximum 2 électrons  
**Couche L (2ème couche):** Maximum 8 électrons  
**Couche M (3ème couche):** Maximum 18 électrons

**Ordre de remplissage:** On remplit d'abord la couche K, puis la L, puis la M, etc.

**Exemples:**
- H (1 électron): (1) → 1 sur K
- C (6 électrons): (2, 4) → 2 sur K, 4 sur L
- O (8 électrons): (2, 6) → 2 sur K, 6 sur L
- Na (11 électrons): (2, 8, 1) → 2 sur K, 8 sur L, 1 sur M

---

### 📝 Partie 2: Exercices 4 et 5 de la fiche

#### Exercice 4: Compléter les cartes d'identité

**Consigne:** À partir du tableau périodique, compléter les cartes d'identité des atomes suivants.

**Atome 1: Azote (N)**

| Propriété | À compléter |
|-----------|-------------|
| Symbole | N |
| Numéro atomique (Z) | 7 |
| Nombre de protons | 7 |
| Nombre de masse (A) | 14 |
| Nombre de neutrons | 14 - 7 = **7** |
| Nombre d'électrons | 7 |
| Répartition électronique | **(2, 5)** |

**Atome 2: Sodium (Na)**

| Propriété | À compléter |
|-----------|-------------|
| Symbole | Na |
| Numéro atomique (Z) | 11 |
| Nombre de protons | 11 |
| Nombre de masse (A) | 23 |
| Nombre de neutrons | 23 - 11 = **12** |
| Nombre d'électrons | 11 |
| Répartition électronique | **(2, 8, 1)** |

**Atome 3: Aluminium (Al)**

| Propriété | À compléter |
|-----------|-------------|
| Symbole | Al |
| Numéro atomique (Z) | 13 |
| Nombre de protons | 13 |
| Nombre de masse (A) | 27 |
| Nombre de neutrons | 27 - 13 = **14** |
| Nombre d'électrons | 13 |
| Répartition électronique | **(2, 8, 3)** |

---

#### Exercice 5: Représenter la structure de l'atome

**Consigne:** Dessiner la structure des atomes suivants avec le noyau et les électrons sur les couches.

**Méthode:**
1. Dessiner un cercle au centre (noyau)
2. Écrire dedans le nombre de protons et neutrons
3. Dessiner les couches électroniques (cercles autour du noyau)
4. Placer les électrons sur les couches (respecter le nombre maximum par couche)

**Exemple: Atome de Carbone (C)**

```
              e⁻
           e⁻    e⁻     ← Couche L (4 électrons)
        e⁻    ⊕     e⁻
              6p⁺      ← Noyau (6 protons + 6 neutrons)
           e⁻ 6n⁰ e⁻
              e⁻
           e⁻    e⁻     ← Couche K (2 électrons)
```

**À faire dessiner à l'élève:**

1. **Atome de Fluor (F) - Z=9, A=19**
   - Noyau: 9 protons + 10 neutrons
   - Couche K: 2 électrons
   - Couche L: 7 électrons

2. **Atome de Néon (Ne) - Z=10, A=20**
   - Noyau: 10 protons + 10 neutrons
   - Couche K: 2 électrons
   - Couche L: 8 électrons (couche complète = stable)

---

### 📚 Partie 3: Exercices 16 et 17 page 30 du livre

#### Exercice 16: Calculer le nombre de particules

**Énoncé type:** Un atome de phosphore a pour symbole P. Son numéro atomique est Z=15 et son nombre de masse est A=31.

**Questions:**

**a) Combien de protons contient le noyau?**
- Réponse: Le nombre de protons = Z = **15 protons**

**b) Combien de neutrons contient le noyau?**
- Calcul: Nombre de neutrons = A - Z = 31 - 15 = **16 neutrons**

**c) Combien d'électrons possède cet atome?**
- Réponse: Un atome neutre a autant d'électrons que de protons = **15 électrons**

**d) Quelle est la répartition électronique?**
- 1ère couche (K): 2 électrons
- 2ème couche (L): 8 électrons
- 3ème couche (M): 5 électrons
- Réponse: **(2, 8, 5)**

**e) Représenter cet atome**
```
            e⁻ e⁻ e⁻
       e⁻            e⁻    ← Couche M (5 électrons)
    e⁻                 e⁻
  e⁻       15p⁺         e⁻  ← Couche L (8 électrons - cercle complet)
    e⁻     16n⁰       e⁻
       e⁻            e⁻
            e⁻ e⁻        ← Couche K (2 électrons)
```

---

#### Exercice 17: Les ions

**Rappel:** Un ion est un atome qui a gagné ou perdu un ou plusieurs électrons.

**Règles:**
- Si l'atome **perd** des électrons → il devient un **ion positif** (cation)
- Si l'atome **gagne** des électrons → il devient un **ion négatif** (anion)

**Formule de la charge:** Charge = (nombre de protons) - (nombre d'électrons)

---

**Exemple 1: Ion sodium Na⁺**

Atome de sodium neutre:
- Z = 11 (11 protons)
- 11 électrons
- Répartition: (2, 8, 1)

L'atome perd 1 électron de la couche externe:
- 11 protons
- 10 électrons (11 - 1)
- Répartition: (2, 8)
- Charge: 11 - 10 = **+1** → symbole: **Na⁺**

---

**Exemple 2: Ion oxyde O²⁻**

Atome d'oxygène neutre:
- Z = 8 (8 protons)
- 8 électrons
- Répartition: (2, 6)

L'atome gagne 2 électrons sur la couche externe:
- 8 protons
- 10 électrons (8 + 2)
- Répartition: (2, 8) → couche externe complète = stable
- Charge: 8 - 10 = **-2** → symbole: **O²⁻**

---

**Questions types de l'exercice 17:**

**a) L'atome de chlore (Cl, Z=17) gagne 1 électron. Quel ion forme-t-il?**

- Atome neutre: 17 protons, 17 électrons, (2, 8, 7)
- Gagne 1 électron: 17 protons, 18 électrons, (2, 8, 8)
- Charge: 17 - 18 = -1
- **Réponse: Cl⁻ (ion chlorure)**

**b) L'atome de calcium (Ca, Z=20) perd 2 électrons. Quel ion forme-t-il?**

- Atome neutre: 20 protons, 20 électrons, (2, 8, 8, 2)
- Perd 2 électrons: 20 protons, 18 électrons, (2, 8, 8)
- Charge: 20 - 18 = +2
- **Réponse: Ca²⁺ (ion calcium)**

**c) Un ion magnésium Mg²⁺ possède 12 protons. Combien d'électrons possède-t-il?**

- Charge: +2 signifie qu'il a perdu 2 électrons
- Nombre d'électrons = 12 - 2 = **10 électrons**
- Répartition: (2, 8)

---

### 🎯 Méthode de résolution pour tous les exercices:

#### Pour identifier un atome:
1. Trouver Z dans le tableau périodique
2. Z = nombre de protons
3. A (si donné) - Z = nombre de neutrons
4. Nombre d'électrons = Z (si atome neutre)
5. Répartir les électrons: 2 sur K, puis 8 sur L, puis le reste sur M

#### Pour les ions:
1. Identifier l'atome de départ (Z)
2. Regarder la charge de l'ion
3. Si charge positive (+n): l'atome a perdu n électrons
4. Si charge négative (-n): l'atome a gagné n électrons
5. Calculer le nouveau nombre d'électrons
6. Nouvelle répartition électronique

---

## 📌 Conseils pour la Séance

### Pour la Technologie:
- Utiliser des feuilles blanches pour refaire les 4 diagrammes proprement
- Utiliser des couleurs différentes pour les flux (rouge, vert, noir)
- Faire vérifier chaque diagramme avant de passer au suivant
- Insister sur la légende (EE, EM, I/O)

### Pour la Physique-Chimie:
- Avoir un tableau périodique sous les yeux
- Faire des schémas pour chaque atome
- Créer des fiches pour les 10 premiers éléments (H, He, Li, Be, C, N, O, F, Ne, Na)
- S'entraîner à calculer rapidement: neutrons = A - Z
- Vérifier la répartition électronique (2, 8, 8, ...)

---

## ✅ Checklist Finale

### Technologie - 4 diagrammes:
- [ ] Diagramme A: Toutes les exigences listées avec niveaux
- [ ] Diagramme B: Tous les cas d'utilisation identifiés
- [ ] Diagramme C: Séquence complète du robot (début → boucle)
- [ ] Diagramme D: Tous les composants placés avec flux corrects

### Physique-Chimie:
- [ ] Définitions apprises (atome, noyau, proton, neutron, électron)
- [ ] Cartes d'identité de 3 atomes maîtrisées (H, C, O)
- [ ] Exercice 4: Cartes d'identité complétées
- [ ] Exercice 5: Schémas des atomes dessinés
- [ ] Exercice 16: Calculs de particules réussis
- [ ] Exercice 17: Ions compris et calculés

---

## 📖 Vocabulaire Important

### Technologie:
- **SysML:** Langage de modélisation de systèmes
- **Diagramme d'exigence:** Ce que le système doit faire
- **Cas d'utilisation:** Qui utilise le système et comment
- **Diagramme d'activité:** Ordre des actions (algorithme)
- **Blocs internes:** Composants et leurs liaisons
- **EE:** Énergie Électrique
- **EM:** Énergie Mécanique
- **I/O:** Input/Output (entrée/sortie numérique)

### Physique-Chimie:
- **Atome:** Plus petite partie d'un élément
- **Noyau:** Centre de l'atome (protons + neutrons)
- **Proton:** Particule positive dans le noyau
- **Neutron:** Particule neutre dans le noyau
- **Électron:** Particule négative autour du noyau
- **Z (numéro atomique):** Nombre de protons
- **A (nombre de masse):** Protons + neutrons
- **Ion:** Atome qui a gagné ou perdu des électrons
- **Cation:** Ion positif (a perdu des électrons)
- **Anion:** Ion négatif (a gagné des électrons)

---

**Bon courage pour la séance! 💪**

*Temps estimé de la séance: 1h30 - 2h*
*Prévoir des pauses entre les deux matières*





------------------
Très bien 👍 Voici un résumé **clair, simple et complet** de ce qu’un élève de **3ᵉ année collège** doit connaître sur **le dynamisme de la France contemporaine** en **géographie** :

---

## 🇫🇷 Le dynamisme de la France contemporaine

### 1. **Une France qui change et qui s’adapte**

* La France est un pays développé, membre de l’Union européenne et du G7.
* Elle cherche à rester **attractive et compétitive** dans un monde globalisé.
* Son territoire évolue : certaines régions sont très dynamiques, d’autres en difficulté.

---

### 2. **Les espaces dynamiques**

#### 🔹 Les métropoles

* **Paris** est la capitale et la principale métropole française.
* Elle concentre les **emplois, les services, les universités, les sièges d’entreprises**.
* D’autres grandes villes comme **Lyon, Marseille, Toulouse, Bordeaux, Lille** sont aussi dynamiques : on les appelle des **métropoles régionales**.

#### 🔹 Les littoraux et les axes de transport

* Les **littoraux** (bords de mer) sont des espaces très attractifs : tourisme, ports, industries.
* Les **axes de transport** (autoroutes, TGV, aéroports) favorisent les échanges et le développement économique.

#### 🔹 Les régions attractives

* Le **Sud et l’Ouest** de la France (Toulouse, Bordeaux, Nantes, Montpellier) attirent beaucoup d’habitants et d’entreprises.
* Le **Nord-Est** et certaines zones rurales connaissent parfois des difficultés économiques.

---

### 3. **Les activités économiques**

* La France a une économie **diversifiée** :

  * **Agriculture moderne** (champagne, vin, céréales, élevage).
  * **Industrie de pointe** (aéronautique à Toulouse, automobile, luxe, énergie).
  * **Services** : tourisme, finance, recherche, commerce, santé.

---

### 4. **Les inégalités territoriales**

* Tous les territoires ne se développent pas au même rythme.
* On parle de **fractures territoriales** :

  * Les zones rurales isolées ont parfois moins d’emplois et de services.
  * Les banlieues peuvent connaître des difficultés sociales.
  * Les métropoles attirent la majorité des richesses et de la population.

---

### 5. **L’intégration européenne et mondiale**

* La France est au cœur de l’**Union européenne** (UE).
* Elle profite du **marché unique**, des **fonds européens** et participe aux grandes décisions.
* Ses grandes entreprises (TotalEnergies, Airbus, L’Oréal, etc.) sont présentes dans le monde entier.

---

### ✅ À retenir

* La France est un **pays développé et attractif**, mais **inégalement dynamique**.
* **Les métropoles**, les **littoraux** et les **régions du Sud et de l’Ouest** sont les plus dynamiques.
* Les **zones rurales et industrielles anciennes** doivent se reconvertir.
* La France joue un **rôle important dans l’Europe et dans le monde**.

---

Souhaites-tu que je te fasse une **fiche de révision simplifiée** (avec mots-clés, carte et schéma faciles à retenir) pour ton cours ou ton évaluation ?






***


Parfait 👍 Voici ta **fiche de révision simplifiée** sur
🇫🇷 **Le dynamisme de la France contemporaine** (niveau 3ᵉ collège)

---

## 🧭 1. Idée principale

La France est un pays développé et dynamique, mais son territoire n’évolue pas de la même manière partout.

---

## 🏙️ 2. Les espaces dynamiques

### 🔸 Les métropoles

* **Paris** : capitale, centre politique, économique et culturel.
* **Métropoles régionales** : Lyon, Marseille, Toulouse, Bordeaux, Lille, Nantes...
  ➡️ Concentrent les emplois, les universités, les innovations.

### 🔸 Les littoraux

* Espaces attractifs : ports (Marseille, Le Havre), tourisme, industries maritimes.
* Zones de commerce international.

### 🔸 Les régions attractives

* **Sud et Ouest** : croissance démographique, emploi, qualité de vie.
* **Nord-Est et zones rurales** : difficultés économiques (anciennes zones industrielles).

---

## ⚙️ 3. Les activités économiques

* **Agriculture performante** : céréales, vin, élevage, produits de qualité.
* **Industrie moderne** : Airbus (Toulouse), automobile, énergie, luxe.
* **Services** : tourisme (1er pays touristique du monde), commerce, santé, finance.

---

## ⚖️ 4. Les inégalités territoriales

* **Fractures territoriales** : les richesses et les emplois sont concentrés dans les grandes villes.
* **Campagnes isolées** : moins de transports et d’emplois.
* **Banlieues** : parfois en difficulté sociale.

---

## 🌍 5. La France dans l’Europe et le monde

* Membre de l’**Union européenne**, du **G7**, de l’**ONU**.
* Participe aux grands échanges mondiaux.
* Grandes entreprises connues mondialement : **Airbus, TotalEnergies, L’Oréal, Renault...**

---

## 🧠 À retenir (mots-clés)

**Métropole – Littoral – Attractivité – Inégalités – Innovation – Europe – Mondialisation**

---

## 🗺️ 6. Schéma à retenir (mentalement)

```
           🌍 PARIS (centre)
          /   |   \
   LYON   BORDEAUX   MARSEILLE
    ↓        ↓          ↓
   Dynamisme, transport, emploi

→ Sud et Ouest : dynamiques
→ Nord-Est : en reconversion
→ Littoraux : tourisme, commerce
```

---




*******

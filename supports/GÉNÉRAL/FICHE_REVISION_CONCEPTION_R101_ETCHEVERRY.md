# 📐 GUIDE OFFICIEL DE RÉVISION : DESSIN DE CONCEPTION EN R1.01
## Initiation au Développement — IUT de Bayonne et du Pays Basque (Campus d'Anglet)
**Enseignant Référent :** M. Patrick Etcheverry  
**Public cible :** Matéi de Saint Leger (BUT 1 Informatique — Promotion 2026-2027)  
**Modalité de l'évaluation :** Épreuve sur table en TD (100% Méthodologie, Schémas et Conception — Zéro syntaxe C++ requise)

---

## 🎯 0. L'ESPRIT DE L'ÉVALUATION DE CONCEPTION

> *"Un bon informaticien résout 90% du problème sur une feuille blanche avant même d'allumer un écran."*  
> — M. Patrick Etcheverry

Dans cette évaluation, le correcteur n'attend **AUCUN CODE C++** (pas de `#include`, pas de `cout <<`, pas de point-virgule).  
Le sujet évalue votre capacité à **modéliser un problème algorithmique de manière rigoureuse, formelle et sans ambiguïté** selon la norme stricte enseignée à l'IUT d'Anglet.

---

## 🏗️ 1. LES 4 TYPES DE DESSINS & SCHÉMAS OBLIGATOIRES

À chaque exercice de conception, vous devez impérativement produire **les 4 artefacts méthodologiques suivants** :

```mermaid
graph TD
    A["Problème Posé en Français<br/>(Énoncé TD)"] --> B["1. Spécifications Externes<br/>(But, Entrées, Sorties, Jeux d'Essais)"]
    B --> C["2. Spécifications Internes<br/>(Dictionnaire des Données)"]
    C --> D["3. Schéma de Flot de Données<br/>(Cartouches >> et Boîtes Fonctionnelles)"]
    D --> E["4. Ordinogramme Normalisé<br/>(Algorigramme Géométrique : Ovale, Rectangle, Losange)"]
```

---

### ARTEFACT 1 : LES SPÉCIFICATIONS EXTERNES (Point de vue Utilisateur)
Les spécifications externes définissent **CE QUE** fait le programme pour l'utilisateur final (considéré comme une boîte noire).

Elles comportent toujours 4 rubriques :
1. **But :** Une seule phrase commençant par un verbe à l'infinitif (ex: *"Calculer et afficher le prix net d'un article après application d'une remise"*).
2. **Données d'Entrée (Inputs) :** Ce que l'utilisateur doit taper au clavier :
   - Nom signifiant
   - Type conceptuel (`Entier`, `Réel`, `Caractère`, `Booléen`, `Chaîne`)
   - Unité éventuelle (euros, km, %, kg)
   - **Contraintes de validité** (ex: $prix \ge 0$, $remise \in [0, 100]$)
3. **Résultats / Données de Sortie (Outputs) :** Ce qui est produit et affiché à l'écran :
   - Nom signifiant
   - Type conceptuel
   - Précision attendue (ex: au centime d'euro près)
4. **Jeux d'Essais (Tableau des Tests) :**
   - **Cas nominal :** Valeurs standard représentatives d'une utilisation courante.
   - **Cas limites / frontières :** Valeurs extrêmes acceptables ($0$, bornes exactes de l'intervalle).
   - **Cas d'erreurs / rejet :** Valeurs non conformes aux contraintes (doivent déclencher un message d'erreur ou une boucle de redemande).

#### Modèle Canonique du Tableau de Jeux d'Essais :
| N° Cas | Intention du Test | Données d'Entrée | Résultats Attendus | Statut / Observation |
|:---:|:---|:---|:---|:---|
| **Cas 1** | Nominal standard | `prix = 100`, `remise = 20` | `prixSolde = 80` | Calcul régulier |
| **Cas 2** | Limite borne basse | `prix = 100`, `remise = 0` | `prixSolde = 100` | Pas de réduction |
| **Cas 3** | Limite gratuité | `prix = 100`, `remise = 100` | `prixSolde = 0` | Produit offert |
| **Cas 4** | Limite prix nul | `prix = 0`, `remise = 50` | `prixSolde = 0` | Article gratuit de départ |
| **Cas 5** | Erreur valeur négative | `prix = -15`, `remise = 10` | Message d'erreur / Rejet | Violation contrainte $prix \ge 0$ |

---

### ARTEFACT 2 : LE DICTIONNAIRE DES INFORMATIONS (Spécifications Internes)
Le dictionnaire recense **TOUTES les variables et constantes** nécessaires à la résolution.

#### Les 4 Natures Possibles d'une Information (Question d'Examen Fréquente) :
1. **Donnée (Entrée) :** Valeur fournie de l'extérieur (généralement saisie au clavier par l'utilisateur).
2. **Résultat (Sortie) :** Valeur produite par le programme et restituée à l'extérieur (affichée à l'écran).
3. **Intermédiaire :** Variable temporaire créée pour un besoin algorithmique interne (compteur de boucle, somme cumulée, variable temporaire d'échange `temp`).
4. **Constante :** Valeur invariante connue dès la conception (ex: `TAUX_TVA = 20%`, `SENTINELLE = 999`). Écrite conventionnellement en **MAJUSCULES**.

#### Structure Officielle du Tableau de Dictionnaire :
| Nom de l'Information | Nature | Type Conceptuel | Rôle / Description | Contraintes de Domaine |
|:---|:---:|:---:|:---|:---|
| `prix` | Donnée | Réel | Prix initial avant remise | $\ge 0$ |
| `remise` | Donnée | Réel | Taux de remise en pourcentage | $\in [0, 100]$ |
| `prixSolde` | Résultat | Réel | Prix final à payer par le client | $\ge 0$ |
| `PRIX_MIN` | Constante | Réel | Seuil minimal autorisé ($0.0$) | Fixe |

---

### ARTEFACT 3 : LE SCHÉMA DE FLOT DE DONNÉES (Dataflow & Cartouches de P. Etcheverry)
Le schéma de flot de données visualise la circulation des informations entre les périphériques externes et les fonctions/boîtes de traitement.

#### Règles Graphiques de M. Etcheverry :
1. **Périphériques d'E/S :** Dessinés dans des **ovales ou cercles** avec leur nom entre parenthèses : `(clavier)`, `(écran)`.
2. **Boîtes de Traitement :** Dessinées dans des **rectangles** avec le verbe d'action à l'infinitif : `[ Saisir Prix ]`, `[ Calculer Remise ]`.
3. **Flèches Orientées :** Les flèches portent obligatoirement le **nom exact de la variable** qui transite.
4. **Constantes :** Flèches descendantes venant d'en haut qui pénètrent dans la boîte de traitement.

#### La Syntaxe Formelle des Cartouches Textuels :
À l'IUT d'Anglet, chaque étape du flot se formalise par l'opérateur double chevron `>>` :
```text
(clavier) >> saisirPrix >> prix
(clavier) >> saisirRemise >> remise
prix, remise >> calculerPrixSolde >> prixSolde
prixSolde >> afficherPrixSolde >> (écran)
```

```mermaid
graph LR
    subgraph Saisie
        CL1["(clavier)"] -->|saisie| SP["[ Saisir Prix ]"]
        SP -->|prix| P[prix]
        CL2["(clavier)"] -->|saisie| SR["[ Saisir Remise ]"]
        SR -->|remise| R[remise]
    end
    subgraph Calcul
        P --> CR["[ Calculer Prix Soldé ]"]
        R --> CR
        CR -->|prixSolde| PS[prixSolde]
    end
    subgraph Restitution
        PS --> AP["[ Afficher Résultat ]"]
        AP -->|affichage| EC["(écran)"]
    end
```

---

### ARTEFACT 4 : L'ORDINOGRAMME NORMALISÉ (L'Algorigramme Visuel)
L'ordinogramme représente le déroulement pas-à-pas de l'exécution avec des formes géométriques normalisées.

#### La Table des 4 Formes Géométriques Officielles :

| Forme Géométrique | Nom du Symbole | Utilisation Rigoureuse | Exemple |
|:---:|:---|:---|:---|
| ⬭ | **Ovale / Rectangle Arrondi** | Point de départ et point d'arrêt de l'algorithme | `Début`, `Fin` |
| ▱ | **Parallélogramme** | Opération d'Entrée/Sortie (Interaction utilisateur) | `Lire prix`, `Afficher prixSolde` |
| ▭ | **Rectangle** | Action interne, calcul arithmétique ou affectation | `prixSolde <- prix - (prix * remise / 100)` |
| ◊ | **Losange** | Décision conditionnelle (Test logique) | `note == 999 ?`, `prix < 0 ?` |

> ⚠️ **RÈGLE DU LOSANGE :** Un losange a **UNE SEULE flèche entrante**, et **EXACTEMENT DEUX flèches sortantes** étiquetées `Oui` (ou `Vrai`) et `Non` (ou `Faux`). Oublier d'étiqueter les branches est une erreur sanctionnée !

---

## 📚 2. LES 5 CAS D'ÉCOLE TD À MAÎTRISER SUR LE BOUT DES DOIGTS

Voici la résolution complète et les dessins types des 5 situations fondamentales travaillées depuis la rentrée :

---

### CAS 1 : SÉQUENCE PURE (Calcul de la Course de Taxi / Remise)
- **Énoncé :** Une course de taxi coûte un forfait fixe de prise en charge ($3€$) plus $1.50€$ par kilomètre parcouru. Calculer le total.

#### Spécifications Externes :
- *But :* Calculer et afficher le prix total d'une course de taxi.
- *Entrées :* `distance` (Réel $\ge 0$, en km).
- *Sorties :* `prixTotal` (Réel $\ge 3$, en euros).
- *Constantes :* `PRISE_EN_CHARGE = 3.0`, `TARIF_KM = 1.50`.

#### Ordinogramme (Cas Séquentiel Simple) :
```mermaid
flowchart TD
    D(["Début"]) --> S[/"Lire distance"/]
    S --> C["prixTotal <- PRISE_EN_CHARGE + (distance * TARIF_KM)"]
    C --> A[/"Afficher prixTotal"/]
    A --> F(["Fin"])
```

---

### CAS 2 : ÉCHANGE DE DEUX VALEURS (Le Piège du SWAP)
- **Énoncé :** Échanger les contenus de deux variables `nb1` et `nb2`.

#### Règle Fondamentale :
On ne peut pas faire directement `nb1 <- nb2; nb2 <- nb1;` car la première instruction **écrase définitivement la valeur initiale de `nb1`** !  
Il faut impérativement une **variable intermédiaire** (nature : `Intermédiaire`).

#### Dictionnaire des Données :
| Nom | Nature | Type | Rôle |
|:---|:---:|:---:|:---|
| `nb1` | Donnée / Résultat | Réel | Premier nombre |
| `nb2` | Donnée / Résultat | Réel | Deuxième nombre |
| `temp` | **Intermédiaire** | Réel | Mémoire tampon pour sauvegarder `nb1` |

#### Ordinogramme de l'Échange :
```mermaid
flowchart TD
    D(["Début"]) --> L[/"Lire nb1, nb2"/]
    L --> E1["temp <- nb1"]
    E1 --> E2["nb1 <- nb2"]
    E2 --> E3["nb2 <- temp"]
    E3 --> A[/"Afficher nb1, nb2"/]
    A --> F(["Fin"])
```

---

### CAS 3 : L'ALTERNATIVE CONDITIONNELLE (Calculette / Signe d'un Nombre)
- **Énoncé :** Saisir un nombre réel `x` et afficher s'il est strictement positif, strictement négatif ou nul.

#### Ordinogramme avec Losanges Imbriqués :
```mermaid
flowchart TD
    D(["Début"]) --> L[/"Lire x"/]
    L --> T1{"x > 0 ?"}
    T1 -- Oui --> A1[/"Afficher 'Positif'"/]
    T1 -- Non --> T2{"x < 0 ?"}
    T2 -- Oui --> A2[/"Afficher 'Négatif'"/]
    T2 -- Non --> A3[/"Afficher 'Nul'"/]
    A1 --> J1(( ))
    A2 --> J2(( ))
    A3 --> J2
    J2 --> J1
    J1 --> F(["Fin"])
```

---

### CAS 4 : LA SAISIE CONTRÔLÉE AVEC BOUCLE (TP4 : Note comprise entre 0 et 20)
- **Énoncé :** Demander une note à l'utilisateur. Tant que la note n'est pas comprise entre 0 et 20, afficher un message d'erreur et redemander la saisie.

#### Modèle Graphique de la Boucle `Répéter ... Tant Que` :
Dans l'ordinogramme, le corps de la boucle s'exécute **au moins une fois**. Le losange teste si la valeur est **invalide** :
- Si `note < 0 OU note > 20` est **VRAI** $\to$ flèche de retour qui remonte AVANT la lecture.
- Si c'est **FAUX** (la note est correcte) $\to$ sortie de boucle.

```mermaid
flowchart TD
    D(["Début"]) --> L[/"Lire note"/]
    L --> T{"note < 0 OU note > 20 ?"}
    T -- Oui (Invalide) --> Err[/"Afficher 'Erreur : note entre 0 et 20 !'"/]
    Err --> L
    T -- Non (Valide) --> Ok[/"Afficher 'Note enregistrée : ', note"/]
    Ok --> F(["Fin"])
```

---

### CAS 5 : L'ACCUMULATEUR ET LA SENTINELLE 999 (TP5 : Calcul de Moyenne)
- **Énoncé :** Saisir une série de notes terminées par la valeur sentinelle `999`. Calculer et afficher la moyenne des notes valides saisies. Si aucune note n'est saisie, afficher un message d'avertissement.

#### Analyse des Variables :
- `note` : Donnée (la note courante).
- `somme` : Intermédiaire (**Accumulateur**, initialisé à $0$).
- `nbNotes` : Intermédiaire (**Compteur**, initialisé à $0$).
- `moyenne` : Résultat.
- `SENTINELLE = 999` : Constante marquant l'arrêt.

#### Ordinogramme Complet avec Protection Division par Zéro :
```mermaid
flowchart TD
    D(["Début"]) --> Init["somme <- 0<br/>nbNotes <- 0"]
    Init --> L1[/"Lire note"/]
    L1 --> TFin{"note == 999 ?"}
    
    TFin -- Non (Continuer) --> TVal{"0 <= note <= 20 ?"}
    TVal -- Oui (Note Valide) --> Acc["somme <- somme + note<br/>nbNotes <- nbNotes + 1"]
    TVal -- Non (Note Hors Domaine) --> Err[/"Afficher 'Note ignorée'"/]
    Acc --> L2[/"Lire note"/]
    Err --> L2
    L2 --> TFin
    
    TFin -- Oui (Arrêt Saisie) --> TNb{"nbNotes > 0 ?"}
    TNb -- Oui --> Calc["moyenne <- somme / nbNotes"]
    Calc --> AffMoy[/"Afficher 'Moyenne = ', moyenne"/]
    TNb -- Non --> AffZero[/"Afficher 'Aucune note valide saisie'"/]
    AffMoy --> F(["Fin"])
    AffZero --> F
```

---

## 🚫 3. LES 10 FAUTES ÉLIMINATOIRES EN CONCEPTION (Le Barème Cache)

Les enseignants de l'IUT d'Anglet pénalisent sévèrement les erreurs conceptuelles suivantes. Passez-les en revue avant de rendre votre feuille :

1. **Confusion des formes géométriques :**
   - Utiliser un rectangle au lieu d'un parallélogramme pour une saisie clavier `Lire x` (Perte de points immédiate).
   - Utiliser un rectangle au lieu d'un losange pour un test conditionnel.
2. **Losange sans étiquettes :**
   - Dessiner un losange sans écrire explicitement `Oui` et `Non` (ou `Vrai` et `Faux`) sur les branches de sortie.
3. **Flèches sans pointe de direction :**
   - Dessiner de simples traits sans flèches orientées (l'ordinogramme n'a plus de sens de lecture univoque).
4. **Oubli de la variable temporaire dans un échange (Swap) :**
   - Écrire `a <- b; b <- a;` : Faute de logique majeure ($a$ est écrasé).
5. **Division par zéro non protégée :**
   - Calculer `moyenne <- somme / nbNotes` sans tester préalablement `nbNotes > 0`. Si l'utilisateur saisit directement `999`, le programme crashe mathématiquement.
6. **Accumulateur ou compteur non initialisé :**
   - Oublier la boîte `somme <- 0` ou `nbNotes <- 0` avant la boucle.
7. **Condition de boucle inversée :**
   - Confondre la **condition de maintien** (continuer tant que) et la **condition d'arrêt** (sortir quand).
8. **Dictionnaire incomplet :**
   - Oublier de déclarer une variable intermédiaire ou déclarer une constante en minuscule.
9. **Manque de contraintes de domaine :**
   - Écrire qu'un prix est un `Réel` sans spécifier la contrainte $\ge 0$.
10. **Absence de jeux d'essais :**
    - Ne pas tester les cas limites ($0$, bornes) et les cas d'erreurs.

---

## 📝 4. CHECKLIST MINUTE AVANT DE RENDRE LA COPIE

- [ ] Mon **But** commence-t-il par un verbe à l'infinitif ?
- [ ] Mes **Données d'entrée** ont-elles toutes leurs contraintes (ex: $> 0$, $[0..20]$) ?
- [ ] Mon tableau de **Jeux d'essais** contient-il au moins 1 cas nominal, 1 cas limite et 1 cas d'erreur ?
- [ ] Mon **Dictionnaire** contient-il bien les 4 natures exactes (`Donnée`, `Résultat`, `Intermédiaire`, `Constante`) ?
- [ ] Tous mes blocs de saisie/affichage sont-ils bien des **Parallélogrammes** ?
- [ ] Tous mes tests sont-ils bien des **Losanges avec Oui et Non** ?
- [ ] Ai-je bien vérifié qu'il n'y a **aucune division par zéro possible** ?

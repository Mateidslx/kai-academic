# 📘 FICHE DE RÉVISION INTÉGRALE — R1.01 INITIATION AU DÉVELOPPEMENT
### BUT 1 Informatique — IUT de Bayonne et du Pays Basque (Campus d'Anglet)
**Enseignants référents :** M. Patrick Etcheverry & M. Marc Dalmau  
**Objectif :** Évaluation sur table (Exercice de TD / Algorithmique & C++)  

---

## 🎯 SOMMAIRE RAPIDE
1. [Les Définitions Fondamentales (Les Concepts Clés)](#1-les-définitions-fondamentales)
2. [La Norme Académique IUT Anglet (La Présentation Obligatoire)](#2-la-norme-académique-iut-anglet)
3. [Les Types de Données & Déclarations](#3-les-types-de-données--déclarations)
4. [Entrées / Sorties & Calculs Séquentiels (TP1 & TP2)](#4-entrées--sorties--calculs-séquentiels)
5. [Structures Conditionnelles Alternatives (TP3)](#5-structures-conditionnelles-alternatives)
6. [Structures Répétitives / Boucles (TP4 & TP5)](#6-structures-répétitives--boucles)
7. [Accumulateurs, Sentinelles & Cas Limites](#7-accumulateurs-sentinelles--cas-limites)
8. [Les 7 Pièges Récurrents qui Font Perdre des Points](#8-les-7-pièges-récurrents-en-partiel)
9. [Exercices Types de TD Corrigés Pas à Pas](#9-exercices-types-de-td-corrigés)
10. [Méthode de Mémorisation & Check-list Examen](#10-méthode-de-mémorisation--check-list)

---

## 1. LES DÉFINITIONS FONDAMENTALES

### 🔹 Qu'est-ce qu'une Donnée ?
> **Définition :**  
> Une **donnée** est une information élémentaire manipulée par un programme.  
> En mémoire, une donnée possède 4 caractéristiques indissociables :
> 1. **Un nom (identifiant) :** ex. `somme`, `prixArticle`, `nbNotes`.
> 2. **Un type :** définit la nature de l'information, l'espace mémoire alloué en octets et les opérations autorisées (ex. `int`, `float`, `char`, `bool`, `string`).
> 3. **Une valeur :** le contenu effectif stocké à cet emplacement (ex. `42`, `19.5`, `'A'`).
> 4. **Une adresse mémoire :** l'emplacement physique en mémoire vive (RAM) où elle est stockée.

### 🔹 Qu'est-ce qu'un Traitement ?
> **Définition :**  
> Un **traitement** est une suite ordonnée d'actions ou d'instructions exécutées par le processeur pour transformer des **données en entrée** en de **nouvelles données en sortie** (résultats).  
> *Exemple :* `prixSolde = prix - (prix / 100 * remise);`  
> - Données en entrée : `prix`, `remise`  
> - Traitement : calcul du pourcentage et soustraction  
> - Donnée en sortie : `prixSolde`

### 🔹 Qu'est-ce qu'un Algorithme ?
> **Définition :**  
> Un **algorithme** est une séquence finie, non ambiguë et ordonnée d'instructions permettant de résoudre un problème donné en transformant un état initial en un état final attendu.

### 🔹 Qu'est-ce qu'une Variable ?
> **Définition :**  
> Une case mémoire dont le contenu (la valeur) peut varier au cours de l'exécution du programme.

### 🔹 Qu'est-ce qu'une Constante ?
> **Définition :**  
> Une valeur symbolique fixe, déclarée avec le mot-clé `const`, qui est verrouillée en lecture seule dès son initialisation et qui ne peut **jamais** être modifiée durant l'exécution.  
> *Exemple :* `const float TAUX_TVA = 20.0;`  
> *Convention IUT :* Écrite en majuscules (`UPPER_SNAKE_CASE`).

---

## 2. LA NORME ACADÉMIQUE IUT ANGLET
*(Exigée rigoureusement par M. Etcheverry et les enseignants en TD / DS)*

Tout exercice ou programme doit respecter la structure canonique en **3 sections strictes** :

### 1. Le Cartouche d'En-tête
```cpp
/*
 Programme : CalculMoyenneModule
 But : Calculer et afficher la moyenne des notes saisies par l'étudiant
 Date de dernière modification : 02 octobre 2026
 Auteur : Matéi de Saint Leger
 Remarques : Saisie terminée par la sentinelle 999
*/
```

### 2. La Structure Tripartite (dans le `main`)
```cpp
#include <iostream>
using namespace std;

int main(void)
{
    // ==========================================
    // 1. CONSTANTES
    // ==========================================
    const float NOTE_MIN = 0.0;
    const float NOTE_MAX = 20.0;
    const float SENTINELLE = 999.0;

    // ==========================================
    // 2. VARIABLES
    // ==========================================
    float noteSaisie;       // La note entrée par l'utilisateur
    float sommeNotes;       // L'accumulateur des notes valides
    unsigned int nbNotes;   // Le compteur de notes valides
    float moyenne;          // La moyenne finale calculée

    // ==========================================
    // 3. TRAITEMENTS
    // ==========================================
    // Initialisation impérative des accumulateurs et compteurs
    sommeNotes = 0.0;
    nbNotes = 0;

    // Suite des traitements...

    return 0;
}
```

### 3. Les Flèches de Flot de Données
Dans les commentaires de code, les enseignants de l'IUT d'Anglet apprécient la notation par flèches :
- `// (clavier) >> saisir >> noteSaisie`
- `// sommeNotes, nbNotes >> calculerMoyenne >> moyenne`
- `// moyenne >> afficherResultat >> (ecran)`

### 4. Le Style Allman (Accolades)
Les accolades ouvrantes `{` et fermantes `}` sont **isolées sur leur propre ligne**, alignées verticalement avec l'instruction mère, avec une indentation stricte de **4 espaces** :
```cpp
if (nbNotes > 0)
{
    moyenne = sommeNotes / nbNotes;
    cout << "Moyenne = " << moyenne << endl;
}
else
{
    cout << "Aucune note saisie." << endl;
}
```

---

## 3. LES TYPES DE DONNÉES & DÉCLARATIONS

| Type C++ | Rôle | Taille | Exemple de valeur |
| :--- | :--- | :--- | :--- |
| `int` | Entier relatif (positif ou négatif) | 4 octets | `-5`, `0`, `42` |
| `unsigned int` | Entier naturel positif uniquement (compteurs, indices) | 4 octets | `0`, `1`, `100` |
| `float` | Nombre réel décimal (précision simple) | 4 octets | `3.14f`, `12.5f` |
| `double` | Nombre réel décimal (haute précision) | 8 octets | `1.3383`, `0.00001` |
| `char` | Caractère unique (code ASCII) | 1 octet | `'a'`, `'Z'`, `'+'` (entre apostrophes) |
| `bool` | Valeur booléenne (vrai ou faux) | 1 octet | `true`, `false` |
| `string` | Chaîne de caractères (texte) | Variable | `"Bonjour IUT"` (entre guillemets) |

---

## 4. ENTRÉES / SORTIES & CALCULS SÉQUENTIELS (TP1 & TP2)

### A. Affichage à l'écran : `cout`
```cpp
cout << "Le résultat est : " << resultat << endl;
```
- `<<` : opérateur d'insertion dans le flux.
- `endl` : effectue un retour à la ligne et vide le tampon (flush).

### B. Saisie au clavier : `cin`
```cpp
cout << "Entrez votre note : ";
cin >> note;
```
- `>>` : opérateur d'extraction depuis le flux clavier.

### C. L'Algorithme Canonique d'Échange de Deux Variables (SWAP)
> ⚠️ **Piège classique de TD :**  
> Si on écrit :  
> `a = b;`  
> `b = a;`  
> La valeur d'origine de `a` est écrasée et perdue à tout jamais ! Les deux variables contiendront `b`.

**La Solution Universelle avec Variable Temporaire :**
```cpp
// VARIABLES
float a, b;
float temporaire; // Variable tampon

// TRAITEMENTS
temporaire = a;  // 1. On sauvegarde l'ancienne valeur de a
a = b;           // 2. On affecte la valeur de b dans a
b = temporaire;  // 3. On récupère la valeur sauvegardée dans b
```

---

## 5. STRUCTURES CONDITIONNELLES ALTERNATIVES (TP3)

### A. L'Instruction `if / else if / else`
Permet d'exécuter des blocs d'instructions différents selon la véracité d'une condition booléenne :
```cpp
if (note >= 16.0)
{
    cout << "Mention Très Bien" << endl;
}
else if (note >= 14.0)
{
    cout << "Mention Bien" << endl;
}
else if (note >= 10.0)
{
    cout << "Admis" << endl;
}
else
{
    cout << "Ajourné" << endl;
}
```

### B. L'Instruction d'Aiguillage Multiple : `switch`
À utiliser pour tester une seule variable discrète (`char` ou `int`) parmi plusieurs valeurs précises :
```cpp
switch (operateur)
{
    case '+':
        resultat = val1 + val2;
        break; // INDISPENSABLE : sort du switch
    case '-':
        resultat = val1 - val2;
        break;
    case '*':
        resultat = val1 * val2;
        break;
    case '/':
        if (val2 != 0)
        {
            resultat = val1 / val2;
        }
        else
        {
            cout << "Erreur : division par zéro impossible !" << endl;
        }
        break;
    default:
        cout << "Opérateur inconnu !" << endl;
        break;
}
```

---

## 6. STRUCTURES RÉPÉTITIVES / BOUCLES (TP4 & TP5)

Il existe 3 types de boucles en C++. Savoir choisir la bonne est la première compétence évaluée par les professeurs !

### 1. La Boucle `for` (Répétition Déterminée)
> **Quand l'utiliser ?**  
> Quand on **connaît à l'avance** le nombre précis d'itérations à effectuer (ex. afficher $N$ étoiles, calculer une somme de $1$ à $N$).

```cpp
// Afficher 5 étoiles sur nbLignes lignes
for (unsigned int i = 0; i < nbLignes; i++)
{
    cout << "*****" << endl;
}
```

### 2. La Boucle `do ... while` (Post-Test : Au Moins 1 Fois)
> **Quand l'utiliser ?**  
> Idéale pour la **saisie contrôlée** au clavier !  
> On doit demander la valeur au moins une fois, puis recommencer tant que la saisie est invalide.

```cpp
// Saisie contrôlée d'une note entre 0 et 20
do
{
    cout << "Entrez une note entre 0 et 20 : ";
    cin >> note;

    if (note < 0 || note > 20)
    {
        cout << "Valeur invalide ! Veuillez recommencer." << endl;
    }
} while (note < 0 || note > 20); // Recommencer TANT QUE invalide
```

### 3. La Boucle `while` (Pré-Test : 0 à $N$ Fois)
> **Quand l'utiliser ?**  
> Quand la boucle peut potentiellement **ne jamais s'exécuter** si la condition d'arrêt est déjà vérifiée dès le départ.

```cpp
while (soldeCompte > 0 && joursRestants > 0)
{
    soldeCompte -= depenseQuotidienne;
    joursRestants--;
}
```

---

## 7. ACCUMULATEURS, SENTINELLES & CAS LIMITES

### A. La Règle d'Or de l'Accumulateur
Un accumulateur est une variable qui additionne des valeurs au fur et à mesure (`somme += valeur;`).
> 🔴 **RÈGLE CRITIQUE D'EXAMEN :**  
> Un accumulateur et un compteur **DOIVENT TOUJOURS ÊTRE INITIALISÉS À 0** avant la boucle !  
> En C++, si vous n'initialisez pas une variable locale, elle contient un nombre aléatoire résiduel présent dans la mémoire RAM (ex. `-858993460`).

### B. La Notion de Valeur Sentinelle
Une **sentinelle** est une valeur spéciale choisie en dehors du domaine des données valides pour signaler la fin d'une suite de saisies.  
*Exemple du TP5 :* Pour des notes valides comprises entre `0` et `20`, la valeur `999` sert de sentinelle.

### C. La Protection contre la Division par Zéro (Edge Case)
Si l'utilisateur tape immédiatement la sentinelle `999` sans entrer aucune note, `nbNotes` vaut `0`.  
Calculer `moyenne = somme / nbNotes;` déclenche un crash ou un résultat `NaN` (Not a Number) !
```cpp
// TOUJOURS protéger le calcul de moyenne :
if (nbNotes == 0)
{
    cout << "Aucune note saisie, calcul de moyenne impossible." << endl;
}
else
{
    moyenne = somme / nbNotes;
    cout << "Moyenne = " << moyenne << endl;
}
```

---

## 8. LES 7 PIÈGES RÉCURRENTS EN PARTIEL

1. **Confusion entre `=` (Affectation) et `==` (Comparaison) :**  
   - `if (valeur = 0)` : ❌ Écrase `valeur` avec `0` et teste si `0` est vrai (toujours faux) !
   - `if (valeur == 0)` : ✅ Vérifie si `valeur` est égale à zéro.

2. **Le Piège de la Division Entière :**  
   - `float r = 1 / 2;` $\rightarrow$ donne `0.0` (car `1` et `2` sont des entiers) !
   - Pour obtenir `0.5`, il faut écrire : `float r = 1.0f / 2.0f;` ou forcer le type avec `float(a) / b`.

3. **Oubli de l'Incrémentation dans une Boucle `while` :**  
   - Si vous oubliez `i++` dans un `while`, la condition reste vraie indéfiniment $\rightarrow$ **Boucle Infinie**.

4. **Inversion des Conditions de Maintien et de Sortie :**  
   - Dans `while (condition)`, la condition exprime **la raison de continuer**, pas la raison d'arrêter.  
   - Pour redemander tant qu'une note n'est pas dans $[0, 20]$, la condition de répétition est : `while (note < 0 || note > 20);` (Lois de De Morgan).

5. **Oubli du `break` dans les `case` d'un `switch` :**  
   - Sans `break`, le programme continue d'exécuter les instructions des `case` suivants en cascade (fall-through).

6. **Utilisation d'un Flottant comme Compteur de Boucle `for` :**  
   - ❌ `for (float i = 0; i <= 10; i++)` : risque d'erreurs d'arrondi binaire IEEE 754.  
   - ✅ Toujours utiliser un entier : `for (unsigned int i = 0; i <= 10; i++)`.

7. **Variables non déclarées dans la section `// VARIABLES` :**  
   - À l'IUT, déclarer une variable au milieu du code sans commentaire pénalise la note de propreté algorithmique.

---

## 9. EXERCICES TYPES DE TD CORRIGÉS

### Exercice 1 : Calcul d'un Prix Soldé avec Taux de Remise (TP2)
```cpp
/*
 Programme : CalculRemiseArticle
 But : Calculer et afficher le montant de la réduction et le prix final remisé
 Date : 02 octobre 2026
 Auteur : Matéi de Saint Leger
*/

#include <iostream>
using namespace std;

int main(void)
{
    // VARIABLES
    float prixInitial;  // Le prix d'origine en euros
    float tauxRemise;   // Le pourcentage de réduction (ex: 20 pour 20%)
    float montantRemise;// L'économie réalisée
    float prixFinal;    // Le prix à payer en caisse

    // TRAITEMENTS
    // (clavier) >> saisir >> prixInitial, tauxRemise
    cout << "Entrez le prix initial de l'article (en euros) : ";
    cin >> prixInitial;

    cout << "Entrez le pourcentage de remise (ex: 25 pour 25%) : ";
    cin >> tauxRemise;

    // Calculs
    montantRemise = (prixInitial * tauxRemise) / 100.0f;
    prixFinal = prixInitial - montantRemise;

    // Affichage des résultats >> (ecran)
    cout << "Montant de la remise : " << montantRemise << " euros" << endl;
    cout << "Prix net à payer     : " << prixFinal << " euros" << endl;

    return 0;
}
```

---

### Exercice 2 : Somme des Entiers Bornés entre $A$ et $B$ (TP5)
```cpp
/*
 Programme : SommeEntiersBornes
 But : Calculer la somme des entiers compris entre borneInf et borneSup
 Date : 02 octobre 2026
 Auteur : Matéi de Saint Leger
*/

#include <iostream>
using namespace std;

int main(void)
{
    // VARIABLES
    int borneInf; // Borne de départ
    int borneSup; // Borne d'arrivée
    int somme;    // Accumulateur de la somme

    // TRAITEMENTS
    cout << "Entrez la borne inférieure : ";
    cin >> borneInf;

    cout << "Entrez la borne supérieure : ";
    cin >> borneSup;

    // Vérification de cohérence des bornes
    if (borneInf > borneSup)
    {
        cout << "Erreur : la borne inférieure doit être <= à la borne supérieure !" << endl;
    }
    else
    {
        somme = 0; // INITIALISATION OBLIGATOIRE

        for (int i = borneInf; i <= borneSup; i++)
        {
            somme += i;
        }

        cout << "La somme des entiers de " << borneInf << " à " << borneSup 
             << " est égale à : " << somme << endl;
    }

    return 0;
}
```

---

### Exercice 3 : Moyenne des Notes avec Sentinelle 999 (TP5)
```cpp
/*
 Programme : MoyenneModuleAvecSentinelle
 But : Saisir des notes [0..20] jusqu'à 999 et afficher la moyenne
 Date : 02 octobre 2026
 Auteur : Matéi de Saint Leger
*/

#include <iostream>
using namespace std;

int main(void)
{
    // CONSTANTES
    const float SENTINELLE = 999.0f;
    const float NOTE_MIN = 0.0f;
    const float NOTE_MAX = 20.0f;

    // VARIABLES
    float note;            // La note courante saisie
    float sommeNotes;      // L'accumulateur des notes
    unsigned int nbNotes;  // Le compteur de notes valides
    float moyenne;         // La moyenne calculée

    // TRAITEMENTS
    sommeNotes = 0.0f;
    nbNotes = 0;

    cout << "--- SAISIE DES NOTES DU MODULE (Tapez 999 pour terminer) ---" << endl;

    do
    {
        cout << "Entrez une note : ";
        cin >> note;

        if (note == SENTINELLE)
        {
            break; // Sortie immédiate de la boucle
        }

        if (note >= NOTE_MIN && note <= NOTE_MAX)
        {
            sommeNotes += note;
            nbNotes++;
        }
        else
        {
            cout << "Attention : la note doit être comprise entre 0 et 20 !" << endl;
        }

    } while (true);

    // Traitement du résultat final
    if (nbNotes == 0)
    {
        cout << "Aucune note valide n'a été saisie. Moyenne impossible." << endl;
    }
    else
    {
        moyenne = sommeNotes / nbNotes;
        cout << "Nombre de notes prises en compte : " << nbNotes << endl;
        cout << "Moyenne générale obtenue         : " << moyenne << " / 20" << endl;
    }

    return 0;
}
```

---

## 10. MÉTHODE DE MÉMORISATION & CHECK-LIST EXAMEN

### 🧠 Les 3 Étapes Réflexes Face à un Sujet de TD / Partiel :
1. **Étape 1 : Identifier les Données (Le Quoi ?)**  
   - Quelles sont les valeurs en entrée ? (fournies par l'utilisateur via `cin`)
   - Quelles sont les valeurs en sortie ? (à afficher via `cout`)
   - Quelles variables intermédiaires sont nécessaires ? (accumulateur, compteur, variable temporaire)
2. **Étape 2 : Choisir les Structures Algorithmiques (Le Comment ?)**  
   - Y a-t-il un choix ? $\rightarrow$ `if / else` ou `switch`.
   - Y a-t-il une répétition ?  
     - Nombre de tours connu d'avance ? $\rightarrow$ Boucle `for`.  
     - Saisie au clavier à valider ? $\rightarrow$ Boucle `do ... while`.  
     - Condition de maintien incertaine dès le départ ? $\rightarrow$ Boucle `while`.
3. **Étape 3 : La Check-list Relecture Avant de Rendre la Copie (Le Contrôle Qualité) :**  
   - [ ] Cartouche présent en haut de page ?
   - [ ] Tripartition respectée (`CONSTANTES`, `VARIABLES`, `TRAITEMENTS`) ?
   - [ ] Toutes les variables déclarées avec leur type ?
   - [ ] Les accumulateurs et compteurs sont-ils bien initialisés à `0` ?
   - [ ] Y a-t-il une protection contre la division par zéro (`if (nb == 0)`) ?
   - [ ] Les comparaisons utilisent-elles bien `==` et non `=` ?
   - [ ] Accolades bien alignées verticalement (Style Allman) ?
   - [ ] Présence de `return 0;` à la fin du `main` ?

# R1.05 — Bases de Données & Modélisation Conceptuelle (Merise / SQL)
## Cours Magistral Intégral — Résolution & Complétion des 140 Diapositives (35 Pages)
**Formation :** BUT Informatique 1ère année (BUT 1) | **IUT de Bayonne et du Pays Basque (Anglet)**  
**Groupe :** TD2 / TP4 | **Auteurs :** Maya (Pédagogie) & Axel (Systèmes de Données)

---

# 📖 TABLE DES MATIÈRES DES 140 DIAPOSITIVES

1. **Partie 1 (Diapos 1 à 25) :** Fondements des Systèmes d'Information & SGBD Relationnels
2. **Partie 2 (Diapos 26 à 60) :** Modélisation Conceptuelle des Données (Méthode Merise / MCD) & Résolution de Tous les Trous
3. **Partie 3 (Diapos 61 à 85) :** Passage du MCD au Schéma Logique Relationnel (MLD-R) & 7 Règles de Traduction
4. **Partie 4 (Diapos 86 à 110) :** Théorie de la Normalisation, Dépendances Fonctionnelles (DF) & Formes Normales (1FN, 2FN, 3FN, BCNF)
5. **Partie 5 (Diapos 111 à 140) :** Algèbre Relationnelle & Langage SQL Complet (DDL, DML, DQL, Jointures, Agrégats & Sous-requêtes)

---

# 🏛️ PARTIE 1 : FONDEMENTS DES SYSTÈMES D'INFORMATION & SGBD (Diapos 1 à 25)

### 📌 1. Définitions Fondamentales (Zéro Omission)

* **Donnée (Data) :**
  Un fait brut, non interprété et sans contexte (Exemple : 18, 'Anglet', 2026-09-02). En soi, elle n'a pas de signification opérationnelle.
* **Information :**
  Une donnée contextualisée et interprétable par un humain ou un algorithme (Exemple : 18 / 20 est la note de Matei au TP de C à Anglet). Formule clé : **Information = Donnée + Contexte**.
* **Base de Données (BDD / Database) :**
  Un ensemble structuré, organisé et persistant de données reliées logiquement entre elles, représentant les éléments d'un domaine du monde réel.
* **Système de Gestion de Base de Données (SGBD / DBMS) :**
  Logiciel système assurant le stockage, la structuration, la manipulation, la cohérence, la sécurité et le partage d'une base de données entre plusieurs utilisateurs ou applications simultanées (Exemples : *PostgreSQL*, *Oracle*, *MySQL*, *SQLite*).

---

### 📌 2. Pourquoi un SGBD ? (Résolution des Trous : Limites des Fichiers Plats)

Avant les SGBD, les applications stockaient leurs données dans des fichiers texte/binaire (CSV, JSON). Cela posait 5 problèmes majeurs résolus par le SGBD :
1. **Redondance des données :** La même information (ex: l'adresse d'un étudiant) était dupliquée dans plusieurs fichiers.
2. **Incohérence (Anomalies de mise à jour) :** Si l'adresse change dans un fichier mais pas dans l'autre, le système devient incohérent.
3. **Absence de contrôle de concurrence :** Si deux personnes écrivent en même temps dans un fichier, l'une écrase les données de l'autre.
4. **Intégrité non garantie :** Rien n'empêche d'écrire un âge négatif ou une date impossible dans un fichier texte.
5. **Sécurité et Confidentialité faibles :** Difficile de masquer certaines colonnes confidentielles (salaires, notes) à certains utilisateurs.

---

### 📌 3. L'Architecture ANSI/SPARC à 3 Niveaux & L'Indépendance

L'architecture standardisée d'un SGBD repose sur 3 niveaux d'abstraction :
* **1. Niveau Externe (Vues utilisateurs) :** La façon dont chaque utilisateur ou application perçoit les données (ex: l'étudiant voit ses notes, la scolarité voit les frais d'inscription).
* **2. Niveau Conceptuel (Schéma global) :** La structure logique globale de toutes les données et leurs relations, indépendamment de tout stockage physique ou logiciel.
* **3. Niveau Interne / Physique :** L'organisation physique des octets sur le disque dur / SSD (fichiers, blocs, index B-Tree, hachage).

**Propriétés Clés d'Indépendance :**
* **Indépendance Physique :** On peut modifier le stockage sur disque (ajouter un SSD, un index) sans changer les programmes applicatifs ni le schéma conceptuel.
* **Indépendance Logique :** On peut modifier le schéma conceptuel (ajouter une table ou une colonne) sans impacter les vues existantes qui ne l'utilisent pas.

---

### 📌 4. Les Propriétés ACID des Transactions (Question Classique d'Examen)

Une **Transaction** est une unité logique de travail regroupant une ou plusieurs opérations SQL. Tout SGBD relationnel doit garantir les 4 propriétés **ACID** :
* **A — Atomicité (All-or-Nothing) :** La transaction s'exécute entièrement ou pas du tout. Si une erreur survient au milieu (ex: virement bancaire débité mais pas crédité), tout est annulé (ROLLBACK).
* **C — Cohérence (Consistency) :** La transaction fait passer la base d'un état valide à un autre état valide, en respectant toutes les contraintes d'intégrité (NOT NULL, CHECK, FOREIGN KEY).
* **I — Isolation :** L'exécution concurrente de plusieurs transactions produit le même résultat que si elles s'étaient exécutées séquentiellement (pas d'interférences invisibles).
* **D — Durabilité :** Une fois la transaction validée (COMMIT), ses modifications sont enregistrées de façon permanente sur disque, même en cas de coupure de courant.

---

# 📐 PARTIE 2 : MODÉLISATION CONCEPTUELLE MERISE (MCD) (Diapos 26 à 60)

### 📌 1. Définitions Complètes des Composants Merise

* **Entité (ou Type d'Entité / Entité-Type) :**
  Objet ou concept du monde réel, abstrait ou concret, possédant une existence propre et présentant un intérêt pour le système d'information (Exemple : Etudiant, Module, Enseignant, Salle). Représenté par un **rectangle**.
* **Occurrence d'Entité (Instance) :**
  Un élément particulier et concret appartenant à une entité (Exemple : L'étudiant *Matei de Saint Léger* est une occurrence de l'entité Etudiant).
* **Attribut (ou Propriété) :**
  Caractéristique élémentaire qualifiant une entité ou une association (Exemple : 
om, prenom, date_naissance). Chaque attribut prend ses valeurs dans un **Domaine** défini (ex: Entier, Chaîne, Date).
* **Identifiant (Clé Primaire Conceptuelle) :**
  Un attribut (ou groupe d'attributs) d'une entité permettant de désigner de façon **unique et certaine** chaque occurrence de cette entité (Exemple : 
um_etudiant). Il est toujours **souligné** sur le MCD.
  *Règles absolues :* L'identifiant est **unique**, **non nul** et **immuable**.
* **Association (ou Type d'Association / Relation) :**
  Lien sémantique entre deux ou plusieurs entités (Exemple : L'association Inscrire relie Etudiant et Groupe). Représenté par un **ovale** ou un **hexagone**.
* **Arité (ou Dimension) d'une Association :**
  Le nombre d'entités participant à l'association :
  - **Binaire :** Relie 2 entités (cas le plus fréquent, 90% des cas).
  - **Unaire (ou Réflexive) :** Relie une entité avec elle-même (Exemple : Employe est le manager d'un autre Employe).
  - **Ternaire :** Relie 3 entités simultanément.
  - **N-aire :** Relie n entités.

---

### 📌 2. Les Cardinalités (min, max) — Remplissage Complet des Trous

Les cardinalités caractérisent la participation d'une entité aux occurrences d'une association. Elles s'écrivent sous la forme **(minimum, maximum)** du côté de l'entité concernée.

* **Signification de la Cardinalité Minimale (min) :**
  * **min = 0 (Optionnel) :** Une occurrence de l'entité peut exister sans participer à l'association.
  * **min = 1 (Obligatoire) :** Une occurrence de l'entité DOIT participer à au moins une occurrence de l'association.
* **Signification de la Cardinalité Maximale (max) :**
  * **max = 1 (Unique) :** Une occurrence de l'entité participe au maximum à 1 seule occurrence.
  * **max = n (Multiple) :** Une occurrence de l'entité peut participer à plusieurs occurrences.

#### 📊 Les 4 Combinaisons Possibles :
1. **(0,1) :** Au maximum un, potentiellement zéro (Ex: Un étudiant peut posséder 0 ou 1 casier).
2. **(1,1) :** Exactement un, toujours un (Ex: Un étudiant est inscrit dans 1 et 1 seul groupe de TD).
3. **(0,n) :** Zéro, un ou plusieurs (Ex: Un enseignant peut être responsable de 0 à n modules).
4. **(1,n) :** Au moins un, potentiellement plusieurs (Ex: Un module de cours contient 1 à n chapitres).

---

### 📌 3. Attributs Portés par une Association (Règle d'Or)

* **Règle absolue :** Une association ne peut porter des attributs propres QUE si **toutes ses cardinalités maximales sont à n** (association N:M ou ternaire).
* *Exemple résolu :* L'association Noter entre Etudiant (0,n) et Module (0,n) porte l'attribut 
ote et date_evaluation. Si l'une des cardinalités max valait 1, l'attribut devrait être déplacé dans l'entité côté 1 !

---

### 📌 4. Concepts Avancés : Entités Faibles & Héritage

* **Entité Faible (Identification Relative) :**
  Entité dont l'existence et l'identification dépendent totalement d'une entité parente (Exemple : Une Chambre (1,1) identifiée relativement à son Hotel (0,n)). Sur le MCD, la cardinalité est notée (1,1) entre parenthèses ou soulignée.
* **Héritage (Spécialisation / Généralisation) :**
  Permet de modéliser une hiérarchie entre une super-entité (mère) et des sous-entités (filles) qui héritent de tous ses attributs.
  - **Disjonction [X] (Exclusion) :** Une occurrence de la mère ne peut appartenir qu'à une seule fille au maximum.
  - **Totalité [T] :** Toute occurrence de la mère appartient obligatoirement à au moins une fille.
  - **Partition [XT] :** Disjonction + Totalité (exactement une fille).

---

# 🔄 PARTIE 3 : DU MCD AU SCHÉMA RELATIONNEL (MLD-R) (Diapos 61 à 85)

### 📌 Les 7 Règles Universelles de Traduction MLD

1. **Règle 1 (Entité) :** Toute entité devient une Table. L'identifiant devient la Clé Primaire (PRIMARY KEY).
   * *Exemple :* Etudiant(num_etud PK, nom, prenom)
2. **Règle 2 (Association 1:N / 1,1 - 0,N) :** La clé primaire de l'entité côté N migre dans la table côté 1,1 comme Clé Étrangère (FOREIGN KEY).
   * *Exemple :* Etudiant(num_etud PK, nom, prenom, id_groupe FK)
3. **Règle 3 (Association N:M / 0,N - 1,N) :** Devient une nouvelle Table d'Association. Sa clé primaire est composite (concaténation des clés primaires des 2 entités). Les attributs de l'association deviennent des colonnes de cette table.
   * *Exemple :* Inscription(num_etud FK, code_mod FK, date_insc, PRIMARY KEY(num_etud, code_mod))
4. **Règle 4 (Association 1:1 / 1,1 - 0,1) :** La clé migre du côté 0,1 vers le côté 1,1 avec contrainte UNIQUE.
   * *Exemple :* Casier(id_casier PK, etage, num_etud FK UNIQUE)
5. **Règle 5 (Association Ternaire / N-aire) :** Devient une nouvelle Table dont la clé primaire est la réunion des clés de toutes les entités reliées.
   * *Exemple :* Livraison(id_fournisseur FK, id_produit FK, id_depot FK, quantite, PRIMARY KEY(id_fournisseur, id_produit, id_depot))
6. **Règle 6 (Association Réflexive) :** La clé primaire migre dans la même table sous un nom différent (Clé étrangère auto-référencée).
   * *Exemple :* Employe(id_emp PK, nom, id_manager FK)
7. **Règle 7 (Identification Relative) :** La clé de l'entité forte s'ajoute dans la clé primaire de l'entité faible (Clé composite).
   * *Exemple :* Chambre(id_hotel FK, num_chambre, prix, PRIMARY KEY(id_hotel, num_chambre))

---

# 🎯 PARTIE 4 : DÉPENDANCES FONCTIONNELLES & NORMALISATION (Diapos 86 à 110)

### 📌 1. Qu'est-ce qu'une Dépendance Fonctionnelle (DF) ?

* **Définition Formelle :**
  Dans une relation R, on dit que l'attribut Y dépend fonctionnellement de l'attribut X (noté **X -> Y**) si et seulement si pour toute paire de lignes ayant la même valeur pour X, elles ont obligatoirement la même valeur pour Y.
  *Exemple :* 
um_etudiant -> nom, prenom, date_naissance.
* **Fermeture d'un ensemble d'attributs (X+) :**
  L'ensemble de TOUS les attributs que l'on peut déduire logiquement à partir de X en appliquant les règles de déduction (Axiomes d'Armstrong : Réflexivité, Augmentation, Transitivité).
* **Clé Candidate :**
  Un ensemble minimal d'attributs K tel que sa fermeture K+ contient TOUS les attributs de la relation (K+ = R).

---

### 📌 2. Les 3 Formes Normales (Guide Anti-Pièges d'Examen)

Le but de la normalisation est d'**éliminer la redondance** et d'**éviter les anomalies d'insertion, de suppression et de mise à jour**.

* **1ère Forme Normale (1FN) :**
  Tous les attributs doivent contenir des **valeurs atomiques** (indivisibles, pas de listes dans une case).
  *Contre-exemple :* Une case contenant '0601020304, 0559001122'.
* **2ème Forme Normale (2FN) :**
  Être en 1FN **ET** tout attribut non-clé doit dépendre de la **totalité de la clé primaire** (pas d'une sous-partie de clé composite).
  *Contre-exemple :* Note(num_etud PK, code_module PK, note, nom_etudiant). Ici 
om_etudiant dépend seulement de 
um_etud, pas du couple entier !
* **3ème Forme Normale (3FN) :**
  Être en 2FN **ET** aucun attribut non-clé ne doit dépendre d'un autre attribut non-clé (**pas de dépendance transitive** Clé -> A -> B).
  *Contre-exemple :* Etudiant(num_etud PK, nom, code_postal, ville). Ici code_postal -> ville. ille dépend transitivement de 
um_etud via code_postal !
* **Forme Normale de Boyce-Codd (BCNF) :**
  Pour toute DF non triviale X -> Y, X est obligatoirement une superclé.

---

# 💻 PARTIE 5 : ALGÈBRE RELATIONNELLE & SQL COMPLET (Diapos 111 à 140)

### 📌 1. Les Opérateurs de l'Algèbre Relationnelle

1. **Sélection (sigma_condition(R)) :** Filtre les lignes (tuples) qui vérifient la condition (SQL : WHERE).
2. **Projection (pi_attributs(R)) :** Filtre et ne garde que certaines colonnes (SQL : SELECT col1, col2).
3. **Renommage (rho_nouveau(R)) :** Renomme une table ou un attribut (SQL : AS).
4. **Jointure Naturelle (R JOIN S) :** Associe les lignes ayant les mêmes valeurs sur les attributs de même nom (SQL : INNER JOIN ON).
5. **Union (R U S), Intersection (R inter S), Différence (R - S) :** Opérations ensemblistes sur relations de même schéma (SQL : UNION, INTERSECT, EXCEPT).

---

### 📌 2. Mémento SQL Exhaustif & Syntaxes Types

`sql
-- 1. CRÉATION DE TABLE AVEC TOUTES LES CONTRAINTES D'INTÉGRITÉ
CREATE TABLE etudiant (
    num_etud INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nom VARCHAR(50) NOT NULL,
    prenom VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    groupe_td VARCHAR(10) NOT NULL DEFAULT 'TD2',
    groupe_tp VARCHAR(10) NOT NULL DEFAULT 'TP4',
    note_bac NUMERIC(4,2) CHECK (note_bac BETWEEN 0.0 AND 20.0),
    id_formation INTEGER NOT NULL,
    CONSTRAINT fk_formation FOREIGN KEY (id_formation) 
        REFERENCES formation(id_formation) 
        ON DELETE RESTRICT 
        ON UPDATE CASCADE
);

-- 2. REQUÊTE DQL AVANCÉE : JOINTURE, AGRÉGATION & GROUP BY
SELECT 
    f.nom_formation,
    e.groupe_td,
    COUNT(e.num_etud) AS nombre_etudiants,
    ROUND(AVG(n.valeur), 2) AS moyenne_generale
FROM etudiant e
INNER JOIN formation f ON e.id_formation = f.id_formation
LEFT JOIN note n ON e.num_etud = n.num_etud
WHERE e.groupe_td = 'TD2'
GROUP BY f.nom_formation, e.groupe_td
HAVING AVG(n.valeur) >= 10.0
ORDER BY moyenne_generale DESC;
`

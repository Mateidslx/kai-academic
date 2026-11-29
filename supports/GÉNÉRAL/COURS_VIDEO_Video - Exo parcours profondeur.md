# 🎓 Cours Numérisé : Video - Exo parcours profondeur
**Matière :** BUT 1 Informatique • BUT 1 Informatique (Campus d'Anglet)
**Généré automatiquement par Kai Academic :** 27/11/2026 à 19:25

---

## 🎯 1. Résumé Pédagogique & Objectifs

Ce cours a été retranscrit et synthétisé automatiquement à partir de la ressource vidéo/audio officielle déposée sur Elearn.

## 📝 2. Transcription Découpée & Notions Clés

**[00:00]** L'objectif de cet exercice est de réaliser un parcours en profondeur en commençant à utiliser une méthode itérative avec des types abstraits.

**[00:09]** Par exemple, une liste ou un tableau de prédécesseurs pour reconstituer l'arbre de parcours, prède,

**[00:15]** une liste booléenne ou un tableau booléen pour signaler les sommets déjà visités, nous l'appellerons vue,

**[00:21]** et une pile pour les sommets qui vont être à traiter, donc on l'appellera pile.

**[00:25]** A chaque étape, on dépile un sommet de la pile pile

**[00:32]** Ce sommet est le sommet que l'on va traiter

**[00:35]** Traiter ce sommet signifie qu'on va regarder ses successeurs

**[00:38]** ceux qui n'ont pas déjà été visités

**[00:41]** et on va mettre à jour les tableaux PRED et VU pour ses successeurs

**[00:45]** et on empilera ensuite les successeurs dans la pile

**[00:48]** PRED a été initialisé par des valeurs nulles

**[00:55]** vu par des valeurs fausses, sauf pour le sommet 1, qui est le sommet de départ,

**[01:00]** pour lequel vu de 1 est égal à vrai, et on a empilé le sommet 1.

**[01:09]** Donc première étape, on dépile ce sommet et on le traite.

**[01:15]** On le traite, ça signifie qu'on regarde ses successeurs, 2, 3, 4.

**[01:19]** 2, 3, 4 ont donc été vus, et ils ont été vus à partir du sommet 1,

**[01:23]** On met à jour les vecteurs ou les tableaux vus et prèdes et on empile les sommets 2, 3, 4.

**[01:33]** Étape suivante, on dépile et on traite le sommet 4 en regardant ses successeurs 8 et 10.

**[01:44]** 8 et 10 ont donc vus Ils ont vus partir du sommet 4 donc on met jour le tableau pr et le tableau vu et on empile les sommets 8 et 10

**[01:57]** Troisième étape, on dépile.

**[02:00]** On traite le sommet 10 qui a deux successeurs 8 et 9 mais un seul qui n'a pas encore été vu, le sommet 9.

**[02:05]** Donc on met à jour près des vues pour le sommet 9 et on rentre 9 dans la pile

**[02:14]** Quatrième étape, on dépile et donc on traite le sommet 9

**[02:21]** Mais 9 n'a pas de successeur non vu

**[02:27]** Donc on dépile à nouveau et on passe au sommet 8 qui n'a pas non plus de successeur non vu

**[02:34]** Étape suivante, on dépile et on obtient le sommet 3 qui lui a un successeur non vu, le sommet 6

**[02:46]** On met à jour près des vues pour le sommet 6 et on en pile 6

**[02:54]** On dépile 6, 6 a un successeur 7, on met à jour près des vues pour le sommet 7 et on en pile 7

**[03:03]** on dépile le 7

**[03:07]** 7 a un successeur 5

**[03:09]** donc on met à jour près des vues pour le sommet 5

**[03:12]** et on en pile le 5

**[03:14]** on voit bien que tous les sommets ont été vus

**[03:20]** mais on peut continuer jusqu'à vider la pile

**[03:23]** c'est à dire qu'on va dépiler le sommet 5

**[03:26]** qui n'a pas de successeur non vu

**[03:28]** et le sommet 2 qui n'a pas non plus de successeur non vu

**[03:30]** et on a terminé notre méthode itérative

**[03:33]** Sous-titrage Société Radio-Canada

---

## 💡 3. Synthèse de Révision (Règle 80/20)

- **Recommandation d'apprentissage :** Relire les points d'ancrage ci-dessus et pratiquer les exercices associés.
- **Support originel :** Consultable en format multimédia direct.

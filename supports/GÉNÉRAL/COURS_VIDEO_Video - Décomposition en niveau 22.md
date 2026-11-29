# 🎓 Cours Numérisé : Video - Décomposition en niveau 22
**Matière :** BUT 1 Informatique • BUT 1 Informatique (Campus d'Anglet)
**Généré automatiquement par Kai Academic :** 27/11/2026 à 19:25

---

## 🎯 1. Résumé Pédagogique & Objectifs

Ce cours a été retranscrit et synthétisé automatiquement à partir de la ressource vidéo/audio officielle déposée sur Elearn.

## 📝 2. Transcription Découpée & Notions Clés

**[00:00]** Dans ce diaporama, nous allons étudier une méthode itérative pour décomposer en niveaux un graphe sans circuit.

**[00:08]** F est une file dans laquelle nous enfilons les sommets pour lesquels nous connaissons les niveaux.

**[00:13]** Ces sommets peuvent être traités, c'est-à-dire qu'on peut regarder leurs successeurs.

**[00:18]** NB-PRED est une liste ou un tableau contenant initialement le nombre de prédécesseurs,

**[00:24]** puis au fil des itérations, le nombre de prédécesseurs qu'il reste à voir pour chaque sommet.

**[00:29]** et NIV, c'est le tableau résultat avec les niveaux que l'on cherche.

**[00:38]** Les sommets qui n'ont pas de prédécesseurs sont des sommets de niveau 0,

**[00:42]** donc on connaît leurs niveaux, on peut les enfiler.

**[00:47]** A partir de là, un peu sur le modèle du parcours en largeur,

**[00:51]** à chaque étape, nous allons défiler un sommet de la file et regarder ses successeurs.

**[00:56]** A la diff du parcours en largeur classique nous n pas syst rentrer les successeurs dans la file nous n que les sommets pour lesquels nous avons vu tous les pr et donc pour lesquels nous connaissons le niveau

**[01:13]** Nous défilons le sommet 1 et nous le traitons, c'est-à-dire que nous regardons ses successeurs 2 et 7.

**[01:19]** Nous mettons un jour NB prêt pour ces deux sommets, donc il ne reste plus de prédécesseurs à voir pour 2

**[01:25]** et il reste deux prédécesseurs à voir pour 7.

**[01:27]** Comme il ne reste plus de prédécesseur à avoir pour 2, ça veut dire que nous connaissons son niveau.

**[01:33]** Le niveau de 2 est égal au niveau de son dernier prédécesseur, c'est-à-dire au niveau de 1 plus 1.

**[01:39]** Donc 2 est de niveau 0 plus 1, 1.

**[01:45]** Nous défilons 4 maintenant, 4 à 2 successeurs 3 et 5.

**[01:49]** Et nous mettons un jour NBPRED, donc il reste un prédécesseur à avoir pour 3 et il n'y a plus de prédécesseur à avoir pour 5.

**[01:55]** Donc nous connaissons son niveau. Le niveau de 5 est égal au niveau de son dernier prédécesseur, au niveau de 4 plus 1.

**[02:03]** Donc 5 est de niveau 1.

**[02:05]** Et nous rentrons 5 dans la file.

**[02:09]** Nous d maintenant le sommet 8 8 1 successeur 7 Nous mettons un jour NB pr pour 7 Il reste un pr avoir pour 7 avant de conna son niveau

**[02:25]** Étape suivante.

**[02:27]** Nous défilons 9.

**[02:28]** 9 n'a pas de prédécesseur, donc nous ne faisons rien.

**[02:32]** Nous défilons 2 qui a deux successeurs, 3 et 7.

**[02:36]** Nous mettons un jour NB prête.

**[02:38]** et nous constatons qu'il n'y a plus de prédécesseurs à voir pour 3 comme pour 7.

**[02:44]** Donc nous connaissons les niveaux de 3 et 7.

**[02:47]** Le niveau de 3 est égal au niveau de 2 plus 1, c'est-à-dire au niveau du dernier prédécesseur plus 1.

**[02:55]** Même chose pour 7, donc 3 et 7 sont de niveau 2 et nous les rentrons dans la file.

**[03:01]** On peut remarquer que les sommets sont enfilés par le croissant de leur niveau.

**[03:07]** Quand on étudie le niveau d'un sommet, le dernier prédécesseur de ce sommet est le dernier en filet,

**[03:15]** donc c celui parmi les pr du sommet en question qui a le plus haut niveau C une raison pour laquelle il est int d une file dans cette m it plut qu pile

**[03:31]** Continuons.

**[03:32]** Nous défilons 5, 5 à un successeur 6. Nous mettons un jour

**[03:36]** NBPRED, il reste un prédécesseur à avoir pour 6.

**[03:40]** Nous défilons maintenant 3, 3 à un successeur

**[03:44]** 6, nous mettons un jour NB pred, il n'y a plus de prédécesseur à avoir pour 6, donc

**[03:49]** nous pouvons mettre à jour le niveau de 6 qui est égal au niveau de son dernier prédécesseur,

**[03:55]** au niveau de 3 plus 1, donc 6 est de niveau de plus 1, 3.

**[04:00]** Et nous pouvons rentrer 6 dans la file.

**[04:05]** Étape suivante, nous défilons 7, 7 n'a pas de successeur, donc nous ne faisons rien.

**[04:12]** Nous défilons 6. 6 n'a pas de successeur, donc nous ne faisons rien.

**[04:17]** Et c'est terminé car la file est vide.

---

## 💡 3. Synthèse de Révision (Règle 80/20)

- **Recommandation d'apprentissage :** Relire les points d'ancrage ci-dessus et pratiquer les exercices associés.
- **Support originel :** Consultable en format multimédia direct.

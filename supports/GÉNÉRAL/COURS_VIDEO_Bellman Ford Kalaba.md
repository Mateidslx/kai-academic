# 🎓 Cours Numérisé : Bellman Ford Kalaba
**Matière :** BUT 1 Informatique • BUT 1 Informatique (Campus d'Anglet)
**Généré automatiquement par Kai Academic :** 27/11/2026 à 19:25

---

## 🎯 1. Résumé Pédagogique & Objectifs

Ce cours a été retranscrit et synthétisé automatiquement à partir de la ressource vidéo/audio officielle déposée sur Elearn.

## 📝 2. Transcription Découpée & Notions Clés

**[00:00]** L'algorithme de Bellman-Ford-Kalaba est un algorithme de recherche de chemin de point minimum.

**[00:05]** Contrairement à Dichtra, il peut fonctionner sur des graphes à valuation négative,

**[00:09]** et il peut aussi s'adapter à des recherches de chemin de point maximum.

**[00:13]** Son principe est simple, l'itération se fait sur la longueur des chemins, c'est-à-dire leur nombre d'arcs.

**[00:18]** L'idée cependant n'est pas d'étudier tous les chemins de longueur 1, 2 et ainsi de suite,

**[00:23]** mais de ne regarder que ceux susceptibles d'améliorer l'accès à un sommet.

**[00:26]** Pour présenter cet algorithme, nous utiliserons un tableau similaire à celui de Dichtra dans lequel les valeurs sont des poids minimum obtenus à une étape donnée, indiquée par le prédécesseur du sommet atteint.

**[00:38]** Étape 1, nous regardons les chemins de longueur 1. En partant de A, nous avons deux chemins, AB et AC. Nous modifions donc les poids d'accès AB et C dans la première ligne, comme nous l'aurions fait dans l'algorithme de Dichtra.

**[00:51]** Étape 2, les chemins de longueur 2. Nous les obtenons en regardant les successeurs des sommets précédents B et C.

**[00:57]** Nous complétons le tableau pour les nouveaux sommets atteints et le cas échéant, mais ce n'est pas le cas ici, nous modifions les poids d'accès aux sommets antérieurs s'ils ont été améliorés.

**[01:07]** Nous remarquons que dans les poids de la dernière ligne de l'étape 2, il y en a qui correspondent à des chemins de longueur 1, 4 et 7 et d'autres à des chemins de longueur 2, les deux valeurs 12.

**[01:17]** L'étape 2 correspond donc à des chemins minimum de longueur inférieure ou égale à 2.

**[01:24]** 3 chemin de longueur inf ou 3 Quel sommet choisir Inutile de regarder nouveau les successeurs de B et C puisque leur poids n pas chang entre l 1 et l 2

**[01:35]** Par contre, des chemins de longueur 2 nous ont donné accès au sommet D et E.

**[01:40]** Nous allons donc nous intéresser à leurs successeurs.

**[01:43]** À la fin de l'étape 3, seul l'accès au sommet F a changé.

**[01:47]** Donc pour l'étape 4, nous allons regarder uniquement les successeurs de F.

**[01:52]** F n'a pas de successeur, donc pas de changement entre l'étape 3 et l'étape 4, ce qui signifie qu'il n'y en aurait pas non plus de l'étape 4 à l'étape 5, et ainsi de suite.

**[02:05]** Donc l'algorithme est terminé, et nous avons dans la dernière ligne les distances minimales.

**[02:13]** L'algorithme s'est arrêté ici parce qu'il y avait invariance entre une étape K et une étape K plus 1.

**[02:18]** Quoi qu'il arrive, il doit s'arrêter à l'étape n-1.

**[02:24]** Pourquoi ?

**[02:25]** S'il y a n sommés dans un graphe, les plus longs chemins sans circuit sont des chemins de longueur n-1.

**[02:33]** Si par hasard il y a encore un changement entre l'étape n-1 et l'étape n,

**[02:39]** cela signifie qu'il y a un circuit absorbant, c'est-à-dire un circuit de points négatifs dans le graphe,

**[02:45]** qui rend le problème impossible.

**[02:46]** L'algorithme de Bellman-Ford-Kalaba permet de détecter ces circuits absorbants de points négatifs.

---

## 💡 3. Synthèse de Révision (Règle 80/20)

- **Recommandation d'apprentissage :** Relire les points d'ancrage ci-dessus et pratiquer les exercices associés.
- **Support originel :** Consultable en format multimédia direct.

# 🎓 Cours Numérisé : Bellman
**Matière :** BUT 1 Informatique • BUT 1 Informatique (Campus d'Anglet)
**Généré automatiquement par Kai Academic :** 27/11/2026 à 19:25

---

## 🎯 1. Résumé Pédagogique & Objectifs

Ce cours a été retranscrit et synthétisé automatiquement à partir de la ressource vidéo/audio officielle déposée sur Elearn.

## 📝 2. Transcription Découpée & Notions Clés

**[00:00]** Nous allons voir ici un exemple d'application de l'algorithme de Bellman.

**[00:05]** Il s'agit donc de relâcher tous les argents graphes n-1 fois.

**[00:10]** L'objectif est de trouver tous les chemins minimums du sommet 1 vers les autres sommets du graphe.

**[00:14]** Comme pour les algos précédents, le résultat d'un tel algorithme est un tableau diste des distances ou des poids minimums et une table prête des prédécesseurs.

**[00:23]** Ici, nous associons à chaque sommet un couple diste de S prête de S.

**[00:28]** L'initialisation est la même que pour les algorithmes précédents, nulle pour PRED et des valeurs infinies pour 10 à l'exception du sommet de départ auquel nous attribuons la valeur 0.

**[00:39]** Nous allons donc relâcher tous les arcs du graphe N-1 fois, peu importe l'ordre dans lequel on traite les arcs.

**[00:45]** Donc ici dans l'étape 1, nous allons relâcher successivement les arcs 1, 3, 5, 2, 4, 3, 3, 5, 1, 4, 4, 2 et 5, 4.

**[00:54]** 10 de 1 est égal à 0, donc 10 de 1 plus poids de 1 de 3 est égal à 10, qui est inférieur à plus l'infini, donc à 10 de 3.

**[01:02]** Nous pouvons donc modifier 10 de 3.

**[01:05]** Nous avons trouvé un meilleur chemin pour atteindre 3, l'arc 1 de 3, donc 10 de 3 est égal à 10, et le prédécesseur de 3 dans ce chemin est égal à 1.

**[01:16]** Nous mettons à jour le sommet dist-prède associé au sommet 3.

**[01:20]** Relâchement de l'arc 5, 2

**[01:24]** 10 de 5 est égal à plus infini

**[01:26]** donc 10 de 5 plus poids de 5 2 est plus infini donc nous ne changeons rien nous n pas trouv de meilleur acc au sommet 2 Rel de l 4 3 10 de 4 est plus l donc 10 de 4 plus poids de 4 3 est plus l

**[01:42]** 10 de 3 est égal à 10, nous n'améliorons pas par l'arc 4, 3 l'accès au sommet 3, on ne change rien.

**[01:49]** Relâchement de l'arc 3, 5, 10 de 3 plus poids de 3, 5 est égal à 10 plus 5, 15, c'est mieux que plus l'infini,

**[01:56]** donc on met à jour 10 de 5 et on met à jour prête de 5

**[02:00]** et le couple associé au sommet 5 qui devient 15 de 3.

**[02:05]** Relâchement de l'arc 1, 4

**[02:07]** 10 de 1 plus poids de 1, 4 est égal à 8, c'est mieux que plus l'infini

**[02:10]** donc on met à jour 10 de 4 et prête de 4.

**[02:14]** On met à jour également le couple 10 de 4 prête de 4 associé au sommet 4.

**[02:20]** Relâchement de l'arc 4, 2

**[02:22]** 10 de 4 plus poids de 4, 2 est égal à 8 plus 9, 17

**[02:25]** c'est mieux que plus l'infini, donc on met à jour 10 de 2 et prête de 2.

**[02:32]** On met également à jour le couple 10 de 2 prête de 2 associé au sommet 2.

**[02:37]** Relâchement de l'arc 5, 4, 10 de 5 plus poids de 5, 4 est égal à 15 plus 2, 17,

**[02:44]** c'est moins bien que 8, donc on ne change rien.

**[02:47]** Nous avons terminé l'étape 1 en relâchant une première fois tous les arcs.

**[02:51]** Étape 2, nous recommençons le relâchement de tous les arcs 1, 3, 5, 2, 4, 3, 3, 5, 1, 4, 4, 2 et 5, 4.

**[03:00]** Rel de l 1 3 rien ne change par rapport l 1 Rel de l 5 2 10 de 5 plus poids de 5 2 est 15 plus 1 16 c mieux que 10 de 2 qui est 17

**[03:13]** On met donc à jour le couple 10 de 2 près de 2 qui est associé au sommet 2. Relâchement de 4-3, 10 de 4 plus poids de 4-3 est égal à 8 plus 1, 9, c'est mieux que 10,

**[03:24]** donc on met à jour 10 de 3 près de 3 et le couple 10 de 3 près de 3 qui est associé au sommet 3.

**[03:31]** Relâchement de l'arc 3-5, 10 de 3 plus poids de 3-5 est égal à 9 plus 5-14, c'est mieux que 15

**[03:39]** Donc on met à jour le couple 10 de 5 près de 5 qui est associé au sommet 5

**[03:44]** Relâchement de l'arc 1-4, rien ne change par rapport à l'étape précédente, on continue

**[03:53]** Relâchement de l'arc 4-2, 10 de 4 plus poids de 4-2 est égal à 8 plus 9, c'est 17, ce n'est pas mieux que 16, donc on ne change rien

**[04:00]** Relâchement de l'arc 5-4

**[04:02]** 10 de 5 plus poids de 5-4 est égal à 14 plus de 16

**[04:06]** Ce n'est pas mieux que 8, donc on ne change rien

**[04:08]** Nous avons terminé la deuxième étape

**[04:11]** C'est-à-dire que nous avons relâché une deuxième fois tous les arcs du graphe

**[04:15]** Nous entamons la troisième étape

**[04:17]** Relâchement de l'arc 1-3

**[04:20]** On ne change rien

**[04:22]** Relâchement de l'arc 5-2

**[04:25]** 10 de 5 plus poids de 5-2 est égal à 14 plus 1, donc 15

**[04:28]** 15 c'est mieux que 16

**[04:30]** donc on met à jour 10 de 2 et prête de 2

**[04:33]** ainsi que le couple 10 de 2 prête de 2 associé au sommet 2

**[04:36]** Rel de l K3 10 de 4 plus poids de K3 est 8 plus 1 9 10 de 3 est 9 donc on ne change rien

**[04:47]** Relâchement de l'arc 3-5, on ne change rien

**[04:51]** Relâchement de l'arc 1-4, rien ne change

**[04:56]** Relâchement de l'arc 4-2, rien ne change

**[05:00]** Idem pour le relâchement de l'arc 5-4

**[05:04]** Nous avons relâché trois fois tous les arcs du graphe, il nous reste une dernière étape, la quatrième, pour nous assurer d'avoir trouvé les chemins minimums.

**[05:13]** On ne détaillera pas ces derniers relâchements, mais ils ne donneront lieu à aucune modification, ni de diste, ni de prête.

**[05:21]** Alors, pourquoi est-on sûr d'avoir obtenu les chemins minimums ?

**[05:25]** En fait, quel que soit l'ordre dans lequel les arcs sont relâchés, on est sûr qu'à la première étape, tous les premiers arcs des plus courts chemins ont été parcourus, et donc relâchés.

**[05:34]** De même, à la deuxième étape, tous les deuxièmes arcs des plus courts chemins ont été relâchés,

**[05:39]** et ainsi de suite, donc à la N-1ème étape, tous les N-1ème arcs,

**[05:44]** donc au pire, les derniers arcs des plus courts chemins, ont été relâchés.

**[05:49]** Dans l'exemple que nous venons de voir, il n'y a pas eu de changement à l'étape 4,

**[05:54]** ça veut dire aussi que tous les plus courts chemins sont au plus de longueur 3.

**[05:58]** Il n'y a pas de plus courts chemins de longueur 4.

**[06:00]** On peut bien sûr utiliser cet algorithme, comme pour Bellman-Ford-Calabar,

**[06:04]** pour détecter des circuits absorbants en allant jusqu'à l'étape N.

**[06:09]** Et donc s'il y a encore des changements de l'étape N-1 à l'étape N,

**[06:12]** cela signifie qu'il y a un circuit absorbant.

---

## 💡 3. Synthèse de Révision (Règle 80/20)

- **Recommandation d'apprentissage :** Relire les points d'ancrage ci-dessus et pratiquer les exercices associés.
- **Support originel :** Consultable en format multimédia direct.

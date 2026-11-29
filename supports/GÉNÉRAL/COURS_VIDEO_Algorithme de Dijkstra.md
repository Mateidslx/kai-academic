# 🎓 Cours Numérisé : Algorithme de Dijkstra
**Matière :** BUT 1 Informatique • BUT 1 Informatique (Campus d'Anglet)
**Généré automatiquement par Kai Academic :** 27/11/2026 à 19:25

---

## 🎯 1. Résumé Pédagogique & Objectifs

Ce cours a été retranscrit et synthétisé automatiquement à partir de la ressource vidéo/audio officielle déposée sur Elearn.

## 📝 2. Transcription Découpée & Notions Clés

**[00:01]** L'algorithme DISTRA permet de déterminer, en partant d'un sommet donné, tous les chemins de poids minimum vers les autres sommets d'un graphe.

**[00:10]** Il repose sur un parcours de graphe qui n'est ni en profondeur ni en largeur, un parcours à partir du meilleur.

**[00:17]** Nous allons expliquer ce que cela signifie et comment cela fonctionne.

**[00:21]** Prenons un exemple un peu particulier.

**[00:26]** Considérons un graphe dans lequel les arcs correspondent aux rues d'une ville,

**[00:31]** les sommets à des carrefours et l'évaluation à des durées de parcours de ces rues en vélo.

**[00:37]** Un message doit être transmis de vive voix et le plus rapidement possible en partant d'un sommet A,

**[00:44]** et donc vers les autres sommets du graphe.

**[00:46]** On confie cette mission à une entreprise qui dispose de coursiers à vélo,

**[00:51]** Au niveau de chaque sommet, chaque coursier étant affecté à un arc,

**[00:56]** donc par exemple le coursier que nous noterons C indice AB,

**[01:00]** sera amené à parcourir uniquement l'arc AB.

**[01:07]** Voici la situation.

**[01:08]** Au niveau de chaque sommet, nous avons autant de coursiers que d'arcs qui partent du sommet.

**[01:16]** Première étape, nous partons du sommet A, donc à l'instant T égale 0,

**[01:21]** Nous partons de A et donc nous envoyons un coursier sur l'arc AB et un coursier sur l'arc AE.

**[01:27]** Le coursier CAB arrivera au sommet B à l'instant t égale 10 et le coursier CAE arrivera au sommet E à l'instant t égale 5.

**[01:37]** Ce que nous pouvons conclure dans cette première étape, c'est que pour aller de A à E, il n'y a pas de meilleur chemin que AE.

**[01:44]** En effet, si je ne passe pas par AE, il faudra que je passe par AB, qui a déjà un poids de 10,

**[01:50]** ou encore que je passe par le coursier CAB, qui, à l'instant t égale 5, n'est arrivé nulle part.

**[01:58]** Évidemment, pour que ce raisonnement soit valide, il faut un graphe avec des valuations positives,

**[02:04]** ce qui est une condition nécessaire à l'application de Dichtra dans la recherche des plus courts chemins.

**[02:09]** Deuxième étape, à l'instant t égale 5, nous arrivons en E

**[02:14]** et comme il y a trois arcs qui partent de E,

**[02:18]** le message va être transmis à trois coursiers

**[02:20]** qui vont quitter le sommet E vers B, C et D.

**[02:25]** Donc à partir de l'instant t égale 5,

**[02:27]** nous allons avoir simultan quatre coursiers en course CAB qui atteindra le sommet B l T 10 CEB qui atteindra le sommet B l T 8

**[02:41]** CEC qui atteindra le sommet C à l'instant T égale 14 et CED qui atteindra le sommet D à l'instant T égale 7.

**[02:50]** Remarquons tout de suite qu'il n'est plus nécessaire de s'intéresser au coursier CAB

**[02:56]** puisqu'il arrivera sur le sommet B après le coursier qui se trouve sur l'arc B

**[03:01]** Autre remarque, le prochain sommet atteint est le sommet D

**[03:08]** Il sera atteint par le coursier CED à l'instant T égale 7

**[03:12]** Cette durée est donc minimum pour atteindre le sommet D

**[03:16]** Cela signifie que le chemin AED est un chemin minimum pour atteindre, en partant de A, le sommet D.

**[03:26]** Troisième étape, donc, à l'instant T égale 7, nous venons d'arriver en D,

**[03:31]** et donc nous avons un coursier qui va partir de D, puisqu'il y a un arc qui part de D, le coursier CDC.

**[03:38]** Donc simultanément nous aurons donc en course trois coursiers CEB, CEC et CDC.

**[03:51]** Remarquons pour commencer que le coursier CEC ne nous intéresse plus puisqu'il va atteindre le sommet C après le coursier CDC qui se trouve sur l'arc DC.

**[04:02]** Parmi les deux coursiers restants, le premier à atteindre un sommet est le coursier qui se trouve sur l'arc EB et qui à l'instant t égale 8 va atteindre le sommet B

**[04:14]** Nous avons donc un nouveau chemin minimum pour atteindre le sommet B par le coursier EB et donc par le chemin AEB

**[04:24]** Étape suivante, à l'instant t égale 8, nous partons de B, donc un coursier part de B

**[04:30]** Bien sûr, nous n'allons pas envoyer le coursier sur l'arc BE,

**[04:35]** puisque nous avons déjà trouvé un chemin minimum pour aller en E.

**[04:38]** Par contre, nous allons envoyer un coursier sur l'arc BC.

**[04:43]** Nous avons donc simultanément deux coursiers encore en course.

**[04:47]** Toujours le coursier sur l'arc DC qui atteindra le sommet C à l'instant T égale 13

**[04:53]** et le coursier sur l'arc BC qui atteindra le sommet C à l'instant T égale 9.

**[05:00]** Le coursier sur l DC ne nous int plus puisqu arrivera apr le coursier qui se trouve sur l BC Nous avons donc un chemin minimum pour atteindre C par le coursier qui vient du sommet B et donc un chemin minimum AEBC

**[05:18]** C'est terminé, nous avons trouvé un chemin minimum

**[05:21]** pour chacun des sommets du graphe

**[05:23]** pour atteindre les sommets E, B, C et D.

**[05:29]** Habituellement, nous présentons les étapes de l'algorithme de Dichtra

**[05:32]** dans un tableau.

**[05:33]** Nous allons faire le lien entre cette présentation tabulaire et les étapes que nous venons de voir.

**[05:39]** Finalement, dans la première étape, en faisant partir des coursiers du sommet A, nous étions juste en train de regarder les successeurs de A.

**[05:47]** Donc dans le tableau, nous partons de A, qui est le sommet de départ, donc d'une distance nulle, et nous regardons les successeurs de A.

**[05:55]** Nous marquons dans le tableau les distances pour atteindre ces successeurs, 10 pour le successeur B et 5 pour le successeur E.

**[06:05]** Nous rappelons en indice que ces distances ont été obtenues dans des chemins dans lesquels le prédécesseur de B et de E ici est égal à A.

**[06:16]** Comme 5 est inférieur à 10, nous en concluons que ce chemin de poids 5 est un chemin de poids minimum pour atteindre E

**[06:27]** Étape suivante donc, exploration à partir du meilleur

**[06:32]** Nous partons du sommet E pour lequel nous venons d'obtenir un chemin de poids minimum

**[06:36]** et nous regardons les successeurs de E

**[06:38]** Nous allons voir si à partir de ce sommet E, nous pouvons améliorer les chemins existants ou accéder à de nouveaux sommets

**[06:46]** Alors c'est le cas, nous améliorons le poids du chemin pour atteindre B qui devient 8 et nous accédons au sommet C et D.

**[06:58]** A l'issue de cette étape, nous obtenons un nouveau chemin de poids minimum.

**[07:02]** Et bien le chemin pour atteindre D, on ne pourra pas faire mieux qu'un chemin de poids 7.

**[07:08]** donc à l'étape suivante

**[07:12]** nous regardons les successeurs de D

**[07:15]** et là encore

**[07:17]** nous n'améliorons pas l'accès au sommet B

**[07:19]** mais nous améliorons l'accès au sommet C

**[07:22]** 8 étant inférieur à 13

**[07:24]** nous avons donc un chemin minimum de poids 8

**[07:27]** pour atteindre B

**[07:28]** dernière étape

**[07:30]** nous regardons les successeurs de B

**[07:32]** qui n'ont pas encore été vus

**[07:34]** et donc il y a un successeur C

**[07:36]** Bien s nous ne nous int pas au successeur E puisque nous avons d trouv un chemin minimum pour atteindre E Et le successeur l BC nous permet d C en am notre chemin notre acc C

**[07:52]** Et donc nous avons un nouveau chemin minimum pour atteindre C et nous avons terminé notre algorithme.

**[08:01]** Nous remarquons que pour améliorer le tableau, à chaque étape d'une ligne à l'autre,

**[08:05]** Nous cherchons à diminuer les distances, donc à diminuer les valeurs du tableau.

**[08:12]** Si la modification des éléments du tableau se fait quand on trouve un poids plus petit,

**[08:17]** il est naturel d'initialiser les premières valeurs par des valeurs infinies pour qu'elles soient modifiées dès qu'un sommet est atteint.

**[08:26]** Voici une écriture manuelle du tableau.

**[08:29]** Le fait d'encadrer les distances signifie que la valeur obtenue est minimale et ne peut plus changer.

**[08:35]** On est ici avec un algorithme qui, à chaque étape, va prendre une décision définitive, sur laquelle il ne reviendra pas. On parle d'algorithme glouton.

**[08:46]** Pour terminer, quelle est l'information qui se cache derrière ce tableau ?

**[08:50]** Deux informations. Les prédécesseurs qui me permettront de reconstituer les chemins et les distances minimums.

**[08:57]** Donc, un tableau de prédécesseurs et un tableau de distances.

**[09:01]** Vous avez ici l'arbre de parcours qui a été reconstitué à partir du tableau des prédécesseurs.

**[09:14]** J'espère que vous avez compris le fonctionnement de cet algorithme, pourquoi on parlait de parcours ou d'exploration à partir du meilleur.

**[09:21]** A chaque étape, on choisit un sommet pour voir ses successeurs, comme dans un parcours classique,

**[09:27]** mais ici le sommet choisi n'est ni le premier visité comme dans un parcours en largeur, ni le dernier comme dans un parcours en profondeur, mais le meilleur, c'est-à-dire le premier atteint ou celui qui a une distance minimale parmi les sommets restants à traiter.

**[09:45]** Remarque importante, on ne peut pas adopter cet algorithme à des recherches de chemin maximum

**[09:54]** et par ailleurs l'algorithme ne fonctionne que sur des graphes dans lesquels il n'y a que d'évaluations positives

**[10:01]** Une dernière remarque, nous parlerons de la complexité un peu plus tard

**[10:07]** mais pour l'instant nous pouvons retenir que c'est un algorithme glouton

**[10:11]** et donc à chaque étape, une décision est prise,

**[10:15]** ce qui fait que c'est un algorithme qui est quand même très efficace et assez rapide.

---

## 💡 3. Synthèse de Révision (Règle 80/20)

- **Recommandation d'apprentissage :** Relire les points d'ancrage ci-dessus et pratiquer les exercices associés.
- **Support originel :** Consultable en format multimédia direct.

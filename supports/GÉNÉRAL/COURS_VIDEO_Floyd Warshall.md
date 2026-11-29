# 🎓 Cours Numérisé : Floyd Warshall
**Matière :** BUT 1 Informatique • BUT 1 Informatique (Campus d'Anglet)
**Généré automatiquement par Kai Academic :** 27/11/2026 à 19:25

---

## 🎯 1. Résumé Pédagogique & Objectifs

Ce cours a été retranscrit et synthétisé automatiquement à partir de la ressource vidéo/audio officielle déposée sur Elearn.

## 📝 2. Transcription Découpée & Notions Clés

**[00:00]** Dans cette petite vidéo, nous allons voir l'algorithme de Floyd-Warshall qui a deux particularités.

**[00:05]** Tout d'abord, de calculer les plus courts chemins de tous les sommets vers tous les autres sommets du graphe

**[00:10]** et ensuite d'itérer non pas sur la longueur des chemins, mais sur les sommets par lesquels passent ces chemins.

**[00:18]** Comme nous cherchons les chemins minimums de tous les sommets vers les autres sommets,

**[00:22]** le résultat attendu n'est pas un vecteur dist et un vecteur pred, comme pour les autres algorithmes,

**[00:27]** mais une matrice des distances ou des poids et une matrice des prédécesseurs.

**[00:33]** Chaque ligne de ces matrices correspondra à un sommet de départ.

**[00:36]** Pour les obtenir, nous passerons par des calculs successifs de matrices MEK et PK que nous allons maintenant définir.

**[00:45]** Tout d'abord la matrice MEK qui va représenter la matrice des poids minimums des chemins passant par les sommets de 1 à K.

**[00:54]** Quelques conventions.

**[00:56]** On mettra des zéros dans la diagonale, estimant que le poids pour aller d'un sommet à lui-même est de zéro.

**[01:03]** Et nous mettrons des valeurs infinies si nous n'avons pas encore trouvé de chemin pour relier les sommets considérés.

**[01:11]** Par exemple, dans la matrice M2, M2 de 2,4 est égal à l'infini.

**[01:16]** Cela signifie qu'il n'y a pas d'arc direct ou de chemin passant par 1 ou 2 allant de 2 vers 4.

**[01:22]** M2 de 4,3 est égal à 1, cela signifie que le point minimum des chemins allant de 4 vers

**[01:29]** 3 et passant par le sommet 1 et ou 2 est de 1.

**[01:36]** Les matrices M K nous donnent les points minimums des chemins passant par les sommets 1 K La matrice MN nous donnera les poids minimums des chemins dans le gr Pour reconstituer les chemins de poids minimum

**[01:51]** nous avons besoin de connaître les prédécesseurs de chaque sommet dans ces chemins. Nous allons

**[01:55]** donc utiliser une autre suite de matrices contenant ces prédécesseurs. Alors par convention,

**[02:02]** dans la diagonale où il n'y a pas de chemin à trouver ou quand il n'y a pas de chemin,

**[02:06]** nous mettrons une valeur nulle.

**[02:10]** Nous n'avons pas de prédécesseur.

**[02:12]** Ici, P de 2, 3, P2 de 2, 3 est égal à 2.

**[02:16]** Le prédécesseur de 3 dans le chemin minimum allant de 2 vers 3 est 2.

**[02:22]** Le chemin minimum est donc l'arc de 3 qui a donc un poids de moins 3.

**[02:26]** On a aussi P2 de 4, 3 égale 2 et P2 de 4, 2 égale 4.

**[02:32]** Cela signifie que dans le chemin de poids minimum allant de 4 vers 3, le prédécesseur de 3 est 2 et le prédécesseur de 2 est 4.

**[02:43]** Le chemin minimum est donc 4, 2, 3.

**[02:48]** Nous allons donc initialiser notre processus itératif par la matrice M0 contenant le poids des arcs et la matrice P0 contenant les origines des arcs.

**[02:59]** Première étape, nous nous intéressons au chemin passant par 1

**[03:03]** La colonne 1 va nous donner les chemins allant vers 1

**[03:08]** Ici ce sont des arcs car nous venons d'initier l'algorithme

**[03:11]** Et la ligne 1 va nous donner les chemins, ici des arcs, venant de 1

**[03:16]** 3 arcs mènent à 1, 2 arcs partent de 1, nous allons donc avoir 6 chemins passant par 1

**[03:22]** Le chemin 2 1 2 ne nous int pas car c un circuit qui va de 2 vers 2 2 1 4 est un chemin de poids 1 4 moins 3 c mieux que l

**[03:36]** 3, 1, 2 est un chemin de poids 7 qui n'est pas mieux que 1.

**[03:40]** 3, 1, 4 un chemin de poids 3 qui est mieux que 5.

**[03:43]** 4, 1, 2 un chemin de poids 4 plus 1, 5 qui est mieux que l'infini.

**[03:47]** Et 4, 1, 4 ne nous intéresse pas car c'est un circuit.

**[03:50]** Nous allons donc pouvoir modifier les matrices M1 et P1 en conséquence.

**[03:56]** Les trois points 1, 3 et 5 ont été mis à jour dans la matrice M1.

**[04:01]** Pour les prédécesseurs, comme il s'agissait de la première étape, nous pouvons remarquer que les chemins partant de 1 sont des arcs 1, 4 et 1, 2.

**[04:10]** Donc 1 est le prédécesseur de 4 et 2 dans les chemins que nous avons obtenus 2, 1, 4, 3, 1, 2, 4, 1, 2.

**[04:18]** Donc nous remplaçons les anciens prédécesseurs par 1 dans P1.

**[04:25]** Nous nous intéressons maintenant aux chemins qui passent par 2 à partir de la matrice M1.

**[04:31]** Comme celle-ci prend en compte les chemins passant par 1, à l'arrivée la matrice M2 nous donnera les poids minimums de chemins correspondant soit à des arcs directs, soit des chemins passant par 1, soit par 2, soit par 1 et 2.

**[04:46]** Nous remarquons que quatre chemins ici peuvent être améliorés.

**[04:51]** A l'intersection de la première ligne et de la troisième colonne, nous obtenons un chemin de poids 1 plus 2 égale 3.

**[05:01]** A l'intersection de la troisième ligne et première colonne, nous obtenons un chemin de poids 5.

**[05:07]** l de la troisi ligne et quatri colonne un chemin de poids 2 et l de la quatri ligne et troisi colonne un chemin de poids 7 Qu est des pr

**[05:21]** C'est un peu plus délicat.

**[05:24]** Pour un chemin allant vers un sommet S,

**[05:27]** le prédécesseur va dépendre du chemin allant de 2 vers S.

**[05:32]** Ici, dans les trois premiers cas, qui sont des chemins allant en 1 ou en 3,

**[05:37]** les chemins passant par 2 allant de 2 vers 3 ou de 2 vers 1 sont des arcs de 3 de 1.

**[05:45]** Le prédécesseur est donc 2.

**[05:47]** Dans le quatrième cas, pour le chemin allant de 3 vers 4,

**[05:51]** le chemin allant de 2 vers 4 n'est pas un arc mais un chemin de 1, 4.

**[05:58]** Le prédécesseur de 4 est donc 1.

**[06:00]** Finalement, à l'étape 2, nous récupérerons les prédécesseurs des sommets dans la ligne 2 de la matrice P1

**[06:10]** De façon générale, à l'étape K, si nous avons trouvé un nouveau chemin allant de I vers J, celui-ci passe par K

**[06:17]** Le prédécesseur de J dans ce nouveau chemin allant de I vers J sera donc le prédécesseur de J

**[06:23]** dans le meilleur chemin allant de K vers J obtenu dans les étapes précédentes

**[06:28]** le prédécesseur se trouvant dans pk-1.

**[06:35]** Étape 3, nous prenons la troisième colonne

**[06:37]** et la troisième ligne dans la matrice M2

**[06:40]** pour étudier les chemins passant par le sommet 3.

**[06:46]** Donc ici, pas d'amélioration,

**[06:48]** la matrice M2 est égale à M3 et P2 égale à P3.

**[06:54]** Idem pour l'étape 4, pas de changement.

**[06:58]** Merci.

---

## 💡 3. Synthèse de Révision (Règle 80/20)

- **Recommandation d'apprentissage :** Relire les points d'ancrage ci-dessus et pratiquer les exercices associés.
- **Support originel :** Consultable en format multimédia direct.

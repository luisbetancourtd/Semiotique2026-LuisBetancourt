# TD 3 – Interfaces gestuelles et visuels dynamiques

**Luis Eduardo Betancourt Diaz**
Sémiotique du numérique, Master 1 NET, Université Paris 8

## Phase 1 – Le geste comme signe

J'ai testé les gestes de deux applications que j'ai sur mon téléphone : WhatsApp et Google Maps. Dans la première, les gestes agissent sur des messages. Dans la seconde, ils agissent sur un espace.

| Application | Geste | Localisation | Action déclenchée | Motivé ou conventionnel ? |
|---|---|---|---|---|
| WhatsApp | Tap | Photo dans une conversation | La photo s'ouvre. On peut y répondre ou réagir avec un emoji. | **Mixte.** Toucher un objet pour le désigner est un geste courant. Mais une photo en papier ne s'ouvre pas quand on la touche. |
| WhatsApp | Swipe | Message envoyé | On voit si le message a été reçu et, si l'option est activée, s'il a été lu. | **Conventionnel.** Pousser un objet sur le côté ne donne pas d'information sur lui. |
| WhatsApp | Pinch | Photo ouverte | Zoom | **Motivé.** Les doigts s'écartent et l'image grandit avec eux, comme une matière élastique. |
| WhatsApp | Double tap | Photo ouverte | Zoom | **Conventionnel.** Taper deux fois sur un objet ne le rapproche pas. |
| WhatsApp | Long press, puis glisser vers la gauche | Bouton du micro | L'enregistrement s'annule. | **Mixte.** Appuyer pour parler rappelle le talkie-walkie. Glisser pour annuler ressemble au geste d'écarter quelque chose, mais la direction est une convention. |
| Google Maps | Tap | Restaurant ou autre lieu | Une fiche s'ouvre : note sur 5, itinéraire, appel, photos, horaires, avis, etc. | **Mixte.** On montre un lieu du doigt, comme sur une carte en papier. L'ouverture de la fiche s'apprend. |
| Google Maps | Drag | Carte | La carte se déplace et d'autres lieux apparaissent. | **Motivé.** On fait glisser une carte en papier de la même façon sur une table. |
| Google Maps | Pinch | Carte | Zoom arrière quand on rapproche les doigts | **Motivé.** L'espace entre les doigts diminue, et la carte aussi. |
| Google Maps | Double tap | Carte | Zoom avant | **Conventionnel.** Il n'y a pas de rapport entre le nombre de taps et la distance. |
| Google Maps | Long press | Point vide de la carte | Des informations sur ce point s'affichent, s'il y en a. | **Conventionnel.** La durée de l'appui ne ressemble pas à une demande d'information. |
| Google Maps | Rotation à deux doigts | Carte | La carte tourne. | **Motivé.** La main fait le même mouvement que pour tourner une feuille. |

### Ce que j'en retiens

Les gestes les plus naturels pour moi sont le déplacement de la carte et le zoom arrière. Les deux sont motivés : le mouvement de la main et celui de l'image se ressemblent. Google Maps a plus de gestes de ce type que WhatsApp, sans doute parce que la carte existait déjà comme objet en papier. Un message n'a pas de poids ni de bord que l'on peut attraper, donc l'application doit inventer davantage.

Aucun geste ne m'a paru étrange, même parmi les conventionnels. Le double tap en est un bon exemple. Il produit un zoom dans les deux applications, et je l'utilise sans y penser alors que rien ne le justifie physiquement. Je le trouve naturel parce que je l'ai répété. Le cours parle de réflexes infra-ordinaires pour ces gestes que l'on ne remarque plus.

La motivation a aussi des limites. Une carte en papier ne s'agrandit pas quand on écarte les doigts. Le pinch imite une surface élastique qui n'existe pas dans l'objet d'origine, et il faut l'avoir vu ou essayé une fois pour le connaître.

Avec les catégories de Cadoz, le tap sur un restaurant est proche du geste déictique : il sert à montrer. Mais l'application attend un contact précis, à un endroit précis. C'est ce que Candel appelle un geste formel, c'est-à-dire un mouvement que la machine peut reconnaître.

## Phase 2 – L'animation de scroll comme énonciation

J'ai réalisé cette phase seul.

J'ai choisi deux sites qui utilisent le scroll de façon très différente : [kubrick.life](https://kubrick.life/), sur la vie et les films de Stanley Kubrick, et [l'article de The Pudding](https://pudding.cool/2017/05/song-repetition/) sur la répétition dans les paroles de chansons pop.

Les captures datent du 18 décembre 2026 (navigateur Edge sur ordinateur, fenêtre de 1366 × 768 pixels, sauf les captures 5 et 6 de kubrick.life, prises sur un écran plus grand).

### Progression visuelle

**kubrick.life**

| 1. Titre | 2. Premier scroll | 3. Suite du zoom | 4. Chronologie |
|---|---|---|---|
| ![Titre Kubrick en rouge](captures/kubrick_1_titre.jpg) | ![Une photo apparaît dans les lettres](captures/kubrick_2_lettres.jpg) | ![Les lettres s'agrandissent](captures/kubrick_3_zoom.jpg) | ![La chronologie commence en 1928](captures/kubrick_4_chronologie.jpg) |

| 5. *Paths of Glory* | 6. *Lolita* |
|---|---|
| ![Le titre Paths of Glory dépasse de l'écran](captures/kubrick_5_paths_of_glory.jpg) | ![Section Lolita sur fond rose](captures/kubrick_6_lolita.jpg) |

**The Pudding**

| 1. Titre | 2. Paroles compressées | 3. Début du graphique | 4. Courbe complète |
|---|---|---|---|
| ![Titre de l'article](captures/pudding_1_titre.jpg) | ![Les répétitions disparaissent du texte](captures/pudding_2_paroles.jpg) | ![Un seul point sur le graphique](captures/pudding_3_graphique_debut.jpg) | ![La courbe de 1960 aux années 2010](captures/pudding_4_graphique_fin.jpg) |

### A – Description plastique de l'animation

| Site | Type d'animation | Description du mouvement | Couches impliquées |
|---|---|---|---|
| kubrick.life | Zoom avant, fondu, éléments fixes, changement de couleur | Le titre rouge remplit l'écran. Au premier scroll, une photo de Kubrick apparaît à l'intérieur des lettres. Les lettres grandissent jusqu'à sortir du cadre, et la photo devient entière. Le titre *Paths of Glory* s'agrandit aussi avec le scroll, jusqu'à dépasser les bords de l'écran. Ensuite, les textes et les images arrivent et disparaissent en fondu. Le fond passe du noir au blanc cassé, puis change selon les films : rose, bleu, orange, rouge. | Lettres, photo, textes, fond. Le menu et le titre du film, écrit à la verticale, restent fixes. |
| The Pudding | Élément fixe (sticky), apparition progressive, transformation | À droite, les paroles restent en place pendant que les commentaires défilent à gauche. À chaque étape, des mots répétés s'effacent et des points bleus les remplacent. Plus bas, un graphique commence avec un seul point, puis la courbe se dessine. | Colonne de texte mobile, visualisation fixe |

### B – La métaphore spatiale mobilisée

| Site | Qui bouge ? | Direction spatiale | Mouvement de caméra évoqué | Autres langages |
|---|---|---|---|---|
| kubrick.life | L'utilisateur, au début. Ensuite, le contenu. | Vers la profondeur, puis vers le bas et vers le présent : 1928, 1948, 1951, etc. | Zoom avant ou travelling avant à travers les lettres | Générique de film, livre de photographies |
| The Pudding | Le contenu | Vers le bas pour le texte. Dans le graphique, vers la droite, donc vers le présent. | Plan fixe | Diaporama, cours au tableau |

Sur kubrick.life, les lettres fonctionnent comme une fenêtre. On les lit d'abord, puis on regarde à travers elles. Le doigt fait un geste vertical, mais l'effet est un mouvement vers l'avant. La relation entre les deux est une convention, et on l'accepte en quelques secondes.

La taille des lettres a aussi un sens. Au début, le nom de Kubrick occupe tout l'écran, avant même une image ou une explication. Pour moi, c'est une forme d'hommage : le site présente le réalisateur comme un monument. Dans la partie sur *Paths of Glory*, le titre grandit avec le scroll et le mot « Glory » finit par remplir l'écran. La forme suit ici le sens du mot.

### La couleur : l'exemple de *Lolita*

La partie sur *Lolita* a un fond rose. J'ai d'abord pensé que cette couleur correspondait au côté féminin du personnage. Le lien paraît évident, mais il est culturel : rien dans le rose n'est féminin par nature. C'est une connotation, au sens de Barthes.

Le choix est aussi un peu gênant. Le film raconte l'obsession d'un homme adulte pour une adolescente. Avec l'affiche, les lunettes en forme de cœur et la sucette, le rose donne une image légère et séduisante de cette histoire. La couleur reprend donc le regard porté sur Lolita, plus que ce qu'elle vit.

### C – Effet sur l'organisation de l'information

| Site | Lecture guidée ou libre ? | Animation pertinente pour le contenu ? | Ce que l'animation révèle / cache |
|---|---|---|---|
| kubrick.life | Guidée par l'ordre des dates et des films. Le menu permet d'aller directement à un film. | En partie. Le zoom rappelle le cinéma et convient au sujet, mais les informations resteraient les mêmes sans lui. | Révèle le visage derrière le nom. Cache la longueur du site, qui est énorme. |
| The Pudding | Très guidée pour les paroles et la courbe. Plus libre à la fin, où l'on choisit un artiste. | Oui. Le mouvement montre comment l'algorithme supprime les répétitions. | Révèle le calcul étape par étape. Cache le résultat jusqu'à la fin de l'explication. |

Le menu de kubrick.life a un comportement curieux. Quand on choisit un film, on arrive d'abord sur un écran vide, et le titre n'apparaît qu'ensuite. C'est peut-être une solution technique pour que l'animation démarre correctement. À l'usage, cet écran ressemble au noir entre deux scènes : même avec un raccourci, le site garde son propre rythme.

Chez The Pudding, l'animation est nécessaire. Sans elle, je n'aurais pas compris de la même façon comment on mesure la répétition : on voit les mots répétés disparaître du refrain, et ce qui reste donne la taille réelle du texte. Le graphique par année fait la même chose avec le temps. La courbe avance et monte, donc les chansons à succès deviennent plus répétitives. Cela m'a fait penser aux films d'aujourd'hui, où j'ai aussi une impression de répétition, mais je n'ai pas de données pour le vérifier.

### D – Verbes d'interaction

| Site | Verbe 1 | Verbe 2 | Verbe 3 | Élément d'interface associé |
|---|---|---|---|---|
| kubrick.life | Plonger | Parcourir | Choisir | Scroll (plonger et parcourir), menu (choisir) |
| The Pudding | Dérouler | Comparer | Sélectionner | Scroll (dérouler), graphiques (comparer), liste d'artistes et bouton « Random » (sélectionner) |

## Conclusion

Les deux sites utilisent le même geste, mais il n'a pas le même sens. Sur kubrick.life, le scroll fait entrer dans un univers. L'animation parle du cinéma avec des moyens proches du cinéma, et elle agit surtout au niveau de la connotation. Chez The Pudding, le scroll fait avancer une démonstration : sans le mouvement, il faudrait expliquer la compression avec plusieurs schémas.

Dans les deux cas, l'utilisateur contrôle la vitesse, pas l'ordre. Il peut s'arrêter ou revenir en arrière, mais le concepteur a déjà décidé ce qui apparaît et à quel moment.
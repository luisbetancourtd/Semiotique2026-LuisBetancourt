# TD 1 – Analyse computationnelle des couvertures de Wired

**Luis Eduardo Betancourt Diaz**
Sémiotique du numérique, Master 1 NET, Université Paris 8

## 1. Question et méthode

Je suis parti d'une question simple : est-ce que la couleur suffit à reconnaître *Wired* ? Le corpus contient les 363 couvertures du dossier `wired_cover`. Je les ai chargées dans deux outils de [Drag & Hue](https://ereyes.github.io/drag_and_hue/).

Plot place chaque couverture sur un graphique, avec la teinte en horizontal et la saturation ou la luminosité en vertical. Listmaker donne les valeurs de la couleur dominante de chaque image dans un tableau. Les pourcentages de ce dossier viennent de ce tableau ([colorlist.csv](colorlist.csv)).

## 2. Ce que montrent les graphiques

### Teinte et saturation

![Couvertures de Wired selon la teinte et la saturation](plot_saturation.png)

La plupart des couvertures sont dans la moitié basse du graphique : 78 % ont une saturation de 50 ou moins. La médiane est de 24, donc assez faible.

### Teinte et luminosité

![Couvertures de Wired selon la teinte et la luminosité](plot_brightness.png)

| Zone de teinte | Part du corpus | Luminosité médiane | Observation |
|---|---|---|---|
| 0–60 (rouge, orange, jaune) | 51 % | 60 | Le plus grand groupe, plutôt clair |
| 61–179 (verts) | 10 % | 52 | Zone presque vide |
| 180–240 (cyan, bleu) | 20 % | 29 | Deuxième groupe, plutôt sombre |
| 241–299 (violets) | 4 % | 25 | Très peu de couvertures |
| 300–360 (magenta, rose, rouge) | 15 % | 53,5 | Couvertures dispersées, claires et sombres |

Sur l'axe horizontal, 0 et 360 sont le même rouge. Les deux extrémités du graphique se touchent donc, et le groupe des tons chauds va en réalité de 340 à 60. Il réunit 57 % des couvertures.

## 3. Interprétation

En regardant les graphiques, j'ai d'abord pensé à une stratégie de marketing : des couleurs vives pour que les lecteurs se souviennent du magazine. Les chiffres m'ont fait changer d'avis. Seulement 14 % des couvertures ont une couleur dominante vive, c'est-à-dire avec une saturation de plus de 50 et une luminosité entre 35 et 65.

Mon hypothèse est que la couleur vive attire l'œil parce qu'elle est rare. Chez Saussure, un signe prend sa valeur dans sa différence avec les autres signes du système. Une couverture jaune se remarque donc mieux à côté de couvertures grises ou beiges. Le graphique ne permet pas de vérifier si les lecteurs s'en souviennent vraiment.

J'ai choisi trois couvertures pour regarder cela de plus près.

| Couverture 155 | Couverture 261 | Couverture 285 |
|---|---|---|
| <img src="couvertures/image155.jpg" width="180" alt="Couverture 155"> | <img src="couvertures/image261.jpg" width="180" alt="Couverture 261"> | <img src="couvertures/image285.jpg" width="180" alt="Couverture 285"> |
| Teinte 29, saturation 35, luminosité 61 | Teinte 58, saturation 95, luminosité 44 | Teinte 60, saturation 1, luminosité 17 |

**Couverture 155.** Le visage d'Al Gore remplit presque toute la page. L'outil a retenu un beige orangé, proche de la couleur de la peau. Beaucoup de couvertures du corpus sont des portraits, ce qui explique sans doute une partie du groupe 0–60 : ces tons chauds viennent des visages autant que d'un choix graphique. Al Gore regarde le lecteur en face, et le titre « Climate crisis! » est placé sur son front. La crise climatique a ici un visage, celui d'un homme politique qui nous parle directement.

**Couverture 261.** Presque toute la surface est jaune. Au centre, il y a deux petites bulles de conversation, et le titre « Sex in the Digital Age » est écrit en petit plus bas. Le sujet est le sexe, mais on ne voit aucun corps. Les bulles dénotent un échange de messages. Pour moi, elles connotent aussi une certaine solitude, à cause de leur taille et du vide autour d'elles.

**Couverture 285.** La photo est grise et sombre, et « The News » apparaît en lettres gothiques jaunes. On a vu en cours que le gothique du logo du *Monde* renvoie à l'ancienneté et à l'autorité de la presse. Ici, les mots « in crisis » arrivent juste en dessous. La typographie parle d'une presse solide, le texte dit le contraire.

## 4. Limites de l'outil

| Couverture 306 | Couverture 276 |
|---|---|
| <img src="couvertures/image306.jpg" width="180" alt="Couverture 306"> | <img src="couvertures/image276.jpg" width="180" alt="Couverture 276"> |
| Fond vert, teinte calculée : 14 (orangé) | Fond rouge, teinte calculée : 198 (bleu) |

L'outil se trompe parfois sur la couleur dominante. La couverture 306 a un fond vert, mais elle est placée dans les orangés. Pour la 276, le fond est rouge et l'outil donne un bleu, proche de celui des lettres. Un lecteur ne ferait pas cette erreur.

Les couleurs presque neutres posent un autre problème. Un quart des couvertures a une saturation de 10 ou moins, et leur teinte ne veut pas dire grand-chose. La couverture 285 est grise pour l'œil, mais l'outil la classe à 60, dans les jaunes.

Il faut aussi faire attention au mot « Brightness » : dans le code de la page, la valeur calculée est la luminosité du modèle HSL, pas celle du modèle HSB vu en cours.

## 5. Conclusion

La couleur seule ne suffit pas à reconnaître *Wired*. Les tons chauds et peu saturés dominent, et une partie vient simplement de la peau des personnes photographiées. Le graphique m'a permis de voir cette régularité sur 363 images, ce que je n'aurais pas pu faire à l'œil nu. Mais il ne dit rien du gothique de la couverture 285, ni du vide de la 261. Pour ces deux couvertures, le sens passe par la typographie et la composition, que l'outil ne mesure pas.

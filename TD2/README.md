# TD 2 – CV datafié : « Circuit trilingue »

**Luis Eduardo Betancourt Diaz**
Sémiotique du numérique, Master 1 NET, Université Paris 8

![CV datafié dessiné à la main](cv_datafie.jpg)

Une version interactive, réalisée en HTML, CSS et JavaScript, accompagne le dessin : [voir le circuit interactif](https://luisbetancourtd.github.io/Semiotique2026-LuisBetancourt/TD2/) ([code source](index.html)).

## 1. L'idée

J'ai choisi l'angle « ce que j'ai fait » et j'ai représenté mon parcours comme un circuit électronique. Les langues sont le courant. Elles passent dans presque tous mes emplois et mes études, au Honduras puis en France.

Le circuit se lit de gauche à droite, de 2018 à 2026. Il est divisé en deux zones, une par pays, et un connecteur les relie en 2022, l'année de mon arrivée en France. Le fil du français commence juste après.

## 2. Les données

J'ai retenu 11 éléments : quatre emplois, trois formations et quatre compétences. Les compétences n'apparaissent que dans la version interactive. Pour les emplois et les formations, j'ai noté cinq variables.

| Élément | Type | Dates | Langues | Autonomie | Plaisir |
|---|---|---|---|---|---|
| Hotel Marriott | Emploi | 2018 – 2020 | ES, EN | 4 | 4 |
| Xfinity Mobile | Emploi | 2020 – 2022 | ES, EN | 4 | 3 |
| DU FLE | Formation | 09/2022 – 04/2023 | FR | 2 | 4 |
| Licence LEA | Formation | 09/2023 – 05/2026 | ES, EN, FR | 4 | 3 |
| NST-PGL | Emploi | 04/2024 – 10/2024 | ES, EN, FR | 5 | 5 |
| Hôtel Botaniste | Emploi | 07/2026 – en cours | ES, EN, FR | 5 | 4 |
| Master NET | Formation | 09/2026 – en cours | FR | 3 | 4 |

L'autonomie et le plaisir sont des notes de 1 à 5 que je me suis données. Elles sont donc subjectives. Pour le Marriott et Xfinity, je ne me souviens plus des mois exacts : les bords en pointillé indiquent cette incertitude.

Les compétences sont la relation client, la gestion des imprévus, les outils (Opera, Mews, Office) et les premiers secours (PSC-1).

## 3. La légende et le choix des signes

| Donnée | Type de donnée | Signe |
|---|---|---|
| Nature de l'élément | Nominale | Forme : puce (emploi), condensateur (formation), transistor (compétence, notée T1 à T4) |
| Dates et durée | Quantitative | Position et longueur sur l'axe du temps |
| Langues | Nominale | Couleur du fil : rose (ES), vert (EN), bleu (FR), noir (DE) |
| Autonomie | Ordinale | Nombre de pattes |
| Plaisir | Ordinale | Nombre de rayons de la LED |

J'ai suivi le principe de Bertin : la variable visuelle dépend du type de donnée. Les langues n'ont pas d'ordre entre elles, donc j'ai utilisé des teintes différentes. La durée est une quantité, et la longueur permet de la comparer d'un seul regard. Pour l'autonomie et le plaisir, j'ai préféré des éléments que l'on peut compter.

Les formes viennent des schémas électroniques. Pour Peirce, ce seraient surtout des symboles, car il faut connaître la convention pour les lire. J'ai gardé un lien avec leur fonction : un condensateur stocke de l'énergie, comme une formation stocke des connaissances, et un transistor peut amplifier un signal, comme une compétence renforce un travail. Une personne qui ne connaît pas l'électronique ne verra pas ce lien. La légende est donc nécessaire.

## 4. Ce que le circuit montre

Sur un CV classique, les langues sont une petite liste dans un coin. Ici, elles traversent toute la page. On voit aussi que la licence et NST-PGL se superposent en 2024, ce qui est difficile à remarquer dans un CV avec deux rubriques séparées.

Le fil de l'allemand n'est relié à rien. J'ai un niveau B1, mais je ne l'ai utilisé dans aucun de ces emplois. Un CV écrit « Allemand (B1) » et s'arrête là.

La durée prend beaucoup de place dans ce système. NST-PGL n'a duré que sept mois et paraît petit à côté du Marriott, alors que c'est l'expérience qui a la meilleure note de plaisir. La longueur attire l'œil avant les rayons de la LED, et un lecteur pressé peut passer à côté.

## 5. Du papier à l'écran

Le dessin à la main n'est pas exact. Je l'ai fait avec peu de matériel et en peu de temps. Dans la légende, j'ai inversé les couleurs de l'espagnol et de l'anglais : il faut suivre les étiquettes ES et EN placées au début des fils. Les années ne sont pas toutes à la même distance, et NST-PGL se trouve trop à droite. J'ai aussi dessiné trois rayons sur presque toutes les LED, j'ai oublié une patte pour l'Hôtel Botaniste, les pointillés du Marriott et le fil de l'espagnol pour la licence. Le tableau de la partie 2 donne les bonnes valeurs.

La version interactive part de ces valeurs, et le code calcule la position de chaque élément. On peut choisir une langue pour voir seulement les emplois et les formations où elle passe. Sur le papier, il faut suivre le fil avec le doigt ou avec les yeux, donc on voit tout le parcours en même temps.

Les deux versions utilisent la même forme, au sens de Hjelmslev, dans deux substances différentes. Sur la feuille, les ratures et les traits irréguliers montrent que quelqu'un a dessiné ce CV. À l'écran, les données sont justes, mais cette trace disparaît.

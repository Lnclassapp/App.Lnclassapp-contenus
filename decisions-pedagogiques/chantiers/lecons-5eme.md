# lecons-5eme

> Choix pédagogiques et leçons tirées de la rédaction, repris du journal du chantier `lecons-5eme` de l'application ([dossier d'origine](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/lecons-5eme)).
> Ouvert le — · statut à la clôture : —.

## Périmètre

Leçons 1 à 5 de la progression DPFC 2026-2027 de 5ème, en Mathématiques, Français, Physique-Chimie, SVT, Histoire-Géographie et EDHC : 30 leçons, rangées dans `docs/contenus/lecons-traitees/5eme/<matière>/`. L'anglais n'en fait pas partie.

| Lot | Matières | Contrôle du fond |
|---|---|---|
| A | Mathématiques, Physique-Chimie | sympy sur chaque calcul |
| B | Français, SVT | extrait de la fiche pour chaque bonne réponse |
| C | Histoire-Géographie, EDHC | extrait de la fiche pour chaque bonne réponse |

Chaque leçon : un rédacteur, puis un relecteur indépendant qui refait chaque calcul et chaque analyse. Le script hors dépôt passe `valider.rb` sur le fichier et sur chaque sujet mis à la place des 4 problèmes, puis les règles que `valider.rb` ne vérifie pas (2e exercice, « Je m'entraîne », sujets, doublons, `$` hors calcul).

## Décisions prises en cours de route

| Date | Décision | Pourquoi | Promue en ADR ? |
|---|---|---|---|
| 2026-11-14 | Entrées `5eme/<matière>` du jeu standard ajoutées en fin de liste `lecons`, avec la leçon 1 | `StandardTestSet` refuse un couple qui a du v3 sans entrée ; en fin de liste, les leçons du test d'activité réduite ne bougent pas | Non |
| 2026-11-14 | Une pile retournée n'est jamais une solution, seulement une panne (PC 3) ; opposition limitée à 2 piles ou à une seule pile à l'envers sur 3-4 | En circuit fermé, la pile retournée est forcée à l'envers ; la fiche ne pose la règle que pour 2 piles | Non |
| 2026-11-14 | Les règles que le rédacteur oubliait sont passées dans le script de contrôle : décimal d'un `fill_blank` accepté avec virgule et point, correction qui ne désigne pas une proposition par son rang | Deux relectures les ont trouvées ; l'application mélange les propositions et ne convertit pas la virgule | Non |

## Ce qui a dérapé

- Lot A : la relecture indépendante a trouvé de 11 à 27 défauts par leçon, dont 0 à 7 « faux » : corrections qui parlaient d'un autre appareil (PC 1), triangles impossibles et symétrique faux (Maths 5), données qui contredisaient l'énoncé (Maths 3), voltmètre en série « qui ne donne pas la tension » (PC 5), pile retournée présentée comme solution (PC 3). Tous corrigés, contrôle relancé jusqu'à ✓.
- Lot B : 0 à 4 « faux » par leçon, surtout des corrections qui réfutaient une proposition retirée pour tenir sous 230 000 octets (SVT 3 : 46 cas), et des conclusions contraires aux données (SVT 4 : humidité « favorable » alors que le lot sans eau est à zéro). Tous corrigés, contrôle relancé jusqu'à ✓.
- La limite de quota a coupé les rédacteurs deux fois ; ils ont repris là où ils étaient.
- Le script de contrôle supprimait « œ » dans le nom attendu du fichier ; corrigé en « oe », comme la 3ème.
- Lot C : 0 ou 1 « faux » par leçon sauf HG 4 (4 : deux explications du ‰ et deux figures qui contredisaient leur énoncé) ; en EDHC surtout des fuites, une question ou un indice qui donne la réponse d'une autre du même exercice (EDHC 4 : 18). La leçon HG 5 disait les Gur venus du Mali et du Burkina, la leçon 3 du seul Burkina : alignée. Tous corrigés, contrôle relancé jusqu'à ✓.
- Develop a reçu la 4ème (#591), la 6ème (#595) puis #587 pendant le chantier : intégrés par merge, tous les blocs gardés dans `jeu.yml`, `PRD_COUPLES` recalculé (73).

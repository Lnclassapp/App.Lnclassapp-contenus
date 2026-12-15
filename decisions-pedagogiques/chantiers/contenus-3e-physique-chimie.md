# Les 10 premières leçons de Physique-Chimie de 3ème, tracé optique, molécule et planches de PC

> Choix pédagogiques et leçons tirées de la rédaction, repris du journal du chantier `contenus-3e-physique-chimie` de l'application ([dossier d'origine](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/contenus-3e-physique-chimie)).
> Ouvert le 2026-10-30 · statut à la clôture : planifié.

## Décisions prises en cours de route

| Date | Décision | Pourquoi | Promue en ADR ? |
|---|---|---|---|
| 2026-10-30 | Lot P : avec `numbering: "numbers"`, les numéros suivent l'ordre du tableau `labels` (1, 2, 3…), pas celui des parties de la planche. Les 3 leçons à planche sont déjà écrites dans cet ordre. | Règle réelle de `plate.js` (index + 1) | Non |
| 2026-10-30 | Lot V (corrections après revues) : molécule bornée avant tout calcul (50 000 atomes refusés en moins de 0,5 s), clés d'un autre mode refusées (œil, alcane, dessin libre), curseur `carbons` entier, `bonds: []` accepté, liaison en double refusée (serveur et molecule.js). Dans figure_controller, le callback des modules ne fait que mémoriser le texte pendant un geste de curseur ; il écrit la zone live tout de suite hors curseur (poignées de géométrie). | Revues de sécurité et de tests de la PR | Non |

## Ce qui a dérapé

Les impasses, les hypothèses fausses, le temps perdu et sa cause. **Cette section est la plus utile du fichier** : c'est la seule trace de ce qu'il ne faut pas refaire.

- Le contrôleur écrasait la mesure annoncée par le module avec le libellé du curseur : corrigé au lot D (`this.spoken`). Toute nouvelle sorte qui annonce doit passer par ce callback.
- Étiquettes de l'optique superposées et texte de l'œil coupé à 390 px : vu seulement sur les captures, aucun test ne le prenait. Les captures à 390 px se font avant la revue, pas après.
- La fusion de la vague 3 a touché 6 fichiers partagés (sortes, contrôleur, prompt, tests) : la règle « ajouter en fin de liste » a rendu chaque conflit mécanique.
- Les revues ont trouvé ce que les tests ne voyaient pas : validation quadratique d'une molécule (18 s pour 20 000 atomes) et figures acceptées au serveur mais cassées au navigateur (curseur non entier, clés d'un autre mode, liaison en double). Corrigé au lot V.

## Dette laissée derrière

Ce qu'on a consciemment choisi de ne pas faire, et ce qu'il faudra reprendre.

| Quoi | Pourquoi reporté | Chantier de suivi |
|---|---|---|
| `geometry_errors` a la même boucle quadratique (`ids.count` dans la boucle, sans garde de taille) | Code d'une autre vague, hors périmètre | [`validation-figures-bornee`](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/validation-figures-bornee/memo.md), livré |
| Marge du libellé de curseur à 390 px dans le contrôleur partagé | Fichier partagé par toutes les sortes | Même suivi ou chantier UI |
| Couverture 100 % lignes et branches non mesurée par fichier (SimpleCov mélange les processus) | Outillage | — |

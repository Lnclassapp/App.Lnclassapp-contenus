# Les leçons de Terminale D préparées comme Thalès

> Choix pédagogiques et leçons tirées de la rédaction, repris du journal du chantier `lecons-tle-d-comme-thales` de l'application ([dossier d'origine](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/lecons-tle-d-comme-thales)).
> Ouvert le 2026-11-07 · statut à la clôture : en cours (2026-11-07).

## Décisions prises en cours de route

| Date | Décision | Pourquoi | Promue en ADR ? |
|---|---|---|---|
| 2026-11-07 | Les 31 leçons dont la fiche est la même qu'en Tle C reprennent tels quels les ajouts de Tle C, recontrôlés par le script sur le fichier de Tle D | Décision 6 de #484 : une fiche commune n'est traitée qu'une fois | Non |
| 2026-11-07 | Même méthode qu'en Tle C pour les 14 leçons propres : un rédacteur par leçon hors dépôt, script de contrôle, relecture indépendante de chaque question | Les relectures de Tle C avaient trouvé 18 défauts de fond en mathématiques que le script ne voyait pas | Non |
| 2026-11-07 | Le jeu standard charge une leçon de Tle D par matière (manifeste : 16 couples) | `StandardTestSet` exige une ligne par couple qui a du v3 | Non |

## Leçons reprises de Tle C (31, non réécrites)

Ajouts repris du chantier [`lecons-tle-c-comme-thales`](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/lecons-tle-c-comme-thales/journal.md#fichiers-communs-avec-dautres-dossiers-non-modifiés-ici), même script, 0 erreur sur chaque fichier de Tle D :

- **Français** (6) : les 6 leçons.
- **Philosophie** (9) : les 9 leçons.
- **Mathématiques** (5) : dérivabilité et étude de fonctions, fonctions logarithmes, limites et continuité, nombres complexes, primitives.
- **Physique-chimie** (8) : acides carboxyliques, cinématique du point, composés carbonylés, fabrication d'un savon, les alcools, mouvement du centre d'inertie, mouvements dans les champs g et E, oscillations mécaniques libres.
- **SVT** (3) : l'infection par le VIH, la transmission d'un caractère héréditaire chez l'homme, le système de défense.

Le correctif d'affichage à 390 px de « composés carbonylés » (formules condensées) vient de Tle C et vaut ici aussi.

## Ce qui a dérapé

- **Relecture partielle** : un relecteur (acides aminés) n'avait relu que les deux questions signalées. Relancé sur les 104 questions, il a trouvé un défaut de plus (une correction qui désignait des propositions par leur rang).
- **Distracteurs qui nomment la bonne molécule** : en amines, deux mauvaises propositions sont des noms non conformes de la même molécule que la bonne réponse. Laissé : la correction explique la règle de la chaîne la plus longue (voir « À trancher »).
- **Contre-exemple hors hypothèses** (calcul intégral) : la correction prenait f = g = 1 alors que l'énoncé fixe ∫f = 8 et ∫g = −4. Le script ne contrôle que les valeurs des réponses, pas les explications ; seule la relecture l'a vu.

- **Débordement à 390 px** (calcul intégral, feuille du sujet 1) : la formule d'intégration par parties écrite en entier dans une étape d'ordering élargissait la page à 453 px. Formules raccourcies (énoncé en $u$, $v$ ; étape réduite au membre de droite) et preuve adaptée.
- **Leçon la plus longue** : la leçon de SVT « maintien de la constance du milieu intérieur » de Tle D (282 150 octets) dépasse « le scrutin électoral » de 3ème ; la clé `longue` de `jeu.yml` la désigne maintenant.

## Dette laissée derrière

| Quoi | Pourquoi reporté | Chantier de suivi |
|---|---|---|
| `valider.rb` ne contrôle pas les sujets | Le chantier ne touche que du contenu | À ouvrir |

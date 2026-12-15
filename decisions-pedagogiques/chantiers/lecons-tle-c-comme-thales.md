# Les leçons de Terminale C préparées comme Thalès

> Choix pédagogiques et leçons tirées de la rédaction, repris du journal du chantier `lecons-tle-c-comme-thales` de l'application ([dossier d'origine](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/lecons-tle-c-comme-thales)).
> Ouvert le 2026-11-05 · statut à la clôture : en cours (2026-11-05).

## Décisions prises en cours de route

| Date | Décision | Pourquoi | Promue en ADR ? |
|---|---|---|---|
| 2026-11-05 | Même méthode que la 3ème : un rédacteur par leçon écrit ses ajouts hors dépôt, un script les fusionne dans la version de `Develop` et contrôle tout | Le cours, les fiches et les 4 problèmes restent identiques octet pour octet | Non |
| 2026-11-05 | En mathématiques, chaque question est prouvée par sympy ; aucune preuve par extrait | Toutes les réponses sont des calculs | Non |
| 2026-11-05 | Une relecture indépendante de chaque leçon, par un agent qui ne l'a pas écrite, avant son commit | Les trois premières relectures (commentaire de texte, « Dieu et la religion », dissertation littéraire) ont chacune trouvé des défauts que le script ne voit pas | Non |
| 2026-11-05 | Une leçon de Tle C dont la même fiche existe dans un autre dossier de Terminale n'est modifiée qu'ici | Décision 6 de #484 : le chantier suivant reprend les ajouts depuis le fichier de Tle C | Non |

## Ce qui a dérapé

- **sympy 1.14 se trompe sur les limites de puissances à base numérique** : `limit(3**x, x, -oo)` rend `oo`, `limit((1/2)**x, x, -oo)` rend `0`. Une preuve a donc validé une limite fausse aux exponentielles. Correctif dans l'outil de preuve : toute limite passe par `a**u = exp(u ln a)`. Les 10 leçons de mathématiques ont été recontrôlées après ce correctif.
- **Réponse faussée qui retombe sur la bonne valeur** : pour −1, la valeur faussée `2v + 1` redonnait −1. Le script décale maintenant la valeur quand c'est le cas.
- **Faux positif du contrôle de rang** : « proposition d'action » était pris pour « proposition A ». Expression corrigée.
- **Rang non vu par le script** : « la première égalité », « la seconde », « les deux premières » échappent à l'expression ; ce sont les relecteurs qui les ont attrapés et réécrits.
- **Rédacteurs qui génèrent par script** : plusieurs ont écrit leurs JSON avec un petit générateur au lieu de fichier par fichier. Le contrôle porte sur le JSON produit ; les générateurs restent hors dépôt.
- **Develop a rangé la Tle C pendant le chantier** : le chantier `base-de-lecons` (2026-11-06) a déplacé les 45 fichiers vers `a-reprendre/` (36 en `sujets-manquants/`, 9 en `exercices-et-sujets-manquants/`). La fusion de Develop a suivi le déplacement sans conflit ; les 45 fichiers fusionnés étaient identiques octet pour octet aux fichiers contrôlés. Ils sont revenus dans `lecons-traitees/tle-c/` selon la règle de retour de `a-reprendre/README.md` (format complet, `valider.rb` ✓).
- **Deux feuilles plus larges que l'écran à 390 px** : la preuve de vague, qui contrôle maintenant les feuilles d'exercices, a trouvé deux débordements. En géométrie de l'espace (sujet 4), une étape de remise en ordre portait une équation longue : elle devient « Substituer $x$, $y$ et $z$ dans l'équation du plan $2x-2y+z-21=0$ ». En composés carbonylés (notion « nommer »), les formules semi-développées longues débordaient : le MathML caché de KaTeX garde toute sa largeur même quand la formule visible passe à la ligne. Les chaînes de CH₂ sont écrites en notation condensée, $\mathrm{(CH_2)_n}$. Une question du **premier exercice d'origine** a dû changer aussi : $\mathrm{CH_3CH_2CH_2COCH_2CH_3}$. C'est la seule entorse au « contenu d'origine inchangé ». Les deux leçons ont été recontrôlées (0 erreur) et leur affichage est vert.
- **Manifeste du jeu standard** : `StandardTestSet` refuse un couple niveau-matière qui a du v3 dans `lecons-traitees/` sans ligne dans `db/seeds/standard/jeu.yml`. Les 5 lignes `tle-c/…` retirées par `base-de-lecons` sont donc remises, avec les mêmes leçons. Le jeu compte 11 couples au lieu de 6 et son empreinte d'activité passe de `8645917579` à `4b3ddc5219` (tests du manifeste et de l'activité mis à jour sciemment).
- **Quota de la session** : une vingtaine d'agents (rédacteurs de physique-chimie et de SVT, relecteurs de mathématiques) se sont arrêtés en pleine tâche le 5/11 ; ils ont repris le 7/11 sans rien perdre.

## Fichiers communs avec d'autres dossiers (non modifiés ici)

Même fiche dans un autre dossier de Terminale ; le chantier suivant (Tle D, puis Tle A1 et A2) reprend les mêmes ajouts — 2e exercice et sujets — depuis le fichier de Tle C (décision 6 de #484).

- **Français** (6) : les 6 leçons, même fiche en `tle-a1`, `tle-a2` et `tle-d`.
- **Philosophie** (9) : les 9 leçons, même fiche en `tle-a1`, `tle-a2` et `tle-d`.
- **Mathématiques** (5) : dérivabilité et étude de fonctions, fonctions logarithmes, limites et continuité, nombres complexes, primitives — même fiche en `tle-d`.
- **Physique-chimie** (8) : acides carboxyliques, cinématique du point, composés carbonylés, fabrication d'un savon, les alcools, mouvement du centre d'inertie, mouvements dans les champs g et E, oscillations mécaniques libres — même fiche en `tle-d`.
- **SVT** (3) : l'infection par le VIH, la transmission d'un caractère héréditaire, le système de défense — même fiche en `tle-d`.
- Homonymes qui sont d'autres leçons (rien à reprendre) : dérivabilité (1ère A1, A2), limites (1ère C, D), production d'énergie et cycles sexuels (1ère A1, A2), commentaire composé et résumé (1ère) ; œuvre narrative et résumé ont des copies v1 en 2nde.

## Dette laissée derrière

| Quoi | Pourquoi reporté | Chantier de suivi |
|---|---|---|
| Le MathML caché de KaTeX déborde des feuilles à 390 px quand une formule est longue, même si la formule visible passe à la ligne | Code de `app/` (CSS), hors du chantier | À ouvrir |
| `valider.rb` ne contrôle pas les sujets (déjà noté en 3ème) | Le chantier ne touche que du contenu | À ouvrir |

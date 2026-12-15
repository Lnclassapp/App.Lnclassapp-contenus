# Les leçons de Terminale A1 préparées comme Thalès

> Choix pédagogiques et leçons tirées de la rédaction, repris du journal du chantier `lecons-tle-a1-comme-thales` de l'application ([dossier d'origine](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/lecons-tle-a1-comme-thales)).
> Ouvert le 2026-11-07 · statut à la clôture : en cours (2026-11-07).

## Décisions prises en cours de route

| Date | Décision | Pourquoi | Promue en ADR ? |
|---|---|---|---|
| 2026-11-07 | Les 15 leçons dont la fiche est la même qu'en Tle C et D reprennent tels quels les ajouts de Tle C, recontrôlés par le script sur le fichier de Tle A1 | Décision 6 de #484 : une fiche commune n'est traitée qu'une fois | Non |
| 2026-11-07 | « Suites numériques » est traitée comme propre à la Tle A1 | Sa fiche diffère de celle de Tle D (254 écarts) | Non |
| 2026-11-07 | Même méthode qu'en Tle C et D pour les 17 leçons propres : un rédacteur par leçon hors dépôt, script de contrôle, relecture indépendante de chaque question | Les relectures de Tle D avaient trouvé 31 défauts de fond que le script ne voyait pas | Non |
| 2026-11-08 | Le jeu standard charge une leçon de Tle A1 par matière (manifeste : 20 couples) | `StandardTestSet` exige une ligne par couple qui a du v3 | Non |

## Leçons reprises de Tle C (15, non réécrites)

Ajouts repris du chantier [`lecons-tle-c-comme-thales`](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/lecons-tle-c-comme-thales/journal.md#fichiers-communs-avec-dautres-dossiers-non-modifiés-ici), déjà repris en Tle D ([`lecons-tle-d-comme-thales`](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/lecons-tle-d-comme-thales/journal.md)), même script, 0 erreur sur chaque fichier de Tle A1 :

- **Français** (6) : groupement de textes théâtraux, dissertation littéraire, commentaire composé, œuvre narrative, préparation à l'oral du baccalauréat, résumé du texte argumentatif.
- **Philosophie** (9) : Dieu et la religion, la connaissance de l'homme, la connaissance scientifique, la dissertation philosophique, la valeur de la philosophie, la vie en société, langage et vérité, le commentaire de texte philosophique, progrès et bonheur.

## Ce qui a dérapé

- **Valeurs approchées sans tolérance** (fonction exponentielle) : 11 réponses `numeric` approchées avaient une tolérance 0, si bien que 13,86 était refusé quand la réponse arrondie était 14. Le relecteur a posé une tolérance ; un balayage de toutes les leçons n'a trouvé ailleurs que des valeurs exactes.
- **Énoncés incomplets** : ln 4 absent d'un énoncé qui en avait besoin (exponentielle), une question sur le volume crânien sans volume dans l'énoncé (lignée humaine), « la série » sans données (statistique), un énoncé muet sur l'attention alors que trois questions concluent dessus (activité cérébrale).
- **Personnages et textes trahis** : raisonnements prêtés à un élève fictif absents de l'énoncé (primitives, suites, réactions émotionnelles), « progrès » ajouté à Rousseau (histoire et humanité).
- **Leurres vrais ou paires ambiguës** : en SVT, trois matchings avaient une paire défendable de deux façons ; en poésie, deux mauvaises propositions étaient vraies (« répète la voyelle e », « allitération de r »).
- **Rédacteurs qui génèrent par script** : comme en Tle C, plusieurs rédacteurs ont produit leurs JSON avec un petit générateur. Le contrôle porte sur le JSON produit.

## Dette laissée derrière

| Quoi | Pourquoi reporté | Chantier de suivi |
|---|---|---|
| `valider.rb` ne contrôle pas les sujets | Le chantier ne touche que du contenu | À ouvrir |

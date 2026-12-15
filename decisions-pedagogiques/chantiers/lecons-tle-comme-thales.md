# Les leçons de Terminale (Histoire-Géographie) préparées comme Thalès

> Choix pédagogiques et leçons tirées de la rédaction, repris du journal du chantier `lecons-tle-comme-thales` de l'application ([dossier d'origine](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/lecons-tle-comme-thales)).
> Ouvert le 2026-11-08 · statut à la clôture : en cours (2026-11-09).

## Décisions prises en cours de route

| Date | Décision | Pourquoi | Promue en ADR ? |
|---|---|---|---|
| 2026-11-09 | Les 10 leçons sont rédigées, prouvées et relues une par une : aucune n'est partagée avec un autre dossier de Terminale | La comparaison des fiches (hors série et sous-titre) ne trouve aucune leçon commune | Non |
| 2026-11-09 | Les questions non calculées sont prouvées par un extrait de la leçon (25 caractères au moins, retrouvé mot pour mot) ; les questions chiffrées le sont en plus par `proof.py` | Une question d'histoire se prouve par le texte de la leçon, pas par un calcul | Non |
| 2026-11-09 | Les documents des sujets sont écrits pour Lnclass, sans fausse citation d'un personnage réel ; les dates, chiffres et faits viennent tous de la leçon d'origine | Un fait inventé dans une leçon d'histoire passe pour vrai auprès de l'élève | Non |
| 2026-11-09 | Le jeu standard charge une leçon d'Histoire-Géographie de Tle (manifeste : 25 couples) | `StandardTestSet` exige une ligne par couple qui a du v3 | Non |

## Ce qui a dérapé

- **Extraits de preuve qui ne prouvaient rien** : le script vérifie qu'un extrait existe dans la leçon, pas qu'il justifie la réponse. Les relecteurs en ont remplacé beaucoup (bipolarisation 13, montée des nationalismes 30, fin de la guerre froide 12, France 7, ONU 5, secteurs 3).
- **Fill_blank à deux réponses vraies** (secteurs d'activités) : « tertiaire », « africain », « Abidjan / San Pedro » admettaient une autre réponse juste. Reformulés.
- **Faits absents de la leçon** (indépendance de la Côte d'Ivoire, 14 défauts ; ONU ; bipolarisation ; fin de la guerre froide) : présidence d'Houphouët-Boigny après 1960, causes du SAA, « téléphone rouge ». Retirés ou ramenés au texte de la leçon.
- **Distracteurs vrais** : Brazzaville (nationalismes), Rhin fleuve frontalier et « 18 ans » (France), Libéria dont la guerre civile se poursuit après 1991 (fin de la guerre froide). Remplacés.
- **Générateurs partagés** : les rédacteurs écrivaient leurs générateurs dans un même dossier de travail et se sont écrasés. Les ajouts eux-mêmes, dans des dossiers séparés, n'ont pas été touchés ; le script les a recontrôlés un par un.

## Dette laissée derrière

| Quoi | Pourquoi reporté | Chantier de suivi |
|---|---|---|
| `valider.rb` ne contrôle pas les sujets | Le chantier ne touche que du contenu | À ouvrir |

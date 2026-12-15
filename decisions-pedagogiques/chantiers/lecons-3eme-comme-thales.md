# Les leçons de 3ème préparées comme Thalès

> Choix pédagogiques et leçons tirées de la rédaction, repris du journal du chantier `lecons-3eme-comme-thales` de l'application ([dossier d'origine](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/lecons-3eme-comme-thales)).
> Ouvert le 2026-11-05 · statut à la clôture : PR prête vers `Develop` (2026-11-05).

## Décisions prises en cours de route

| Date | Décision | Pourquoi | Promue en ADR ? |
|---|---|---|---|
| 2026-11-05 | Un rédacteur par leçon, qui écrit ses ajouts hors dépôt ; un script les fusionne dans la version de `Develop` | Le cours, les fiches et les exercices existants restent identiques octet pour octet, ce que le script contrôle | Non |
| 2026-11-05 | `valider.rb` ne contrôle pas les sujets : le script de vérification le relance avec chaque sujet à la place des 4 problèmes | Mêmes règles de question qu'à l'import, sans toucher au script du dépôt | Non |

## Ce qui a dérapé

- **Message du commit de mathématiques** : il annonce 884 questions et 15 figures. Les bons chiffres sont 888 questions et 18 figures. Le commit n'a pas été réécrit, car l'historique était déjà poussé.
- **Message du commit de physique-chimie** : il annonce 10 figures ajoutées. Il y en a 11 (5 aux lentilles, 2 aux alcanes, 2 à masse et poids, 1 à équilibre, 1 aux défauts de l'œil).
- **Quota de la session** : les 18 rédacteurs de physique-chimie et de SVT se sont arrêtés en pleine rédaction. Ils ont repris chacun leur travail après la levée du quota, sans rien perdre.
- **Corrections trop maigres** : deux leçons de SVT, « La dégradation des sols » et « Les grossesses précoces », avaient des corrections de sujets de 23 à 41 caractères (« Méthode. 25 − 14 = 11 »). check.py ne mesurait pas leur longueur. Elles ont été réécrites : 337 à 385 caractères en moyenne, 204 au minimum. « Les grossesses précoces » portait aussi des `$` dans ses corrections, que check.py ne cherchait que dans les énoncés.
- **Défauts de forme récurrents chez les rédacteurs**, tous attrapés par check.py et corrigés :
  - clé `blank` ou `hint` sur un `select` ;
  - énoncé qui recopie un énoncé déjà dans la leçon ;
  - réponses acceptées en doublon à un accent ou une apostrophe près ;
  - `true_false` dont `correct` est un entier ;
  - extrait de justification coupé par le gras d'une fiche ;
  - mauvaise proposition désignée par son rang.

## Dette laissée derrière

| Quoi | Pourquoi reporté | Chantier de suivi |
|---|---|---|
| `valider.rb` ne contrôle pas les sujets ; il ne mesure pas la longueur des corrections ni les `$` hors Mathématiques et Physique-Chimie | Le chantier ne touche que du contenu ; le contrôle a été fait par un script hors dépôt | À ouvrir |
| SVT « Le sang » : la planche `lame-de-sang-numeros` ne numérote pas dans le même ordre que l'exercice existant de la leçon | Défaut de la leçon d'origine, que le chantier ne touche pas ; aucune question ajoutée ne s'appuie sur cette numérotation | À ouvrir |

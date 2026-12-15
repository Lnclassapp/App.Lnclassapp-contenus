# lecons-2nde-4-5

> Choix pédagogiques et leçons tirées de la rédaction, repris du journal du chantier `lecons-2nde-4-5` de l'application ([dossier d'origine](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/lecons-2nde-4-5)).
> Ouvert le — · statut à la clôture : —.

## Périmètre

Leçons 4 et 5 de la progression DPFC 2026-2027, format v3 complet (4 blocs, « Je m'entraîne » et 2 exercices par notion, 4 problèmes, 4 sujets de devoir) :

| Matière | Série | Leçon 4 | Leçon 5 |
|---|---|---|---|
| Français | A, C (commun) | Les outils de l'argumentation | Groupement de textes poétiques |
| Mathématiques | A | Équations et inéquations dans ℝ | Généralités sur les fonctions |
| Mathématiques | C | Généralités sur les fonctions | Droites et plans de l'espace |
| Physique-Chimie | A, C (commun) | Actions mécaniques ou forces | Classification périodique des éléments chimiques |
| SVT | A | La production de la matière organique | Le changement climatique |
| SVT | C | Le devenir des substances absorbées par la plante verte | Les relations entre les êtres vivants dans un écosystème |
| Histoire-Géographie | commune | Géographie — La planète terre | Histoire — La méthodologie de la dissertation, du commentaire de document et de la situation d'évaluation |

14 leçons distinctes, 18 fichiers. Généralités sur les fonctions est écrite séparément en A et en C (programmes différents).

## Méthode

Un rédacteur par leçon (6 en parallèle au plus), puis une relecture IA indépendante qui refait chaque calcul (sympy en Mathématiques et Physique-Chimie). Contrôle hors dépôt : `valider.rb` sur la leçon et sur chaque sujet mis à la place des problèmes, format Thalès, aucune formule en ligne de 40 caractères ou plus (débordement à 390 px, leçon du correctif #573).

## Ce qui a dérapé

- **Limite d'usage atteinte** en cours de vague : 9 agents (rédacteurs et relecteurs) coupés ensemble, repris après la remise à zéro sans rien perdre des fichiers déjà écrits.
- **Scratchpad partagé** : deux rédacteurs de SVT ont pris le même sous-dossier ; l'un a réécrit ses scripts à l'identique. Les fichiers livrés n'en ont pas souffert (relus ensuite). À retenir : un sous-dossier par leçon, nommé dans la consigne.
- **La relecture a trouvé des défauts dans chaque leçon** (3 à 31 corrections) : distracteurs incohérents, figures `number_line` dessinant une borne finie sur un intervalle infini, témoin d'expérience inversé, « amidon transporté par la sève élaborée », vers faux de 9 syllabes dans un sonnet d'octosyllabes, zone tempérée « entre l'équateur et les pôles ». Tous corrigés ; aucun calcul faux en Mathématiques ni en Physique-Chimie.
- **Sorte `solid`** : elle ne dessine que pyramides et cônes, sans nom de sommet ; les exercices sur le cube (Droites et plans de l'espace) sont sans figure. Demande de sorte nouvelle possible (cube ou pavé à sommets nommés).

# lecons-2nde-6-a-10

> Choix pédagogiques et leçons tirées de la rédaction, repris du journal du chantier `lecons-2nde-6-a-10` de l'application ([dossier d'origine](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/lecons-2nde-6-a-10)).
> Ouvert le — · statut à la clôture : —.

## Constat de départ (2026-11-23)

Comparaison de `lecons/` du dépôt de contenus avec les progressions DPFC 2026-2027 (10 premières leçons de l'année) :

- 3ème et Terminale : complètes dans leurs matières principales.
- 6ème, 5ème, 4ème, 2nde et 1ère : 5 leçons par matière sur 7 à 10. Il en manque 216, dont 42 en 2nde.
- Anglais, allemand, espagnol, arts plastiques, éducation musicale et EPS : aucune leçon, à aucun niveau.
- Les 463 leçons présentes ont toutes le format complet (2 exercices par notion, 4 sujets).

## Périmètre

Leçons 6 à 10 de la 2nde, format v3 complet. 34 leçons distinctes, 42 fichiers.

| Matière | Série | Leçons |
|---|---|---|
| Français | A et C (commun) | 6 L'énonciation · 7 Les figures de style ou de rhétorique · 8 Le commentaire composé · 9 La pièce de théâtre · 10 L'implicite |
| Mathématiques | A | 6 Étude de fonctions élémentaires · 7 Statistique · 8 Systèmes d'équations linéaires dans ℝ × ℝ |
| Mathématiques | C | 6 Fonctions polynômes et fractions rationnelles · 7 Angles inscrits · 8 Angles orientés et trigonométrie · 9 Statistique à une variable · 10 Produit scalaire |
| Physique-Chimie | A | 6 Ions et molécules · 7 Équilibre d'un solide soumis à deux forces · 8 Mole et grandeurs molaires · 9 Le courant électrique · 10 Intensité d'un courant continu |
| Physique-Chimie | C | 6 Équilibre d'un solide soumis à deux (02) forces, puis à trois (03) forces · 7 Ions et molécules · 8 Équilibre d'un solide mobile autour d'un axe fixe · 9 Mole et grandeurs molaires · 10 Principe de l'inertie |
| SVT | A | 6 La diversité des comportements alimentaires de l'Homme · 7 Les habitudes alimentaires et la santé de l'Homme · 8 La structure d'une cellule · 9 La reproduction conforme ou mitose |
| SVT | C | 6 Le changement climatique · 7 L'organisation d'une cellule · 8 La division cellulaire · 9 L'évolution de l'équipement chromosomique d'une cellule au cours de la mitose · 10 La structure géologique de la Côte d'Ivoire |
| Histoire-Géographie | commune | 6 à 10 |

Partagés entre A et C : les 5 leçons de Français, Ions et molécules, Mole et grandeurs molaires. Le changement climatique (2nde C, rang 6) est la copie de la leçon déjà faite en 2nde A (rang 5).

## Méthode

Un rédacteur par leçon (6 en parallèle au plus), un relecteur indépendant par leçon, puis le validateur pédagogique par matière. Contrôle hors dépôt, à chaque étape :
- `valider.rb` sur la leçon et sur chaque sujet mis à la place des problèmes ;
- format Thalès ;
- pièges connus : blanc `___` dans une formule, formule en ligne de 50 caractères ou plus, doublons, nombre de bonnes réponses.

## Ce qui a dérapé

- Limite d'usage de 5 h atteinte deux fois (2026-11-23) avec 10 à 12 agents en parallèle : agents arrêtés puis repris. Depuis le 2026-11-24, consigne du pilote : **une matière à la fois**, finie jusqu'à la PR, et arrêt à 80 % de la limite (lue dans les événements de la session).
- Défauts récurrents trouvés par la relecture : corrigés qui désignent une proposition par son rang (les propositions sont mélangées), associations où deux réponses se défendent, leurres absurdes, corrigés de sujets trop brefs. Ajoutés aux consignes de relecture.

## 2026-11-24 — Copie retirée du dépôt de l'application (décision du porteur)

Le porteur demande que les contenus vivent dans le dépôt dédié `App.Lnclassapp-contenus`, et non dans `Develop`. Les 10 leçons y sont déjà, identiques octet pour octet, sur `main` (PR #5, `86b3a88`). La synchronisation `df007d06b` est annulée : les 10 fichiers sont retirés de `docs/contenus/lecons-traitees/`, et `docs/contenus/VERSION` revient à `1b69fc1` (463 fichiers). `synchroniser.rb --verifier` passe.

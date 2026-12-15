# Leçons de 3ème en SVT, Physique-Chimie, Histoire-Géographie, Français et EDHC, et leurs figures

> Choix pédagogiques et leçons tirées de la rédaction, repris du journal du chantier `contenus-3e-autres-matieres` de l'application ([dossier d'origine](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/contenus-3e-autres-matieres)).
> Ouvert le 2026-10-30 · statut à la clôture : livré, clos (5 vagues fusionnées dans `Develop`, #373 à #377, 2026-10-30).

## Décisions prises en cours de route

| Date | Décision | Pourquoi | Promue en ADR ? |
|---|---|---|---|
| 2026-10-30 | L'UDR des figures prend le slug `dessin-des-figures-de-3eme`, distinct de celui de l'ADR | `script/docs/build_index --number` refuse un ADR et une UDR de même slug | Non (ADR-0117, UDR-0142) |

## Ce qui a dérapé

Les impasses, les hypothèses fausses, le temps perdu et sa cause. **Cette section est la plus utile du fichier** : c'est la seule trace de ce qu'il ne faut pas refaire.

- …

## Dette laissée derrière

Ce qu'on a consciemment choisi de ne pas faire, et ce qu'il faudra reprendre.

| Quoi | Pourquoi reporté | Chantier de suivi |
|---|---|---|
| `geometry_errors` a une boucle non bornée (`ids.count` dans la boucle, sans garde de taille) | Code d'une autre vague, hors périmètre de la vague 4 | [`validation-figures-bornee`](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/validation-figures-bornee/memo.md), livré |
| Relecture des 8 planches de SVT et des points « à faire valider » des 10 leçons (vocabulaire, valeurs données en exemple) par un enseignant de SVT | Hors de portée d'un agent | Avant publication ; captures envoyées au porteur |
| Relecture des 3 planches de PC et des chiffres des 10 leçons par un enseignant de Physique-Chimie | Hors de portée d'un agent | Avant publication |
| Relecture par un enseignant de Français : faits d'œuvre (L4), décompte des mots (L7), pronoms à l'impératif et participes (L8, L9), barèmes — **soldé le 2026-11-14 par le validateur pédagogique** ([`validation-pedagogique-agent`](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/validation-pedagogique-agent/journal.md#décisions-du-validateur)) | Aucun enseignant disponible | Liste dans `docs/contenus/README.md`, section 3ème Français |
| Relecture par un enseignant d'EDHC : renvois aux textes, Croix-Rouge (L2), juridictions (L5, L6), taxe et redevance (L7), carte des alliances (L10) — **soldé le 2026-11-14 par le validateur pédagogique** ([`validation-pedagogique-agent`](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/validation-pedagogique-agent/journal.md#décisions-du-validateur)) | Aucun enseignant disponible | Liste dans `docs/contenus/README.md`, section 3ème EDHC |
| `valider.rb` ne contrôle ni `statement_blocks` ni les clés inconnues du cours, de la notion, de l'exemple et de l'exercice, que l'import refuse | Défaut antérieur au programme | À ouvrir : parité complète du contrôle avec le schéma v3 |
| Le contrôle n'avertit ni d'un `*` ou d'un `**` dans un énoncé ou une question, ni d'une correction qui désigne une proposition par sa position (« les trois premières »), alors que l'application mélange les propositions | Hors périmètre des vagues 1 et 5 | À ouvrir : avertissements du contrôle |
| À 390 px, le texte des figures fait ~10 px : le plafond de `--figure-text` (1,4) de `figure_controller` n'a pas été revu ; flèche diagonale du schéma `flow` non traitée | Fichier partagé par toutes les sortes | À ouvrir : chantier UI des figures (même suivi que les deux lignes suivantes) |
| Libellés longs d'abscisse d'une courbe coupés à 390 px (contournés dans les leçons de SVT) ; marge du libellé de curseur à 390 px | Code partagé des vagues 2 et 4 | Chantier UI des figures |
| Couverture 100 % lignes et branches non mesurée par fichier (SimpleCov mélange les processus) | Outillage | — |

## Annexe : `feuille-de-route.md`

### Feuille de route — Leçons de 3ème en SVT, Physique-Chimie, Histoire-Géographie, Français et EDHC, et leurs figures

> Programme (`docs/workflows/programme.md`) : il ne produit pas de code. Chaque vague ouvre son chantier `docs/chantiers/<slug>/` (memo, prd, plan), avec la ligne `Programme : contenus-3e-autres-matieres`, sa PR et sa mise en production.
> Seule la vague qui s'ouvre est détaillée en lots, dans le `plan.md` de son chantier.

#### Les vagues

Ordre choisi par le porteur (grill, revu après le premier plan) : **FR, HG, SVT, PC, EDHC**.

```
Vague 1  contenus-3e-francais            script aligné sur l'import + prompt par matière + 10 leçons → PR (aucun code déployé)
  ↓
Vague 2  contenus-3e-histoire-geographie frise, carte (3 fonds), schéma, courbe  + 10 leçons → PR, train, production
  ↓
Vague 3  contenus-3e-svt                 planches (8 de SVT)                     + 10 leçons → PR, train, production
  ↓
Vague 4  contenus-3e-physique-chimie     tracé optique, molécule, planches (3)   + 10 leçons → PR, train, production
  ↓
Vague 5  contenus-3e-edhc                aucune sorte nouvelle (schéma, carte, graphique déjà là) + 10 leçons → documentation
```

| Vague | Chantier | Sortes de figures livrées | Leçons | Porte de sortie |
|---|---|---|---|---|
| 1 | `contenus-3e-francais` | aucune ; `valider.rb` accepte les types de questions que l'import accepte déjà (rédigée, appariement…) et avertit sous 50 % de questions corrigées automatiquement | 10 de Français | les 10 fichiers passent `valider.rb` sans avertissement, relus, envoyés au porteur ; prompt généralisé aux 5 matières |
| 2 | `contenus-3e-histoire-geographie` | `timeline`, `map` (`cote_d_ivoire`, `africa`, `world`), `diagram`, `stat_chart` `line`  | 10 d'HG | code en production ; les 10 fichiers s'importent en brouillon en production et leurs figures sont `ready` |
| 3 | `contenus-3e-svt` | `plate` et ses 8 planches de SVT | 10 de SVT | idem ; planches relues par un enseignant de SVT sur captures |
| 4 | `contenus-3e-physique-chimie` | `optics`, `molecule`, planches `dynamometer`, `electrolyser`, `eudiometer` | 10 de PC | idem ; planches relues par un enseignant de PC |
| 5 | `contenus-3e-edhc` | aucune | 10 d'EDHC | les 10 fichiers passent `valider.rb`, relus, envoyés au porteur |

**Dépendances réelles.** La vague 5 ne dépend que de la vague 2 (schéma, carte de Côte d'Ivoire) : elle peut partir dès que la vague 2 est en production, sans attendre SVT et PC, si le porteur le décide. Les vagues 3 et 4 sont indépendantes l'une de l'autre (elles se partagent seulement `plate` : la vague 3 crée le module, la vague 4 ajoute ses planches).

**Réutilisation.** Une sorte livrée par une vague est réutilisée telle quelle par les suivantes. Une vague qui a besoin de changer la forme d'une sorte déjà livrée rouvre la décision (amendement de l'ADR), jamais en silence dans son lot.

#### Registre des décisions de fondation

| Décision | Options | Recommandation | Bloque | Tranchée par | Statut |
|---|---|---|---|---|---|
| Sortes de figures nouvelles, leurs paramètres, leurs listes fermées | voir l'ADR §3 | A : sortes à identifiants fermés | vagues 2, 3, 4 | ADR-0117 | Accepté (porteur, 2026-10-30) |
| Dessin des sortes nouvelles (catégories teinte + motif, numérotation de repli) | — | — | vagues 2, 3, 4 | UDR-0142 | Accepté (porteur, 2026-10-30) |
| Textes de Français : œuvres et droits | textes originaux · une œuvre · plusieurs œuvres en courtes citations | plusieurs œuvres, courtes citations référencées, textes longs du domaine public ou originaux (porteur) | vague 1 | memo, grill | Tranché |

#### Registre des contradictions

| Sources | Écart | Tranché par |
|---|---|---|
| ADR-0116 §4.2 (« liste fermée de 5 sortes ») ↔ besoin des matières | la liste est trop courte | ADR-0117, qui amende ADR-0116 §4.2 |
| `valider.rb` (4 types à choix) ↔ import (tous les types de question) | le script refuse des questions que l'import accepte | vague 1 : le script reprend la règle de l'import (`Entities::Assessment::Question`) |
| CLAUDE.md « une PR par chantier » ↔ « matière par matière » | une seule PR ne livre pas matière par matière | programme : un chantier, donc une PR, par matière |

#### Portes du programme

- [x] Vague 1 livrée : 10 fichiers de Français envoyés au porteur (#373)
- [x] ADR et UDR des figures acceptés avant le Lot 0 de la vague 2 (porteur, 2026-10-30)
- [x] Vagues 2 à 4 : 10 fichiers chacune, figures `ready` à 390 px et sur ordinateur (captures envoyées) (#374, #376, #377)
- [ ] Vagues 2 à 4 : code en production — reste ouverte tant que le train `Staging` → `main` n'est pas passé
- [x] Vague 5 livrée (#375)
- [x] 50 leçons rangées dans `docs/contenus/lecons-traitees/3eme/`, README des contenus à jour
- [x] `journal.md` du programme clos (2026-10-30)

#### Challenger empirique — par vague, non négociable

Un rôle **distinct de celui qui a écrit le code** exécute : il importe en brouillon une leçon de la vague, ouvre sa fiche de révision à 390 px et sur ordinateur, vérifie que chaque figure est `ready` et lisible, fait varier un curseur ; puis il importe un fichier dont une figure est incohérente (lieu inconnu, partie inconnue) et constate le refus `figure_invalid`. **Il ne relit pas le code, il le met à l'épreuve.**

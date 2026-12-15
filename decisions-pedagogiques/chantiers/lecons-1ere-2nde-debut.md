# Les trois premières leçons de 1ère et de 2nde, comme Thalès

> Choix pédagogiques et leçons tirées de la rédaction, repris du journal du chantier `lecons-1ere-2nde-debut` de l'application ([dossier d'origine](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/lecons-1ere-2nde-debut)).
> Ouvert le 2026-11-12 · statut à la clôture : livré (2026-11-12) : 1ère #567, 2nde en PR.

## Décisions prises en cours de route

| Date | Décision | Pourquoi | Promue en ADR ? |
|---|---|---|---|
| 2026-11-12 | En 1ère, le 2e exercice de chaque notion est ajouté même pour les fichiers `sujets-manquants` ; leur `practice` reste tel quel | C'est le format Thalès (Tle C, 36 fichiers de la même catégorie) ; `practice` (3 ou 4 questions) n'est pas l'exercice de 6 questions | Non |
| 2026-11-12 | Une leçon de même fiche dans plusieurs séries est écrite une fois et recopiée, avec le `series_name` et le `theme` de chaque série | Demande du porteur ; une seule source à relire | Non |

## Ce qui a dérapé

- **Contre-exemple hors programme** : en Mathématiques 1ère C (Généralités sur les fonctions), deux corrections prenaient $f(x)=x \bmod 6$ comme contre-exemple de période. Le reste modulo n'est pas au programme : les deux phrases ont été réécrites sans lui.
- **Références de rang** : en SVT 1ère C (gonades, sujet 2), « la première fonction » et « la seconde fonction » de l'ovaire ; réécrites (« liée aux gamètes », « liée aux hormones »). Les autres « premier » et « second » trouvés renvoient à l'énoncé de la question elle-même (strophe, axe, coupe), pas à une autre question.
- **`core.hooksPath` absolu** : la création des worktrees des rédacteurs l'a réécrit en chemin absolu dans le dépôt ; remis à `.githooks` après chaque intégration.
- **Doublons d'accents refusés** : `valider.rb` refuse deux réponses acceptées qui ne diffèrent que par l'accent (`duplicate_accepted`) ; les rédacteurs n'en gardent qu'une.

## Dette laissée derrière

| Quoi | Pourquoi reporté | Chantier de suivi |
|---|---|---|
| `valider.rb` ne contrôle pas les sujets | Le chantier ne touche que du contenu | À ouvrir (déjà noté en 3ème et Tle C) |
| Leçons de rang 4 et plus en 1ère et en 2nde | Demande limitée aux 3 premières | Chantiers suivants |

## Correctif après le train #571

- **Débordement à 390 px** : en Mathématiques 2nde A (Calcul littéral), une réponse d'ordonnancement portait une formule d'une seule pièce de 72 caractères (développement d'un produit) ; la feuille à remplir faisait 538 px. La preuve de #570 ne l'a pas vu : le test d'affichage ne rend que 5 leçons tirées au hasard parmi les changées (`Selection::MAX`), et ce fichier n'était pas tiré. Correctif : les formules en ligne de 50 caractères ou plus des Mathématiques et de la Physique-Chimie de 2nde sont coupées en plusieurs `$…$` aux signes « = », « + », « − » de premier niveau (27 formules, 3 fichiers, corrections comprises) ; les 6 leçons de Mathématiques de 2nde rendues une à une, vertes.
- **À retenir** : pour une vague de leçons, rendre toutes les leçons touchées par lots de 5 (`LECONS=<5 chemins>`), pas seulement le tirage de `bin/ci-quiet`.
- **1ère, rendu complet après #573** : les 63 leçons de 1ère rendues d'un coup (copie hors dépôt du test d'affichage sans la limite de 5, 9 min). Un défaut, le même en A1 et A2 : Généralités sur les fonctions, feuille « Étudier le sens de variation et les extremums », 432 px à 390 px, à cause d'une réponse portant $f(b) - f(a) = b^2 - a^2 = (b - a)(b + a)$ d'une pièce. Corrigé comme en 2nde : formules en ligne de 40 caractères ou plus coupées dans ce fichier, de 50 ou plus dans les autres leçons de Mathématiques et de Physique-Chimie de 1ère (14 fichiers) ; les 14 rendues vertes.

## Correctif « Je m'entraîne » (2nde)

- **Constat** : aucune des 90 notions des 27 fichiers de 2nde n'avait le bloc « Je m'entraîne » (`practice`, UDR-0147) : la fiche de révision n'y proposait aucun exercice. Cause : les consignes de réécriture v1 → v3 ne l'exigeaient pas, et `docs/contenus/prompt-redaction.md` ne le citait pas. Même défaut en 1ère Philosophie (14 notions × 4 séries) et Histoire-Géographie (12 notions), corrigés dans une PR à part.
- **Correctif** : un `practice` de 3 ou 4 questions corrigées automatiquement, d'au moins 2 types, sur chaque notion (le même pour A et C en Français et Physique-Chimie) ; rien d'autre ne change dans les fichiers (vérifié par script contre `Develop`). `prompt-redaction.md` rend le bloc obligatoire, avec une ligne de la liste de contrôle.
- **Rendu** : les 27 leçons de 2nde rendues à 390 px (copie du test d'affichage sans la limite de 5).
- **À faire vérifier par un enseignant** : SVT 2nde C (Knop et carences, sol inondé, mots attendus des textes à trous) ; Mathématiques 2nde A (distracteur $2\sqrt{16}$) ; Français (lettre formelle, marge de 10 %) ; Physique-Chimie (Fe³⁺, argon (K)2(L)8(M)8, propane) ; Histoire-Géographie (distracteurs sur les devises, Grand-Bassam 2012).

## Correctif « Je m'entraîne » (1ère)

- **Constat** : en 1ère, la Philosophie (14 notions, recopiées dans les 4 séries) et l'Histoire-Géographie (12 notions) n'avaient pas le bloc « Je m'entraîne » (`practice`, UDR-0147). Les autres matières de 1ère l'avaient déjà. La règle qui le rend obligatoire est ajoutée à `prompt-redaction.md` par la PR 2nde.
- **Correctif** : 3 ou 4 questions corrigées automatiquement, d'au moins 2 types, sur chaque notion. La Philosophie compte 48 questions par série, identiques en A1, A2, C et D ; l'Histoire-Géographie en compte 45. Hors `practice`, aucun fichier ne change (vérifié par script contre `Develop`). Les 15 leçons sont rendues à 390 px.
- **À faire vérifier par un enseignant** :
  - Philosophie : « travail » et « seulement » comme termes à définir ; la thèse sur l'argent et le bonheur ; paraphrase contre explication ; les synonymes acceptés dans les textes à trous (« mais » ou « cependant », « enfin » ou « finalement »).
  - Histoire-Géographie : la vraisemblance des montants en F CFA et des taux démographiques, qui sont des valeurs d'exercice ; la réponse « La sécurité » à la question sur l'IDH ; les écarts de dates calculés à la main.

## Vague 2 : leçons 4 et 5 de 1ère — Mathématiques et Physique-Chimie

- **Périmètre** : leçons 4 et 5 de la progression DPFC 2026-2027, revenues de `a-reprendre/sujets-manquants/` au format complet (2e exercice par notion, 4 sujets de devoir). 16 fichiers :
  - Mathématiques A1 et A2 : Dérivabilité et étude de fonctions, Suites numériques.
  - Mathématiques C : Barycentre, Limites et continuité.
  - Mathématiques D : Limites et continuité, Dénombrement.
  - Physique-Chimie A1 et A2 : la pile (loi de Pouillet), Pétroles et gaz naturels.
  - Physique-Chimie C : Hydrocarbures saturés (les alcanes), Énergie cinétique.
  - Physique-Chimie D : Énergie cinétique, Hydrocarbures insaturés (les alcènes et les alcynes).
- **Contrôles** :
  - Script hors dépôt (format, `valider.rb` sur la leçon et chaque sujet, contenu d'origine inchangé).
  - sympy sur chaque réponse et chaque distracteur.
  - Les 16 leçons rendues à 390 px. Un débordement trouvé et corrigé : Barycentre, une réponse d'ordonnancement de 118 caractères d'une seule pièce, coupée.
- **Alcanes de 1ère C** : c'est la leçon 3 de 1ère D (déjà traitée en vague 1), recopiée avec le `series_name` C. L'origine C de `a-reprendre/` différait légèrement de l'origine D ; la version D, complétée et vérifiée, fait foi.
- **Énergie cinétique et Limites et continuité** : écrites une fois et recopiées en D. Chaque copie garde son sous-titre de rang (leçon 4 en D, leçon 5 en C).
- **À trancher (réversible, laissé tel quel)** :
  - `practice` d'origine n'ayant qu'un type de question (`numeric`) : Barycentre (notion 4) et Limites et continuité (notions 1 et 3, en C et D). La règle de vague 2 en demande deux.
  - Formules d'origine de 41 à 49 caractères non coupées (Dérivabilité, Suites, Énergie cinétique, Alcènes, Dénombrement) : le rendu à 390 px est vert, on les laisse.
- **À faire relire par un enseignant** :
  - Suites (A) : décompte des termes par « dernier rang − premier rang + 1 » ; un sujet commence au mois 1 au lieu de $u_0$.
  - Physique-Chimie : la composition du gaz naturel est une valeur d'exercice ; Br = 80 g/mol est ajouté aux données (alcènes) ; la loi d'Ohm de 2nde est employée dans un sujet de la pile.
  - Les contextes ivoiriens et leurs chiffres sont fictifs.

## Vague 2 : leçons 4 et 5 de 1ère — Français, SVT, Philosophie, Histoire-Géographie

- **Périmètre** : 26 fichiers revenus de `a-reprendre/` au format complet.
  - Français : Le rythme dans le texte (A1, A2, C, D), La focalisation (A1, A2), Les tonalités littéraires (C, D).
  - SVT : Les cycles sexuels chez la femme et La régulation des naissances (A1, A2), La fécondation chez les mammifères (C), La synthèse des protéines (C, D), Le monohybridisme (D).
  - Philosophie : L'essai de problématisation et La période antique, dans les 4 séries.
  - Histoire-Géographie : La croissance démographique mondiale et ses conséquences ; Le mouvement impérialiste et le congrès de Berlin.
  - En Philosophie et en Histoire-Géographie, le « Je m'entraîne » a été ajouté à chaque notion.
- **Contrôles** : le même script hors dépôt que pour la vague 1, et un script pour les proportions génétiques et les traductions du code génétique. Les 26 leçons ont été rendues à 390 px.
- **`practice` d'origine corrigés** (réversible), parce qu'une question `written` ne peut pas être corrigée automatiquement :
  - La focalisation (A1, A2), notion 3 : la question `written` est remplacée par un QCM sur le marqueur du changement de focalisation.
  - Les cycles sexuels (A1, A2) : une question vrai/faux est ajoutée aux notions 2 et 3, qui n'en avaient que 2. La `written` de la notion 4 est remplacée par un vrai/faux.
- **À faire relire par un enseignant** :
  - Le rythme : les comptes de syllabes. Les diérèses et synérèses ambiguës ont été évitées.
  - La focalisation : la focalisation attribuée à chaque texte.
  - Philosophie : les sujets de problématisation proposés (« Doit-on toujours pardonner ? »…) ; une question qui associe un texte support à la maïeutique.
  - SVT : les valeurs des courbes de température et d'hormones sont schématiques ; les génotypes sont écrits en toutes lettres (« Hétérozygote R//r ») pour que l'import les distingue.
  - Histoire-Géographie : les chiffres démographiques autres que ceux de la fiche sont des valeurs d'exercice, vérifiées à la main ; « la Côte d'Ivoire est dominée par la France vers 1914 » s'appuie sur la carte `afrique-1914`.

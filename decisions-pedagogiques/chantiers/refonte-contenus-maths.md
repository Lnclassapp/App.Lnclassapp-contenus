# Refonte des contenus de mathématiques

> Choix pédagogiques et leçons tirées de la rédaction, repris du journal du chantier `refonte-contenus-maths` de l'application ([dossier d'origine](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/refonte-contenus-maths)).
> Ouvert le 2026-10-29 · statut à la clôture : livré ([#362](https://github.com/Lnclassapp/App.Lnclassapp/pull/362) vers `Develop`, 2026-10-29), clos.

## Décisions prises en cours de route

| Date | Décision | Pourquoi | Promue en ADR ? |
|---|---|---|---|
| 2026-10-29 | Lot A : le schéma v3 refuse d'abord (5 questions, explanation 20-2000, 4 problèmes, 1 exercice par notion) ; le rapport donne alors le code `schema` au chemin de l'élément. Les raisons propres (`too_few_questions`, `lesson_exercise_count`…) restent dans l'adaptateur, pour un appel sans schéma. | Le moteur valide le schéma avant l'adaptateur ; les deux disent le même chemin. | Non |
| 2026-10-29 | Lot R : `essentials.sheet` devient `NOT NULL default {}` (l'ADR dit « non nul ») ; `{}` = notion sans fiche, exclue par `RevisionSheetQuery`. `SheetDocument` est remplacé par `StatementBlocks` (sujet en blocs, ADR-0115) et `CourseSheetTextHelper` par `Catalog::SheetTextHelper`, car encore utilisés. `/courses/:slug/fiche` répond 301 vers `#fiche-de-revision`. | Garder la validation des sujets en blocs et les vues cahier sans l'ancien code. | Non |
| 2026-10-29 | Alignement des raisons (CA-18) : l'import fait foi. Le schéma v3 ne compte plus les questions, les problèmes, l'exercice d'une notion ni la correction, et ne juge plus le fond des figures : l'adaptateur rend `essential_exercise_count`, `lesson_exercise_count`, `too_few_questions`/`invalid_count`, `blank`/`too_short`(nouveau)/`too_long`, `figure_invalid`. Le script rend le code de l'import pour tout le reste (`schema` quand le schéma refuse, qui masque alors l'adaptateur), et n'avertit que de ce que l'import ignore. Remplace la décision du Lot A ci-dessous. | Un fichier refusé par le script doit l'être par l'import pour la même raison ; test de parité. | Non (ADR §4.1 mis à jour) |
| 2026-10-29 | Lot A : `replace_draft` garde l'auteur de la leçon (le port n'a pas d'`author_id`) ; les séances de remédiation hors leçon dont la lacune disparaît deviennent ordinaires. | Pas de port à changer ; la base impose `remediation ⇔ lacune`. | Non |
| 2026-10-29 | Lot F2 : le point dérivé (Thalès) est une contrainte `{"point","on","parallel_to","through"}` recalculée à chaque tracé ; le volume du solide est affiché en `V ≈` sans unité ; le solide se recadre à chaque curseur (pas d'échelle fixe). | Aucun curseur sur geometry (Lot 0 bis) : le point déplaçable D commande E ; la sortie de `solid` reste lisible sans connaître le maximum du curseur. | Non (forme ajoutée à l'ADR §4.2) |
| 2026-10-29 | Correction solide : l'échelle est calculée une seule fois, sur le solide dont chaque dimension réglée par un curseur vaut son `max` (le contrôleur passe `controls` au module, dans l'objet de rappels) ; elle remplace « se recadre à chaque curseur » du Lot F2. | Le recadrage à chaque mouvement masquait l'effet du curseur de hauteur. | Non |
| 2026-10-29 | Lots P1+P2 : la bande des mesures de `geometry` passe sur deux colonnes et s'ajoute à la hauteur de la figure (le `viewBox` grandit) au lieu de prendre sur elle ; les curseurs de la pyramide et du cône de la leçon 9 ont des `max` resserrés (9/8 et 6/8). | Avec 6 longueurs, la bande prenait 188 px sur 320 : le triangle de Thalès sortait écrasé (vu sur la capture) ; l'échelle fixée sur le `max` rendait les solides trop petits. | Non |
| 2026-10-29 | Figures responsives (mesuré sur les 10 leçons, de 320 à 1 280 px) : rien ne débordait, mais le texte tombait à 8 px sur téléphone et montait à 26 px sur ordinateur. Le contrôleur agrandit le texte (`--figure-text`, de 1 à 1,4 selon la largeur affichée) ; la figure est limitée à 520 px ; sous 1 000 px son cadre s'amincit ; le canvas prend la hauteur de son dessin ; sur la droite graduée, des étiquettes trop proches se répartissent sur 2 rangs. | Une figure illisible sur téléphone ne sert à rien ; le format 4/3 laissait un grand vide sous les droites graduées. | Non |
| 2026-10-29 | Lot revues (6 revues + challenger) : `Figure` exige les paramètres de chaque sorte, min < max et des curseurs dans les bornes de la sorte (le navigateur ne reçoit plus une figure qu'il refuse) ; `NotDraft` à l'écriture devient `lesson_already_published` ; `stat_chart.js` borne ses valeurs ; jeton de génération dans `figure_controller` ; le script ne plante plus sur une méthode ou des figures mal formées ; la migration R compte ce qu'elle supprime et retire les variantes. | Constats vérifiés des revues ; aucun n'était une faille exploitable. | Non |

## Ce qui a dérapé

Les impasses, les hypothèses fausses, le temps perdu et sa cause. **Cette section est la plus utile du fichier** : c'est la seule trace de ce qu'il ne faut pas refaire.

- Lot A : le plan ne listait pas `import_error.rb` ni `run_import.rb` ; sans eux, aucun nouveau motif d'import (`format_retired`…) n'existe. Le champ du lot a été élargi en cours de route.
- Lot A : `saint_michel.rb` importe des leçons de Tle D au format 1, désormais retiré ; la démo `--activite` s'arrête avec un message clair. Le Lot P2 ne couvre que `lecons_completes.rb` (3e) : voir la dette.
- Lot R : retirés en plus du plan, car morts sans la fiche cahier : create/update_essential, essential_input, image_slot, helpers course_sheet_*, schéma `lnclass.essentials.v1`. Anciens tests système de la page v2 supprimés ; `course_catalog`, `boucle_pedagogique`, `import_flow`, `imports_end_to_end` migrés vers la fiche v3. Échecs préexistants : QuestionFillBlank/Numeric/Ordering/Matching (balisage du résultat), `figure_test` sans durée enregistrée, garde de migrations sans `origin/main` dans le worktree.

- Alignement des raisons (CA-18) : le test système CA-3 de `import_course_tree_test` attendait encore le message du schéma ; vu seulement en phase 5, car les tests système ne tournent pas à chaque lot. `teams/import_flow_test` (fichier de 20 Mo) a échoué une fois en suite chargée, vert seul deux fois : course au rendu de la modale.

## Dette laissée derrière

Ce qu'on a consciemment choisi de ne pas faire, et ce qu'il faudra reprendre.

| Quoi | Pourquoi reporté | Chantier de suivi |
|---|---|---|
| Rapport d'import : une leçon brouillon remplacée est comptée comme créée (pas de `courses_replaced`). | Le PRD ne le demande pas ; le journal applicatif trace désormais le remplacement. | — |
| CA-10 : aucun test ne crée de copie avant le réimport refusé pour prouver qu'elle reste intacte. | Le refus a lieu avant toute écriture (testé) ; le cas copie est indirect. | — |
| La migration R retire les lignes des images sans purger les octets du service de stockage. | Base remise à zéro par le porteur ; aucun fichier en production. | — |
| Rejet en bloc (format retiré) : le message n'apparaît pas dans la modale d'import, seulement dans la liste et le rapport (vu par le challenger). | Comportement antérieur du rejet en bloc, hors périmètre. | À ouvrir si gênant |
| `bin/tester-pr --activite` (`saint_michel.rb`) s'arrête : ses 18 leçons de Tle D, toutes matières, sont au format 1 retiré. | Le pilote ne réécrit que les mathématiques de 3e. Les autres matières attendent leur propre gabarit. | Réécriture v3 des leçons de Tle D, à ouvrir |

## Annexe : `validation-enseignant.md`

### Validation enseignant — les 10 leçons pilotes de 3e

> Lots P1 et P2. Chaque leçon a été écrite par un agent auteur, puis relue par un agent relecteur indépendant qui a refait tous les calculs. Aucune bonne réponse n'était mal marquée. Les relecteurs ont corrigé 40 défauts au total, tous dans des corrections, des pièges ou des descriptions de figure. Ce qui reste ci-dessous, c'est ce qu'un enseignant doit trancher : la conformité au programme DPFC 2026-2027, que l'IA ne peut pas garantir.

| # | Leçon | Défauts corrigés à la relecture | À trancher par l'enseignant |
|---|---|---|---|
| 1 | Calcul littéral | 4 | Factorisation complète, ex. F = 4(x−1)(x+2) : quel niveau d'exigence ? 101² et 99² − 1 par identités remarquables : est-ce l'usage attendu ? Le bénéfice pour 0 caisse vendue (`exercises[2]`, question 6) est un contexte peu réaliste. |
| 2 | Propriétés de Thalès | 5 (dont 3 `\neq` cassés par l'échappement JSON) | La notion 3 sur le non-parallélisme (par contraposée) est-elle au programme, avec quel vocabulaire ? La réciproque demande « les points dans le même ordre » : est-ce la formulation attendue ? Papillon et agrandissement-réduction ne sont pas traités. |
| 3 | Racines carrées | 3 | Rendre rationnel un dénominateur a/√b seulement, sans conjugué : est-ce le périmètre du programme ? Comparer deux racines en passant par les carrés : est-ce une règle admise ? |
| 4 | Triangle rectangle | 6 | Les relations métriques (dont AB × AC = AH × BC), cos² + sin² = 1, tan = sin/cos et les valeurs exactes à 30°, 45° et 60° sont-elles au programme ? La leçon ne contient aucun calcul d'angle à la calculatrice. |
| 5 | Calcul numérique | 4 | Le contenu retenu est-il le bon (puissances de 10, écriture scientifique, encadrement et arrondi, ordre de grandeur) ? Valider la définition de l'ordre de grandeur et la formule « valeur approchée à 0,01 près ». La leçon pose 1 Go = 10⁹ octets. |
| 6 | Angles inscrits | 7 (dont 1 calcul faux dans une correction) | Peut-on résoudre des équations comme 5x = 2(x + 24) avant la leçon 8 ? La mesure d'un arc et le cercle circonscrit au triangle rectangle sont-ils au programme ? Les figures sont fixes : la sorte `geometry` n'a pas de point qui glisse sur un cercle. |
| 7 | Vecteurs | 0 | La colinéarité par x·y′ = x′·y et le produit k·u sont-ils au programme ? « (AB) // (CD) » inclut-il le cas des droites confondues ? Valider la formulation « AB = DC si et seulement si ABCD est un parallélogramme ». Norme et milieu ne sont pas traités. |
| 8 | Équations et inéquations dans ℝ | 4 | Attend-on la notation des intervalles (]−∞ ; a], [0 ; 20[) en 3e, ou seulement la droite graduée ? Systèmes et x² = a ne sont pas traités. |
| 9 | Pyramides et cônes | 6 | L'aire latérale du cône (πrg) et celle de la pyramide régulière (apothème) sont-elles au programme ? La sorte `solid` ne trace ni l'apothème ni la génératrice. |
| 10 | Statistique | 1 | Médiane, effectifs cumulés, classe modale et moyenne par centres de classes sont-ils au programme ? Faut-il garder `exercises[1]`, question 4 (l'angle d'une classe dans un diagramme circulaire) ? |

**Tranché le 2026-11-14** par le validateur pédagogique, à la place de l'enseignant : décisions dans [`validation-pedagogique-agent/decisions/mathematiques-college.md`](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/validation-pedagogique-agent/decisions/mathematiques-college.md) (ADR-0135).

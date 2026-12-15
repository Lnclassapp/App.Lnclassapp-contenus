# lecons-4eme

> Choix pédagogiques et leçons tirées de la rédaction, repris du journal du chantier `lecons-4eme` de l'application ([dossier d'origine](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/lecons-4eme)).
> Ouvert le — · statut à la clôture : —.

## Décisions prises en cours de route

| Date | Décision | Pourquoi | Promue en ADR ? |
|---|---|---|---|
| 2026-11-14 | Lots redécoupés : A = rang 1 seul (au lieu des rangs 1 et 2) | Une limite de quota a coupé 7 agents et la machine a redémarré : on met à l'abri ce qui est relu | Non |
| 2026-11-14 | `db/seeds/standard/jeu.yml` reçoit la leçon 1 de chaque matière de 4ème (en fin de liste) et `PRD_COUPLES` passe de 55 à 61 | `StandardTestSet` refuse un couple v3 oublié : sans cela, le semis standard et `standard_manifest_test` échouent. En fin de liste, les 27 premières leçons du test d'activité ne changent pas | Non |
| 2026-11-14 | Lots redécoupés une seconde fois : B = rang 2 seul, C = rangs 3 à 5 | Seconde limite de quota : 7 rédacteurs du rang 3 et plus arrêtés ; le rang 2, relu, est mis à l'abri | Non |
| 2026-11-14 | Districts sans distinction « ordinaires / autonomes » en HG L2 et L4 | La présentation « 12 ordinaires, 2 autonomes » est probablement dépassée depuis la réforme de 2021 ; option prudente : 14 districts dirigés par des gouverneurs nommés | Non |

## Ce qui a dérapé

- **Limite de quota**, deux fois (au rang 2, puis aux rangs 3 à 5) : 7 agents arrêtés à chaque fois, repris après la levée sans perte de fichier.
- **Figure jamais citée** (SVT L1, courbe de masse) : `valider.rb` l'accepte, le test d'affichage la refuse (« absente de la page ») ; retirée. Contrôle ajouté à la main sur les fichiers suivants.
- **Corrections réduites à un squelette** (« Étape 1 — Lire. Étape 2 — … ») dans des sujets d'HG : 17 étoffées à la relecture ; consigne ajoutée aux rédacteurs suivants.
- **Références de rang** (« les deux premières propositions ») encore produites par les rédacteurs : retirées à chaque relecture.

## Dette laissée derrière

| Quoi | Pourquoi reporté | Chantier de suivi |
|---|---|---|
| `valider.rb` ne contrôle pas les sujets | Chantier de contenu | À ouvrir (déjà noté en 3ème, Tle C, 1ère) |
| Planche de l'appareil génital masculin absente (`plate`) | Nouvelle sorte de figure : du code | Demande de sorte |
| Option « sans mesures » de `geometry` (bandeau de longueurs et de rapports inutile en PC) | Du code | Demande de moteur |
| Sortes de figure absentes : prisme, disque de Newton, phases de la Lune, aimant, bobine, cube et pavé aux arêtes cachées en pointillés | Nouvelles sortes : du code | Demande de sorte |
| Leçons de rang 6 et plus en 4ème ; 6ème et 5ème vides | Demande limitée aux 5 premières | Chantiers suivants |

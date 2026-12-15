# lecons-6eme

> Choix pédagogiques et leçons tirées de la rédaction, repris du journal du chantier `lecons-6eme` de l'application ([dossier d'origine](https://github.com/Lnclassapp/App.Lnclassapp/blob/911068d7ed244cc321fe5602d0b809341a70ff6f/docs/chantiers/lecons-6eme)).
> Ouvert le — · statut à la clôture : —.

## Périmètre

Rangs 1 à 5 de la progression DPFC 2026-2027 de 6ème, en Mathématiques, Français, Physique-Chimie, SVT,
Histoire-Géographie et EDHC : 30 leçons, rangées dans `docs/contenus/lecons-traitees/6eme/<matière>/`.

## Décisions prises en cours de route

| Date | Décision | Pourquoi | Promue en ADR ? |
|---|---|---|---|
| 2026-11-13 | Les couples `6eme/<matière>` sont ajoutés à la fin de `lecons:` dans `db/seeds/standard/jeu.yml` | Sans eux, `StandardTestSet` refuse le manifeste (`couple_missing`) ; en fin de liste, les 27 premières leçons du test d'activité ne bougent pas | Non |
| 2026-11-14 | `PRD_COUPLES` du test du manifeste suit le nombre de couples (57 au lot A, 59 au lot B ; 65 après la fusion de Develop, qui apporte les 6 couples de 4ème ; 67 au lot C) | Le test compte les couples du jeu standard | Non |

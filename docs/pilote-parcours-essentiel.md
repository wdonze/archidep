# Pilote : parcours essentiel (issue n° 2), u01 et u03

Branche `claude/fervent-tesla-8ehivk`, décembre 2026. Format : `docs/format-contenu.md` § « Parcours essentiel ».

## Ce qui change pour l'élève

| | Avant | Pilote |
|---|---|---|
| Exercices de leçon (u01 / u03) | 39 / 39 | 27 / 29 essentiels (+ renforts après une erreur) |
| Mini-jeu | 10 tours, obligatoire avant le quiz | facultatif, « Continuer » le saute |
| Quiz | 17 / 17 questions | 12 tirées, au moins une par notion |
| **Réponses obligatoires par passage** | **66 / 66** | **39 / 41 (−40 %)** |

Aucun exercice supprimé, aucun `id` changé : 22 exercices passent `"role": "pratique"` (renfort, défi du jour). Une sauvegarde existante garde ses leçons faites ; le quiz reste au seuil de 80 %.

## Choix des essentiels

Par leçon, 5 ou 6 exercices : d'abord les terminaux (le geste du cours), puis un exercice de compréhension par notion (schéma, ordre, qcm sur un piège du cours : `git init` dans le dossier personnel, `rm` sans corbeille…). En « pratique » : les associations et vrai/faux redondants avec un autre exercice de la même notion, les variantes (`parsons` après deux terminaux, `predire` sur la même commande).

| Leçon | Pratique |
|---|---|
| u01-l1 | e4 tri, e6 vf |
| u01-l2 | e2 tri, e6 assoc |
| u01-l3 | e4 predire, e7 vf |
| u01-l4 | e5 parsons, e7 assoc |
| u01-l5 | e1 ordre (Vim), e3 EDITOR, e4 schéma PATH, e8 permissions |
| u03-l1 | e6 vf, e8 vf |
| u03-l2 | e2 tri, e7 assoc |
| u03-l3 | e6 predire, e8 vf |
| u03-l4 | e3 qcm, e8 vf |
| u03-l5 | e6 assoc, e8 vf |

## À arbitrer (William)

1. Généraliser `jeuxFacultatifs` à tout le cours (`config.json`) ou unité par unité ?
2. Quiz tiré (différent à chaque essai) ou sous-ensemble fixe ?
3. Un mode « Complet » (tous les exercices) dans Profil : maintenant ou plus tard ?
4. Le choix des essentiels ci-dessus.

## Tests

`valider-contenu.py` (rôles connus, un essentiel par notion, tirage couvrant), `test-parcours.py` § « Parcours essentiel » (leçon courte, renfort sur la bonne notion, quiz tiré, mini-jeu sauté avec quiz accessible), `tester-exercices.py` teste toujours tous les exercices.

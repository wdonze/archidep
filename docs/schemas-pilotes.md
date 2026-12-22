# Schémas pédagogiques — branche pilote

Objectif : expliquer les mécanismes plutôt que faire animer des icônes. Aucun changement de progression, d'identifiant de carte/question, de dépendance, de service worker ou de configuration.

## Périmètre
- u01-l3-c1 : arbre + répertoire courant.
- u02-l3-c2 : séquence SSH, distinction entre actions locales et messages réseau.
- u03-l2-c1 : copie de travail, index, dernier commit, avec versions persistantes.
- u07-l5-c1 : réseau, deux interrupteurs et quatre résultats simulés.
- u08-l5-c1 : pipeline et stderr avec données réelles.
Les anciennes fiches et questions SVG ne sont pas migrées. Le champ `schema.presentation` est optionnel et n'est utilisé que par `schemaAnime`. Les anciennes données SVG restent présentes (compatibilité et repli), les exercices de repérage continuent d'utiliser `schemaSVG`.

## Format
Dans une carte ou une fiche qui contient déjà `schema`, ajouter `schema.presentation` :
- `type` : arbre, sequence, etats, reseau ou flux.
- `elements` : liste de composants avec `label`, `sous` facultatif.
- `etapes` : liste avec `texte` (explication enrichie), et les champs décrits ci-dessous.
Les valeurs dans le schéma restent du texte, pas du HTML ; les vraies commandes ne sont jamais exécutées.

| Type | Champs des éléments / présentation | Champs d'une étape |
|---|---|---|
| arbre | id, niveau (0–5) | actif (id), commande, resultat |
| sequence | deux ou plusieurs acteurs | de et a (indices 0-based ; mêmes indices = action locale), message |
| etats | zones | commande, valeurs (une par zone), actifs (indices) |
| reseau | composants ; interrupteurs facultatifs (labels) | valeurs, liens (une flèche entre composants), actifs, succes (bool), resultat, reglages si interrupteurs (booléens ; toutes les combinaisons) |
| flux | processus, entree pour les composants après le premier ; commande globale | valeurs (null = en attente), actifs, erreur facultative (stderr) |

Exemples de référence : les cinq cartes ci-dessus. Tous les états sont déterministes, reviendront correctement en arrière et sont rejouables. Le rendu est HTML/CSS sans coordonnées fixes. Le SVG historique bénéficie aussi de marqueurs uniques, d'une flèche de trajet actif et de délais de lecture adaptés au texte.

## Généralisation (décembre 2026)
Les cinq pilotes ont été relus à 320, 390 et 680 px, en clair et en sombre : navigation ◀ / ↺ Début / Suivant ▶ qui tient à 320 px, valeurs longues sous leur libellé, récits avec les commandes en code et les analogies du cours. Tous les schémas animés des unités u01 à u10 (cartes, fiches, cartes de boss) ont ensuite reçu une présentation, sauf les graphes de commits (u03 : photos, fusions) et la carte de l'île (u01), qui restent en SVG. Identifiants et nombre de cartes inchangés. Champs ajoutés au moteur : `statut`, `legende` (présentation), `icone` et `sous` (éléments d'un arbre). Le texte enrichi comprend désormais l'italique `*…*` (hors code). Format court : `docs/format-memo.md` § « Présentation adaptative ».

## Reprise par Claude
1. Examiner le diff et ouvrir les cartes en aperçu, par ex. `?ex=u01-l3-c1` (ou passer par `?dieu`).
2. Vérifier à 320, 390 et 680 px, en clair/sombre et au clavier ; ajuster le design si nécessaire.
3. Migrer les fiches correspondantes puis les autres cartes par famille ; garder les anciens identifiants et le nombre de cartes.
4. Ne pas migrer les questions SVG cliquables avec ce format sans ajouter un contrat de réponse testé.
5. Pour le modèle commun, reporter le moteur CSS/JS et le validateur ; utiliser des exemples génériques plutôt que les données ArchiDep.
6. ✅ Corrections de contenu de l'audit, faites en décembre 2026 contre les supports : Ed25519 ne fait que signer (le chiffrement asymétrique du cours, c'est RSA) ; adresses inventées passées dans les plages réservées à la documentation (`192.0.2.x`, `198.51.100.x`, `203.0.113.x`), signalées dans la fiche « adresse IP », et un vrai exemple public (`8.8.8.8`) dans le tri ; PostgreSQL sous Docker Desktop (variables `POSTGRES_*`, table seule à créer, prompt `#` du superutilisateur du conteneur) ; `sudo` sans mot de passe : le durcissement conseillé en production ; SFTP dans l'ordre du schéma du cours (nouvelle session, `sshd` qui retourne attendre, puis `server.js`, `schema.sql`, `node_modules`).

## Tests
```sh
python3 tools/valider-contenu.py
python3 tools/tester-schemas.py
python3 tools/tester-exercices.py
python3 tools/test-parcours.py
```
Le test dédié parcourt les états, la navigation et les interrupteurs réseau, vérifie les débordements des conteneurs sur trois largeurs/thèmes et les identifiants de marqueurs SVG. Il est ajouté à la CI. Relecture visuelle humaine toujours nécessaire : un test de dimensions ne prouve pas la clarté pédagogique.

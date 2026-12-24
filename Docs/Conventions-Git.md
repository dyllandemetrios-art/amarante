# Conventions Git d'Amarante

## Commits
- Titre : `type(zone) : résumé à l'impératif`, 60 caractères au plus.
- Types : ajout, correction, retrait, réglage, texte, niveau, son, doc, outil.
- Zones : prologue, madeleine, hospice, combat, pause, manette, son, carte, docs.
- Corps : ce qu'on voit en jeu, puis une ligne « Testé : oui » ou « Testé : non ».
- Exemple : `retrait(combat) : retire l'ancien combat et le combat V2`.

## Tags
- `lotNN` : fin d'un lot (ex. `lot18`).
- `avant-<sujet>` : point de retour avant un gros changement (ex. `avant-refonte-combat`).
- `jalon-<nom>` : étape importante (ex. `jalon-soutenance`).

## Branches
- `joueur/<sujet>` : travail de Dyllan.
- `agent/<sujet>` : travail d'une IA (Claude ou Codex).
- `main` est toujours jouable. On n'y fusionne qu'après le test de Dyllan.

## Règles
- Un push = une idée.
- Aucun fichier à licence inconnue. Les packs tiers restent hors du dépôt (voir `.gitignore` et `Docs/Reports/Licences-Content.md`).
- Le jeton `SecurityToken` de `Config/DefaultEngine.ini` est vidé dans la version publiée.
- Adresse de commit : l'adresse « noreply » de GitHub.

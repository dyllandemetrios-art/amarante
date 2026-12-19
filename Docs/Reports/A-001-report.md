# A-001 : carte de certification et point de retour

## Contrôle du 30 novembre 2026

Statut du ticket : **ouvert**. Contrôle technique : **PASS**. Le commit et le verdict de Dyllan manquent.

### État Git initial
- Branche `chore/a-001-point-de-retour`, créée plus tôt le 30/11. Dernier commit : `6387a45`.
- 44 fichiers de la carte déjà préparés (index Git), sans commit.
- Autres changements, laissés à part : `.gitattributes`, `.gitignore`, `CLAUDE.md`, fichiers non suivis dans `.claude/`, `.codex/` et `Docs/`, et `Content/EuropeanBeech/`.
- Aucun dépôt distant configuré.
- Un essai de commit par Claude a été refusé (interdiction dans `.claude/settings.json`).

### Carte réellement ouverte
- `/Game/Amarante/Maps/Prototype/L_Prototype_Certification`, Unreal 5.8.4.
- Ouverte au départ : `Lvl_ThirdPerson`, sans jeu en cours ni changement non enregistré.

### Acteurs et références
- 28 acteurs chargés. Le périmètre contient 28 External Actors et 15 External Objects.
- `PlayerStart_Prototype` : position X -6800, Y 0, Z 120.
- Mode de jeu propre à la carte : `BP_ThirdPersonGameMode`.
- Base du tutoriel présente : 12 `GB_TUT_*`, 5 `ANCHOR_TUT_*`, `NAV_Tutorial`. Aucun `ANCHOR_CERT_*`.
- L'Organiseur montre aussi les dossiers `Lighting` et `Playground` à part. Ils ont été laissés tels quels.
- Seule référence directe vers `/Game` : `BP_ThirdPersonGameMode`. Ses dépendances `/Game` (`Characters`, `Input`, `ThirdPerson`) étaient suivies et sans changement au contrôle Git précédent. Aucune référence à EuropeanBeech trouvée.

### Tests exécutés
- Historique du journal : enregistrement à 18:06:03, fermeture de l'éditeur à 18:06:41, puis relance. La carte a été rouverte ensuite, à 19:25 (heure locale).
- Ouverture de la carte, passage sur `Lvl_ThirdPerson`, puis réouverture : 28 acteurs et le PlayerStart retrouvés.
- Vérification de carte au journal après réouverture : 0 erreur, 0 avertissement.
- Aucun enregistrement : Unreal ne signalait aucun changement.
- Non testés : jeu en PIE (ticket A-002), compilation des Blueprints, build, récupération du commit.

### Fichiers et LFS
- Empreintes des 44 fichiers identiques avant et après l'intervention.
- 44 fichiers préparés, 0 hors carte. Les 44 pointeurs LFS correspondent aux fichiers sur le disque.

### Captures (dans `%LOCALAPPDATA%\UnrealEngine\5.8\Saved\VibeUE\Captures`, hors du dépôt)
- `capture-window-20261130-192546.png` : nom de la carte, Organiseur et PlayerStart. **Limite :** la vue 3D de cette image n'est pas à jour (géométrie différente de la carte).
- `capture-editor-20261130-192550.png` : vue 3D correcte du greybox.

### Modifications effectuées
- Aucun asset ni réglage modifié. Dans l'éditeur : carte ouverte changée, PlayerStart sélectionné, vue rafraîchie.
- Blueprints touchés : **aucun**. `BP_ThirdPersonGameMode` est seulement référencé : il définit les classes utilisées au lancement du jeu.
- Documents : ce rapport et les résultats du relais.

### Reste à faire
1. Dyllan fait le commit des 44 fichiers déjà préparés :
   `git commit -m "chore(A-001): point de retour de la carte de certification"`
2. Test : `(git show --name-only --pretty=format: HEAD | Where-Object { $_ }).Count` doit afficher 44.
3. Pour retrouver le commit : `git log --oneline -- "Content/Amarante/Maps/Prototype/L_Prototype_Certification.umap"`
4. Dyllan donne son verdict.

Le commit sera local, sur le même disque. La récupération dans une copie de test n'est à faire que si la certification demande de la démontrer.

## 30 novembre 2026 : verdict de Dyllan
- Verdict : **A-001 validé** (message de Dyllan).
- Contrôle Git après le verdict : **commit absent**. Le dernier commit reste `6387a45` et les 44 fichiers sont seulement préparés.
- Statut : validé par Dyllan, **point de retour à créer** pour remplir le critère « Terminé quand ».
- Correction : `git lfs ls-files` compte aussi des fichiers préparés. Il ne prouve pas qu'un commit existe. Utiliser `git log -1 --oneline` et le compte par `git show`.

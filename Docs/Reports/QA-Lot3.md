# QA du lot 3 : Madeleine et moine (7 décembre 2026)

## Verdict

**FAIL, sur un seul point du lot : Vidal ne reste pas au sol.** Il tombe, se relève, retombe.

- Les parcours vont tous jusqu'à l'écran de fin.
- Un défaut du lot 2 a été trouvé au passage (voir « Hors lot 3 »).

## À corriger

### 1. La chute de Vidal boucle (FAIL)

- Dans `LS_Madeleine_V2`, l'animation `MM_Death_Front_01` dure 1,1 s.
- Sa section (le bloc sur la piste) va de l'image 96 à l'image 210, soit 3,8 s. L'animation recommence donc.
- Hauteur de sa tête en jeu : 119 cm à 3,5 s, 82 à 3,9 s, **156 à 4,3 s**, 74 à 5,2 s, **134 à 5,6 s**, 76 à 6,4 s.
- Même résultat sur deux parcours.
- Captures `03` (il tombe) et `04` (il est de nouveau debout).
- Piste proposée, non essayée : raccourcir la section à la durée de l'animation et garder la dernière pose.

### 2. Lot 2 : on peut marcher pendant le réveil (FAIL, hors lot 3)

- Environ 2 s après le réveil, le personnage a marché de 12000,7875 à 11817,7742. La scène dure 10 s.
- Vu dans les parcours. Le rapport du lot 2 dit que le joueur ne bouge pas.
- Cause lue dans `BP_AmaranteChute` : 0,8 s après la téléportation, le nœud `Reset Ignore Move Input` annule tous les blocages, dont celui de `BP_AmaranteReveil`.
- Aëlya est masquée à ce moment : on déplace un personnage invisible.

## Points demandés

### Parcours

- **PASS, voie A.** Écran de fin : « Fin du prologue. Aelya ne se souvient plus. » à 79 s.
- **PASS, voie B.** Même écran à 100 s.
  - Le vrai dialogue d'Amat a été joué : touche E, puis « Laisse-la ouverte ». Porte ouverte, déplacement rendu.
  - Une capture par le garde à 20 s, puis « Reprendre » et réussite.

### Madeleine, nouvelle version

Séquence lue en jeu : `LS_Madeleine_V2`, 7 s. Joueur bloqué pendant la scène, libre à la fin.

- **PASS, Dolça s'approche.** De 10150,15420 à 9790,15300. Elle n'est pas cachée par Aëlya (captures `01`, `02`).
- **PASS, Amat va vers Aëlya.** De 10230 à 9930 en X. Que cela se lise comme « Vidal le pousse » reste à juger par Dyllan.
- **FAIL, Vidal tombe.** Voir « À corriger ». Depuis la caméra par défaut, il est en plus en partie caché par Amat.
- **PASS, poutre.** Hauteur de 650 à 40 cm (capture `05`).
- **PASS, pan de mur.** Hauteur de -400 à 150 cm (captures `05`, `06`).
- **PASS, famille ensevelie.** Les trois silhouettes finissent à -400 cm (sous le sol), les trois décombres entre 40 et 70 cm.
  - À l'écran, la famille est surtout cachée par le mur. Le mot « ensevelie » est à juger par Dyllan.
- **PASS, chemin vers l'est libre.** Après la scène, marche de 10006 à 10493 sans blocage (capture `07`).

### Touche G

- **PASS, G tenue.** Tenue 6,99 s sur 7,01. Texte : « Tu serres sa main jusqu'au bout. La foule l'emporte quand même. » (capture `07`).
- **PASS, G non tenue.** Tenue 0 s. Texte : « Ta main s'ouvre. La foule l'emporte. » (capture `08`).
- **NON VÉRIFIÉ** : gâchette de manette, mode bascule.

### Ancienne version (`bNouvelleVersion` décoché)

- **PASS.** `LS_Madeleine`, 4 s, « La foule se referme. La main de Dolça lâche la tienne. »
- Le pan de mur et les décombres restent cachés. Écran de fin atteint (capture `09`).

### Moine blanc

- **PASS.** Visible **2,50 s** après la première touche, puis caché (4 parcours).
- Il est à l'écran, près du bord droit dans le cadrage du test (capture `10`).
- Son socle est bien masqué.

### `bCombatActif` décoché

- **PASS, parcours complet jusqu'à la fin** (75 s). Épée, ribaud et moine du combat cachés.
- La chute se déclenche par la zone. Le texte « un moine en blanc te regarde » s'affiche, avec un moine blanc sur socle au loin (capture `11`).
- Réglage changé sur l'acteur en cours de jeu, puis `AppliquerMode` (la fonction appelée au démarrage).

### `bPoursuiteActive` décoché

- **PASS.** Pas de plan de face, ancien tracé direct, écran de fin atteint. Madeleine atteinte à 22 s au lieu de 32 s.
- Réglage changé en cours de jeu, puis `AppliquerTrace`.

### Version enregistrée (Dolça déplacée)

- **PASS.** Tous les parcours ont été joués sur la version enregistrée. Dolça est visible et la scène va au bout.

### Journaux

- **PASS pour les Blueprints d'Amarante.** Aucune erreur d'exécution dans `Saved/Logs`.
- Deux erreurs de compilation dans `PWL_Light_Manager/BP_Lighting_Manager` (pack externe), déjà signalées : « In use pin Film Grain Texel Size no longer exists ».
- Journaux de la build `Mandat-Lot3` : 0 ligne d'erreur. Journal de fabrication : `BUILD SUCCESSFUL`.

### Build

- **NON VÉRIFIÉ.** La QA n'a pas lancé la build ni regardé la scène dedans.

## Limites du test

- Le jeu a été joué dans l'éditeur, par un pilote automatique.
- Touches simulées : E, G, Maj gauche, clic gauche.
- Les déplacements sont envoyés au personnage, pas par les touches ZQSD.
- Les boutons (dialogue, Reprendre) sont déclenchés par le test, sans clic.
- Le pilote téléporte le personnage à certains endroits (capture forcée, Amat, combat).
- Le ressenti de la scène n'est pas jugé.

## Incident de la QA, à connaître

- **L'outil Python de l'éditeur enregistre les fichiers modifiés avant chaque appel.**
- Pendant le test de l'ancienne version, `CERT_Madeleine_Reglage` a donc été enregistré décoché (17:58:28), puis recoché (17:59:58).
- Vérifié après rechargement depuis le disque : `bNouvelleVersion` = coché, 7 s, même texte.
- Le fichier de cet acteur a été réécrit : `Content/__ExternalActors__/Amarante/Maps/Prototype/L_Prototype_Certification/4/GY/FMTRPBH1KXJB7500KSM8F9.uasset`. Aucun autre fichier de `Content` ou `Config` n'a changé.
- À ajouter aux « Pièges actifs » de `REPRISE.md`.

## Vu en passant

- Le cube à écouter de l'hospice est masqué tant que `bReveilAllonge` est coché. C'est voulu par le lot 2, mais le souvenir de la fiche F-003 n'est plus jouable. À décider par Dyllan.
- « Objectif : fuir vers la Madeleine » reste affiché après la Madeleine, pendant le combat.

## Captures

Dossier : `Saved/QA-Lot3/` (11 images, numérotées comme ci-dessus). Ce dossier n'est pas suivi par Git.

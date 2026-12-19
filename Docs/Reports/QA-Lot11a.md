# QA du lot 11a : rue et cour (8 décembre 2026)

## Verdict actuel, après le correctif : PASS

- **La famille ne s'arrête plus et ne réapparaît plus immobile.**
- PASS dans l'éditeur seulement. La build et le jeu à la main restent NON VÉRIFIÉS.
- Le premier passage (FAIL) est gardé plus bas, pour mémoire.

## Deuxième passage : méthode

- Éditeur redémarré par l'auteur, rien à enregistrer. Même pilote, mêmes limites.
- Réglages décochés dans la partie en cours seulement.
- Journaux détaillés (dossier temporaire) : `C:\Users\Boite\AppData\Local\Temp\claude\s\002790971664\scratchpad\qa11a\` (`R1.txt` à `R3.txt`).
- Les parcours complets sont relevés par le pilote, pas dans ces fichiers.

## Allers-retours dans la cour

- PASS, « barrer » : X 1750, X 1000, deux visites avant l'attaque, deux après. `avec=True` partout, `suivi_perdu` 0, `doublon` 0 (`R1`). Capture `161623`.
- PASS, « laisser ouverte » : même parcours, 0 perte, 0 double (`R2`).
- PASS, sans parler à Amat : rien ne part avant l'attaque, même à X 2200. Départ à l'attaque, puis deux retours dans la cour sans perte (`R3`).
- PASS : retour avant X 1550, le défaut du premier passage ne se reproduit pas.

## Reprendre et Recommencer

- PASS : saisie ratée, `CAPTURE a (3039, 14999)`, Reprendre, saisie réussie. La famille est toujours là.
- PASS : capture par le garde après l'attaque (3830, 14844), Reprendre, la famille suit.
- PASS : Recommencer depuis la pause, après « barrer » et après « ouverte ». Départ à (-1850, 15000), famille à la maison, barre debout, porte fermée.
- PASS : Recommencer depuis l'écran de fin, même état.

## Porte

- PASS : avant le choix, la barre est debout près d'Amat. Capture `161433`.
- PASS : « barrer », la barre se pose en travers de la porte. Capture `161441`.
- PASS : « laisser ouverte », la barre disparaît, la porte va contre le mur, le voisin apparaît.
- PASS : voisin bien visible dans l'ouverture. Capture `161815`. Vu du côté escalier, en partie derrière Aëlya (`161659`).
- Quand Aëlya est juste devant l'ouverture à l'image, son corps cache le voisin (`161705`, `161712`). Il suffit de tourner la caméra.

## Parcours complets jusqu'au réveil et à l'écran de fin

- PASS : voie A (« barrer »), avec allers-retours, capture, Reprendre, retour dans la cour après l'attaque. `suivi tenu jusqu'a la Madeleine, perdu=0 doublon=0`.
- PASS : voie B (« laisser ouverte »), même contenu, `perdu=0 doublon=0`.
- PASS : sans parler à Amat, par la grand-rue, jusqu'à `ecran de fin`.

## Réglages décochés

- PASS : `bPNJAjoutes` et `bPoursuiteActive`, voie A jusqu'à la fin.
- PASS : `bCombatActif` et `bPNJAjoutes`, voie B jusqu'à la fin.
- PASS : `bFamilleSuit`, voie A jusqu'à la fin. Personne ne suit, Vidal, Dolça et Amat restent dans la cour jusqu'à la Madeleine.
- NON VÉRIFIÉ : `bDepartApresChoixAmat` décoché.

## Avis sur le nouveau comportement (`bDepartApresChoixAmat`)

- **Aucun blocage trouvé en partant sans parler à Amat.** La grand-rue reste ouverte et la partie va au bout.
- La voie des cours reste fermée sans réponse « ouverte ». C'est voulu.
- La famille apparaît à l'attaque, derrière Aëlya, vers (2775, 14999). Le premier écran d'attaque s'affiche au même instant. L'image juste après n'a pas été regardée.
- La décision reste à Dyllan : le canon ne dit pas quand la famille part.

## À savoir (non bloquant)

- « Parler à Amat » s'affiche dans la cour alors qu'Amat suit Aëlya et que sa place est vide. Capture `161815`.
- Cela arrive sans réponse, et aussi après une réponse. La « limite connue » du rapport ne cite que le cas sans réponse.
- Sans réponse, on peut encore choisir après l'attaque. Testé avec « ouverte » : la porte s'ouvre, la grand-rue se ferme, les cours s'ouvrent, Aëlya les atteint.
- NON VÉRIFIÉ : reparler à Amat pour changer une réponse déjà donnée.

## Journaux et état du projet

- 0 « Accessed None », 0 erreur de Blueprint.
- 5 lignes `Error:` : tests du moteur au démarrage et connexion MCP.
- Projet non modifié par la QA : 1175 fichiers identiques avant et après le deuxième passage.
- Jeu arrêté, rien à enregistrer, `Reglages.sav` inchangé.

## Reste non vérifié

- Jeu à la main, manette, build `Mandat-Lot11a-c`.
- Durée réelle et ressenti.
- Image de Jacobus et de la chute.

---

## Premier passage, avant le correctif : FAIL (historique)

### Verdict : FAIL

- **FAIL : revenir dans la cour après le départ, même après l'attaque, arrête le suivi de la famille.**
- Tout le reste de la demande est PASS dans l'éditeur, avec les limites en bas.

### Méthode

- Éditeur ouvert sur `L_Prototype_Certification`, rien à enregistrer au départ.
- Déplacements pilotés par script. E, clic d'attaque et Maj sont des touches simulées.
- Boutons du dialogue, Reprendre et Recommencer déclenchés par script, pas à la souris.
- Réglages changés dans la partie en cours seulement. Rien n'est enregistré.
- Captures dans `Saved/VibeUE/Captures/` (nom commençant par `capture-game-20261208-`).
- Journaux détaillés (dossier temporaire) : `C:\Users\Boite\AppData\Local\Temp\claude\s\002790971664\scratchpad\qa11a\` (`T1.txt` à `T5.txt`).

### 1. Retour dans la cour

#### FAIL : après l'attaque

- Parcours à pied : cour, choix « barrer », départ, attaque, saisie réussie, retour dans la cour.
- Porte de la cour, famille encore là : `RETOUR` à (1434, 15141), `avec=True`.
- En entrant dans la cour, à (1389, 15409) : `avec=False courDolca=True courVidal=True courAmat=True attaque=True`.
- On voit Vidal sur l'escalier, Dolça assise et Amat, tous immobiles. Capture `154452`.
- Même résultat avec « laisser ouverte » : bascule à (1392, 15402).
- Même résultat sans avoir parlé à Amat : bascule à (1390, 15420).
- En ressortant, la famille réapparaît à la porte et suit de nouveau (`avec=True`).

#### FAIL : après le départ, avant l'attaque

- La famille arrête de suivre dès qu'Aëlya revient à X 1550, **dans la rue**, avant la cour. Relevé : (1547, 15123).
- Vidal et Dolça sont de nouveau sur l'escalier. Capture `154411`.
- Sur cette capture, le texte « Ils fuient ensemble » est encore affiché.
- Elle repart quand Aëlya repasse X 1550. Chaque aller et retour la fait disparaître puis revenir.
- Le rapport du lot présente ce retour comme PASS. Il ne répond pas au critère demandé ici.

#### Cause (lue dans `BP_AmaranteFamille`, fonction `Surveiller`)

- « La famille est partie » est recalculé à chaque image, selon la position.
- Avec `bPasDeDepartDansLaCour` coché, être dans la cour annule le départ, même après le choix et après l'attaque.
- Après le choix d'Amat, c'est un défaut ajouté par le lot 11a.
- Sans choix d'Amat, et avant l'attaque dans la rue, la règle vient du lot 10.
- Proposition, non testée : une fois que la famille suit, la garder jusqu'à la Madeleine. L'exception « cour » ne doit empêcher que le premier départ.

#### PASS : le reste du retour dans la cour

- Jamais deux Dolça ni deux Vidal visibles en même temps que la famille qui suit : compteur `doublon` à 0 sur les 5 essais.
- Entrer et sortir 3 fois avant le dialogue : rien ne part (`T2`, `T3`).
- Entrer et sortir 3 fois après le choix, et attendre : rien ne part (`T3`).
- Retour dans la cour après la Madeleine : cour vide, pas de double (`T5`, avec téléportations).

### 2. Parcours complets

#### PASS : voie A (« barrer »)

- Départ à (-1850, 15000), indice (`examen examine : 1`), dialogue ouvert puis fermé, départ de la famille.
- Capture par le garde (`CAPTURE, ecran=1`), puis Reprendre : `pause=False pos=2700,15000`.
- Attaque, saisie réussie, fuite, Madeleine, combat (2 touches), chute, réveil, souvenir, écran de fin.
- Environ 127 secondes au pilote. Ce n'est pas la durée d'un joueur.
- La ville en feu est traversée. Capture `155011`.

#### PASS : voie B (« laisser ouverte »)

- Mêmes étapes, jusqu'à `ecran de fin`. Environ 134 secondes au pilote.

#### PASS : Recommencer

- Depuis l'écran de fin, après la voie A puis après la voie B.
- Retour à (-1850, 15000). Porte fermée, barre visible, voisins, Vidal, Dolça et tour de retour.

### 3. Porte et voisin derrière la porte

#### Avec « barrer »

- **Rien ne change à l'écran.** La barre est déjà sur la porte avant le dialogue.
- Choisir « barrer » ou ignorer Amat donne la même image. Capture `154846`.
- Voisin caché (`voisin_cache=True`) : PASS.
- Que « barrer » n'ait aucun retour visible reste à décider (revue, point 2).

#### PASS : avec « laisser ouverte »

- La barre disparaît. Le panneau pivote vers la cour. Une ouverture éclairée apparaît, avec un voisin dedans.
- Vu de la gauche, le voisin est visible. Capture `154715`.
- Vu de la droite, côté escalier, le panneau et Aëlya le cachent : on ne le voit pas. Capture `154705`. À juger en jeu.
- On ne peut pas sortir par la porte : arrêt à Y 16200.

### 4. Passages

- PASS : les quatre voisins se traversent, aucun blocage.
- PASS : le bout de la rue arrête Aëlya (X -2164).
- PASS : l'escalier arrête Aëlya (X 1614), elle ne monte pas.
- PASS : les deux voies passent sans `BLOQUE`.
- Amat arrête Aëlya à Y 15939 quand elle marche droit sur lui. Il ne ferme pas la cour.

### 5. Tour

- PASS : visible depuis le départ, au bout de la rue. Capture `154836`.
- PASS : cachée après la chute. Au réveil, en regardant dans sa direction, on voit le ciel. Capture `155053`.
- À savoir : à la Madeleine, elle apparaît comme une grosse colonne en haut à droite. Capture `154947`.

### 6. Caméras de scène

- PASS pour les vues regardées : saisie (`154911`), poursuite (`154926`), Madeleine (`154947`), réveil (`155036`). Aucun PNJ ni la tour ne masque l'action.
- NON VÉRIFIÉ : image de Jacobus et de la chute de la poutre.

### 7. Réglages

- PASS : `bPNJAjoutes` coupé. Voisins, Vidal, Dolça, poupée et voisin de la porte cachés. Tour toujours là. Parcours voie A complet jusqu'à la fin. Captures `155502` et `155512`.
- PASS : `bPoursuiteActive` coupé (dans ce même parcours), fin atteinte.
- PASS : `bCombatActif` coupé, voie B complète jusqu'à la fin.
- NON VÉRIFIÉ : `bPNJAjoutes` coupé avec « laisser ouverte ».

### 8. Reprise et repères

- PASS : le jeu et Recommencer partent du nouveau départ.
- PASS : Reprendre ramène à (2700, 15000), la partie continue.
- Le texte au sol du départ est visible, mais coupé par la fenêtre étroite de test.

### 9. Journaux et état du projet

- Journal de l'éditeur : 0 « Accessed None », 0 erreur de Blueprint.
- 5 lignes `Error:` : 2 tests du moteur au démarrage, 3 de la connexion MCP. Aucune ne vient du jeu.
- Avertissement répété en jeu : `Unable to find RecastNavMesh instance` (pas de maillage de navigation). Ancienneté non vérifiée.
- PASS, projet non modifié : 1175 fichiers de `Content/Amarante`, `Config` et acteurs externes identiques avant et après.
- Jeu arrêté. Rien à enregistrer. `Reglages.sav` inchangé.

### Non vérifié

- Jeu à la main : clavier, souris, manette.
- Build `Mandat-Lot11a-b` : non lancée par la QA.
- Durée réelle et ressenti.

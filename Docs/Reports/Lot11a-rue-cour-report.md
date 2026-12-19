# Lot 11a : la rue et la cour (8 décembre 2026)

Tout est provisoire. Le lot 11b n'est pas commencé.

**La QA du 8 décembre a donné FAIL.** Le correctif est décrit à la fin (section « Correctif »). Il n'a pas encore repassé la QA. En cas de différence, la section « Correctif » l'emporte.

PNJ : personnage non joueur.

## L'essentiel

- Le jeu commence au bout d'une rue allongée. L'entrée de la cour est à environ 32 mètres.
- Quatre voisins immobiles dans la rue. Aucun texte.
- Dans la cour : un escalier, Vidal dessus, Dolça assise avec une poupée.
- Porte laissée ouverte : elle pivote, et un voisin apparaît derrière.
- Une tour en volume simple, visible depuis la rue.
- Un réglage coupe tous les PNJ ajoutés.

## Où régler (acteur `CERT_VieAvant`)

- `Chute` : la tour est cachée après la chute de la poutre.
- `bPNJAjoutes` : décoché, plus de voisins, de Vidal, de Dolça ni de voisin derrière la porte. La rue, l'escalier, la tour et la porte qui pivote restent.
- `PositionPorteOuverte`, `RotationPorteOuverte` : la porte laissée ouverte.
- Sur `CERT_Famille_Fuite` : `bPasDeDepartDansLaCour` (coché).

## Modifié

### Nouveau Blueprint

- `/Game/Amarante/Recit/BP_AmaranteVieAvant`, commenté en français.
- Il affiche ou cache les PNJ selon trois étiquettes : `CERT_PNJ_Rue`, `CERT_PNJ_Cour`, `CERT_PNJ_Porte`.
- Il cache la tour (étiquette `CERT_Tour`) après la chute : on la voyait depuis l'hospice, qui est à Valcaire.

### Blueprint changé

- `BP_AmaranteFamille`, fonction `Surveiller` : nouveau réglage `bPasDeDepartDansLaCour`.
- Pourquoi : après le choix, s'approcher de Dolça faisait partir la famille. Dolça aurait disparu sous tes yeux.
- Décoché : comportement du lot 10.

### Objets existants déplacés (ancienne position, puis nouvelle)

- `PlayerStart_Prototype` : (200, 15000, 120), puis (-1850, 15000, 120).
- `ANCHOR_CERT_Depart` : (200, 15000, 50), puis (-1850, 15000, 50).
- `CERT_Texte_Rue_a_reecrire_par_Dyllan` : (550, 15000, 4), puis (-1500, 15000, 4). Texte inchangé.
- `GB_CERT_01_Mur_01` (fond de la rue) : (-20, 15000, 200), puis (-2220, 15000, 200).
- `GB_CERT_01_Mur_11` (mur du fond de la cour) : position (1400, 16220, 200) et échelle (8,8 ; 0,4 ; 4), puis (1135, 16220, 200) et (3,5 ; 0,4 ; 4). Il est raccourci pour ouvrir la porte.

Aucun objet existant n'est supprimé ni masqué dans la carte. `CERT_Porte_Cour` ne bouge qu'en jeu.

### Objets ajoutés (dossiers de l'Outliner)

- `Greybox/Certification/ZONE_01_VieAvant` : sol et deux murs de la rue ajoutée, mur droit et linteau de la porte.
- `CERT_VieAvant/PNJ_Rue` : quatre voisins.
- `CERT_VieAvant/Decor` : une porte plate derrière la voisine.
- `CERT_VieAvant/Escalier` : huit marches de 30 cm. Aëlya bute dessus et ne peut pas monter.
- `CERT_VieAvant/PNJ_Cour` : Vidal, Dolça, poupée (deux volumes).
- `CERT_VieAvant/PorteCour` : petit réduit derrière la porte, voisin, lumière douce, bloc invisible qui empêche de sortir.
- `CERT_Repere_Lointain` : la tour et son toit, sans collision ni ombre.
- `CERT_VieAvant` (acteur de réglage), dans `Prototype/Gameplay/Certification`.

### Écarts avec les coordonnées de la fiche

- Dolça : (1695, 15735) au lieu de (1620, 15620), pour être assise sur la première marche.
- Escalier : X 1650 à 1800, contre le mur.
- Voisins qui discutent : X -700 et -590.
- Tour : Y 16100 au lieu de 15200, et environ 39 mètres. À Y 15200, la tête d'Aëlya la cachait au départ.

## Testé

Dans l'éditeur, après redémarrage d'Unreal. Parcours pilotés par script, touches simulées. Les boutons du dialogue sont déclenchés par script, pas à la souris. La capture est provoquée en plaçant Aëlya devant le garde.

- PASS : voie A et voie B rejouées après le dernier changement (tour visible au départ, cachée après la chute).
- PASS : voie A, départ à -1850, indice, dialogue d'Amat « barrer », départ de la famille, capture puis Reprendre, quatre écrans, fuite, Madeleine, combat, réveil, écran de fin.
- PASS : voie B, même parcours avec « laisser ouverte ». La porte pivote et le voisin apparaît.
- PASS : porte barrée, le voisin reste caché.
- PASS : Vidal, Dolça et la poupée sont cachés quand la famille suit. Aucun doublon relevé.
- PASS : retour en arrière avant l'attaque, ils reviennent.
- PASS : après le choix, rester dans la cour ne fait pas partir la famille.
- PASS : Recommencer revient au nouveau départ, porte fermée, Vidal et Dolça revenus.
- PASS : `bPNJAjoutes` décoché, tous les PNJ ajoutés sont cachés (état seulement, pas de parcours complet). Réglage recoché et enregistré.
- PASS : l'escalier, la porte et le bout de la rue arrêtent Aëlya.
- PASS : journal de l'éditeur, aucun « Accessed None ».

## Non vérifié

- Jeu à la main : clavier, souris, manette.
- Build jouée en entier.
- Durée réelle avec la rue allongée.
- Le ressenti : longueur de la rue, taille de la tour, lisibilité du voisin derrière la porte.
- La tour cachée à l'hospice : état vérifié par script, pas regardé en jeu depuis la salle.
- Recommencer et `bPNJAjoutes` décoché : testés avant l'ajout du masquage de la tour, pas rejoués après.
- Voie sans combat, poursuite décochée, écrans coupés, avec ce nouveau départ.

## À savoir

- Tous les personnages sont des mannequins. Rien ne distingue un voisin de la famille.
- Les voisins n'ont pas de collision : on peut les traverser.
- Vidal est une pose de marche figée. Il ne descend pas vraiment.
- Le texte de la rue parle de F et E. Il est maintenant loin de l'indice (environ 23 mètres).
- L'invite « Parler à Amat » reste affichée après le choix (déjà ainsi avant ce lot).
- Pendant le lot, un bloc invisible d'escalier a été créé puis retiré. Il n'existait pas avant.

## Référence canon

- LDD v2.2, « Carte d'intention micro — Béziers, prototype » : rue lisible, un seul indice, voisins. CONFORME. « Rue courte » : aucune longueur donnée, 32 mètres reste à juger.
- Même section, « les voisins se saluent » : ÉCART partiel. Ils sont tournés les uns vers les autres ou vers Aëlya, sans geste ni parole.
- GDD V4.9, « Tutoriel », scène jouable de la couche 1 : cour, Amat à la porte, Dolça sur une marche avec sa poupée, escalier et Vidal. CONFORME pour le placement. ÉCART : Vidal est immobile.
- Même section, retours du choix : ÉCART. Pas de signe de tête de Vidal, pas de pierre sous la porte, Dolça ne répète rien. La porte pivote seulement.
- GDD V4.9, « Tutoriel du prototype » : « le choix modifie un détail visible plus tard ». CONFORME : chemins inchangés.
- GDD V4.9, « Déroulé et apprentissage », moment 6 : la famille reste ensemble. CONFORME.

## Décisions pour toi

### La tour

NON DÉFINI AU CANON : décision de Dyllan.

- La garder comme repère de la Madeleine (actuel).
- La retirer de la vue (la déplacer ou la masquer).

### La disparition de Vidal et Dolça

NON DÉFINI AU CANON : décision de Dyllan.

- Garder : ils disparaissent quand la famille part, hors de ta vue (actuel).
- Plus tard : les montrer quitter la cour avec toi (animation à faire).

### Ce que font les voisins

NON DÉFINI AU CANON : décision de Dyllan.

- Rester immobiles et muets (actuel).
- Ajouter un geste de salut, s'il existe une animation gratuite.

## Build

- **À jouer : `D:\GameDev\Builds\Amarante\Mandat-Lot11a-b`**. Windows Development réussie, 0 erreur, 0 avertissement.
- Deux lancements : la carte se charge, 0 erreur, 0 « Accessed None ». Aucune partie jouée dans la build.
- `Mandat-Lot11a` existe aussi. Elle date d'avant le masquage de la tour après la chute : ne pas l'utiliser.

## Captures

`C:\Users\Boite\AppData\Local\Temp\claude\s\002790971664\scratchpad\envoi11a\` (dossier temporaire) : rue au départ, voisins, cour, vue vers la tour.

## Correctif (après la QA FAIL)

Rapports lus : `Docs/Reports/QA-Lot11a.md` et `Docs/Reports/Revue-Lot11a.md`.

### À jouer

- **`D:\GameDev\Builds\Amarante\Mandat-Lot11a-c`**. Windows Development réussie, 0 erreur, 0 avertissement.
- Deux lancements : la carte se charge, 0 « Accessed None ». Aucune partie jouée dans la build.
- `Mandat-Lot11a` et `Mandat-Lot11a-b` sont dépassées.

### 1. La famille revenait immobile (bloquant)

- `BP_AmaranteFamille`, `Surveiller` : le départ est verrouillé. Une fois partie, la famille suit jusqu'à la Madeleine, où qu'Aëlya aille.
- Recommencer remet tout à la maison. Reprendre la garde avec Aëlya.
- Nouveau réglage `bDepartApresChoixAmat` (coché) : avant l'attaque, la famille ne part que si Amat a reçu sa réponse.
- Pourquoi : avec le verrou, passer devant la cour sans parler faisait partir la famille pour de bon, Amat compris.
- Changement par rapport au lot 10 : sans réponse à Amat, la famille part à l'attaque, plus à X 1550.
- Changement par rapport au lot 10 : revenir en arrière avant l'attaque ne la remet plus à la maison.

### 2. « Barrer » ne changeait rien

- Avant le choix, la barre est debout à côté d'Amat.
- « Barrer » : elle se pose en travers de la porte. « Laisser ouverte » : elle disparaît, comme avant.
- Pas d'animation de personnage.
- Réglages sur `CERT_VieAvant` : `BarrePorte`, `PositionBarreEnAttente`, `RotationBarreEnAttente`, `PositionBarrePosee`, `RotationBarrePosee`.
- Objet existant modifié : `CERT_Porte_Barre`, matière `WorldGridMaterial` remplacée par `M_AmaranteBois`. Sa place dans l'éditeur ne change pas : (1400, 16165, 125).

### 3. Voisin caché vu de droite

- La porte ouverte pivote jusqu'au mur : position (1598, 16168, 130), rotation 170 (avant : (1458, 16094, 130), 65).
- Le voisin avance : (1395, 16278) au lieu de (1380, 16310).

### Testé (éditeur, après redémarrage, pilote par script)

- PASS : voies A et B jusqu'à l'écran de fin, avec les deux boutons du dialogue.
- PASS : dans les deux voies, aller-retours avant l'attaque (X 1750, X 1000, deux visites de la cour), puis retour dans la cour après l'attaque. La famille suit toujours, Vidal et Dolça restent cachés, aucun doublon.
- PASS : capture puis Reprendre, la famille suit.
- PASS : sans parler à Amat, rien ne part en passant X 1750 ; départ à l'attaque.
- PASS : saisie ratée, Reprendre, retour dans la cour : la famille suit.
- PASS : Recommencer depuis la pause : départ à -1850, famille à la maison, barre debout, porte fermée.
- PASS : barre posée avec « barrer », vue sur capture. Voisin visible depuis le côté escalier et le côté gauche, vu sur captures.
- PASS : journal de l'éditeur, aucun « Accessed None ».

### Non vérifié

- Jeu à la main, manette, build jouée.
- `bPNJAjoutes`, `bCombatActif`, `bPoursuiteActive` et `bFamilleSuit` décochés : pas rejoués après ce correctif.
- Place de la famille quand Aëlya fait demi-tour (elle peut frôler un mur ou sortir du cadre) : non regardée.

### Limite connue

- Si la famille part sans réponse à Amat (à l'attaque) et qu'Aëlya revient dans la cour : la barre est encore debout, et « Parler à Amat » reste possible alors qu'Amat la suit.

### Écarts restant à animer (GDD V4.9, « Tutoriel », scène de la couche 1)

- Choix « barrer » : Amat pousse la barre en soupirant (la barre se pose, sans geste ni son).
- Choix « barrer » : Vidal approuve d'un signe de tête.
- Choix « ouverte » : Amat cale la porte avec une pierre.
- Choix « ouverte » : Amat sourit.
- Choix « ouverte » : Dolça répète la phrase à sa poupée.
- Choix « ouverte » : Vidal fronce les sourcils sans rien dire.
- Avant le choix : Amat « tient » la barre. Ici elle est debout près de lui, sa pose ne change pas.

### Référence canon du correctif

- GDD V4.9, « Tutoriel », « Feedback immédiat », choix 1 : CONFORME pour la barre posée, ÉCART pour le geste.
- GDD V4.9, « Déroulé et apprentissage », moment 6 (la famille ensemble) : CONFORME.
- Moment du départ avant l'attaque : NON DÉFINI AU CANON : décision de Dyllan. Après la réponse à Amat (actuel), ou dès X 1550 (décocher `bDepartApresChoixAmat`).


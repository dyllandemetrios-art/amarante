# QA du lot 7 : touches du GDD et esquive à la Madeleine, 8 décembre 2026

## Verdict

**PASS dans l'éditeur pour tout ce qui a pu être simulé. Aucun FAIL.**

NON VÉRIFIÉ : vraie manette, vrai clavier AZERTY, stick et souris physiques, bouton A sur les menus, fumée à la Madeleine, partie complète dans la build.

## À savoir (rien de bloquant)

1. L'esquive est inactive pendant la poursuite dans les **deux** modes, pas seulement en course automatique. `REPRISE.md` et le rapport du lot sont à préciser. Le LDD demande « courir, esquiver ».
2. Commandes classiques : il faut tenir Z, mais le texte dit seulement « Cours ! Gauche et droite pour te diriger. »
3. Dialogue d'Amat : la phrase est coupée à gauche et à droite (taille des textes 125 %, fenêtre presque carrée). L'invite « [E] » reste visible derrière les boutons. Hors lot.
4. Écran d'échec : « Un garde vous a rattrapee. » (accent absent, « vous » au lieu de « tu »). Hors lot.
5. Les réglages enregistrés de l'éditeur sont à 150 % (caméra) et 125 % (textes). La QA les a trouvés ainsi.

## Conditions

- Avant : jeu arrêté, aucun fichier non enregistré, carte `L_Prototype_Certification`.
- Après : `Content/` et `Config/` identiques octet pour octet (empreintes comparées).
- Réglages de test changés en mémoire avant le lancement, sans marquer la carte, puis remis.
- Touches simulées. Boutons des menus : vrais messages clavier Windows. Positions en cm. Départs par téléportation.

## 1. Tableau « Controls » du GDD : PASS (simulé)

- Z, S : 600 cm/s. Q, D : 214 cm de côté puis le mur. PASS.
- Maj et L3 : 800 cm/s. PASS.
- Ctrl et B : accroupie, 300 cm/s en avançant, debout au relâchement. B n'esquive pas. PASS.
- Espace et A : élan de 300 cm, vitesse 1200, sans quitter le sol. PASS.
- E et X : examiner, parler, ramasser. Invite [E] au clavier, [X] après un bouton de manette. A et Espace n'examinent pas. PASS.
- Clic gauche et RT : une touche sur le ribaud chacun. PASS.
- F et LB : Observation tant que la touche est tenue. PASS.
- Menu (manette) et P : pause ouverte. PASS.
- Échap : PASS dans la **build** (menu Pause ouvert). Dans l'éditeur, Échap arrête le jeu : c'est le raccourci d'Unreal.
- C, V, Y : aucun effet (0 cm, pas accroupie). PASS.
- Aucun saut : `JumpMaxCount` 0, hauteur constante à 92, 6 appuis d'Espace en 0,9 s. PASS.
- Caméra et déplacement analogiques : `Mouse2D`, `Gamepad_Right2D` et `Gamepad_Left2D` sont bien reliés. L'action de caméra injectée tourne la vue (75 degrés). **Souris et sticks physiques : NON VÉRIFIÉ.**
- L'ancienne action de saut reste reliée à Espace et Y, sans effet.

## 2. Un seul effet par appui

- Menu pause, « Reprendre » avec Espace : reprise, 0 cm. PASS.
- Menu pause, « Recommencer » avec Espace : retour au départ (200, 15000), 0 cm. PASS.
- Écran d'échec avec Espace : reprise en (2700, 15000), 0 cm. L'appui suivant esquive. PASS.
- Écran de fin avec Espace : recommence, 0 cm. PASS.
- Amat : E, flèche bas, Espace. Porte ouverte, dialogue fermé, 0 cm, pas de réouverture. PASS.
- Build : Échap, Espace sur « Reprendre » (pas d'élan), puis Espace en jeu (élan). PASS.
- G près du ribaud : aucune attaque. RT : une attaque, la main compte aussi sans effet visible. X : aucune attaque. PASS.
- **Les mêmes boutons validés avec A (manette) : NON VÉRIFIÉ**, la simulation n'atteint pas les menus.

## 3. Madeleine : PASS

L'invite « Esquive ! Espace (ou A à la manette) » apparaît à 4,8 s et reste 1,6 s.

- Appui Espace : élan de 308 cm, second appui 0 cm.
- Sans appui : 0 cm.
- Trois appuis trop tôt : 0 cm.
- 47 appuis répétés : un seul élan pendant la scène. Les suivants esquivent après la fin.
- Espace enfoncé avant l'invite et gardé : 0 cm.
- Même fin dans tous les cas : pan de mur à z=150, Dolça disparue à (10100, 15520), commandes rendues à 7,2 s, freinage 2000, esquive normale (300 cm) ensuite.
- Murs : A avec RT pour la main, arrêt à 35 cm d'un mur (34 cm d'élan). Autre mur : même arrêt (65 cm d'élan).
- `bEsquiveDansLaScene` décoché : pas d'invite, Espace répété sans effet pendant la scène.
- Invite lisible : blanc, au centre, bien détaché. Capture `Saved/VibeUE/Captures/capture-game-20261208-061507.png`.
- **« Invite claire sous la fumée » (LDD) : NON VÉRIFIÉ.** Il n'y a aucune fumée dans la scène.

## 4. Textes et touches : PASS

- Carrefour : « Esquive : Espace (ou A à la manette)… ».
- Main : « Maintiens G (ou la gâchette droite)… ».
- Épée : « Clic gauche (ou RT à la manette) : frapper le ribaud. »
- Textes au sol relus : Ctrl, Espace, Maj, E, F, G, clic gauche. Aucune ancienne touche (C, V). Ils citent seulement le clavier.
- Poursuite : « Cours ! Gauche et droite pour te diriger. (texte provisoire) », sans touche.
- Invite [X] après un mouvement de stick seul : NON VÉRIFIÉ.

## 5. Parcours complets (temps du pilote)

- Voie A, E et clic : écran de fin à 80,7 s. PASS.
- Voie B, X et RT : écran de fin à 82,9 s. PASS. Le choix d'Amat est appliqué par le test ; le vrai dialogue est testé au point 2.
- `bCourseAutomatique` décoché : sans touche, elle ne bouge pas. Z : 600 cm/s (800 avec Maj). D et Q dirigent. Fin de partie atteinte (82,2 et 82,4 s). Jouable : PASS. Stick : NON VÉRIFIÉ.
- `bPoursuiteActive` décoché (voie A) : pas de poursuite, fin à 70,4 s. PASS.
- `bCombatActif` décoché (voie B) : pas de combat, scène Jacobus, fin à 78,0 s. PASS.

## 6. Journaux : PASS

- Build `Mandat-Lot7`, deux lancements de l'auteur : 0 « Error », 0 « Accessed None », fermeture propre. Deux avertissements de navigation (maillage non enregistré, reconstruit au lancement).
- Lancement de la QA (`Saved/Logs/QA-Lot7-build.log`, profil séparé) : 0 erreur.
- Éditeur : 0 « Accessed None ». Les lignes « Error » viennent du démarrage d'Unreal, de la connexion de l'outil ou de mes scripts de test.
- Build : seuls le départ, la pause et une esquive ont été joués. Partie complète : NON VÉRIFIÉ.
- Captures build : `Saved/VibeUE/Captures/qa7-build-*.png`.

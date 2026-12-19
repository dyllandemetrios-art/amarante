# QA Lot 14 (12/12) : parcours nouveau PASS ; FAIL si `bPoursuiteActive` est décoché. Éditeur, touches simulées, rien modifié (cartes et Reglages.sav identiques).
Durée scriptée jusqu'à l'écran de fin : 245 s (4 min 05). Preuves : `C:\Users\Boite\AppData\Local\Temp\claude\s\942139754568\scratchpad\qa14\` (runA.txt, bou.txt, course.txt, s1-s3.png, c.png).
- 1 PASS : 220 en Maj et L3, après Reprendre et Recommencer (boutons déclenchés par script) ; 800 après le cri (clavier). L3 après le cri NON VÉRIFIÉ. 2 PASS : fond noir ; le long texte du drapier touche le bas et couvre l'invite.
- 3 PASS : caméra sur la tour puis rendue, fumée visible de la rue (captures). 4 PASS : Aëlya ouvre ; après refus, seul « Ouvrir » reste. Réserve : texte condensé, « Venez, Amat » ajouté, « barrer » encore proposé.
- 5 PASS : saisie réussie ; ribaud immobile à son poste jusqu'à la course. 9 PASS : aucun « sabre » lu. 10 PASS : phrase exacte ; moine sous le sol hors de la porte.
- 6 PASS avec réserves : chute, mort, écran noir, reprise ; dézoom ; course finie avec de vrais messages Q/D pilotés par script (réaction 0,3 s), pas par un humain. Ribaud forcé de dos : course sautée, nef atteinte. Ribaud hors champ à l'approche ; caméra collée (130 cm) à la reprise ; texte au sol à l'envers pendant la course.
- 7 PASS : passages fermés puis ouverts, comptine, retrouvailles. Son non écouté. 8 PASS : relâchée tôt (maintien 0), tenue 2,56 s, poupée, fuite.
- 11 PASS : un seul dialogue à la fois, un appui scripté par réplique, question, fin noire, Recommencer. 12 PASS : noir (sans texte à 0,5 s), puis debout dans la rue.
- Textes (nouveau mode) PASS : aucun tutoiement, « provisoire » ni « à réécrire » (widgets et textes 3D). Combat : franchissable. Journal : 0 « Accessed None ».
- Décoché `bPrologueBeziers` PASS : voie A 115 s et voie B 118 s jusqu'à la fin. L'ancien parcours garde tutoiements et « (texte provisoire) ».
- FAIL `bPoursuiteActive` décoché (nouveau mode) : blocage, grand-rue (`CERT_Porte_BlocageGrandRue`, x 3988) et cours (`CERT_Bouchon_JonctionCours`, y 13937). `bCombatActif` décoché : sans effet, le jeu le remet à vrai.
- NON VÉRIFIÉ : manette réelle et stick, jeu à la main, build, plein écran.
- Bruit de test : un rappel orphelin des scripts a rempli le journal (environ 555 000 lignes d'erreurs Python, arrêté).

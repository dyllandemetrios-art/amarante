# QA du lot 6 : esquive (G-002), 7 décembre 2026

## Verdict

**PASS dans l'éditeur. Jouer la build : NON VÉRIFIÉ.**

- Déplacement (arrêt, marche, course, clavier et bouton B) : PASS.
- Murs, fermetures, barrières, garde : PASS.
- Blocage ou contournement (boucle, pause, dialogue, réveil, combat) : PASS.
- Voies A et B en course, sans esquive : PASS.
- Journaux (éditeur et build) : PASS.

## À juger par toi (rien de bloquant)

1. Accroupie, V donne aussi 3 m. En boucle : environ 500 cm/s, contre 300 en marchant accroupie. La discrétion peut en être contournée. Effet sur la détection du garde : non mesuré.
2. Capture par le garde en plein élan : après « Reprendre », la fin de l'élan continue. Reprise en (2700, 15123) au lieu de (2700, 15000).
3. Manette, bouton B : esquive **et** accroupi en même temps (confirmé).
4. L'esquive coûte du terrain : sur 1 s, 418 cm avec, 595 cm sans (marche).
5. `Docs/Reports/G-002-report.md` est périmé (2 m, 900, `DureeEsquive` inutilisée). `Lot6-esquive-report.md` est à jour.

## Conditions

- Avant : jeu arrêté, aucun fichier non enregistré, carte `L_Prototype_Certification`.
- Touches simulées, jeu dans l'éditeur. Départs des mesures par téléportation.
- Positions en cm (x, y). Aucune capture d'écran : toutes les preuves sont des relevés.
- Un premier appel à l'éditeur a échoué (connexion coupée), le suivant a réussi.

## 1. Déplacement : PASS

Distance à 0,25 s après la touche.

- À l'arrêt : V 300 cm, bouton B 300 cm.
- En marche (W, Z) : 300 cm. Bouton B : 301 cm.
- En course : V 300 cm, B 300 cm. Sans esquive : 200 cm.
- Côtés (D, Q, A, flèche), recul (S), diagonale : 300 cm dans la direction tenue.
- À l'arrêt, caméra tournée à 90 degrés : l'élan suit le corps d'Aëlya.
- Aucun passage en chute au sol.
- Après chaque essai : freinage revenu à 2000, commandes rendues.
- Dos ou flanc collé au mur, en poussant dessus : 0 cm (normal).

## 2. Murs et obstacles : PASS

1156 essais valables. De face, de biais, dans les coins. À l'arrêt, en course, en sautant.

- Aucune traversée, aucune sortie de carte, jamais sous le sol.
- Porte bloquée côté Cours, puis côté Grand-Rue (après le choix d'Amat) : 45 essais chacune, arrêt à 35 cm de la face au plus près.
- Barrières de la poursuite (`Bloc_DirectGrandRue`, `Bloc_DirectCours`, `Mur_Passage_Est`) : 45 essais chacune, 0 passage.
- Fermeture du détour (déclenchée en y entrant) : 45 essais, 0 passage.
- Barrière de flammes : 45 essais, plus 90 dans la salle du combat, 0 passage.
- Mur du couloir de l'hospice, mur du fond de départ : 0 passage.
- Garde figé sur place : 46 essais, jamais traversé (au plus près 70 cm entre centres), jamais monté dessus.
- Essais au hasard (coins, contact, proche) : 360 sur la carte, 150 après coup, 90 salle du combat, 60 hospice.

Écarts examinés, tous normaux :

- 5 essais finissent « derrière » la ligne d'un mur testé : ils passent par l'ouverture de la cour d'Amat, ou butent sur le mur voisin.
- 1 essai à l'hospice finit debout sur le lit (saut).

## 3. Blocage et contournement : PASS

- V en boucle 5 s, à l'arrêt ou en courant : une esquive toutes les 0,6 s, environ 530 cm/s. La course reste plus rapide (800).
- Pause en plein élan : figée à 150 cm, reprend jusqu'à 305 cm, commandes rendues.
- V et B pendant la pause : 0 cm, rien après la reprise.
- « Recommencer » en plein élan : nouveau départ propre, V refait 300 cm.
- Dialogue d'Amat ouvert avec E : V et B en boucle, 0 cm. Choix « ouvrir » : commandes rendues.
- Accroupi (C) : tenu, relâché ou appuyé pendant l'élan, Aëlya se relève toujours. 6 appuis sur B : pas coincée accroupie.
- Saut et V : pas de gain de hauteur (au plus 182, comme un saut seul).
- Poursuite : V juste avant la zone, la scène démarre. V en boucle pendant la course : ignoré, fin normale.
- Madeleine : entrée en esquive, scène jouée. V en boucle : 0 cm pendant 6 s.
- Capture par le garde en plein élan : V sans effet sur l'écran d'échec, commandes et freinage rendus après « Reprendre ».
- Combat : frappe et V ensemble, 3 touches comptées une à une, combat terminé. Sans frapper, la barrière arrête.
- Chute et réveil (avec et sans combat) : 0 esquive acceptée pendant le réveil, position fixe jusqu'à l'écran de fin.
- Écran de fin : V sans effet.

## 4. Voies et réglages : PASS

Parcours pilotés par script, avec des téléportations (combat, capture de départ). Maj tenue. **0 esquive** comptée à chaque fois.

- Voie A : écran de fin à 77,7 s.
- Voie B : écran de fin à 92,6 s, avec une capture au carrefour puis réussite.
- `bCombatActif` décoché, voie A : écran de fin à 73,7 s.
- `bPoursuiteActive` décoché, voie B : écran de fin à 79,3 s (même capture au carrefour).
- La capture de la voie B vient du moment choisi par le pilote. Essai séparé, vrai dialogue d'Amat puis course seule par la voie B : 4 passages sur 4 sans capture (5,2 s).
- `bAncienneEsquive` coché : l'ancien saut revient (état « chute », 372 cm avec la vitesse 1200).
- Ces réglages ont été changés dans le jeu seulement. La case décochée avant le lancement n'a pas été testée.
- Les durées ne mesurent pas la cible de 5 à 6 minutes.

## 5. Journaux : PASS

- Éditeur (`Saved/Logs/Amarante_AshesAwaken.log`) : 0 « Accessed None », 0 erreur de Blueprint.
- Autres lignes « Error » : appels de la QA (« play mode », 2 scripts), connexion de l'outil, 2 `LogAutomationTest`.
- Build `Mandat-Lot6` : fabrication « BUILD SUCCESSFUL », 0 erreur, 0 avertissement.
- Les 2 journaux de lancement : carte de certification chargée, 0 erreur, 0 « Accessed None ».

## NON VÉRIFIÉ

- Jouer la build (elle n'a été que lancée).
- Vrai clavier, vraie manette, direction au stick analogique.
- Sensation et lisibilité à l'écran, invite « Esquive ».
- Pentes et marches.

## État laissé

- Jeu arrêté, aucun fichier non enregistré.
- `Content` et `Config` identiques avant et après (empreintes comparées).
- Seul fichier ajouté au projet : ce rapport.

## Test pour toi

1. Lance la build. Dans la première rue, à l'arrêt, appuie sur V : tu dois voir Aëlya avancer d'environ 3 m.
2. Tiens Maj et Z, puis V : tu dois voir un à-coup, un court arrêt, puis la course revenir.
3. Face à un mur, appuie sur V : elle s'arrête contre lui.
4. Maintiens C, puis appuie sur V plusieurs fois : juge si ce déplacement accroupi te convient.

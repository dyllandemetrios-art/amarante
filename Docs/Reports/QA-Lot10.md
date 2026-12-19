# QA du lot 10 et du correctif 9c (8 décembre 2026)

## L'essentiel

- **PASS dans l'éditeur.** Aucun FAIL sur les points demandés.
- À savoir : si Aëlya reste immobile après la saisie, le garde la reprend à **8,4 s**.
- **NON VÉRIFIÉ** : build jouée, vrai clavier, vraie manette, écran 16:9, ressenti.

Méthode : jeu dans l'éditeur, touches simulées, parcours pilotés par script (quelques téléportations : combat, cour, pilote après un échec).
Réglages de test changés sur la partie en cours seulement, jamais sur la carte.
Captures : `Saved/QA-Lot10/` (fenêtre de jeu presque carrée).

## État avant et après

- PASS : aucun fichier à enregistrer, jeu arrêté avant les tests.
- PASS : `Content/` et `Config/` identiques avant et après (empreintes SHA-256).
- PASS : `Reglages.sav` remis à l'identique (taille des textes 125 %). Jeu arrêté à la fin.

## Parcours complets

- PASS, voie A : écran de fin à **131,8 s**.
- PASS, voie B : écran de fin à **134,5 s** (choix d'Amat appliqué par script).
- PASS, `bPoursuiteActive` décoché : fin à 100,3 s, aucun blocage.
- PASS, `bCombatActif` décoché : scène de Jacobus, poutre, fin à 100,4 s.
- PASS, `bEcransActifs` décoché : aucun écran affiché, fin à 90 s.
- PASS, `bFamilleSuit` décoché : personne ne bouge, Amat de la cour visible, fin à 117,9 s.
- Dans l'éditeur, changer `bPoursuiteActive` en cours de partie demande d'appeler `AppliquerTrace` (fait par le test).

## Correctif 9c

- PASS, pause pendant la saisie à 100 % et 150 % : « Quitter » est libre, invite et narration cachées (`pause_saisie_100.png`, `pause_saisie_150.png`). Clic sur « Quitter » non testé.
- PASS, fuite après la saisie : voies A et B finies sans reprise par le garde.
- PASS, collision du garde : ignorée pendant le délai, bloquante à nouveau **5,7 s** après la réussite.
- Observé, immobile après le délai : le garde passe d'« alerte » à « poursuite » (pas de retour à la ronde) et capture Aëlya à **8,4 s**. Reprendre la replace à X 2700, sans refaire la saisie ; la partie va ensuite jusqu'à la fin.
- PASS, pause puis Reprendre à 2 s du délai : 12 s de pause, rien ne bouge ; ensuite mêmes temps (5,7 s et 8,4 s).
- PASS, Recommencer pendant le délai : saisie à zéro, garde en ronde et bloquant, famille à sa place.

## Famille

- PASS, ne bloque pas Aëlya : collision coupée sur toutes les images de suivi, tous les parcours finis.
- PASS, indice, invites, caméra : indice examiné avant le départ, invites lisibles. Aucun effet de la famille sur la caméra constaté.
- Pas dû à la famille : au virage avant l'église (X 8960), Aëlya sort à moitié du cadre, avec ou sans famille (`A_fuite_virage3_camera.png`, `sans_famille_virage_camera.png`).
- PASS, virages : `A_fuite_virage1.png`, `A_fuite_virage2.png`, `B_virage_150.png`.
- Réserve visuelle : Amat disparaît par moments (juste après la saisie et à un virage de la voie B, `B_apres_saisie_150.png`).
- Réserve visuelle : dans deux virages de la voie A, Vidal passe à moins de 60 cm d'Aëlya (22 cm au plus près sur le parcours). Pas de capture de ce moment.
- PASS, Amat au garde : visible, à 100 cm (`A_garde_125.png`, `B_garde_150.png`).
- PASS, église : à l'ouverture du QTE de la main, Vidal, Dolça et Amat sont au sol à leurs places (`A_eglise_main_125.png`, `B_eglise_main_150.png`).
- PASS, aucun double pendant le suivi : l'Amat de la cour est toujours caché.
- PASS, retour dans la cour avant le choix : famille replacée, Amat de la cour visible, dialogue ouvert avec E. Après le choix puis départ : Amat de la cour caché. Choix fait par clic de script.
- PASS, suivi coupé (`bFamilleSuit`). À décider : les deux textes disent quand même qu'ils fuient ensemble (`sans_famille_garde_125.png`).
- PASS, écrans noirs coupés : famille à sa place à l'église (`ecrans_coupes_eglise_100.png`). Le saut de place lui-même n'est pas capturé.
- PASS, saisie ratée puis Reprendre : « Un garde vous a rattrapee. », famille replacée derrière elle, saisie à 0 / 8, texte du garde revenu (`saisie_ratee_puis_reprendre_150.png`).
- PASS, Recommencer pendant la saisie : tout revient au départ, aucun texte restant.

## Textes de narration

- PASS, mot pour mot : départ et garde (lus dans le widget). Église : propriété `TexteEglise` conforme à la fiche.
- PASS, 100 % : `A_depart_100.png`, `A_garde_100_apres_passage_150_en_pause.png`.
- PASS, 125 % : `A_depart_125.png`, `A_garde_125.png`.
- PASS, 150 % : `B_depart_150.png`, `B_garde_150.png`.
- PASS, aucun recouvrement entre narration et invite aux trois tailles. Cachés en pause.
- Réserve : changer la taille en pause n'agrandit pas la narration déjà affichée (seulement la suivante).
- `bQTEActif` décoché : le texte du garde n'apparaît pas (attendu, point 8 de la revue).

## QTE, esquive, combat, poutre, réveil

QTE : action à faire à temps avec une touche.

- PASS, main de Dolça (voies A et B) : G tenue, « Esquive ! », « Tu serres sa main jusqu'au bout. La foule l'emporte quand même. »
- PASS, esquive : environ 2,8 m à la Madeleine, 3,0 m dans la rue avec la famille.
- PASS, combat : épée prise, touches 1 et 2.
- PASS, poutre : chute puis écran 4 avec combat ; sans combat, pas d'écran 4.
- PASS, réveil : allongée 6,0 s, assise 4,0 s, debout 2,0 s, puis commandes rendues (`reveil_au_sol_125.png`).

## Journaux

- PASS : 0 « Accessed None » et 0 « Blueprint Runtime Error » (`Saved/Logs/Amarante_AshesAwaken.log`).
- Autres erreurs : deux « LogAutomationTest: Condition failed » au démarrage, trois « LogUtils: The Editor is currently in a play mode » et des « LogPython » venant des scripts de test.
- Build `Mandat-Lot10` : ses deux journaux ont 0 « Error: » et 0 « Accessed None ».

## Hors lot, à regarder

- L'invite « Maintiens G » ne grandit pas à 150 %.
- `TMP_pose1`, acteur d'essai, est toujours dans la carte (déjà dans tes décisions).

## Non vérifié

- Build jouée, vrai clavier, vraie manette.
- Écran 16:9.
- Main lâchée et esquive ratée.
- Durée d'un parcours humain (5 à 6 minutes).
- Ressenti : place de la famille, portage de Dolça, temps de lecture.

# QA du lot 13 (12/12, éditeur, `bPrologueBeziers` coché)

## Verdict : FAIL

- Le parcours complet passe. Deux points bloquent la validation : un tutoiement, et un blocage quand `bCombatActif` est décoché.
- Méthode : touches simulées et pilote par script. Les boutons des menus sont déclenchés par script, pas à la souris.
- Rien modifié. Contrôle SHA-1 de Content, Config et Saved/SaveGames : identique avant et après. Jeu arrêté.

## À corriger

1. **Tutoiement (FAIL).** À l'hospice, la touche F affiche « Tu cherches à voir comme avant. Rien ne se révèle. » (`BP_AmaranteCharacter`, `TexteObservationPerdue`). Reproduit dans R1 et R7.
2. **Blocage, `bCombatActif` décoché (FAIL).** Scène 8 : le sabre ne se ramasse pas, le joueur reste bloqué (plus de 300 s, R8). Réglage forcé sur l'acteur en jeu. Coché par défaut : pas de blocage.
3. **Réplique B (mineur).** Le libellé du choix ne correspond pas à la réplique dite.

## Par scène (durées : passage R1, sans attente volontaire, temps de jeu)

- **S1 boutiques : PASS, 22 s.** 3 marchands et pastilles, cri, course 800 après le cri. Immobile 20 s puis 15 s : on repart. Barrière à x=2049 avec « Pas encore. Je veux d'abord des nouvelles. »
- **S2 maison : PASS, 13 s.** « Ouvrir » au 1er choix (R1). Barrer (R2) et temps écoulé (R3) : le choix revient avec « Ouvrir » seul. Clic droit sans effet, immobile 25 s : le choix reste. E ouvre.
- **S3 croisé : PASS, 27 s.** Saisie réussie (R1). Saisie ratée, Reprendre, position 2700 ; la saisie recommence toutes les 8 s tant qu'on n'appuie pas, puis réussit avec E (R6).
- **S4 Madeleine : PASS, 12 s.** 2 PNJ, Observation (halo et repère visibles) sur Vidal, Amat, Dolça. Immobile 20 s : sans blocage.
- **S5 effondrement : PASS, 19 s.** Ralenti 0,25, écran de cinématique, reprise de la main.
- **S6 rues : PASS, 8 s.** Esquive comptée (`NbEsquives=1`). Contact : temps du personnage 0,40 environ 1 s, puis 1,00 (R8). Immobile 25 s : sans blocage.
- **S7 porte : PASS, 27 s.** Officier, phrase d'Amaury exacte, moine à cheval, regard. Aucun contrôle.
- **S8 chevalier : PASS avec les réglages par défaut, 31 s.** Sabre, 2 parades ratées puis 3 réussies (R7), 3 coups, texte de la poutre. Immobile avant le sabre et pendant les coups : sans blocage. FAIL si `bCombatActif` décoché.
- **S9 hospice : FAIL (point 1), 56 s.** Réveil, supérieure, choix (immobile 25 s : il reste). Réponse A jouée (R1, R7). « Combien de fois ai-je dû fuir » dite par Aëlya, Valcaire nommé, aucun moine vu sur la capture.
- **Réponse B : jouée jusqu'à la fin (R10, 219 s), avec une réserve.** Le choix affiche « Qui est ce moine ? » mais Aëlya répond « Encore... Je ne me souviens plus de rien. » : la réplique ne suit pas le libellé choisi.
- **Écran de fin et Recommencer : PASS.** « Fin du prologue. Aëlya ne se souvient plus. » Recommencer : départ x=-1850, boutiques relancées, pas de pause.
- **Total R1 : 214 s (3 min 34).**

## Autres points

- **`bPrologueBeziers` décoché : PASS.** Ancien parcours jusqu'à la fin (114 s), aucun drapeau du nouveau mode. Tutoiement de l'ancien mode inchangé.
- **`bPoursuiteActive` décoché (nouveau mode) : PASS jusqu'à S8** (R8, forcé en jeu).
- **UI d'objectif : PASS.** Aucun widget d'objectif sur les passages relevés.
- **Journaux : PASS.** 0 `Accessed None`, 0 erreur de Blueprint, 0 ensure sur la partie ajoutée pendant la QA.
- **Restes connus, confirmés visibles :** « Un garde vous a rattrapee. » (aussi pour la saisie du croisé), « Ramasser l'épée », « Cinématique prévue ».
- **Aussi visibles :** « (à réécrire par Dyllan) » en S4 et S5, « (texte provisoire) » et « (provisoire) », invite « Sentir la jusquiame » à l'hospice.
- **À noter :** après S3, un joueur qui court tout droit au carrefour peut être repris par le garde (3 captures de suite, R3). Le trajet par la cour passe. Pas un blocage.

## Non vérifié

- Vraie manette, jeu à la main, ressenti.
- Build `Mandat-Lot13` (antérieure aux correctifs).
- Pause et Recommencer au milieu des scènes (testés par l'auteur, pas rejoués).
- Maintien de E pour la saisie (réussi par accident dans R3, pas testé comme tel).

## Preuves

- Journaux des passages : `C:\Users\Boite\AppData\Local\Temp\claude\s\942139754568\scratchpad\qa13\` (`bilan_R1` à `R5`, `R7`, `R10`, `qa.py` ; R6, R8 et le passage décoché : relevés en session, sans fichier).
- Captures : `Saved/VibeUE/Captures/capture-game-20261212-12*.png` et `-13*.png`.

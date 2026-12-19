# QA du correctif du lot 5 : poursuite (7 décembre 2026, soir)

## Verdict

**PASS dans l'éditeur. Les 5 points de `QA-Lot5.md` sont corrigés.**

- Contournement : PASS.
- Course automatique : PASS.
- Décombres sur le garde : PASS, avec des réserves de lisibilité.
- « Recommencer » : PASS.
- Texte de l'hospice : PASS.
- Voies A et B, réglages, journaux : PASS.
- Jouer la build : **NON VÉRIFIÉ**.

## Conditions

- Avant le test : jeu arrêté, aucun fichier non enregistré.
- Jeu lancé dans l'éditeur. Fenêtre de jeu presque carrée (1000 x 854 après réduction).
- Touches simulées. Parcours complets pilotés par script, avec des téléportations.
- Réglages changés dans le jeu seulement.
- Captures : `Saved/QA-Lot5b/` (non suivies par Git).
- Positions en centimètres (x, y).

## 1. Impossible d'éviter la poursuite : PASS

- Ancien trajet de contournement, touche Z et sauts : elle bute sur le mur (x = 7924), puis la poursuite démarre en (7924, 15426).
- Poursuite coupée, pour tester les murs seuls : 11 essais avec sauts des deux côtés de x = 8000. Tous arrêtés.
  - Arrêts à x = 7924 ou 7964 (côté ouest). Dans les cours, arrêt contre la barrière (y = 14374).
- Balayage automatique de la carte (capsule du joueur, au sol et à hauteur de saut) :
  - Zone de départ de la poursuite interdite : **0 case atteinte à la Madeleine**.
  - Zone autorisée : la Madeleine est atteinte.
  - Fait avant et après le signal d'attaque.

## 2. Course automatique : PASS

- 10 essais : D, Q, flèche droite, flèche gauche tenues toute la scène. Aussi D+Z, Q+S, alternances, touche tenue avant le départ, départ près d'un mur.
- Jamais hors du trajet : dans la première rue (murs à x = 7400 et 8000), elle reste entre x = 7435 et 7924.
- Jamais bloquée : au plus 0,08 s sous 100 cm/s.
- Fin à 8,8 ou 8,9 s à chaque fois. Ensuite Z fait avancer d'environ 3,6 m.

## 3. Décombres sur le garde : PASS, avec des réserves

- Le bloc central tombe et touche le sol à 0,87 s. Le garde bascule à 0,64 s et finit à plat.
- Captures `02` à `04` (caméra du jeu) : on le voit tomber devant le bloc.
- Capture `05` (vue de dessus, caméra de test) : **le bas de ses jambes est sous le bloc central**.
- Route coupée : il reste au plus 55 cm entre deux blocs, moins que la largeur d'un personnage.
- Le joueur n'est pas bloqué : les blocs n'ont pas de collision. Traversés à pied (aller, retour, les trois blocs), puis marche jusqu'à la Madeleine.

Réserves, à juger en jeu :

- La caméra repart **0,2 s après l'impact** (à 1,08 s). C'est très court.
- Le garde commence à tomber avant que le bloc l'atteigne. Seules ses jambes finissent dessous.
- Le joueur peut **marcher à travers les blocs**.

## 4. « Recommencer » : PASS

Testé depuis la pause au début, depuis la pause pendant la fuite, et depuis l'écran de fin. Les trois fois :

- Nouveau personnage en (200, 15000), pas de pause, aucun menu.
- Z tenu 1 s : (200, 15000) vers environ (682, 15000).
- P ouvre la pause. « Reprendre » puis D : le personnage bouge.
- Après la relance pendant la fuite : poursuite rejouable, garde en ronde, blocs cachés.

Limite : le bouton est déclenché par script, pas par un vrai clic.

## 5. Texte de l'hospice : PASS

- Aucune ligne « Objectif » à l'écran (0 widget pendant les voies A et B).
- Les deux lignes sont entières et dégagées. Capture `06`.

À noter, hors du point :

- Le panneau sombre couvre le tiers haut et reste sur l'écran de fin.
- Sur l'écran de fin, le texte blanc passe devant le personnage clair et se lit moins bien. Capture `07`.
- NON VÉRIFIÉ en 16:9 plein écran.

## Parcours complets et réglages : PASS

Durées du pilote. Elles ne mesurent pas la cible de 5 à 6 minutes.

- Voie A : écran de fin à 87,0 s (pauses de capture comprises). Capture par le garde puis « Reprendre ».
- Voie B : écran de fin à 82,9 s. Choix d'Amat appliqué par script, sans le dialogue.
- `bPoursuiteActive` décoché, voie A : écran de fin à 70,4 s, poursuite non jouée.
- `bPoursuiteActive` décoché, voie B : écran de fin à 72,5 s, poursuite non jouée.
- `bCombatActif` décoché, voie A : épée, ribaud et barrière cachés, écran de fin à 76,7 s.
- Pour ces deux réglages : case changée dans le jeu, puis fonction `AppliquerTrace` ou `AppliquerMode` rappelée. La case décochée avant le lancement n'a pas été testée.
- Après les tests : les cases de la carte ont leurs valeurs d'origine.

## Journaux : PASS

- Parcours normaux : aucun « Accessed None ».
- Le journal de l'éditeur en contient quand même 4 erreurs (8 lignes), à 20:57:31 et 20:59:23 (heure du journal).
  - Message : `Accessed None trying to read (real) property CallFunc_GetController_ReturnValue`, nœuds `UnPossess` et `SetActorTickEnabled` de `BP_AmarantePoursuite`.
  - **Causées par la QA** : j'avais retiré le contrôleur du garde pour tester les murs, puis la poursuite a démarré.
- Autres erreurs : 2 `LogAutomationTest` au démarrage, erreurs de connexion de l'outil, « play mode » causées par les appels de la QA.

## Build `Mandat-Lot5b`

- PASS : journal de fabrication « BUILD SUCCESSFUL », 0 erreur, 0 avertissement.
- PASS : les 2 journaux de lancement n'ont ni erreur ni « Accessed None ».
- PASS : aucun fichier de `Content` ou `Config` plus récent que la build.
- **NON VÉRIFIÉ : jouer la build** (poursuite, chute du garde, « Recommencer »).

## NON VÉRIFIÉ

- Le parcours joué dans la build.
- Vrai clavier, vraie souris, manette.
- Commandes classiques (`bCourseAutomatique` décoché) : non rejouées cette fois.
- Le ressenti : à juger par Dyllan.

## État laissé

- Jeu arrêté. Aucun fichier non enregistré.
- `Content` et `Config` identiques avant et après (empreintes comparées).

## Test pour Dyllan

1. Lance la build et va jusqu'à la poursuite.
2. Quand les blocs tombent, je dois voir le garde tomber et rester derrière.
3. Fais P, puis « Recommencer » : quand j'appuie sur Z, je dois avancer.

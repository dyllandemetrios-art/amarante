# QA du lot 8 : hospice, feu et dialogue (8 décembre 2026)

## Verdict : FAIL (un défaut de lisibilité), le reste passe dans l'éditeur

- **FAIL** : la phrase du souvenir est coupée à gauche et à droite dans la fenêtre de jeu de l'éditeur.
- Aucun blocage. Voies A et B finissent. Aucun « Accessed None ».
- Aucun asset, carte ou Blueprint modifié : `Content` et `Config` identiques avant et après.

## À corriger

1. **Souvenir coupé.** On lit « ne voix, très loin : … Puis plus rie ».
   - Vu à 125 % (taille enregistrée sur ce poste) et à 150 %, fenêtre 1430 x 1222.
   - Le texte de fin « siècles » est aussi coupé à 150 % dans cette fenêtre.
   - Cause observée : `WBP_AmaranteSousTitre` > `Ligne`, retour à la ligne automatique décoché.
   - En 16:9, il devrait tenir (calcul : 1596 sur 1920 à 150 %). Non vu à l'écran.
   - Preuves : `Saved/QA-Lot8/m_D.png`, `Saved/VibeUE/Captures/capture-game-20261208-073330.png` et `...073341.png`.
2. **Texte superposé.** F pendant le souvenir : la ligne de F recouvre « Sentir la jusquiame » (`m_D.png`).
3. **Invite qui reste.** « [E] Sentir la jusquiame » reste affichée après le souvenir, même sous le message de fin.

## Points demandés

### 1. Hospice : PASS
- Allongée, assise, debout vues. Guérisseuse entière, de la tête aux pieds.
- 16:9 (1920 x 1080, sans interface) : PASS, `m_169.png`.
- Le reflet se voit, mais c'est une silhouette noire. Allongée, on la devine à peine. Le lit paraît noir dans le miroir.

### 2. Jusquiame : PASS avec réserves
- Reconnaissable sans la couleur : pot, tiges, fleurs en cornet.
- Atteignable sans bouger, en visant. X simulé et E déclenchent.
- Une seule fois : le souvenir ne se rejoue pas à un 2e ni à un 3e appui. Le compteur interne monte pourtant à 3.
- Sans la trouver : écran de fin 44 s après le réveil. PASS.
- Recommencer après un souvenir : compteur 0, départ en 200,15000, poutre remontée à z=900. PASS.
- E pendant la scène allongée : aucune cible, aucun examen. PASS.
  - Remarque : l'interaction n'est pas bloquée en soi. En forçant la visée par script, le souvenir part allongée et les textes s'empilent (`m_reveil.png`). Un joueur ne peut pas viser à ce moment.
- Pause pendant la scène puis Reprendre : pas de blocage. PASS.
- À l'oeil de joueur :
  - Quand la main revient, la caméra tourne le dos à la plante : presque hors champ.
  - Quand on la vise, Aëlya la cache presque entièrement (`m_D.png`).

### 3. F au réveil : PASS
- Une ligne en bas, lisible, sans couvrir miroir ni guérisseuse (`m_B.png`).
- F répété : pas de blocage. 2e F après 6 s : aucune ligne (`m_F.png`).

### 4. Texte de fin « siècles » : PASS à 125 %
- « Tu ne sais plus rien de ces derniers siècles. (texte provisoire) » entier (`m_S.png`).
- À 150 % en fenêtre étroite : coupé (voir défaut 1).
- L'écran final écrit « Aelya » sans tréma (déjà signalé).

### 5. Feu et chute : PASS
- Pilier et poutre brûlent. La poutre tombe, Aëlya tombe, puis noir (`m_chute.png`).
- Au sol : bassin à z=15, tête à z=56, main à z=3. Pas sous le sol.
- Aucune traversée visible. Aucun ragdoll.
- Au réveil : debout, animation normale, commandes rendues.
- Recommencer : poutre, combat, chute et position remis.
- À l'oeil de joueur :
  - La poutre flotte : son dessous est à 45 cm du sol, avec un vide visible.
  - Les flammes sont des cônes jaunes lisses. On comprend « feu », mais c'est rudimentaire.

### 6. `bCombatActif` décoché : PASS
- Valeur en jeu False. La poutre en feu tombe devant la caméra, Aëlya à terre (`m_C.png`).
- Chute puis écran de fin atteints.
- Réglage changé en mémoire seulement, remis à True, non enregistré.

### 7. Dialogue d'Amat : PASS à 100, 125 et 150 %
- Phrase d'Amat et deux réponses entières, même en fenêtre étroite.
- Captures : `Saved/VibeUE/Captures/capture-game-20261208-073244.png`, `...073257.png`, `...073312.png`.
- Déjà connu : « [E] Parler à Amat » reste derrière les boutons. Aëlya cache Amat.
- Réglage remis à son état d'origine (`Reglages.sav` identique).

### 8. Voies et journaux : PASS
- Voie A : écran de fin (87 s en parcours piloté avec examen, 105 s sans).
- Voie B : écran de fin (107 s, sans examen). Choix d'Amat appliqué par script.
- `bPoursuiteActive` décoché : écran de fin, remis ensuite.
- Journal de l'éditeur : 0 « Accessed None ».
  - Erreurs hors lot : `BP_Lighting_Manager` (pack, déjà dans les journaux du 7/12).
  - Deux erreurs Python viennent de mes essais.
- Journaux de la build `Mandat-Lot8` (deux lancements) : 0 erreur, 0 « Accessed None », carte chargée.

## NON VÉRIFIÉ

- Jouer la build (je n'ai lu que ses journaux).
- Vraie manette, vraie souris.
- Affichage 16:9 avec les textes.
- Durée réelle d'une partie jouée par une personne.

## Preuves

- Montages : `Saved/QA-Lot8/`.

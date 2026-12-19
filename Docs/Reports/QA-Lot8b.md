# QA du correctif 8b : hospice, sous-titres, poutre (8 décembre 2026)

## Verdict : PASS dans l'éditeur, avec une réserve sur la poutre

- Les trois défauts de la QA du lot 8 sont corrigés.
- Voies A et B finissent. Aucun « Accessed None ».
- **Réserve** : à l'écran, on ne voit pas la poutre posée sur Aëlya.
- Aucun asset, carte ou Blueprint modifié : `Content` et `Config` identiques avant et après.
- Fenêtre de jeu testée : 1430 x 1222. Captures : `Saved/QA-Lot8b/`.

## Points demandés

### 1. Phrase du souvenir entière à 125 % et 150 % : PASS
- « Une voix, très loin : « Les voisins passent toujours par là… » Puis plus rien. » entière, sur deux lignes.
- Preuves : `11_souvenir_125.png`, `13_souvenir_150.png`.
- Aussi entiers : texte du réveil (`06`, `07`), texte « siècles » (`14`, `15`), écran de fin (`16`, `17`).

### 2. Ligne de F au-dessus de l'invite : PASS
- La ligne de F est en haut. « [E] Sentir la jusquiame » est dessous, lisible.
- F puis E : la ligne de F et le souvenir ne se touchent pas.
- Preuves : `10`, `11` (125 %), `12`, `13` (150 %).

### 3. Invite disparue après le souvenir : PASS
- Après E : cible `None`, invite cachée, compteur 1 (`11`, `13`).
- Pendant le texte de fin et sur l'écran de fin : pas d'invite (`14` à `17`).
- Sans souvenir (fin automatique), en visant la plante : pas d'invite (`21_fin_auto_sans_invite.png`).

### 4. Jusquiame visible au retour des commandes : PASS
- Pot, tiges et fleurs entiers, à gauche du miroir (`08`, `09`).
- Réserve légère : quand on la vise, la guérisseuse cache le pot. Les fleurs restent visibles (`10`).

### 5. Reflet : PASS
- Les personnages du miroir sont éclairés. Ce ne sont plus des silhouettes noires.
- Preuves : `06`, `07`, `08`, `09`.
- Le dessous du lit reste très sombre dans le miroir.

### 6. Poutre : le correctif est en place, mais il ne se lit pas

**Ce que le joueur voit, à la vue de jeu**
- Une poutre en feu descend derrière Aëlya. Elle plie les genoux (`01`, `04`, `05`).
- À la fin, elle est couchée **devant** la poutre : tête, épaules et un bras (`02`, `03`).
- Ses jambes sont cachées derrière. On ne voit pas la poutre sur elle.
- Avec combat, le ribaud reste debout à côté d'elle.
- Puis l'écran devient noir, vu 2,6 s après l'impact (`22_fond_noir_apres_chute.png`).

**Compris ou non ?** (jugement sur images fixes)
- On comprend : une poutre en feu tombe et Aëlya s'effondre.
- On ne comprend pas qu'elle l'écrase ou la bloque.

**Flotte-t-elle ?**
- Non, plus de façon gênante. Le bout gauche touche le sol (point le plus bas : z = 1).
- Elle penche. L'autre bout est en l'air, c'est voulu.

**Le rapport de l'auteur dit-il vrai ?**
- Oui pour la géométrie. Le bassin est sous la poutre : os à z = 16, dessous de la poutre à z = 26.
- Non pour l'image : « poutre posée » ne se voit pas à la vue de jeu. Le relecteur a raison.
- La poitrine entre un peu dans la poutre (os à z = 24, dessous à 27). Cela ne se voit pas.
- Sans combat, sur le **parcours entier**, la vue est la même : Aëlya devant la poutre (`19`, `20`).
- La capture `Saved/Lot8b/02` (poutre en travers du corps) vient d'un test lancé depuis la zone de chute. Elle ne montre pas ce que voit le joueur.

**Précision de Dyllan**
- Il imagine : la poutre tombe, puis fond noir. Cinématique à prévoir plus tard.
- La suite actuelle va dans ce sens. La réserve n'est donc pas bloquante.

## Parcours et réglages

Touches simulées, pilote automatique. Les durées sont en temps de jeu.

- Voie A à 125 % : écran de fin. PASS. La durée n'est pas mesurable (pauses pour captures).
- Voie B à 150 % : écran de fin à 131,8 s, pauses comprises. PASS.
  - Le choix « porte ouverte » d'Amat est appliqué par script.
- `bCombatActif` décoché avant le lancement, parcours entier : valeur en jeu False, écran de fin à 83,4 s. PASS.
- `bPoursuiteActive` décoché avant le lancement : valeur en jeu False, écran de fin à 77,1 s. PASS.
- Recommencer (après la voie A) : PASS (`18_apres_recommencer.png`).
  - Départ en 200, 15000. Compteur 0, plus d'étiquette sur la jusquiame.
  - Poutre remontée à z = 900 et droite. Épée, coups et chute remis à zéro.
- Réglages remis : les deux cases sont cochées, rien à enregistrer.
- `Reglages.sav` remis à son état d'origine (125 %), même empreinte.

## Journaux : PASS

- Éditeur (`Saved/Logs/Amarante_AshesAwaken.log`) : 0 « Accessed None ».
  - Erreurs Python : elles viennent de mes essais de QA.
  - Autres : messages de la connexion MCP, et deux « Condition failed » au démarrage.
- Build `Mandat-Lot8b`, journaux des deux lancements : 0 erreur, 0 « Accessed None ».

## NON VÉRIFIÉ

- Jouer la build (j'ai seulement lu ses journaux).
- Vraie manette, vraie souris.
- Écran 16:9 et autres formes de fenêtre.
- Mouvement de la chute en temps réel (jugé sur images fixes).
- Dialogue d'Amat, textes de poursuite, de Madeleine et de l'épée : non rejoués à l'écran.
- Durée d'une partie jouée par une personne.

## Déjà connu, non corrigé

- L'écran de fin écrit « Aelya » sans tréma (`16`).

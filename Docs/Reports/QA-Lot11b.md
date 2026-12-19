# QA du lot 11b : décors le long de la fuite (8 décembre 2026)

## Verdict actuel, après le correctif caméra : PASS dans l'éditeur, avec réserves

- **Le défaut est corrigé : la caméra n'entre plus dans la foule et Aëlya reste visible.**
- Réserves mineures : la disparition d'un personnage se voit, et il y a de brefs clignotements.
- Build `Mandat-Lot11b-c` et jeu à la main : NON VÉRIFIÉ.
- Le premier passage est gardé plus bas, pour mémoire.

## Complément : voie B après le correctif caméra (8 décembre, soir) : PASS dans l'éditeur

- PASS : porte ouverte, capture, Reprendre, jusqu'à l'écran de fin, puis Recommencer.
- PASS : `11b defauts : avant=0 pendant=0 reveil=0 mur=0 amat_absent=0`.
- PASS : aucun personnage de la foule masqué sur le trajet ni à la Madeleine. Caméra jamais dans la foule.
- PASS : aucun `Accessed None`. Rien à enregistrer, réglages inchangés.
- Captures : `200401`, `200422`, `200430`, `200538`, `200602`.
- NON VÉRIFIÉ : capture après l'attaque, G tenu et esquive à la Madeleine en voie B, build, jeu à la main.
- Hors lot : l'écran de fin écrit « Aelya » sans tréma.
- Le « voie B non rejouée » du deuxième passage est levé par ce complément.

## Deuxième passage : parvis et nef

- PASS : 1584 placements (792 au parvis, 792 dans la nef), le long des murs et dans les coins, 12 regards, inclinaison -10.
- Caméra dans un personnage de la foule : **0**. Aëlya cachée par la foule : **0** (4 points du corps contrôlés).
- Personnages masqués à la fois : aucun dans la plupart des cas, 8 au maximum.
- PASS en marchant le long des murs : caméra dans un personnage 0 image.
- Captures `181421` et `181428` : au point de l'ancien défaut (nef nord-est), Aëlya est dégagée. Un seul personnage est masqué, celui qui gênait.

## Deuxième passage : disparition et clignotement

- PASS : pas de disparition massive. Le masquage reste près de la ligne caméra et Aëlya (484 cm au plus de la caméra).
- **Réserve 1, la disparition se voit.** Même point de vue, captures `181815` (réglage coupé) et `181816` (réglage actif) : un personnage accroupi, à côté d'Aëlya et bien visible, disparaît avec son ombre. Il ne la cachait pas.
- **Réserve 2, brefs clignotements** (un personnage change deux fois en moins de 0,3 s), surtout dans les coins et quand la caméra tourne :
  - caméra vers l'avant : 2 dans la nef (2641 images), 6 au parvis (2178 images) ;
  - caméra qui tourne sans arrêt : 6 dans la nef, 6 au parvis ;
  - le plus court : 0,008 s, soit une image.
- Piste pour l'auteur : un seuil de retour un peu plus grand que 90 cm, ou un petit délai. Non testé.
- À juger par Dyllan : est-ce choquant en jeu ? Le test automatique ne le dit pas.

## Deuxième passage : mur près de la barricade

- PASS : dos à la barricade, la caméra passe derrière le mur (Y 15654). `ECR_IGNORE` : la caméra ignore le mur.
- PASS : le joueur est toujours arrêté à Y 15315.
- PASS : avant l'attaque et après Recommencer, `ECR_BLOCK`, comme avant.
- À savoir : la barricade cache alors le bas du corps d'Aëlya (captures `181823`, `181827`).

## Deuxième passage : pas de régression

- PASS : voie A complète, capture, Reprendre, G tenu à la Madeleine, `ecran de fin` à 121,6 s.
- PASS : `11b defauts : avant=0 pendant=0 reveil=0 mur=0 amat_absent=0`.
- PASS : aucun personnage de la foule masqué sur le trajet ni à la Madeleine.
- PASS : invite de la main, Dolça, famille et poutre lisibles (captures `182002`, `182007`).
- PASS : foule de la nef masquée pendant l'écran noir seulement (`30->0 ecran=True pause=True`).
- PASS : capture après l'attaque, Reprendre, Recommencer, « Parler à Amat ».
- PASS : aucun `Accessed None`. `Content` et `Config` identiques avant et après. Rien à enregistrer. Jeu arrêté.
- NON VÉRIFIÉ : voie B (non rejouée par la QA après ce correctif), cadence avec la nouvelle fonction.

## Deuxième passage : incident

- Le jeu simulé s'est arrêté seul une fois, à 17:12:06 (heure du journal), sans commande de la QA dans le journal.
- La fenêtre avait ensuite une autre taille. Un geste à l'écran est possible : non confirmé.
- Aucun fichier modifié, aucun plantage. Le test interrompu a été refait en entier pour la nef.

---

# Premier passage (avant le correctif caméra)

## Verdict : PASS dans l'éditeur, avec un défaut mineur

- Le parcours va au bout dans les deux voies, jusqu'à l'écran de fin.
- **Défaut mineur (FAIL sur ce seul point) : près d'un mur, la caméra passe derrière ou dans un personnage de la foule.**
- Build et jeu à la main : NON VÉRIFIÉ.

Foule : les personnages ajoutés. Collision : ce qui arrête le joueur ou la caméra.

## Méthode et limites

- Éditeur ouvert, rien à enregistrer au début. Fenêtre non réduite.
- Jeu piloté par script. Touches simulées : E, G, Espace, clic, W, P.
- La marche est surtout commandée par script. Les boutons des menus sont déclenchés par script.
- La capture par le garde est provoquée. Le combat et les vues utilisent des téléportations.
- Les réglages sont changés dans la partie en cours seulement.
- Fenêtre de jeu étroite (679 x 752). Un écran large n'est pas vérifié.
- Fin de séance : jeu arrêté, rien à enregistrer. `Content` et `Config` identiques avant et après (taille et date). `Reglages.sav` non modifié.

Captures : `Saved/VibeUE/Captures/`, préfixe `capture-game-20261208-`.

## Parcours complets

- PASS, voie A : porte barrée, capture, Reprendre, jusqu'au réveil. `ecran de fin` à 119,0 s.
- PASS, voie B : porte ouverte, capture, Reprendre, jusqu'au réveil. `ecran de fin` à 136,8 s.
- PASS, voie A avec G tenu et esquive à la Madeleine : `ecran de fin` à 129,5 s.
- PASS : capture après l'attaque puis Reprendre. `visibles=123/138 mur30_cache=True` avant et après.
- PASS : Recommencer depuis la pause. `visibles=0/138 mur30_cache=False attaque=False`.

## Rien avant l'attaque, rien au réveil

- PASS, voies A et B : `11b defauts : avant=0 pendant=0 reveil=0 mur=0 amat_absent=0`.
- Voie A : 646 images avant l'attaque, 1555 pendant, 403 au réveil. Voie B : 701, 1873, 430.
- PASS : `au reveil, 0 visibles`.
- Carte : 138 ajouts, tous cachés par défaut, 0 avec collision ou effet sur la navigation.

## Passage libre d'au moins 2 mètres

- PASS : mesure sur le trajet, entre les murs et les ajouts.
- Carrefour : au moins 768 cm libres.
- Cours : **212 cm au plus étroit**, vers (5450, 13850). La marge est de 12 cm.
- Parvis : au moins 705 cm. Rue en feu : au moins 359 cm.
- Aucun blocage dû aux ajouts pendant les parcours.

## Garde, saisie, poursuite, esquive, combat

- PASS, saisie : `saisie : reussie` dans les deux voies. Capture `172934` : les fuyards restent au fond.
- PASS, poursuite : `fuite : depart` puis `fuite : garde arrete`. Capture `172959`.
- PASS, garde : capture puis Reprendre dans les deux voies.
- PASS, combat : `epee`, `touche 1`, `touche 2`, `chute`.
- PASS, esquive à la Madeleine : de (9725, 15200) à (9725, 14879).
- PASS, esquive à travers un voisin, la foule et une forme au sol : 300 à 303 cm en 0,25 s, comme le témoin (300 cm).

## Mur GB_CERT_02_Mur_30 invisible

- PASS, barricade : en avançant, Aëlya s'arrête à Y 15315, au ras de la barricade. Capture `173930`.
- PASS, ruelle : aucun trou vu depuis trois angles. Captures `173930`, `173941`, `173942`.
- À savoir : dos à la barricade, la caméra bute sur le mur invisible, à Y 15338. Elle colle au dos d'Aëlya (capture `173938`). Le mur existait déjà, mais on ne le voit plus. Cela peut surprendre.
- NON VÉRIFIÉ : changement d'éclairage dû à l'ombre absente du mur.

## Caméra dans la foule ou la fumée

- PASS sur le trajet : 0 image avec la caméra dans un ajout, dans les parcours observés.
- **FAIL mineur, hors trajet, foule :**
  - Nef nord-est, Aëlya en (11130, 15760), regard vers le centre : la caméra est dans `CERT_F_Foule_Nef_Nord_Est_2`. Un corps couvre presque tout l'écran. Capture `174017`.
  - Nef sud-ouest, Aëlya en (9740, 14650) : un personnage de la foule cache Aëlya. Capture `174016`.
  - L'auteur l'annonçait (« À savoir »).
- PASS, fumée : caméra dans une boule de fumée de la nef, voile léger, scène lisible. Capture `174029`. Fumée affichée à la main pour ce test.

## Madeleine sous la fumée

- PASS, invite de la main : lisible. Captures `173433`, `173704`.
- PASS, Dolça et famille : visibles. Mêmes captures.
- PASS, main tenue : `bMainTenue=True` avec G maintenu.
- PASS, poutre : visible avec l'invite « Esquive ! ». Captures `173444`, `173709`.
- PASS : le pan de mur et la poutre ne touchent aucun personnage de la foule.
- À juger : la fumée de la nef est très légère. On la voit surtout dans le ciel.
- À savoir : après l'esquive, la caméra se rapproche beaucoup d'Aëlya (capture `173712`). Les ajouts n'ont pas de collision : ils n'en sont pas la cause.

## Foule masquée derrière l'écran noir

- PASS : la foule passe de 30 à 0 sur la même image que l'écran, opacité 1,00, jeu en pause.
- PASS : écran de l'effondrement entièrement noir sur capture (`175005`).
- La fumée de la nef et les autres ajouts apparaissent aussi pendant un écran noir.
- NON VÉRIFIÉ : `bEcransActifs` décoché (la foule disparaîtrait à vue, selon l'auteur). `bFouleNefResteVisible` coché non rejoué.

## « Parler à Amat »

- PASS : présent avant son départ (`cible=CERT_Amat`).
- PASS : absent après la réponse et le départ, avant l'attaque (`cible=None invite=HIDDEN`).
- PASS : absent après le départ à l'attaque.
- PASS : de nouveau présent après Recommencer.

## Réglages décochés

- PASS, `bDecorsFuite`, voie A jusqu'à la fin : 0 ajout visible à tous les moments, mur jamais caché. Les `pendant=1501 mur=1507` du script sont attendus ici : il compte les ajouts comme devant être visibles.
- PASS, `bCombatActif` et `bPoursuiteActive`, voies A et B jusqu'à la fin. Aucune fuite lancée. Ajouts conformes (`0` défaut).
- Pour ces deux réglages, le test appelle aussi `AppliquerMode` et `AppliquerTrace`, car ils sont lus au démarrage.
- Un essai sans ces appels s'est bloqué sur les anciens murs : erreur de méthode, pas du jeu.

## Cadence d'images

- PASS dans l'éditeur : médiane 8,3 ms avec et sans les ajouts, à six endroits.
- 95e centile : 8,5 à 9,7 ms avec, 8,6 à 9,4 ms sans.
- 8,3 ms est le plafond de l'éditeur (120 images par seconde), en petite fenêtre.
- NON VÉRIFIÉ : build, 1920 x 1080, machine plus faible.

## Journaux

- PASS : `Saved/Logs/Amarante_AshesAwaken.log`, aucun `Accessed None`, aucune erreur de Blueprint, aucun plantage.
- Erreurs présentes, sans lien avec le lot : deux `LogAutomationTest: Condition failed` au démarrage, des messages de connexion de l'outil, et `The Editor is currently in a play mode` causé par les scripts de test.

## Non vérifié

- Jeu à la main : clavier, souris, manette.
- Build `Mandat-Lot11b-b` jouée.
- Réglages `bPNJAjoutes`, `bFamilleSuit`, `bEcransActifs`, `bFouleNefResteVisible`.
- Ressenti : densité, ton de la rue en feu, personnages figés. À juger par Dyllan.

# Lot 11b : décors le long de la fuite (8 décembre 2026)

Tout est provisoire. Relecture faite (`Revue-Lot11b.md`). QA PASS avec un défaut mineur (`QA-Lot11b.md`), corrigé depuis. Ce dernier correctif n'est pas encore passé par la QA.

PNJ : personnage non joueur. Collision : ce qui arrête le joueur.

## L'essentiel

- Carrefour : trois personnes qui fuient, de la fumée derrière les murs.
- Grand-rue : de la fumée, et trois hommes armés au loin, derrière une barricade, dans une ruelle.
- Cours : sept voisins en fuite.
- Parvis et nef : la foule contre les murs. Fumée dans la nef quand le feu prend.
- La foule de la nef disparaît pendant l'écran noir de l'effondrement.
- Rue en feu : cinq formes au sol, de la fumée. Pas de sang.
- Rien n'apparaît avant l'attaque. Tout disparaît au réveil.
- « Parler à Amat » ne s'affiche plus quand il n'est plus là.

## Quel réglage coupe quoi

Acteur `CERT_DecorsFuite` (lot 11b) :

- `bDecorsFuite` décoché : coupe **tout le lot 11b** (fuyards, hommes armés, barricade, ruelle, foule, toutes les fumées, formes au sol). Le mur de la grand-rue redevient visible.
- `bFouleNefResteVisible` coché : la foule de la nef reste visible après l'effondrement. Décoché par défaut.
- `bMasquerFouleGenante` (coché) : masque un personnage de la foule qui gêne la vue. `RayonMasquageFoule` : 90 (centimètres).

Acteur `CERT_VieAvant` (lot 11a) :

- `bPNJAjoutes` décoché : coupe **seulement** les PNJ de la rue, de la cour et de la porte (lot 11a). Il ne coupe rien du lot 11b.

À savoir :

- Le correctif d'Amat reste actif quels que soient ces réglages.
- Il n'y a pas de réglage séparé pour la fumée, la foule ou les formes. Pour un seul groupe : dossier `CERT_Fuite_Decors` de l'Outliner (un sous-dossier par lieu).

## Modifié

### Blueprints

- Nouveau : `/Game/Amarante/Recit/BP_AmaranteDecorsFuite`, commenté en français.
- Les ajouts portent l'étiquette `CERT_Fuite`. Trois groupes ont aussi `CERT_FouleNef`, `CERT_FumeeNef` et `CERT_Foule` (parvis et nef).
- `BP_AmaranteVieAvant`, fonction `Appliquer` : quand la famille est partie, la collision de `CERT_Amat` est coupée. Plus d'invite à sa place vide, plus de bloc invisible à cet endroit.

### Matières (`/Game/Amarante/Recit`)

- `M_AmaranteFumee`, et sa variante `MI_AmaranteFumeeNef` pour la nef.
- `M_AmaranteHabit` (brun clair) : fuyards et foule. Le garde reste blanc.
- `M_AmaranteSombre` : hommes armés et formes au sol.

### Carte

- 138 objets ajoutés, dont 69 personnages immobiles. Aucune collision, aucun effet sur la navigation.
- Un acteur de réglage `CERT_DecorsFuite`, dans `Prototype/Gameplay/Certification`.
- Aucun objet existant déplacé ni supprimé.
- **Un mur masqué en jeu : `GB_CERT_02_Mur_30`** (côté nord de la grand-rue). Il devient invisible pendant l'attaque. Sa collision reste. Une barricade basse est posée à sa place, une ruelle derrière.
- Trois petites fumées au sol ont été créées puis retirées pendant le lot. Elles n'existaient pas avant.

### Animations du pack `FreeAnimationLibrary` utilisées

- `anim_Crouch_Idle`, `AS_Sleep_02`, `AS_Sleep_03` (ajoutées à la liste « À garder » du Relais), et aussi `AS_Sleep_01`.
- Les formes au sol sont des poses de sommeil figées.

## Correctif (après la relecture)

### 1. Fumée dans la nef

- Elle est demandée par le canon. La mention « NON DÉFINI » du premier rapport était fausse : retirée.
- 15 boules de fumée, au fond, sur les côtés et en hauteur, toutes derrière la famille.
- Elle apparaît à l'écran « La famille se réfugie dans l'église. Le feu prend » (écran déjà existant).
- Sur capture : invite de la main, Dolça et famille restent lisibles. La densité reste à juger en jeu.

### 2. Foule de la nef pendant l'effondrement

**Choix provisoire, à valider par Dyllan.**

- Les 30 personnages de la nef sont masqués à l'écran « Vidal pousse Amat… La famille est ensevelie ».
- Aucun corps ni texte ajouté. Le parvis garde sa foule.
- Avec les écrans coupés (`bEcransActifs`), la foule disparaîtrait à vue.
- Avant cet écran, elle reste debout et calme pendant que la scène commence.

### 3. Technique

- `BP_AmaranteDecorsFuite` agit aussi pendant les écrans noirs (le jeu y est en pause).

### 4. Foule qui gênait la vue (défaut relevé par la QA)

- Nouvelle fonction `MasquerFouleGenante`. Un personnage de la foule à moins de 90 cm de la ligne entre la caméra et Aëlya est masqué (vue de dessus). Il revient dès qu'elle s'écarte.
- Concerne les 51 personnages du parvis et de la nef. Caméra du joueur, scènes de la Madeleine et collisions : non touchées.
- Balayage parvis et nef, 1224 placements. Avant : caméra dans un personnage 176 fois, Aëlya cachée 542 fois. Après : 0 et 0.
- Sur les voies A et B : aucun personnage de la foule masqué le long du trajet.
- À savoir : de près, on peut voir un personnage disparaître. Choix provisoire.
- Non couvert : les fuyards du carrefour et des cours. Pour les ajouter : étiquette `CERT_Foule` sur ces acteurs.

### 5. Caméra et mur invisible

- Nouvelle fonction `CameraMur`. Pendant l'attaque, la caméra traverse `GB_CERT_02_Mur_30`. Le joueur reste arrêté. Au réveil et après Recommencer, comme avant.
- Capture dos à la barricade : la caméra reste à distance. La barricade cache alors les jambes d'Aëlya.
- Vu au même endroit : la famille se place derrière Aëlya, donc dans la barricade. Ce placement n'est pas de ce lot. Non corrigé.

### Tests du dernier correctif (après redémarrage d'Unreal)

- PASS : voies A et B jusqu'à l'écran de fin, avec capture puis Reprendre, aucun défaut relevé.
- PASS : caméra du mur correcte à chaque image des deux voies.
- PASS : capture après l'attaque puis Reprendre, Recommencer, « Parler à Amat ».
- PASS : journal de l'éditeur, aucun « Accessed None ».
- Cadence : éditeur en arrière-plan pendant cette séance, chiffres non comparables aux précédents. Fonction active ou coupée au point de départ : 21,2 à 21,7 ms contre 21,5 ms.

## Choix faits sans demande

NON DÉFINI AU CANON : décision de Dyllan. Pour chacun : garder (actuel) ou retirer.

- Six enfants (mannequins réduits) : un au carrefour, un dans les cours, deux au parvis, deux dans la nef.
- Un duo « Mère » et « Enfant » dans les cours (noms dans l'Outliner seulement).
- Des lances pour les hommes armés.
- Une barricade dans la grand-rue. Le canon ne dit pas qui barre quoi.

## Testé

Dans l'éditeur, après redémarrage d'Unreal, après le correctif de la nef. Parcours pilotés par script, touches simulées. Les boutons sont déclenchés par script. La capture par le garde est provoquée.

- PASS : voies A et B jusqu'à l'écran de fin, avec capture (avant l'attaque) puis Reprendre.
- PASS : contrôle à chaque image dans les deux voies. Rien avant l'attaque, rien au réveil, aucun défaut relevé.
- PASS : écran de l'église, fumée de la nef 15 sur 15. Écran de l'effondrement, foule de la nef 0 sur 30.
- PASS : `bFouleNefResteVisible` coché, foule 30 sur 30 à l'effondrement (voie A).
- PASS : `bDecorsFuite` décoché, voie A entière : aucun ajout visible, mur visible.
- PASS : capture après l'attaque puis Reprendre, les ajouts restent.
- PASS : Recommencer depuis la pause, 0 ajout visible, mur de nouveau visible.
- PASS : « Parler à Amat » présent avant son départ, absent après, présent après Recommencer.
- PASS : journal de l'éditeur, aucun « Accessed None ».

## Cadence d'images

- Avec et sans les ajouts, à cinq endroits : environ 8,3 ms dans les deux cas (carrefour avec : 8,6 ms).
- Limite : c'est le plafond de l'éditeur (120 images par seconde), dans une petite fenêtre. Grand écran et build non mesurés.

## Non vérifié

- Jeu à la main : clavier, souris, manette.
- Build jouée en entier.
- Cadence en 1920 x 1080 et sur une machine plus faible.
- Le ressenti : densité de la fumée, de la foule, ton de la rue en feu, disparition de la foule.
- La poutre qui tombe dans la nef : pas isolée sur une capture avec la fumée.
- Le dernier correctif joué à la main (disparition de la foule, caméra à la barricade).
- La vue sur les hommes armés : vue en plaçant la caméra. En jouant, il faut tourner la tête à gauche.
- `bCombatActif`, `bPoursuiteActive`, `bFamilleSuit`, `bPNJAjoutes`, `bEcransActifs` décochés : pas rejoués.

## À savoir

- On peut traverser tous les personnages.
- Les fuyards sont figés en pleine course.
- Les fumées des rues sont surtout au loin et en hauteur, pas autour d'Aëlya.
- Constat hors lot : à la Madeleine, l'invite dit « Maintiens G ». Non touchée.

## Référence canon

- LDD v2.2, « Carte d'intention micro — Béziers, prototype », carrefour : « cloches, cris, fumée » : ÉCART partiel (pas de son). Deux chemins distincts : géométrie inchangée, à juger en jouant.
- Même section, grand-rue « dans la fumée et parmi les assaillants » : ÉCART partiel. Fumée surtout au loin, assaillants à distance.
- Même section, cours « au milieu des voisins en fuite » : ÉCART partiel (figés).
- Même section, parvis et nef, fumée et « lisibilité sous fumée, invite claire » : CONFORME pour la nef sur capture. Densité à juger.
- Même section, rues en feu « Massacre autour d'elle. Chaos visuel sans bloquer le chemin critique » : chemin libre CONFORME. Massacre et chaos visuel : ÉCART partiel.
- GDD V4.9, « Tutoriel », conséquence locale (grand-rue « plus exposée », cours « encombré » de voisins) : ÉCART partiel. Les deux voies sont peu différentes.
- GDD V4.9, « Déroulé et apprentissage », moment 6 (la famille fait partie de la foule) : ÉCART partiel. Foule immobile, à part, puis masquée.
- Même section, moment 7 (« tout la pousse à fuir ») : ÉCART partiel.
- GDD V4.9, « Garde-fous de production », ton de la Madeleine (« fumée, sons, hors-champ, corps ») : fumée présente, sons absents (ÉCART).
- Même section, « la géométrie reste la même » : ÉCART mineur (mur invisible, ruelle décorative). À accepter par toi.

## Décisions pour toi

### La foule de la nef à l'effondrement

NON DÉFINI AU CANON : décision de Dyllan.

- La masquer derrière l'écran noir (actuel).
- La garder visible (cocher `bFouleNefResteVisible`).

### Les formes au sol

NON DÉFINI AU CANON : décision de Dyllan.

- Garder des mannequins sombres allongés (actuel).
- Les remplacer par des formes couvertes d'un drap.

### Les hommes armés

Le LDD dit « parmi les assaillants » : la ruelle est un écart à ce texte. La mise en scène reste à choisir.

- Garder la ruelle derrière la barricade (actuel, la voie reste sûre).
- Les mettre dans la grand-rue, immobiles, plus proches du trajet.

## Build

- **À jouer : `D:\GameDev\Builds\Amarante\Mandat-Lot11b-c`**. Windows Development réussie, 0 erreur, 0 avertissement.
- Deux lancements : la carte se charge, 0 erreur, 0 « Accessed None ». Aucune partie jouée dans la build.
- `Mandat-Lot11b` et `Mandat-Lot11b-b` sont dépassées.

## Captures

`C:\Users\Boite\AppData\Local\Temp\claude\s\002790971664\scratchpad\envoi11b\` (dossier temporaire) : `1-carrefour.jpg`, `2-grand-rue.jpg`, `3-cours.jpg`, `4-parvis.jpg` (avant la fumée de la nef), `5-rue-en-feu.jpg`, `6-nef-fumee.jpg`. Pour la rue en feu, la famille a été masquée à la main. Le champ de vision des captures 1 à 5 est élargi.

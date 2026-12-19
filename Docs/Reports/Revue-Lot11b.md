# Revue du lot 11b : décors le long de la fuite (8 décembre 2026)

Lecture seule. Rien n'a été modifié, ni lancé.

PNJ : personnage non joueur. Collision : ce qui arrête le joueur ou la caméra.

## Verdict

- Aucun défaut de code relevé dans les scripts du lot.
- Le ton est sobre : pas de sang, pas de mise à mort, formes au sol le long des murs.
- Deux points importants : la fumée de la nef n'est pas un choix libre, et la foule reste intacte pendant l'effondrement.

Sources lues : fiche, rapport auteur, canon, scripts `lot11b_carte.py`, `lot11b_bp.py`, `lot11b_run.py`, `lot11b_t2.py`, les cinq captures. Les scripts montrent l'intention de l'auteur. La carte et les Blueprints n'ont pas été ouverts dans Unreal.

## Écarts importants

### 1. La fumée de la nef est définie au canon

- Le rapport la classe « NON DÉFINI AU CANON » et propose « Rester sans fumée ».
- LDD, « Carte d'intention micro », repère « Parvis et nef » : « Lisibilité sous fumée ».
- Même section, second tableau : l'obstacle de la Madeleine est « Fumée ».
- GDD, « Garde-fous de production », Ton : la Madeleine montre « fumée, sons, hors-champ, corps ».
- Rester sans fumée est donc un écart, pas une option neutre.
- Seuls la densité et le placement restent à choisir.

### 2. La foule reste intacte pendant l'effondrement

- D'après le Blueprint, tous les ajouts restent visibles de l'attaque au réveil.
- La foule de la nef (30 personnages) reste donc debout ou accroupie pendant que le feu prend et que la famille est ensevelie. Aucun ne réagit.
- GDD, « Déroulé et apprentissage », moment 6 : la famille « fait partie de la foule ». Le feu prend, des poutres tombent.
- Ni le rapport ni les « Décisions pour toi » n'en parlent.
- Sur la capture du parvis, la foule forme une rangée calme. La famille traverse un espace vide. Cela peut se lire comme des spectateurs. À juger en jeu.
- NON VÉRIFIÉ : un personnage de la foule traversé par une poutre ou par le pan de mur.

## Écarts moyens

### 3. La fumée est au loin, pas autour d'Aëlya

- Les colonnes sont placées derrière les murs ou en hauteur. Les trois fumées au sol ont été retirées.
- Sur les captures, on la voit surtout dans le ciel.
- LDD, « Carte d'intention micro » : grand-rue « dans la fumée ».
- Même section, rues en feu : « Massacre autour d'elle. Chaos visuel sans bloquer le chemin critique. »
- Le rapport écrit « La fumée est là » pour la grand-rue. C'est trop favorable.
- La citation des rues en feu omet « Chaos visuel ». Cet écart n'est pas annoncé.

### 4. Les deux voies sont peu différenciées

- Le rapport ne cite pas le GDD, « Tutoriel », conséquence locale. Il fait pourtant autorité sur le LDD.
- Barrée : grand-rue « plus exposée à la fumée et aux assaillants ».
- Ouverte : raccourci « encombré de voisins qui fuient ».
- Les cours ont sept voisins collés aux murs, sans gêne. « Encombré » n'est pas atteint.
- La grand-rue a trois hommes au loin, visibles en tournant à gauche. « Plus exposée » est faible.
- La fiche demandait bien « assaillants immobiles au loin » et 2 mètres libres. L'auteur a suivi la fiche.

### 5. La place des hommes armés n'est pas totalement libre

- Le rapport la classe « NON DÉFINI AU CANON ».
- Le LDD dit « parmi les assaillants ». La ruelle derrière une barricade est un écart à ce texte.
- La forme exacte de la mise en scène reste à choisir.

### 6. Contenu ajouté sans être signalé comme choix

NON DÉFINI AU CANON : décision de Dyllan.

- Six enfants (mannequins adultes réduits) : carrefour, cours, parvis, nef. Deux sont dans la nef.
- Un duo nommé « Mère » et « Enfant » dans les cours.
- Des lances pour les hommes armés. Le canon parle de ribauds, sans fixer cet équipement.
- Une barricade. Le canon ne dit pas qui barre quoi dans la grand-rue.

### 7. Le mur `GB_CERT_02_Mur_30` invisible

- Le script cache le mur et garde sa collision. Le passage reste fermé.
- La barricade a la même emprise au sol. Elle est basse, le mur invisible garde sa hauteur.
- Risque : la caméra peut buter sur du vide. Les regards du jeu (lignes de vue) restent aussi bloqués.
- Risque : le mur n'a plus d'ombre pendant l'attaque. L'éclairage de la rue peut changer.
- Les murs et le sol de la ruelle n'ont aucune collision. Seul `Mur_30` empêche d'y aller depuis la grand-rue.
- NON VÉRIFIÉ : pousser contre la barricade, tourner la caméra tout près, fermeture de la ruelle côté est.
- GDD, « Garde-fous de production » : « la géométrie reste la même » entre les états de la ville. Ici, un mur disparaît à la vue et une ruelle apparaît. Le rapport l'annonce comme écart mineur. À accepter par Dyllan.
- La règle de la fiche (« masqué, et noté ») est respectée.

## Écarts mineurs

### 8. Formes au sol

- Les poses viennent d'animations de sommeil, figées à la première image.
- Sur la capture, une forme a une jambe levée. Elle peut sembler dormir ou bouger.
- Les hommes armés et les morts partagent la même matière sombre.
- La représentation reste un vrai choix : GDD, « Rating », la laisse à régler en production.

### 9. Réglages et noms

- La fiche demande « un réglage » pour couper les PNJ ajoutés. Il y en a deux : `bPNJAjoutes` (lot 11a) et `bDecorsFuite` (lot 11b).
- `bPNJAjoutes` décoché ne coupe pas les PNJ du lot 11b. Le nom peut tromper.
- Aucun réglage séparé pour la fumée, la foule ou les formes au sol. Un retour sur le ton oblige à tout couper ou à passer par l'Outliner.

### 10. Assets

- Le lot utilise `anim_Crouch_Idle`, `AS_Sleep_02` et `AS_Sleep_03` du pack `FreeAnimationLibrary`. Le rapport ne le dit pas.
- La liste « À garder » de `Docs/AI/Relais-Codex-Claude.md` ne cite que `AS_Sit_01` et `AS_Sleep_01`. À compléter avant tout nettoyage.
- Aucun asset déplacé.

### 11. Références canon

- La section « Référence canon » de la fiche ne couvre pas le lot 11b.
- « Deux chemins distincts, CONFORME » : aucun test cité ne le montre. À juger en jouant.
- La phrase « fumée, sons, hors-champ, corps » vise la Madeleine. Dans la nef, la fumée et les sons manquent.

## Écarts annoncés par l'auteur

- Pas de sons : écart réel. LDD (carrefour) et GDD (« Tutoriel », couche 2) demandent cloches et cris. La fiche les exclut de ce lot. Un lot son reste à prévoir.
- Personnages figés : conforme à la fiche (« Aucune animation »). Écart avec « en fuite ».
- Pas de fumée dans la nef : voir le point 1.

## Vérifié à la source

- Les citations du LDD et du GDD du rapport existent, avec les réserves des points 3 et 11.
- Le script donne bien 123 ajouts, dont 69 personnages.
- Le journal de build indique « BUILD SUCCESSFUL », 0 erreur, 0 avertissement.

## Non vérifié

- Les résultats des tests en jeu : non rejoués.
- Les Blueprints et la carte dans l'éditeur.
- Le correctif d'Amat avec `bPNJAjoutes` ou `bFamilleSuit` décochés. L'auteur ne l'a pas rejoué non plus.

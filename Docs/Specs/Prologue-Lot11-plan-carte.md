# Lot 11 : plan de la carte (proposition, rien n'est construit)

Écrit le 8 décembre 2026. À valider par Dyllan avant tout travail dans Unreal.

PNJ : personnage non joueur. Greybox : volumes simples, sans habillage.

## Les deux dessins

Le haut du dessin est l'avant. Bleu : déjà dans le jeu. Orange : à ajouter.

![La rue et la cour](Lot11-carte-rue.png)

![Tout le parcours](Lot11-carte-parcours.png)

## Lot 11a : la vie d'avant

### La rue

- Le départ recule. La cour est à environ 32 mètres, au lieu de 12.
- Aëlya arrive dans la rue, croise des voisins, observe l'indice, puis entre dans la cour.
- Quatre voisins immobiles, tournés vers elle ou entre eux.
- Aucun choix de dialogue avec eux. Le seul dialogue à deux choix reste celui d'Amat.

### La cour

- Dolça assise sur une marche, avec sa poupée (un petit volume).
- Un escalier contre le mur de gauche en entrant dans la cour (en haut du dessin). Vidal est dessus, il descend.
- Amat à la barre, comme aujourd'hui.
- Derrière la porte de la cour : une petite ouverture avec un voisin, visible si la porte reste ouverte.
- Quand la famille part, Dolça et Vidal immobiles sont masqués. La famille qui suit les remplace.

## Lot 11b : le long de la fuite

- Carrefour : fumée, deux ou trois personnes qui fuient. Les deux chemins restent bien visibles.
- Grand-rue : fumée, assaillants immobiles au loin.
- Cours : voisins en fuite.
- Parvis et nef : la foule, serrée contre les murs.
- Rue en feu : formes au sol, fumée. Sobre, sans spectacle.

## Règles de construction

- Aucun PNJ ni décor ne bloque le passage : au moins 2 mètres libres.
- Pas de collision sur les PNJ et la fumée.
- Rien n'est supprimé. Un mur gênant est déplacé ou masqué, et noté.
- Un réglage permet de couper les PNJ ajoutés.
- Les sons (cloches, cris) ne sont pas dans ce lot.

## Ce que ce lot ne fait pas

- Aucune animation : les personnages sont immobiles.
- Il n'atteint pas à lui seul les 5 à 6 minutes. La rue allongée ajoute peu de temps. La durée reste à mesurer en jouant.

## Décisions de Dyllan

Réponse du 8 décembre : « Oui, construis », avec les choix proposés. Départ au bout de la rue allongée, voisins sans texte, indice actuel gardé, tour au-dessus de la Madeleine, porte de la cour laissée à sa place avec un voisin derrière.

### 1. Où commence le jeu ?

- Proposé : au bout de la rue allongée, comme sur le dessin.
- Autre choix : garder le départ actuel, et ajouter seulement les voisins.

### 2. Les voisins parlent-ils ?

NON DÉFINI AU CANON : décision de Dyllan.

- Proposé : aucun texte, ils sont seulement tournés vers elle.
- Autre choix : une courte salutation écrite par toi.

### 3. Qu'est-ce que l'indice ?

NON DÉFINI AU CANON : décision de Dyllan.

- Garder l'objet actuel, provisoire, et choisir plus tard.
- Me dire maintenant ce que tu veux qu'on observe.

### 4. Un repère au loin ?

Proposition, pas une exigence.

- Une tour en volume simple au-dessus de la Madeleine, visible depuis la rue.
- Pas de repère.

## Un point à connaître

- La porte de la cour est à droite de la rue. Le raccourci des cours part à gauche, depuis le carrefour.
- Dans le jeu, la porte ouverte n'est donc pas le début du raccourci : elle change seulement le chemin ouvert au carrefour.
- Proposé : le laisser ainsi. Le voisin derrière la porte rend la phrase d'Amat compréhensible.
- Autre choix : déplacer la cour de l'autre côté de la rue. C'est un travail plus risqué.

## Référence canon

- LDD v2.2, « Carte d'intention micro — Béziers, prototype » : rue courte, voisins qui se saluent, un seul indice, carrefour à deux chemins, grand-rue ou cours. CONFORME.
- GDD V4.9, « Tutoriel », scène jouable de la couche 1 : Amat à la barre, Dolça sur une marche avec sa poupée, Vidal descend l'escalier. CONFORME.
- GDD V4.9, « Déroulé et apprentissage », moment 6 : la famille fait partie de la foule. CONFORME.
- Rue allongée : le canon dit « rue courte » sans donner de longueur. 32 mètres est une hypothèse à mesurer.

## Pour l'auteur du lot (coordonnées en centimètres, X puis Y)

- Rue prolongée : X de -2200 à 0, Y de 14750 à 15250. Déplacer `GB_CERT_01_Mur_01` à X -2220.
- Départ : `PlayerStart_Prototype` et `ANCHOR_CERT_Depart` à (-1850, 15000). Déplacer aussi le texte de la rue.
- Voisins : (-1300, 14820), (-650, 15180) à deux, (250, 14820).
- Dolça : (1620, 15620). Escalier : X 1640 à 1780, Y 15720 à 16100.
- Ouverture derrière la porte : modifier `GB_CERT_01_Mur_11` autour de (1400, 16220).
- Vérifier après déplacement : reprise, repères au sol, écrans de cinématique, départ de la famille.

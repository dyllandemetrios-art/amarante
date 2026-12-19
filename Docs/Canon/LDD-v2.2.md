LEVEL DESIGN DOCUMENT·DYLAN BOITEUX

AMARANTE

Le Réveil des Cendres

Niveaux, circulation, interface et expérience utilisateur

Livrable 3 · Gaming Campus · Novembre 2026

Document de conception · cohérent avec le GDD V4.9

Sommaire

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th>STATUT DU DOCUMENT<br />
Les niveaux décrivent une intention de production. Le scénario détaillé et les blockouts n’étant pas finalisés, les durées, embranchements et difficultés sont des hypothèses réglables. Les événements historiques et systèmes validés dans le GDD V4.9 restent prioritaires en cas d’écart.</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

# Cadre et intentions du level design

Le level design d’Amarante doit rendre lisibles trois promesses : enquêter dans des lieux historiquement crédibles, choisir une approche face aux humains et aux créatures folkloriques, puis constater que les lieux et leurs habitants changent avec le temps. Chaque espace doit donc servir simultanément la progression, le récit et la mémoire d’Aëlya.

## Expérience recherchée

**Observer avant d’agir.** Le joueur repère un trajet, une menace, une trace ou un témoin avant de choisir son approche. Le prototype doit le prouver : au moins deux informations utiles sont lisibles sans marqueur flottant.

**Choisir une approche.** Dialogue, infiltration, affrontement ou alliance avec une créature produisent des routes et risques distincts. Le prototype doit le prouver : une même situation possède au moins deux résolutions jouables.

**Ressentir le passage du temps.** Un lieu revisité conserve sa géographie mais change d’usage, d’habitants et de climat social. Le prototype doit le prouver : le joueur reconnaît le lieu avant qu’un texte ne l’explique.

**Craindre d’être reconnue.** L’utilisation visible de pouvoirs et les témoins modifient les accès, réactions et patrouilles. Le prototype doit le prouver : la Notoriété change concrètement un trajet ou un dialogue.

**Rencontrer le folklore.** Une créature peut être comprise, aidée, évitée ou combattue selon son comportement. Le prototype doit le prouver : la première rencontre ne se résout pas automatiquement par un combat.

## Principes transversaux

Les limites de l’espace sont diégétiques : une enceinte, une rivière, une falaise, un incendie, une porte gardée ou une zone socialement interdite. Dans chaque zone, un repère visuel dominant structure la lecture, tandis que la lumière, le son et l’activité humaine guident vers les chemins secondaires. Ces chemins alternatifs ont toujours une contrepartie lisible : du temps, de l’exposition, une ressource, une information manquée ou une relation affectée.

Les créatures folkloriques occupent un habitat et un rôle dans l’écosystème local ; elles ne sont pas placées comme de simples rencontres aléatoires. Enfin, chaque retour dans un lieu modifie au moins deux couches parmi l’espace, la population, l’accès, le danger, l’ambiance et le souvenir.

# Architecture macro, micro et meta

Le level design d’Amarante s’organise selon trois échelles complémentaires. L’échelle macro structure le voyage et la progression entre les actes. L’échelle micro organise la lecture et la traversée de chaque lieu. L’échelle meta montre comment les décisions du joueur laissent des traces visibles au fil du temps.

## Échelle macro — La progression du voyage

Chaque acte se déroule sur une carte complète, composée de plusieurs lieux reliés par des trajets cohérents. Les espaces proches peuvent être parcourus directement ou reliés par une courte transition. Les destinations éloignées sont séparées sur la carte par un traitement graphique représentant la distance, comme des nuages ou une zone non parcourable.

Les cartes privilégient la densité plutôt que la superficie : lieux historiques identifiables, communautés, quêtes, activités secondaires et espaces à explorer. Les changements d’acte provoquent des sauts temporels irréversibles et donnent accès à une nouvelle carte.

**Référence macro — Baldur’s Gate 3.** Chaque acte repose sur une région cohérente et dense, composée de lieux distincts reliés par l’exploration. Amarante reprend ce principe d’organisation, sans reproduire la disposition de ses cartes.

## Échelle micro — La lecture d’un lieu

À l’intérieur d’un lieu, le joueur s’oriente grâce à un repère dominant, un chemin critique lisible et des routes secondaires. La lumière, les sons, l’activité humaine et la composition du décor guident son attention sans dépendre systématiquement d’un marqueur flottant.

Les parcours alternatifs soutiennent différentes approches : observation, dialogue, infiltration, combat ou interaction avec une créature. La verticalité reste mesurée et les obstacles sont intégrés au monde : enceinte, porte gardée, incendie, foule, falaise ou zone socialement interdite.

**Référence micro — A Plague Tale: Requiem.** La lumière, la composition et les éléments du décor orientent le joueur tout en maintenant la tension. Amarante utilise ces principes pour rendre ses chemins lisibles sans rompre l’immersion.

*Source : capture officielle publiée par Focus Entertainment pour A Plague Tale: Requiem, développé par Asobo Studio, 2022. © Asobo Studio et Focus Entertainment*

## Échelle méta — Les traces laissées dans le monde

Les décisions, les silences et les actions d’Aëlya produisent des conséquences qui dépassent le niveau immédiat. Lorsqu’un lieu est revisité, sa géographie reste reconnaissable, mais ses habitants, ses accès, son ambiance, ses dangers et les relations qui s’y développent peuvent avoir changé.

Les mémoires, les savoirs, les relations et les créatures rencontrées donnent une raison de revenir, d’explorer et de comparer les différents états du monde. Ces transformations permettent au joueur de comprendre les conséquences de ses choix sans dépendre uniquement d’un texte explicatif.

**Référence méta — Baldur’s Gate 3,** le monastère de Rosymorn et la crèche Y’llek. La récupération du Sang de Lathandre peut aboutir à deux états durables du lieu : le complexe reste accessible si le mécanisme est neutralisé, ou il est détruit si le joueur choisit de s’enfuir. Cette conséquence environnementale rend immédiatement visible l’effet d’une décision passée sur le monde.

*Captures de Baldur’s Gate 3, Larian Studios, 2023. Sources : BG3 Wiki, captures téléversées par Llamageddon et Arikel. © Larian Studios.*

## Structure d’un niveau

Entrée et promesse → phase de lecture → choix de route ou de relation → montée de pression → résolution → conséquence visible → sortie ou nouvelle piste.

À l’**entrée**, le joueur se demande où il est et ce qui se passe : une vue d’ensemble, un son directeur, une silhouette-repère et l’activité humaine lui font identifier un but proche. Pendant la **lecture**, il cherche les risques et les opportunités ; les hauteurs, les caches, les témoins, les traces, les raccourcis et les signes folkloriques l’amènent à formuler une approche.

Au moment de l’**action**, il choisit de parler, de contourner, d’infiltrer ou de combattre : des routes distinctes, des règles stables et un feedback immédiat lui font assumer un coût. À la **résolution**, l’état des PNJ, les accès, les ressources, la Notoriété et la mémoire lui montrent ce qu’il a changé. La **relance**, enfin, lui donne une raison de continuer : un souvenir, une rumeur, une relation, une menace ou une destination ouvre une nouvelle piste qui nourrit la boucle.

# Parcours global et catalogue des niveaux

Le découpage ci-dessous présente la hiérarchie synthétique du jeu complet, organisée par prologue et par acte. Il conserve le nom, la période, la difficulté, l’objectif, l’apport et l’expérience visée de chaque ensemble jouable. La fiche technique détaillée porte uniquement sur Béziers, le 22 juillet 1209.

Principe retenu : une carte complète par acte, avec des séparations graphiques entre lieux éloignés et une transition dédiée pour les trajets courts. Les actes ont des époques différentes. Chaque acte est délimité comme dans Baldur’s Gate 3 : le joueur entre dans un acte et ne peut pas revenir à l’acte précédent.

Hiérarchie synthétique par acte : durées cibles et expérience recherchée.

<table>
<colgroup>
<col style="width: 14%" />
<col style="width: 8%" />
<col style="width: 25%" />
<col style="width: 27%" />
<col style="width: 24%" />
</colgroup>
<thead>
<tr class="header">
<th>Acte</th>
<th>Durée</th>
<th>Carte et époque</th>
<th>Ce qui change</th>
<th>Expérience recherchée</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Acte I · La Croisade</td>
<td>5 à 7 h</td>
<td>Béziers puis Valcaire, 1209. Prologue de Béziers (environ 1 h), puis réveil à Valcaire. Une carte compacte : la ville et ses abords.</td>
<td><strong>Menace :</strong> un coup suffit, sans barre de santé hors prologue.<br />
<strong>Liberté :</strong> guidée, d’abord par le tutoriel diminué, puis par les leviers sociaux et l’économie.</td>
<td>Fragilité et réapprentissage, après la sidération et la perte du prologue.</td>
</tr>
<tr class="even">
<td>Acte II · L’Inquisition</td>
<td>5 à 7 h</td>
<td>Nouvelle carte compacte, après un saut dans le temps.</td>
<td><strong>Menace :</strong> pression sociale, témoins, interrogatoire, identité à protéger.<br />
<strong>Liberté :</strong> plus large, avec des routes distinctes selon l’approche (dialogue, infiltration, affrontement) et la santé visible à partir de cet acte.</td>
<td>Se savoir observée ; étrangeté d’un monde qui vieillit.</td>
</tr>
<tr class="odd">
<td>Acte III · La Chute du Temple</td>
<td>5 à 7 h</td>
<td>Dernière carte, à partir de 1307. Elle mène au duel final contre Jacobus et aux deux fins.</td>
<td><strong>Menace :</strong> Jacobus, la nuit des arrestations, la Notoriété devenue contrainte spatiale.<br />
<strong>Liberté :</strong> la plus ouverte, mais bornée par la Notoriété ; le duel de dialogue dépend des Voies choisies.</td>
<td>Retenue puis face-à-face sous tension ; conséquences cumulées et silence final.</td>
</tr>
</tbody>
</table>

**Total :** 15 à 20 h, dont environ 13 à 15 h d’histoire principale. Chaque carte privilégie la densité (quêtes, PNJ, lieux à fouiller) plutôt que la taille : trois cartes compactes, nourries, plutôt que de vastes étendues peu habitées.

| **\#** | **Niveau / période**                       | **Place**         | **Diff.** | **Objectif principal**                                                                                                  | **Apport majeur**                                                                                                                                                                                                                           | **Expérience visée**                             |
|--------|--------------------------------------------|-------------------|-----------|-------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------|
| **0**  | Béziers, la veille et la chute · 1209      | Prologue          | 3/5       | Jouer Aëlya entière, faire sortir trois groupes, puis tout perdre.                                                      | Prototype condensé : la famille, la Madeleine (QTE), la ville qui brûle, un premier combat, le regard de Jacobus (moine sans nom), la poutre, l’amnésie. Le prologue complet garde le tutoriel à pleine puissance et le choix de sauvetage. | Sidération puis perte.                           |
| **1**  | L’hospice et Valcaire · 1209               | Acte I · hub      | 2/5       | Se réveiller diminuée, réapprendre, s’intégrer avant la croisade.                                                       | Tutoriel diminué, premier souvenir (jusquiame), leviers sociaux, économie, Notoriété.                                                                                                                                                       | Fragilité et réapprentissage.                    |
| **2**  | Béziers, les cendres · 1209                | Acte I            | 2/5       | Traverser la ville et retrouver une piste parmi les survivants.                                                         | Même carte que le prologue, en ruines. Mémoire sensorielle, conséquences humaines : le joueur reconnaît chaque rue.                                                                                                                         | Silence et reconnaissance de chaque rue.         |
| **3**  | Carcassonne / Muret / Toulouse · 1209–1218 | Acte I            | 3/5       | Suivre l’ennemi et protéger un réseau d’alliés.                                                                         | Premiers choix d’approche complets, infiltration et combat.                                                                                                                                                                                 | Sentir qu’une victoire locale aggrave la traque. |
| **4**  | L’Inquisition · 1229–1233                  | Acte I            | 4/5       | Extraire une personne ou un savoir sans révéler Aëlya.                                                                  | Pression sociale, témoins, interrogatoire, identité.                                                                                                                                                                                        | Se savoir observée.                              |
| **5**  | Montségur · 1244                           | Fin acte I        | 3/5       | Choisir qui et quoi sauver d’un événement irréversible.                                                                 | Climax émotionnel, verrouillage des conséquences, saut temporel.                                                                                                                                                                            | Impuissance historique.                          |
| **6**  | Routes du Nord · 1244–1270                 | Acte II           | 2/5       | Changer d’identité et atteindre un nouvel ancrage.                                                                      | Voyage, traces du temps, rencontre du Drac, première rencontre de Jacobus (la formule).                                                                                                                                                     | Étrangeté d’un monde qui vieillit.               |
| **7**  | Commanderie templière · v. 1280–1305       | Acte II · hub     | 4/5       | Gagner la confiance de l’Ordre et accéder à ses secrets.                                                                | Accès social, assassinat, alchimie avec Jacobus (l’échange, la proposition), le silence de 1305.                                                                                                                                            | Tension entre refuge et surveillance.            |
| **8**  | Paris et le Temple · 1307–1310             | Acte III          | 4/5       | Traverser la nuit des arrestations, puis enquêter au Temple.                                                            | Densité urbaine, choix de sauvetage, Nogaret, Jacobus, conseiller de l’Inquisition, Marguerite Porete.                                                                                                                                      | Contrainte spatiale de la Notoriété.             |
| **9**  | L’île aux Juifs · 18 mars 1314             | Acte III · climax | 5/5       | Se retenir au bûcher de Molay, puis démasquer Jacobus par le duel de dialogue, sans témoin : il ne peut pas mourir ici. | QTE de retenue, duel de dialogue, confrontation par la voie préparée, dialogues déterminés par les Voies.                                                                                                                                   | Retenue puis face-à-face sous tension.           |
| **10** | Les morts de 1314 et le seuil · 1314–1337  | Finale            | 3/5       | Accomplir l’acte irréparable, puis revenir dans les lieux de l’Acte I.                                                  | Assassinat du pape, chasse du roi, hub de 1320–1326, fin et accroche vers l’âge du bronze. Duel final contre Jacobus (boss), entre 1320 et 1326.                                                                                            | Conséquences cumulées, silence final.            |

## Courbe d’apprentissage et de tension

La difficulté ne monte pas en ligne droite. Les niveaux historiques les plus lourds privilégient la décision et la perte ; les pics mécaniques sont placés en amont afin que l’échec ne parasite pas l’émotion. La difficulté indiquée combine charge de lecture, danger, pression sociale et maîtrise demandée.

# Synthèse des niveaux et fiche technique de Béziers

## Fiche technique — Béziers, 22 juillet 1209

Le joueur contrôle Aëlya avant l’amnésie, avec toutes ses capacités, du 21 au 22 juillet 1209 : le pont sur l’Orb, les consuls, la poterne, l’évacuation de trois groupes, la sortie des Biterrois, puis la sidération devant la Madeleine. Un moine sans nom de l’escorte du légat la remarque : le joueur le reconnaîtra plus tard. Une poutre l’abat ; l’écran devient noir. Dans le prototype (5 à 6 minutes), la séquence est condensée en trois couches : la vie d’avant avec la famille, l’attaque et la fuite, puis la Madeleine, la ville qui brûle et le regard de Jacobus.

L’objectif est double : donner au joueur une promesse de puissance à reconquérir, et lui faire ressentir la perte au lieu de la lui expliquer. Une seule carte, en trois états (veille, massacre, ruines), porte l’observation, le dialogue, la furtivité, trois actions de combat et le choix d’évacuation, jusqu’au moment où les commandes cessent de répondre. Le joueur sait alors ce qu’Aëlya a perdu ; elle, non. Il reconnaîtra chaque rue au niveau 2.

## Niveau 1 — L’hospice et Valcaire

Le niveau commence à l’hospice : réveil sans HUD, miroir de bronze, premier souvenir de la jusquiame, but formulé par Aëlya. Valcaire est ensuite un hub compact organisé autour d’un repère vertical. Marché, lieu de pouvoir, quartier populaire, lieu cultuel et sortie fortifiée forment des boucles courtes.

Le joueur y prépare la menace et choisit qui croire et qui protéger. Il mobilise le dialogue, l’observation, l’économie, la discrétion et l’artisanat initial, sous le regard des témoins. Le lieu doit lui devenir familier avant d’être transformé plus tard.

## Niveau 2 — Béziers, les cendres

Parcours resserré dans une ville dévastée, sur la carte du prologue en état de ruines. La progression repose sur les traces, les survivants et les fragments sensoriels ; la violence est surtout lisible dans l’environnement.

Le joueur doit retrouver une piste et mesurer le coût humain de la croisade, par l’observation, la mémoire, les choix d’aide et une collecte limitée. Le rythme est lent : silence, curiosité douloureuse, et premier retour direct d’un choix antérieur.

## Niveaux 3–4 — Guerre et Inquisition

Ensembles plus systémiques où une même cible peut être atteinte par relation, détour, infiltration ou affrontement. La menace dépend aussi des témoins et de la Notoriété.

Le joueur cherche à conserver des alliés et des savoirs tout en restant difficile à identifier. Patrouilles, zones sociales, déguisement contextuel, routes hautes et basses et interrogatoires composent l’espace. Il doit ressentir que gagner localement peut aggraver la traque globale.

## Niveau 5 — Montségur

Séquence de convergence. Les choix antérieurs déterminent les présences, les informations et les personnes qu’Aëlya peut encore aider, sans permettre d’annuler l’événement historique.

Le joueur choisit ce qui peut être sauvé et accepte ce qui ne peut pas l’être. Il navigue sous pression, dialogue, tranche des choix exclusifs et organise une extraction. L’expérience visée mêle impuissance historique, responsabilité intime et fin d’un monde.

## Niveaux 6–7 — Routes du Nord et commanderie

Le voyage montre le temps sur les communautés. La commanderie devient un hub réglé par les horaires et la confiance ; ses portes s’ouvrent socialement avant de s’ouvrir physiquement. Jacobus y revient à chaque période : il enseigne le poison et propose une alliance.

Le joueur recompose un réseau et comprend l’alchimie et l’agenda de Jacobus, à travers une créature majeure, l’identité, la confiance, les horaires, les archives et l’artisanat avancé. Il éprouve l’étrangeté d’un monde qui vieillit sans Aëlya, et la tension entre refuge et surveillance.

## Niveaux 8–10 — Paris, l’île et l’épilogue

La densité urbaine transforme la Notoriété en contrainte spatiale. Les alliés et ennemis survivants réapparaissent. Le niveau 9 concentre le climax sur une seule nuit et un seul lieu ; le niveau 10 enchaîne deux missions courtes (le pape, le roi) puis le hub du seuil, où l’interface se retire.

Le joueur doit démasquer Jacobus et accomplir l’acte irréparable, sans prétendre réécrire l’Histoire. Infiltration nocturne, enquête au Temple, QTE de retenue, duel de dialogue, assassinat au poison, chasse royale et hub de retour se succèdent. Le joueur reconnaît peu à peu les conséquences cumulées de ses choix, jusqu’au silence final et au flashback vers l’âge du bronze.

## Référence macro — Valcaire

Schéma d’organisation macro hérité du LDD v1.0.

Il sert de référence de hub et ne constitue pas la fiche technique détaillée du livrable.

| Repère          | Fonction                                | Lecture / risque                                      |
|-----------------|-----------------------------------------|-------------------------------------------------------|
| Château         | Orientation, pouvoir, point haut.       | Visible depuis les quartiers ; accès social contrôlé. |
| Place et halle  | Économie, rumeurs, témoins.             | Lisible et sûre en apparence ; forte exposition.      |
| Quartier ancien | Mémoire, raccourcis, savoir local.      | Ruelles plus complexes ; indices sensoriels.          |
| Quartier bas    | Alliés vulnérables, infiltration.       | Accès discrets, surveillance variable.                |
| Église          | Tension religieuse, antagonisme social. | Lieu public où les choix augmentent la visibilité.    |
| Jardin clos     | Folklore et refuge temporaire.          | Calme trompeur ; traces d’une présence non humaine.   |

## Carte d’intention micro — Béziers, prototype

La carte de Béziers constitue l’unique carte d’intention micro détaillée. Ses proportions et ses distances restent des hypothèses à mesurer en greybox. Valcaire demeure une référence d’organisation macro du hub.

| Repère                        | Fonction et fonctionnalité testée                                                                 | Narration, lecture et risque                                                                              |
|-------------------------------|---------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| La rue de la famille          | Départ, vie d’avant. Déplacement, observation (un indice), dialogue à deux choix.                 | La famille se connaît, les voisins se saluent. Rue courte et lisible ; un seul indice.                    |
| Le carrefour                  | Bascule : cloches, cris, fumée. Conséquence du choix (chemin ouvert ou fermé), début de la fuite. | L’attaque arrive. Deux chemins qui se distinguent clairement.                                             |
| Parvis et nef de la Madeleine | Refuge, climax émotionnel. Événement à commande (QTE), déplacement bridé.                         | La famille est ensevelie. Lisibilité sous fumée ; invite à l’écran claire.                                |
| Rues en feu                   | Fuite. Courir, esquiver.                                                                          | Massacre autour d’elle. Chaos visuel sans bloquer le chemin critique.                                     |
| Le pilier en feu              | Combat de base à l’épée ramassée.                                                                 | Le dernier coup fait céder la poutre. Un seul ennemi, trois touches.                                      |
| Le bout de la rue             | Point de vue de Jacobus. Regard de 2 à 3 secondes.                                                | Habit blanc dans les cendres : le joueur s’en souviendra. Jacobus ne se bat pas et reste hors d’atteinte. |

Carte d’intention de Béziers, 22 juillet 1209. Schéma d’intention : proportions et distances à valider en greybox Unreal Engine 5.

| Repère                | Objectif          | Obstacle                | Mécanique                                       | Conséquence               |
|-----------------------|-------------------|-------------------------|-------------------------------------------------|---------------------------|
| 1 · Rue de la famille | Vie d’avant       | Aucun ; un seul indice  | Déplacement, observation, dialogue à deux choix | Choix visible             |
| 2 · Carrefour         | Début de la fuite | Porte barrée ou ouverte | Choix de chemin                                 | Grand-rue ou cours        |
| 3 · Madeleine         | Refuge            | Fumée                   | Événement à commande (QTE), déplacement bridé   | La famille est ensevelie  |
| 4 · Rues en feu       | Fuir              | Chaos visuel            | Courir, esquiver                                | Massacre autour d’Aëlya   |
| 5 · Pilier en feu     | Combat de base    | Un seul ennemi          | Trois touches à l’épée ramassée                 | La poutre cède            |
| 6 · Bout de la rue    | —                 | Jacobus hors d’atteinte | —                                               | Le joueur s’en souviendra |

Au carrefour, deux trajets mènent à la Madeleine, selon l’état de la porte. Si elle est barrée, Aëlya passe par la grand-rue, dans la fumée et parmi les assaillants. Si elle est ouverte, elle prend le raccourci des cours, au milieu des voisins en fuite.

# Répartition entre le LDD et le parcours Figma

Le LDD porte les intentions de niveau, la hiérarchie du jeu complet et la fiche technique de Béziers. Figma porte le parcours utilisateur, les écrans et leurs transitions ; il ne remplace pas la documentation de niveau.

Écrans à réaliser dans Figma : calibrage initial, titre, options, HUD d’exploration, dialogue, pause, journal de mémoire, carte, équipement, roue d’Héritage, événement à commande, échec et reprise, écran de fin et chronique illustrée.

Transitions à représenter dans Figma : premier lancement vers calibrage puis titre ; titre vers nouvelle partie, continuer ou options ; monde vers dialogue, mémoire, journal, carte, équipement, pause, roue d’Héritage, événement à commande ou cinématique ; échec vers reprise ; dernière scène vers écran de fin puis retour au titre.

Le fichier Figma « UI Amarante » (<https://www.figma.com/design/ApoMi90WYLCT7NfvfPFcLJ/UI-Amarante>) regroupe : les écrans de menu (titre, chargement, chargement de partie, paramètres, crédits) ; la section « Écrans en jeu » (calibrage, HUD d’exploration, dialogue, pause, journal de mémoire, carte, équipement, roue d’Héritage, événement à commande, échec et reprise, fin et chronique, chapitres) ; le schéma des transitions entre écrans ; le parcours utilisateur de Béziers, avec les deux branches de la porte et leur jonction au parvis de la Madeleine ; les schémas de commandes.

# Expérience utilisateur et commandes

La manette constitue la référence ergonomique pour la caméra à la troisième personne, les déplacements analogiques et les combats. Le clavier-souris offre les mêmes actions et reste entièrement remappable. Une action fréquente doit être accessible sans quitter les commandes de déplacement et de caméra.

## Schéma manette

Schéma de placement des actions — manette. Mapping de travail à tester en prototype.

## Schéma clavier et souris

Schéma de placement des actions — clavier et souris. Configuration AZERTY de travail, remappable.

## Critères UX des commandes

Quatre critères guident les commandes. **Cohérence** : une même action garde la même commande en exploration, en infiltration et en combat ; le test est réussi si le joueur joue dix minutes sans chercher une touche. **Priorité** : observer, interagir, esquiver et attaquer restent disponibles pendant le déplacement, et aucune action critique n’est rangée dans un sous-menu.

**Feedback** : toute entrée produit une animation, un son, une vibration ou un message contextuel, et le joueur distingue une action indisponible, interrompue ou réussie. **Accessibilité** : le remappage, le choix entre maintien et bascule, la sensibilité et les aides visuelles sont réglables ; le parcours complet doit pouvoir se faire au clavier-souris comme à la manette.

# Interface principale

L’interface reste contextuelle afin de préserver l’observation du monde. Le photomontage ci-dessous place les informations principales sur une image de référence ; il valide la hiérarchie et l’encombrement, pas la direction artistique finale.

Photomontage d’intention HUD sur capture de référence. À remplacer par une capture du prototype UE5 dès disponibilité.

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 0%" />
</colgroup>
<thead>
<tr class="header">
<th>Élément</th>
<th>Apparition</th>
<th>Rôle / limite</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Bandeau de cap</td>
<td>Exploration, si une piste est suivie.</td>
<td>Direction et distance approximative ; aucune minicarte permanente.</td>
<td></td>
</tr>
<tr class="even">
<td>Santé / endurance</td>
<td>Danger ou effort.</td>
<td>Disparaît hors tension après un délai court.</td>
<td></td>
</tr>
<tr class="odd">
<td>Interaction</td>
<td>À portée d’un objet, personnage ou trace.</td>
<td>Verbe concret et commande, une seule priorité affichée.</td>
<td></td>
</tr>
<tr class="even">
<td>Sous-titres / monologue</td>
<td>Dialogue, mémoire, commentaire contextuel.</td>
<td>Lisibilité réglable ; n’empêche pas l’observation.</td>
<td></td>
</tr>
<tr class="odd">
<td>Notoriété</td>
<td>Jamais sous forme de jauge chiffrée.</td>
<td>Communiquée par réactions, rumeurs, accès et pression des patrouilles.</td>
<td></td>
</tr>
<tr class="even">
<td>Journal de mémoire</td>
<td>Depuis les états non hostiles.</td>
<td>Carte, mémoires, personnages, bestiaire, équipement et savoirs.</td>
<td></td>
</tr>
<tr class="odd">
<td>Jauge de suspicion</td>
<td>Furtivité.</td>
<td>Lisible, progresse avec visibilité, bruit et distance.</td>
<td></td>
</tr>
<tr class="even">
<td>Roue d’Héritage</td>
<td>À la demande, hors dialogue.</td>
<td>Menu radial qui ralentit le temps sans l’arrêter.</td>
<td></td>
</tr>
<tr class="odd">
<td>Santé (Acte II)</td>
<td>À partir de l’Acte II.</td>
<td>Absente à l’Acte I : un coup suffit. Dans le prologue, une barre de santé visible.</td>
<td></td>
</tr>
<tr class="even">
<td colspan="4">PRINCIPE UX ISSU DU COURS<br />
Concevoir chaque écran depuis la tâche du joueur, hiérarchiser l’information, maintenir la cohérence des signes et vérifier par prototype. Les schémas de ce document sont des hypothèses à tester, pas une validation utilisateur.</td>
</tr>
</tbody>
</table>

# Transitions entre écrans

Schéma des transitions principales. Le combat reste un état du monde jouable, pas un écran séparé.

| Depuis            | Vers                                                                     | Condition                                     | Retour                                                       |
|-------------------|--------------------------------------------------------------------------|-----------------------------------------------|--------------------------------------------------------------|
| Titre             | Nouvelle partie / Continuer / Options                                    | Choix joueur.                                 | Retour au titre depuis options.                              |
| Monde             | Dialogue                                                                 | Interaction avec un interlocuteur disponible. | Retour au monde avec état mis à jour.                        |
| Monde             | Combat / infiltration                                                    | Détection, attaque ou engagement.             | Retour au monde lorsque la menace cesse.                     |
| Monde             | Mémoire                                                                  | Déclencheur sensoriel ou narratif.            | Fondu court, puis restitution du contrôle.                   |
| Monde             | Journal de mémoire / carte / équipement                                  | État non hostile ou pause autorisée.          | Retour au même point et même orientation.                    |
| Échec             | Reprise                                                                  | Mort ou échec bloquant.                       | Dernière sauvegarde valide, information claire sur la perte. |
| Premier lancement | Calibrage (langue, sous-titres, luminosité, périphérique, accessibilité) | Une seule fois.                               | Vers Titre.                                                  |
| Titre             | Chapitres                                                                | Après la première fin.                        | Retour au Titre.                                             |
| Monde             | Pause et Options                                                         | État non hostile.                             | Même point, même orientation.                                |
| Monde             | Roue d’Héritage                                                          | Capacité apprise.                             | Retour au monde.                                             |
| Monde             | Événement à commande (QTE)                                               | Scène scriptée.                               | Retour au monde, ou à la scène suivante.                     |
| Monde             | Cinématique                                                              | Scène scriptée.                               | Retour au contrôle.                                          |
| Dernière scène    | Écran de fin et chronique illustrée                                      | Fin de partie.                                | Titre.                                                       |

# Méthode de production et validation

## Priorité de prototype

| Priorité | Livrable                                                             | But                                        |
|----------|----------------------------------------------------------------------|--------------------------------------------|
| P0       | Couche 1 : rue, indice, dialogue à deux choix, conséquence visible.  | Valider trois mécaniques de base.          |
| P0       | Couche 3 sans combat : Madeleine (QTE), fuite, poutre, noir, réveil. | Valider l’émotion et la perte.             |
| P1       | Combat de base à l’épée ramassée, regard de Jacobus.                 | Valider une capacité et marquer le joueur. |
| P1       | Couche 2 : l’attaque et la fuite.                                    | Valider la fuite.                          |
| P2       | HUD et mapping manette/clavier.                                      | Valider la charge visuelle et le confort.  |

## Critères de validation d’un niveau

Le joueur formule l’objectif local après l’entrée dans la zone sans explication externe.

Le chemin critique est identifiable, mais au moins une route alternative répond à une motivation de gameplay.

Chaque obstacle utilise une règle déjà enseignée ou enseigne explicitement une règle nouvelle.

La réussite, l’échec et les conséquences sont visibles dans l’espace ou le comportement des personnages.

Le niveau possède un budget de production : modules, personnages, créatures, variations d’état et dépendances.

Le test distingue validation fonctionnelle et appréciation du rythme ou du plaisir par Dylan.

## Champs de suivi pour les futurs blockouts

| Champ     | Contenu attendu                                                                      |
|-----------|--------------------------------------------------------------------------------------|
| Identité  | Nom, acte, période, durée cible, difficulté et prérequis.                            |
| Intention | Émotion dominante et décision que le niveau doit provoquer.                          |
| Objectif  | But joueur, condition de réussite, échec et sortie.                                  |
| Espace    | Entrée, repères, chemin critique, boucles, limites, verticalité et zones de tension. |
| Systèmes  | Mécaniques mobilisées, nouvelle règle, témoins, créatures, ressources et états.      |
| Narration | Arc, personnages, mémoire, information obtenue et conséquence future.                |
| UX        | Guidage, HUD, audio, feedback, accessibilité et points de confusion à tester.        |
| QA        | Critères observables, cas limites, preuves et décision après playtest.               |

# Matrice de conformité certification

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 0%" />
</colgroup>
<thead>
<tr class="header">
<th>Exigence</th>
<th>Couverture dans ce LDD</th>
<th>État</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Différents niveaux du jeu</td>
<td>Catalogue synthétique par acte et fiche technique de Béziers.</td>
<td>Présent — découpage à confirmer par blockout.</td>
<td></td>
</tr>
<tr class="even">
<td>Nom, position, difficulté</td>
<td>Catalogue §3 (colonnes nom, place, difficulté et expérience visée).</td>
<td>Présent — difficulté qualitative réglable.</td>
<td></td>
</tr>
<tr class="odd">
<td>Apport de chaque niveau</td>
<td>Colonne « Apport majeur » et fiches §4.</td>
<td>Présent.</td>
<td></td>
</tr>
<tr class="even">
<td>Objectif de chaque niveau</td>
<td>Catalogue §3 et fiches §4.</td>
<td>Présent.</td>
<td></td>
</tr>
<tr class="odd">
<td>Expérience utilisateur</td>
<td>Fiches §4, commandes §5, interface §6.</td>
<td>Présent.</td>
<td></td>
</tr>
<tr class="even">
<td>Actions manette et clavier via schéma</td>
<td>§5.1 et §5.2.</td>
<td>Présent — mapping à playtester.</td>
<td></td>
</tr>
<tr class="odd">
<td>Interface principale via photomontage</td>
<td>§6.</td>
<td>Présent — capture de référence à remplacer par prototype UE5.</td>
<td></td>
</tr>
<tr class="even">
<td>Transitions entre écrans</td>
<td>§7.</td>
<td>Présent.</td>
<td></td>
</tr>
<tr class="odd">
<td>Positionnement micro, macro, meta + références</td>
<td>§2.</td>
<td>Présent — références nommées et illustrées.</td>
<td></td>
</tr>
<tr class="even">
<td>Intention de carte micro cohérente</td>
<td>Carte d’intention micro de Béziers.</td>
<td>Présent — carte d’intention insérée, proportions à valider en greybox.</td>
<td></td>
</tr>
<tr class="odd">
<td colspan="4">LIMITE ACTUELLE<br />
Ce document définit les intentions et les critères. Il ne constitue pas une preuve de gameplay : les parcours, distances, temps de lecture et niveaux de difficulté devront être mesurés dans les blockouts Unreal Engine 5.</td>
</tr>
</tbody>
</table>

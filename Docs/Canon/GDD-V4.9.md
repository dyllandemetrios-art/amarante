GAME DESIGN DOCUMENT·DYLAN BOITEUX

AMARANTE

Le Réveil des Cendres

« Elle doit décider qui elle est avant que le monde ne le décide pour elle. »

RPG d'action-exploration narratif · dark fantasy historique · Unreal Engine 5 · Solo · 15–20 h

Livrable 2 · Gaming Campus · Novembre 2026

Sommaire

# Overview

## Intention

Amarante explore la reconstruction de soi après la perte, le poids de la solitude, de la mémoire et la responsabilité d’agir. À travers Aëlya, le joueur découvre ce que devient une personne à qui l’on a tout pris et qui doit retrouver son identité, avant de choisir ce qu’elle fera de sa colère.

L’expérience suit un arc émotionnel allant du deuil à la colère froide, puis à la vengeance, à une victoire au goût amer et, enfin, au recommencement.

Trois émotions guident le projet : la vulnérabilité d’une femme privée de mémoire et d’armes ; l’impuissance face à une Histoire qui poursuit son cours ; la solitude de celle qui se souvient alors que les autres disparaissent.

L’intention est de donner une portée intime aux événements historiques : le joueur ne peut pas empêcher tous les drames, mais ses actions peuvent changer le destin des personnes qu’il rencontre.

## Concept

Un RPG d’action-exploration narratif où Aëlya reconstruit sa mémoire dans les cendres de la croisade albigeoise et découvre que se souvenir l’oblige à choisir : agir ou laisser faire, et en répondre.

Jouable en solo, Amarante propose une aventure en 3D réaliste, à la troisième personne, avec une caméra à l’épaule. Le joueur explore un monde médiéval où les violences de l’Histoire côtoient la présence de créatures folkloriques. Celles-ci font partie de l’environnement et participent à sa découverte, à son étrangeté et à ses dangers. L’exploration confronte ainsi Aëlya autant aux conflits humains qu’aux êtres qui peuplent les croyances de l’époque.

Le concept repose sur trois particularités :

Un héritage qui peut la trahir. Ses capacités, ses techniques de combat et sa guérison inhabituelle attirent l’attention lorsqu’elles sont observées. Leur utilisation augmente sa Notoriété et l’expose à la traque.

Des choix qui traversent les décennies. Une personne sauvée, un savoir transmis ou une promesse tenue peuvent produire des conséquences bien plus tard. À la fin de chaque acte, les Voies dominantes d'Aëlya ont des conséquences définitives.

Une mémoire réveillée par les sens. Une odeur, une texture, un lieu ou un geste peuvent déclencher un souvenir. Les traités et les maîtres d’armes rencontrés l’aident également à retrouver des savoir-faire oubliés.

L’aventure vise 15 à 20 heures au total, réparties en trois actes de 5 à 7 heures environ (4 à 5 heures d’histoire principale, le reste en quêtes annexes). Le prologue de Béziers, d’environ une heure, fait partie de l’Acte I. Amarante sort une seule fois, en jeu complet, sur PC (Steam), sans accès anticipé, sans sortie par actes et sans DLC prévu. Elle est proposée en achat unique à 49,99 €, sans monétisation intégrée ni dépendance réseau. Le projet écarte le monde ouvert à icônes et privilégie une expérience narrative délimitée : chaque acte se joue sur une carte compacte et dense (une ville et ses abords), organisée sur le modèle de Baldur’s Gate 3 mais à l’échelle d’un RPG de 15 à 20 heures, la densité de contenu primant sur la surface de la carte.

**Promesse au joueur.** Reprendre, souvenir après souvenir, le pouvoir d'agir d'une femme qui a tout perdu, et découvrir que chaque souvenir rend aussi le poids de ce qu'elle a fait.

**Ce qui donne envie de lancer le jeu.** Trois accroches tiennent dans la première heure : jouer Aëlya entière à Béziers puis la perdre, rencontrer un immortel qui en sait plus qu'elle sur elle-même, et entrevoir un passé bien plus ancien que le Moyen Âge. À afficher dès les premières minutes : la différenciation face à The Blood of Dawnwalker (un humain qui perd son humanité, compte à rebours de 30 jours) et à A Plague Tale (le mystère des rats).

**Périmètre.** Le GDD décrit le système idéal ; le jeu commercialisé n’en réalise qu’une partie, afin de tenir une production de 10 à 12 personnes.

## Motivation et engagement à long terme

Le modèle des huit cœurs sert ici de grille de lecture. Amarante ne cherche pas à activer les huit leviers avec la même intensité : l’engagement repose d’abord sur le sens donné aux actions, la curiosité narrative et le risque de perdre ce que le joueur a construit. La progression et la liberté d’approche soutiennent ces trois moteurs.

**Cœur 1 — Sens épique et vocation.** Le joueur accompagne Aëlya dans la reconstruction de son identité et décide de la personne qu’elle choisit de devenir. Il ne peut pas modifier les grands événements historiques, mais il peut sauver des personnes, transmettre des savoirs et laisser une trace dans leur existence. Cette responsabilité donne un sens aux actions locales.

**Cœur 2 — Développement et accomplissement.** Aëlya retrouve progressivement ses capacités, apprend des talents auprès de certains personnages et maîtrise de nouvelles approches au fil des actes. L’exploration permet de découvrir des souvenirs et les hubs rendent visibles certaines conséquences des décisions passées.

Cibles indicatives, réglables au prototype : la fréquence des talents transmissibles, des souvenirs accessibles et des conséquences révélées, sans en faire des quotas artificiels.

**Feedback immédiat.** Le joueur voit immédiatement que son action a été prise en compte : lorsqu’une action modifie une ressource, un talent, une relation, un souvenir ou la Notoriété, un retour bref et compréhensible le confirme. Il peut ensuite consulter, dans les menus, le détail de cette action et son impact cumulé. Par exemple, quand un maître d’armes enseigne une parade d’époque, une ligne brève confirme « Parade d’époque · apprise ». L’arbre de talents montre ensuite la source du talent et le point qui reste à dépenser pour le maîtriser. Pour les Voies de l’âme, la confirmation reste diégétique (ton d’une réplique, regard, allié qui s’ouvre ou se détourne), car la balance n’apparaît jamais à l’écran. Le déroulé à l’écran est montré dans le parcours utilisateur Figma du LDD. L’habillage, la hiérarchie visuelle, les écrans et leurs transitions seront définis dans le Level Design Document.

Le retour immédiat et la consultation détaillée de ses conséquences sont représentés dans le parcours utilisateur Figma du LDD. Le LDD précise également la hiérarchie synthétique du jeu complet, la fiche technique du niveau de Béziers, sa carte d’intention micro, les commandes, l’interface principale, les transitions entre écrans et le positionnement micro, macro et meta.

**Cœur 3 — Créativité et retour d’action.** Le joueur peut combiner observation, dialogue, rang, deniers, Héritage, furtivité, assassinat ou combat. Les Voies de l’âme, la Notoriété et les relations rendent les conséquences visibles dans les dialogues, les talents accessibles, les alliés et la fin obtenue.

**Cœur 4 — Possession et attachement.** L’attachement repose sur les souvenirs retrouvés, les talents appris, les relations construites et la chronique finale des personnes sauvées ou perdues. L’état d’Aëlya est conservé pour le jeu suivant. Le jeu n’ajoute pas de loot ou de collection sans fonction narrative ou systémique.

**Cœur 5 — Influence sociale et proximité.** Ce levier passe par les personnages non joueurs : reconnaissance, confiance, transmission et conséquences relationnelles. Amarante étant une aventure solo, aucune guilde, coopération, compétition ou classement n’est prévu.

**Cœur 6 — Rareté et impatience.** La rareté concerne les ressources, certaines occasions d’agir et les choix incompatibles entre eux. Elle sert la tension et la priorisation, sans fenêtre d’achat limitée ni peur artificielle de manquer un contenu.

**Cœur 7 — Imprévisibilité et curiosité.** L’amnésie d’Aëlya, les souvenirs réveillés par les sens, le mystère de Jacobus, les créatures folkloriques et les conséquences révélées plusieurs décennies plus tard entretiennent l’envie de découvrir la suite.

**Cœur 8 — Perte et évitement.** L’utilisation publique de l’Héritage, la présence de témoins et les actions violentes augmentent la Notoriété et exposent Aëlya à la traque. Certaines décisions ferment des relations, entraînent la perte d’alliés ou modifient définitivement les actes suivants. La perte reste narrative et systémique : elle n’est pas utilisée pour créer artificiellement de la frustration ou du FOMO.

**Hiérarchie retenue.** Les cœurs 1, 7 et 8 constituent les moteurs dominants. Les cœurs 2 et 3 soutiennent la progression et la rejouabilité. Les cœurs 4, 5 et 6 restent volontairement secondaires afin de préserver une aventure solo en achat unique, sans rétention artificielle.

**Vitrine.** La jaquette et la capsule Steam montre Aëlya de trois quarts dos devant Béziers en flammes, des cendres en suspension, dans la palette cendre et ocre avec un seul accent de rouge. L'accroche reste « Elle doit décider qui elle est avant que le monde ne le décide pour elle. » La bande-annonce montre la perte (le prologue, puis le réveil) et quelques cliffhangers destinés à attiser la curiosité.

**Visibilité.** Le plan est détaillé dans l'analyse de marché (conclusion) : une démo jouable et une page Steam pour faire du prototype une preuve, des devlogs et des listes de souhaits pour bâtir la communauté. Le vertical slice de 5 à 6 minutes n'est pas la démo publique. Après la formation, la visibilité passera par des vidéos de moments de lore et de gameplay, des streamers rémunérés et des tests en direct avec l'équipe (à construire d'après les démos et vidéos de studios indépendants).

## Scénario

1209, Languedoc. Une femme se réveille dans l’hospice d’un logis seigneurial, le corps marqué et la mémoire en lambeaux. Elle ignore qui elle est. Elle sait seulement qu’elle devrait être morte.

Pourtant, on la reconnaît. Dans les cours du Languedoc, elle est accueillie comme une dame de haut rang. Elle doit tenir ce rôle sans commettre de faux pas, le temps de comprendre son passé.

Elle s’appelle Aëlya. Immortelle antédiluvienne, issue d’une civilisation ayant modifié son propre génome, elle ne vieillit pas. Cette immortalité ne la rend pas invulnérable : elle peut mourir de tout sauf de vieillesse. Elle guérit plus vite et se montre plus solide qu’un humain, rien de plus.

Alors que la croisade s'abat sur les Cathares, ses souvenirs reviennent par fragments. Elle découvre qu'un autre être doté d'une longévité comparable, infiltré dans l'Église, alimente la croisade puis l'Inquisition. Fasciné, il pressent qu'elle est plus qu'humaine sans savoir quoi, et cherche à se l'attacher pour apprendre d'elle ce qu'il ignore de son propre passé.

Aëlya doit retrouver sa mémoire et le faire tomber sans révéler son identité devant témoin. Son parcours traverse les décennies : elle voit vieillir et mourir ceux qu’elle a connus, puis revient dans des lieux où plus personne ne la reconnaît.

Le conflit central associe une quête personnelle et une menace extérieure : retrouver qui elle était, décider qui elle veut devenir et affronter un adversaire capable de retourner son secret contre elle.

## Setting

Amarante se déroule dans un Moyen Âge historique teinté de dark fantasy, principalement dans le Languedoc, puis dans le nord du royaume de France et à Paris.

La période annoncée s’étend de 1209 à 1337, soit cent vingt-huit ans. La croisade albigeoise, l’Inquisition et le destin des Templiers constituent les principaux repères historiques du récit.

La fiction s’inscrit dans ce cadre sans donner au joueur le pouvoir d’en renverser les grands événements. Son influence s’exerce surtout à l’échelle des individus, des relations et des savoirs transmis.

Le folklore fait partie intégrante de l’environnement : les créatures folkloriques peuplent le monde parcouru par Aëlya, au même titre que les communautés humaines et les traces de leur histoire. Leur présence donne au cadre médiéval une dimension fantastique qui dépasse les seules capacités de l’héroïne.

L’ambiguïté porte sur leur nature, leur origine et la manière dont les habitants les comprennent. Croyances populaires, récits locaux et interprétations religieuses façonnent le regard porté sur ces êtres. Le monde associe ainsi un ancrage historique réaliste à un folklore présent dans l’expérience d’exploration.

## Plateformes

Le jeu sort sur PC (Steam), sous Unreal Engine 5. Il est publié en une seule fois, en jeu complet : ni accès anticipé, ni sortie par actes, ni DLC prévu, et aucun portage sur console n’est prévu.

Ce choix correspond au positionnement recherché : une aventure solo destinée aux amateurs de RPG, d’exploration et de récits historiques. Le PC permet de proposer le couple clavier-souris tout en accueillant les joueurs préférant la manette. Concentrer le développement sur cette plateforme permet aussi de limiter les contraintes de production et de validation.

Les périphériques prévus sont :

- Clavier et souris, avec une configuration AZERTY prévue, pour le déplacement, la caméra et les interactions, dont le mode Observation activé en maintenant une touche.

- Manette dès le départ, en cohérence avec les déplacements, les combats et la caméra à la troisième personne.

Aucune version mobile ni commande tactile n’est prévue dans le périmètre actuel. La justification commerciale du choix PC reste une hypothèse de positionnement à confirmer auprès du public visé.

## Genres

Amarante est un RPG d’action-exploration narratif en solo, situé dans un univers de dark fantasy historique.

Ses composantes se complètent :

- RPG : reconstruction des capacités d’Aëlya, apprentissage et choix ayant des conséquences.

- Action : affrontements directs et mise en pratique des techniques retrouvées.

- Exploration : découverte des lieux, des personnages et des indices liés à sa mémoire.

- Infiltration : progression discrète et dissimulation de sa nature.

- Aventure narrative : histoire personnelle et relations transformées par le passage du temps.

La dominante évolue avec les actes : infiltration dans l’Acte I, assassinat dans l’Acte II, combat dans l’Acte III. Cette progression accompagne le passage de la vulnérabilité à une capacité d’action retrouvée.

## Cible

Le cœur de cible est constitué de joueurs de 18 ans et plus, au profil mid-core, attirés par les aventures solos mêlant Histoire, fantasy et découverte. Le projet vise aussi les millennials (cible d'affinité) et la génération Z adulte (cible de volume) qui veulent redécouvrir les RPG d’avant : la complexité (choix moraux, fins multiples) fait partie de la narration.

Les références de public sont les amateurs d’A Plague Tale, de Kingdom Come: Deliverance et de The Witcher. Ces rapprochements expriment les attentes recherchées : immersion, univers crédible, narration sombre et conséquences des choix.

Selon le profil Quantic Foundry retenu dans le projet, les motivations dominantes sont : Histoire, Fantasy, Découverte et Stratégie. La compétition et les interactions communautaires sont secondaires.

Cette cible recherche une histoire prenante, des personnages marquants et des mécaniques demandant observation, réflexion et maîtrise progressive. La complexité visée doit permettre de s’investir dans les systèmes sans exiger une pratique compétitive ou intensive.

Le format de 15 à 20 heures s’adresse à des joueurs souhaitant une aventure complète et délimitée. La durée d’une session type est de 1 à 2 heures ; le niveau précis de difficulté reste à définir.

## Rating

Le projet vise une classification PEGI 18. Il s’agit d’un objectif de conception, et non d’une classification déjà attribuée.

Ce choix est assumé. Le joueur doit ressentir ce que ressent Aëlya : le désarroi d’avoir perdu ses capacités et la pression de reconstruire sa mémoire sans salir sa réputation. Pour y arriver, elle doit se dissimuler, mentir et porter le poids de ses décisions, même lorsqu’elles coûtent la vie à d’autres pour la sauver elle-même. La violence n’est pas décorative : elle donne leur poids à ces choix.

Les principaux contenus sensibles à évaluer sont :

- La violence : combats à l’arme blanche, assassinats, blessures et mort de personnages humains dans un rendu réaliste. Certaines scènes sont explicites, comme la mort de Simon de Montfort, frappé par une pierre de catapulte sous Toulouse en 1218.

- Les créatures folkloriques : mystérieuses face à Aëlya, elles se défendent à la hauteur de leur pouvoir contre ceux qui veulent les tuer, avec une violence brutale, parfois gore.

- Les persécutions religieuses : croisade, traque, torture et menace du bûcher. Leur traitement visuel et narratif reste à préciser.

- Les scènes potentiellement effrayantes : menace persistante, vulnérabilité et images liées aux violences de l’époque, selon leur mise en scène finale.

Le niveau de détail des blessures, la quantité de sang, la représentation des mises à mort et la durée des scènes de souffrance restent à régler en production, dans le cadre du PEGI 18. Cette classification autorise une violence plus crue, mais le gore doit servir la tension et le poids des décisions, jamais le spectacle seul. [Référence sur les classifications PEGI](https://www.xbox.com/fr-FR/games/gameratings).

Le descripteur Violence est envisagé ; la pertinence d’un descripteur lié à la peur ou à l’horreur devra être vérifiée à partir des scènes effectivement présentes.

Le jeu ne vise pas les moins de 18 ans. La classification d’âge renseigne sur le contenu ; elle ne définit pas la difficulté du jeu.

# Cœur du jeu

## Piliers jeu

Les piliers ne changent plus en production. Cinq piliers de gameplay, deux piliers narratifs.

**L'amnésie.** Le joueur retrouve des bribes de mémoire en explorant. Chaque souvenir fait avancer l'histoire et constitue l'une des trois sources de savoir qui débloque les talents, avec les traités d'époque et les maîtres.

**L'observation.** Un mode de perception met en surbrillance : en bleuté ce qui est lié à la mémoire, en vert le son, en violet les créatures, en jaune-orangé les indices vus ou sentis du présent (même principe que le mode observation de *The Witcher 3* et *Cyberpunk 2077*).

**Les choix d'actions.** Aucune décision n'est gratuite. Sauver quelqu'un attire l'attention. Se cacher en condamne d'autres. Utiliser l'Héritage en public fait monter le risque d'être dénoncée pour « magie ». La force brute pèse sur la réputation.

**Les dialogues.** La narration est ouverte au choix : Héritage (empathie, suggestion), rang, deniers, ou rentrer dans le lard du PNJ.

**Trois voies, ouvertes acte après acte.** Acte I : se cacher, distraire, fuir, dans l'esprit d'*A Plague Tale*. Acte II : la dague et le poison ouvrent l'assassinat. Acte III : l'épée et l'arc/arbalète ouvrent le combat. Chaque voie reste létale et aucune n'est gratuite : le combat fait du bruit, l'assassinat laisse des corps, la fuite abandonne des gens.

**L'Histoire est vraie.** Simon de Montfort, Jacques de Molay, Philippe IV le Bel et Marguerite Porete existent et sont traités d'après les faits documentés, avant toute liberté fictionnelle.

**Le folklore aussi.** Le Drac, les Hadas, les hommes sauvages existent réellement. Ce ne sont pas des démons mais des espèces anciennes, que le Moyen Âge interprète comme démoniaques faute d'autre explication.

## Core loop

Le joueur explore un lieu, le lit grâce à l'observation, rencontre ses habitants ou ses créatures, choisit une approche et agit, puis assume les conséquences. Les découvertes et les souvenirs obtenus ouvrent une nouvelle piste et relancent la boucle. À chaque tour, il gagne ou perd des deniers, de la Notoriété et du savoir.

**Explorer → Observer → Rencontrer → Choisir et agir → Se souvenir → Assumer**

Boucle de zone : six étapes, environ vingt minutes

### Session typique

Une session typique enchaîne ces six phases. Le joueur entre dans une zone et repère ce qui a changé : il en tire une piste, un lieu ou une personne à examiner. Il active l'Observation pour lire les accès, les témoins, les sons, les plantes et les présences folkloriques, ce qui lui révèle plusieurs approches possibles. Il dialogue ensuite avec les habitants, marchande ou croise une créature ; ses options dépendent du rang, des deniers et de l'empathie.

Vient le moment d'agir : selon l'acte, il emploie la ruse, le dialogue, l'Héritage, l'assassinat ou le combat. L'objectif avance, avec un coût en deniers, en relations ou en Notoriété. Il relie un indice à un fragment de mémoire, qui lui donne un savoir ou un talent désormais apprenable. Enfin, il répond aux conséquences (un témoin, une rumeur, une dette ou une mort), et la relation, le risque ou la piste qui en naît relance l'exploration.

Le combat prend plus de place au fil des actes, mais l'activité dominante reste la lecture du monde suivie d'une décision. Les boucles macro, méso et micro sont détaillées dans Gameplay.

# Les 3C

Camera, Controls, Characters : ce qui relie le joueur à Aëlya. L'histoire du personnage se trouve au chapitre 5.

## Camera

Vue à la troisième personne, caméra à l'épaule, comme dans *A Plague Tale*. Elle sert la vulnérabilité : le champ de vision est limité, on entend plus qu'on ne voit, et la peur vient de ce qui est hors cadre.

En exploration, la caméra reste à l'épaule, assez proche pour sentir le terrain, et se règle à la souris ou au stick droit. En furtivité, le cadrage ne change pas, mais le joueur lit la détection à l'écran : la jauge de suspicion et les regards des gardes. En mode Observation, une surbrillance colorée distingue chaque type d'indice (mémoire, son, créature, présent), sans aucun effet lumineux flottant. En dialogue, les plans se resserrent sur les visages, car le visage est un déclencheur de mémoire.

Les réglages fins (champ de vision, distance, inertie, transitions entre situations) seront arrêtés sur le prototype.

## Controls

Le jeu sort en priorité sur PC, mais la **manette constitue le périphérique de référence pour la conception des contrôles**. Le clavier et la souris sont entièrement supportés et toutes les commandes peuvent être reconfigurées.

La manette correspond à la caméra à l’épaule, aux déplacements analogiques, à l’infiltration et au rythme d’une aventure solo. Les gâchettes contrôlent les actions de combat et de visée, tandis que les boutons supérieurs donnent accès à l’Observation et à la roue d’Héritage.

L’interface doit être entièrement utilisable sans souris. Elle adapte automatiquement les pictogrammes au périphérique détecté et prend en charge au minimum les dispositions Xbox et PlayStation. Le changement entre manette et clavier-souris peut se faire pendant la partie.

Le prototype doit permettre de régler séparément la sensibilité de la caméra, la sensibilité de visée, les zones mortes des sticks et l’intensité des vibrations. Une assistance légère à la visée sera évaluée pour l’arc afin de compenser la précision moindre du stick sans viser automatiquement les ennemis.

| Action                        | Clavier / souris (AZERTY) | Manette (Xbox)       |
|-------------------------------|---------------------------|----------------------|
| Se déplacer                   | Z Q S D                   | Stick gauche         |
| Caméra                        | Souris                    | Stick droit          |
| Courir                        | Maj                       | L3                   |
| S'accroupir / furtivité       | Ctrl                      | B                    |
| Esquiver                      | Espace                    | A                    |
| Interagir / fouiller / parler | E                         | X                    |
| Attaquer / tirer              | Clic gauche               | RT                   |
| Parer / viser à l'arc         | Clic droit                | LT                   |
| Mode Observation (maintenir)  | F                         | LB                   |
| Distraction (lancer)          | G                         | Y                    |
| Roue d'Héritage               | A                         | RB                   |
| Changer d'arme                | 1 / 2                     | Croix directionnelle |
| Journal de mémoire / carte    | J / M                     | View                 |
| Pause                         | Échap                     | Menu                 |

## Characters

**Le joueur incarne Aëlya, seule héroïne jouable. Cette section décrit ce qu'elle sait faire ; son histoire et son évolution sont au chapitre 5.**

| Acte | Ce qu'elle sait faire                                                                                                                                                                                                                                                                                      | Santé et létalité                                                                                    |
|------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| 0    | Entière : épée avec un coup de maître (nom à définir), dague contre certains ennemis, exécution des ennemis en armure, furtivité, Observation maîtrisée, Le Chœur (capacité d'Héritage, nom à valider : plus « antédiluvien » qu'« empathie »), lecture des témoins. Elle perd tout à la chute de Béziers. | **Santé visible, plusieurs coups supportés. La barre disparaît au réveil.**                          |
| I    | Se cacher, distraire, fuir. Se dégager d'une prise à mains nues, jamais pour vaincre.                                                                                                                                                                                                                      | **Aucun point de vie** : un seul coup suffit. Fuite obligatoire si elle est repérée.                 |
| II   | \+ dague et poison                                                                                                                                                                                                                                                                                         | Apparition des points de vie. Elle peut éliminer un poursuivant isolé. Face à un groupe, elle meurt. |
| III  | \+ épée et arc (flèches en nombre limité)                                                                                                                                                                                                                                                                  | Le combat ouvert devient possible, mais il est coûteux et bruyant, et fait monter sa Notoriété.      |

**Régénération.** Comme tous ceux de sa lignée, elle guérit plus vite qu'un humain. Sans potions ni soins, elle se régénère hors combat, lentement. Une blessure encore visible à l'entrée d'une ville trahit sa nature et fait monter sa Notoriété.

Art martial. Son style de combat vient d'un art martial antédiluvien (âge du bronze), conservé par habitude et pour se recentrer. Elle peut être maître d'armes ; d'autres personnages lui apprennent des techniques d'époque.

# Gameplay

Ce chapitre décrit les systèmes, leurs mécaniques et les boucles répétées. Une mécanique est identifiée comme quantité, espace, action ou état. Chaque système précise son intention, ses règles, ses limites et les états utiles à sa mise en œuvre.

## Systèmes et mécaniques

### Priorités de production

La priorité mesure ce qu'il faut apprendre avant d'élargir le jeu. Le vertical slice de 5 à 6 minutes prouve d'abord six mécaniques (observation, dialogue à choix, conséquence locale, fuite, événement à commande, combat de base ; voir Technologie et prototype) et l'émotion de la perte. Les fiches gardent leur priorité pour le jeu complet : « P1 Prototype » désigne le cœur à valider en premier, mais seules les six mécaniques ci-dessus sont jouables dans le vertical slice. Les autres passent en extension du prototype, si le temps le permet. Proposition à valider.

| Priorité                                          | Systèmes                                                                                                                        | Question à valider                                                                                                                     |
|---------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| P1 Prototype (vertical slice)                     | Observation et perception ; dialogues à choix et conséquence locale ; fuite ; événement à commande (Madeleine) ; combat de base | Le joueur comprend-il chaque mécanique dès sa première apparition, et ressent-il la perte sans se sentir puni ?                        |
| P1 Extension du prototype (si le temps le permet) | Détection et furtivité ; Mémoire et savoir ; Héritage (Le Chœur) ; Talents (version minimale)                                   | Ces systèmes tiennent-ils dans le même espace sans dépasser la charge disponible ?                                                     |
| P2 Essentiel                                      | Voies de l'âme ; Notoriété et témoins ; Économie et ressources ; Talents complets ; combat des Actes II et III                  | Les approches sont-elles distinctes, viables et réellement coûteuses, et les deniers rendent-ils ce coût lisible sans gestion lourde ? |
| P3 Extension                                      | Rencontres folkloriques ; Conséquences entre les actes                                                                          | Ces systèmes enrichissent-ils la boucle sans la disperser ni dépasser le périmètre solo ?                                              |

### Types de mécaniques

| Type     | Définition                                        | Applications dans Amarante                                                                                    |
|----------|---------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| Quantité | Valeur représentable par un nombre                | Deniers, points de savoir, santé à partir de l'Acte II, paliers de Notoriété, suspicion, consommables         |
| Espace   | Position, collision, portée ou espace de stockage | Zones, lignes de vue, cachettes, distance des témoins, rayon d'interaction, chemins de fuite, roue et journal |
| Action   | Commande ou événement qui provoque un changement  | Observer, parler, distraire, se cacher, fuir, suggérer, offrir, assassiner, combattre, apprendre              |
| État     | Situation qui active des règles particulières     | Discrète, suspecte, repérée, poursuivie, cachée, blessée, en souvenir, en dialogue, en combat, recherchée     |

### Observation et perception

**Intention.** Le système vise à faire lire le lieu avant d'agir et placer la perception au centre du jeu. Le joueur cherche à comprendre un lieu avant d'y agir : savoir qui surveille, par où passer et quel détail peut relancer sa mémoire.

**Fonctionnement.** En mode Observation, le joueur repère les indices de mémoire, les sons, les créatures, les accès et les témoins. La mécanique relève de l'action et de l'espace, avec des états de surbrillance. Le joueur maintient F ou LB. Le système ne révèle que les éléments à portée et dans les conditions prévues par le niveau. Les catégories utilisent un code constant : bleuté pour la mémoire, vert pour le son, violet pour les créatures, jaune orangé pour le présent.

**Limites et retours.** Aucune solution complète ni chemin automatique. La portée, l'occlusion et la durée d'utilisation restent à régler au prototype. L'observation seule ne fait pas monter la Notoriété. Les états s’enchaînent ainsi : inactif → balayage → élément détecté → élément identifié. Un signal visuel et sonore distinct confirme chaque catégorie.

**Exemple.** Devant une place de village, Aëlya maintient F : deux gardes en jaune orangé, la porte d'une remise, un chant lointain en vert et une jusquiame au pied d'un mur en bleuté. Le joueur décide par quoi commencer.

*Priorité de production :* P1 Prototype

### Détection et furtivité

**Intention.** Le système vise à créer la vulnérabilité de l'Acte I et donner au joueur le temps de comprendre pourquoi il est découvert. Le joueur cherche à atteindre un lieu ou une personne sans être repéré, ou comprendre à temps qu'il faut fuir.

**Fonctionnement.** Le joueur lit la suspicion ; Aëlya se déplace accroupie, exploite une cachette, distrait, rompt la ligne de vue, fuit ou se dégage d'une saisie. La mécanique combine quantité, espace, action et état. La détection progresse selon la visibilité, le bruit et la distance. À l'Acte I, Aëlya ne gagne pas un affrontement : si elle est repérée, elle doit fuir ou se cacher. Rattrapée, elle peut tenter un dégagement avant le coup fatal.

**Limites et retours.** Aucun saut libre, aucune escalade générale et aucune nage. Les seuils de vision, d'audition et de retour au calme sont des paramètres de prototype. Un échec ne doit pas effacer plus de deux à trois minutes. Les états s’enchaînent ainsi : non alerté → soupçon → alerte → poursuite → recherche → retour au calme. Feedbacks : jauge de suspicion, orientation du regard, alerte sonore et changement de comportement des gardes.

**Exemple.** Un garde fait sa ronde près d'une porte. Aëlya lance un objet dans la ruelle : son regard se détourne, la jauge de suspicion redescend et elle passe. Si elle est vue, elle doit fuir ou se cacher, car à l'Acte I elle ne peut pas l'affronter.

*Priorité de production :* P1 Prototype

### Mémoire et savoir

**Intention.** Le système vise à faire de l'amnésie une progression jouable : comprendre le passé donne de nouvelles possibilités d'action. Le joueur cherche à retrouver des fragments de son passé et les transformer en savoir utilisable.

**Fonctionnement.** Un sens déclenche un souvenir : le joueur consigne le fragment, en tire un savoir, puis apprend un talent grâce à ce souvenir, à un traité ou à un maître d’armes. La mécanique combine action, état et quantité. Un objet, un lieu, un son, un visage, un geste, une odeur ou un goût peut activer un fragment défini. Le souvenir fournit une information, une réplique ou un savoir-faire. Les éliminations ne donnent pas d'expérience. Le joueur sait ce qu'Aëlya oublie : il choisit en jeu si elle le redécouvre ou non, et si elle en souffre ou non. Ce que le joueur peut perdre en jouant (alliés, accès, capacités, souvenirs) est fixé par les conséquences d'acte des Voies de l'âme. La mécanique concrète du choix de redécouvrir ou non reste à définir.

**Limites et retours.** Les souvenirs sont placés par le level design et ne sont pas générés au hasard. Un maître peut mourir entre deux périodes ; ce qui n'a pas été appris auprès de lui peut être perdu. Le coût exact des talents reste à définir. Les états s’enchaînent ainsi : indice dormant → résonance → souvenir déclenché → fragment acquis → talent disponible → talent appris. Le journal classe les fragments par sens et par époque.

**Exemple.** L'odeur d'une jusquiame bleutée réveille chez Aëlya la recette d'un somnifère. Le fragment entre dans son journal et lui permet de préparer un poison pour endormir un garde.

*Priorité de production :* P1 Prototype

### Talents et progression

**Intention.** Le système vise à faire de la progression une conséquence de ce que le joueur comprend et apprend, jamais de ce qu’il élimine. Le joueur cherche à choisir quoi apprendre, et auprès de qui, avant que la source de savoir disparaisse.

**Fonctionnement.** Le joueur apprend un talent auprès d’une source de savoir, puis le maîtrise en dépensant un point, sur trois arbres : Héritage, Combat et Mobilité (déplacement, fuite, furtivité). La mécanique combine quantité, action et état. Chaque talent se débloque en deux temps. Apprendre exige une source de savoir : un souvenir retrouvé, un traité d’époque ou un maître qui accepte d’enseigner. Maîtriser exige un point gagné en montant de niveau. L’expérience vient des objectifs accomplis, des souvenirs et des découvertes, jamais des éliminations. Proposition à valider : la perte d'un personnage change la progression sans jamais la bloquer. Chaque talent a une version « liée » (obtenue avec le personnage) et une version « cicatrice » (obtenue après sa perte), aussi puissantes. Aucun arbre n'est jamais fermé : la perte éteint une étoile et peut allumer un souvenir plus ancien.

**Limites et retours.** Les maîtres sont mortels : ce qu’Aëlya n’apprend pas d’eux avant leur mort est perdu. Les talents suivent l’ouverture des voies par acte (ruse, puis assassinat, puis combat). Le nombre de talents par arbre et le coût en points restent à définir. Les états s’enchaînent ainsi : verrouillé → source de savoir trouvée → appris → maîtrisé. Les retours visuels et sonores restent à définir.

**Exemple.** Un maître d'armes accepte d'enseigner une parade d'époque à Aëlya. S'il est exécuté avant la fin de la leçon, le talent reste inachevé : le joueur doit décider à quelle source de savoir consacrer son temps.

*Priorité de production :* P1 Prototype

Paramètre réglable : la transmission d’une capacité par chaque PNJ approfondi ou sauvé se règle au prototype, et les types de gains possibles sont limités précisément à ce moment.

### Dialogues et leviers sociaux

**Intention.** Le système vise à laisser le joueur obtenir une information ou un passage par une approche cohérente avec son rôle et ses ressources. Le joueur cherche à obtenir une information ou un passage en choisissant le levier social qui convient : rang, deniers, empathie ou menace.

**Fonctionnement.** Le joueur peut questionner, invoquer le rang, payer, recourir à l'empathie ou à la suggestion, menacer, accepter ou refuser une demande. La mécanique combine action, quantité et état. Une option apparaît seulement si sa condition est remplie. Le rang dépend de l'identité portée, les deniers sont dépensés, l'Héritage expose Aëlya devant témoin et la menace affecte la relation. Les répliques proposées reflètent les Voies que le joueur a choisies jusque-là, et les deux pentes restent toujours offertes : le joueur peut refuser l'arc écrit pour Aëlya (voir la fiche Voies de l'âme).

**Limites et retours.** Une conversation ne garantit pas toutes les solutions. Les choix modifient les options et les relations sans créer d'embranchement complet de l'histoire principale. Les états s’enchaînent ainsi : indisponible → disponible → sélectionnée → résolue. Les conséquences portent sur les deniers, la Notoriété, la fidélité et l'information obtenue.

**Exemple.** Un marchand refuse de parler d'un convoi. Aëlya peut payer, se présenter avec le rang d'une dame, compatir à sa dette ou le menacer. Chaque option a un coût différent : deniers, identité portée, confiance ou risque de dénonciation.

*Priorité de production :* P1 Prototype

### Voies de l'âme

**Intention.** Le système vise à faire de chaque choix une manière d'être d'Aëlya, et non un score à optimiser : le joueur décide qui elle devient, pas l'auteur. Même si l'auteur a écrit une païenne tentée par la vengeance, le joueur peut refuser cette pente. Le joueur cherche à choisir qui incarner, scène après scène, et assumer à la fin de chaque acte ce que ces choix ont fermé ou ouvert.

**Fonctionnement.** Par ses actes (combat, dialogues, alliances, souvenirs acceptés ou refusés), le joueur fait pencher une balance cachée entre deux émotions d'Aëlya, la Solitude et l'Amour. Il choisit des répliques qui relèvent de l'une des six Voies, lit la balance dans les réactions des personnages et reçoit les conséquences définitives de chaque acte. La mécanique combine un état, des actions et une quantité cachée. Aëlya est une immortelle de plusieurs millénaires. Sa Solitude, si elle n'est pas guérie, tourne à l'ego et mène vers Jacobus : Vengeance, Pouvoir, Emprise. L'Amour est la confiance qui lui reste : Confiance, Écoute, Transmission. Il mène aux Parfaits cathares, au bestiaire folklorique et aux maîtres d'armes qui transmettent. Les répliques proposées reflètent les Voies choisies jusque-là, et les deux pentes restent toujours offertes. Un acte cruel sans raison a des conséquences : un simple repentir ne l'efface pas. Changer de Voie reste possible entre les actes, mais le passé pèse.

**Limites et retours.** Aucun chiffre ni jauge à l'écran, et la balance elle-même n'a pas de nom : « Voies de l'âme » désigne le système. Les Voies ne créent pas d'embranchement complet de l'histoire principale : les événements historiques ont lieu quoi qu'il arrive. Les états s’enchaînent ainsi : pente ouverte → Voie choisie → réaction du monde → conséquence d'acte. Feedbacks diégétiques : ton des personnages, répliques proposées, alliés qui s'ouvrent ou se détournent, accès qui se ferment.

Scène exemple : voir 4.6 Tutoriel, « Scène jouable · couche 1 ».

**Exemple.** Un joueur qui a trahi les siens perd à l'Acte II des maîtres d'armes et des Parfaits cathares, donc des alliances, de la mémoire et des objets. Il ne peut les retrouver qu'en refaisant une partie.

*Priorité de production :* P2 Essentiel. Proposition à valider : une scène de dialogue exemple entre au prototype (P1) pour tester le principe.

#### Les six Voies

| Pente               | Voies                           | Ce que le joueur incarne                                    | Où ça mène                                                                                                      |
|---------------------|---------------------------------|-------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Solitude non guérie | Vengeance, Pouvoir, Emprise     | Ego, manque d'écoute, soif de pouvoir                       | Rejoindre Jacobus, récupérer sa mémoire à ses dépens, en savoir plus sur les lignées d’immortels et leur secret |
| Amour               | Confiance, Écoute, Transmission | Faire confiance, compassion, curiosité, partage, solidarité | Les Parfaits cathares, le bestiaire folklorique, les maîtres d'armes qui transmettent                           |

#### Les trois seuls gains

**Mémoire.** Complète le schéma neuronal d'Aëlya et débloque des capacités liées à la mémoire.

**Équipement.** Lié à l'infiltration (début), au poison et à l'assassinat (Acte II), au combat (Acte III). Un objet rare peut ouvrir une option de dialogue plutôt que donner une statistique.

**Capacités.** Capacités physiques par acte, et capacités d'Héritage qui suivent la mémoire retrouvée et l'évolution d'Aëlya. Elles doivent s'accorder avec les Voies.

### Héritage

**Intention.** Le système vise à donner à Aëlya une perception et une influence hors du commun, interprétées comme de la sorcellerie par son époque. Le joueur cherche à se servir de la perception et de l'influence hors du commun d'Aëlya, en acceptant le risque d'être vue.

**Fonctionnement.** Aëlya perçoit par clairaudience, clairalience, psychométrie ou précognition. Elle influence par la suggestion, le lien animal ou un sort d'origine antédiluvienne qui calme un groupe entier, bien au-delà de l'empathie d'un humain. La mécanique combine action, espace, quantité et état. La branche Percevoir réutilise le mode Observation. La branche Influencer passe par la roue d'Héritage et les dialogues. Le Chœur est la capacité enseignée au prologue : c'est la plus facile à apprendre pour une humaine évoluée et la plus utile en situation de panique. Une influence observée augmente la Notoriété selon sa visibilité et sa gravité.

**Limites et retours.** Aucune invulnérabilité ni magie offensive gratuite. Les effets exacts, leur portée et leur coût doivent être validés séparément. La précognition reste à définir pour éviter qu'elle donne la solution. Les états s’enchaînent ainsi : capacité verrouillée → apprise → disponible → utilisée sans témoin ou devant témoin → conséquence de Notoriété.

**Exemple.** Face à un garde, Aëlya tente une suggestion. Si un villageois l'observe, la Notoriété monte ; seule dans la pièce, la même tentative passe inaperçue. Le joueur choisit son moment.

*Priorité de production :* P1 Prototype

### Notoriété et témoins

**Intention.** Le système vise à transformer l'attention du monde en menace persistante et lisible dans l'environnement. Le joueur cherche à agir en laissant le moins de témoins possible, ou accepter l'attention du monde quand le gain la justifie.

**Fonctionnement.** Le jeu détecte les témoins, ajoute ou retire de l'exposition et déclenche des réactions locales ; le joueur peut acheter un silence, se faire oublier ou faire taire un témoin. La mécanique combine quantité, espace et état. La Notoriété possède cinq paliers. Elle augmente lorsqu'un témoin comprend un acte anormal : Héritage d'influence, style antédiluvien, guérison trop rapide ou sauvetage spectaculaire. Après 1326, les conséquences deviennent plus sévères à palier égal.

**Limites et retours.** Le joueur doit pouvoir relier une hausse à un témoin et à un acte. La baisse n'efface pas les conséquences déjà produites. Les valeurs chiffrées et la durée de l'oubli restent à équilibrer. Les états s’enchaînent ainsi : dame connue → On jase → Rumeur → Mal famée → Clameur. Feedbacks diégétiques : regards, rumeurs, contrôles, affiches, enquêteur, traque et procès.

**Exemple.** Aëlya guérit une blessure trop vite devant une servante : la Notoriété monte d'un cran. Des affiches apparaissent, puis un contrôle à la porte de la ville. Le joueur peut acheter le silence de la servante, au prix de deniers qui manqueront ailleurs.

*Priorité de production :* P2 Essentiel

#### Paliers de Notoriété

| Palier        | Ce qui se dit                   | Conséquence                               |
|---------------|---------------------------------|-------------------------------------------|
| 1 Dame connue | Aëlya est reconnue              | Les cours s'ouvrent, mais on l'observe    |
| 2 On jase     | Son savoir intrigue             | Questions et prudence de certains alliés  |
| 3 Rumeur      | Son nom circule                 | Contrôles, gardes et sauf-conduit         |
| 4 Mal famée   | On la dit sorcière ou hérétique | Enquêteur de l'Église et alliés hésitants |
| 5 Clameur     | L'accusation devient publique   | Traque, procès et bûcher après 1326       |

### Approches et combat

**Intention.** Le système vise à faire de chaque confrontation une décision tactique, sociale et morale. Le joueur cherche à neutraliser ou contourner une menace avec l'outil que son époque autorise, et en payer le coût.

**Fonctionnement.** Trois familles d'outils existent. La ruse : se cacher, distraire et fuir. L'assassinat : la dague et le poison. Le combat : l'épée avec un coup de maître, la dague selon l'ennemi, l'arc à flèches comptées, la parade et l'esquive. Contre un ennemi en armure complète, Aëlya esquive, lutte au corps à corps et achève sous les points vitaux. Le joueur choisit un style d'époque ou antédiluvien, et Jacobus fait l'objet d'un combat de boss (duel d'immortels, chapitre 5). La mécanique combine action, espace, quantité et état. Les voies s'ouvrent progressivement : ruse à l'Acte I, assassinat à l'Acte II, combat ouvert à l'Acte III. Le prologue les enseigne à une Aëlya entière, avant la chute. Contre une armure complète, l'épée rebondit : le joueur esquive, attrape l'adversaire au corps à corps, puis glisse la lame sous les points vitaux (animation d'exécution). L'arc se joue comme l'arbalète d'A Plague Tale : un stock limité de flèches, qui oblige à choisir ses cibles. Le style antédiluvien est plus efficace mais augmente la Notoriété devant témoin ; le style d'époque passe inaperçu.

**Limites et retours.** À l'Acte I, un coup suffit et le dégagement ne sert qu'à fuir. À l'Acte II, un adversaire isolé peut être éliminé ; un groupe reste mortel. À l'Acte III, le combat demeure bruyant et coûteux. Jacobus ne meurt pas du poison : le poison l'affaiblit seulement, et seul le duel final peut l'abattre (phases à prototyper). Le coup de maître, la lutte au corps à corps et l'exécution sont des captures de mouvement (mocap : un acteur joue le geste, enregistré par capteurs) à tourner. Valeurs de santé, dégâts, endurance et nombre de flèches à prototyper. Les états s’enchaînent ainsi : discrète → engagée → en danger → blessée → hors combat ou morte. Les corps, le bruit et les témoins persistent après l'action.

**Exemple.** Face à une patrouille, Aëlya se cache ou fuit à l'Acte I ; à l'Acte II, elle élimine un garde isolé au poison ou à la dague ; à l'Acte III, elle combat à découvert, bruyamment, en sachant que cela attire d'autres soldats. Face à un soldat en armure, elle esquive, l'attrape et l'achève à la dague.

*Priorité de production :* P1 Prototype

Acte III : à armes égales, le combat repose sur la parade, l'esquive et quelques coups. Contre une armure complète, l'épée seule est inefficace : le joueur déséquilibre (croche-pied), glisse la dague entre les points vitaux ou passe l'épée à deux mains vers la visière, puis finit l'adversaire. Ces finishers contextuels se déclenchent par événement à commande (QTE) et s'inspirent de ce qui se pratiquait à l'époque et de l'AMHE (arts martiaux historiques européens). Ils s'apprennent auprès de maîtres et de PNJ rencontrés.

Paramètre réglable à tester : le plafond de six finishers, leur répartition par acte, leur lien éventuel avec les Voies et leurs conditions d’accès par arme, mémoire et connaissances.

### Rencontres folkloriques

**Intention.** Le système vise à intégrer les créatures au monde et à l'exploration sans les réduire à des ennemis. Le joueur cherche à découvrir comment une créature réagit, puis choisir entre l'apaiser, négocier, l'éviter, la protéger, la livrer ou la combattre.

**Fonctionnement.** Le joueur peut observer, approcher, offrir, apaiser, négocier, contourner, protéger ou dénoncer ; il ne combat que lorsque la créature et la situation le permettent. Certaines créatures, dont le Cerf sacré, répondent à Aëlya par l'Héritage. La mécanique combine espace, action et état. Chaque créature possède un comportement, une interaction privilégiée, un bénéfice et un effet sur la zone. La rencontre propose trois lectures : celle du pouvoir, celle d'un érudit et celle d'Aëlya. À la manière de The Witcher (un jeu où chaque monstre se règle par un choix moral), le joueur aide la créature, laisse la nature à la nature, ou aide les humains au prix d'une part de nature détruite.

**Limites et retours.** Aucune rencontre ne devient automatiquement un combat. Le Cerf sacré ne peut jamais être combattu. Les bonus doivent soutenir une boucle existante et ne pas créer un système isolé. Face à Aëlya, les créatures restent mystérieuses ; face à qui veut les tuer, elles se défendent à la hauteur de leur pouvoir, avec une violence brutale et parfois gore. Les états s’enchaînent ainsi : inconnue → perçue → méfiante ou calme → relation résolue → zone modifiée. Les feedbacks reposent sur le comportement, le son et les changements du lieu.

**Exemple.** Les Hadas : une offrande ouvre un passage discret ; les dénoncer à une patrouille rapporte un avantage immédiat mais les condamne. Si des soldats les attaquent, elles se défendent sans retenue.

*Priorité de production :* P3 Extension

#### Créatures et effets de jeu

| Créature        | Interaction principale                         | Effet de jeu                                                           | Conséquence dans le monde                                                                                                                                                                                            |
|-----------------|------------------------------------------------|------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Drac aquatique  | Pacte de traversée, négociation ou combat      | Souffle de la Source : régénération d'endurance                        | Les rivières peuvent devenir des voies de fuite                                                                                                                                                                      |
| Hadas           | Offrande ou passage discret                    | Refuge des Eaux : récupération accélérée en zone humide ou souterraine | Leur refuge protège ou expose les Cathares en fuite                                                                                                                                                                  |
| Hommes sauvages | Approche prudente, négociation ou combat       | Sagesse de la Montagne : résistance au froid et à la fatigue           | Leurs savoirs de survie peuvent être transmis                                                                                                                                                                        |
| Cerf sacré      | Échange par l'Héritage (lien animal, Le Chœur) | Vision du Passage : chemin de fuite sûr                                | Il guide sans devenir une cible. Il apparaît à la fin de chaque acte (proposition à valider) : ses réponses portent le ton dark fantasy. En 1314, la chasse royale le traque : Aëlya le protège (Acte III, scène 7). |
| Chauchevieille  | Consultation ou dénonciation                   | Cauchemar Partagé : peur infligée à un ennemi                          | Le village conserve une guérisseuse ou provoque un bûcher                                                                                                                                                            |

### Conséquences et passage du temps

**Intention.** Le système vise à faire revenir les choix après plusieurs décennies et matérialiser la solitude d'Aëlya. Le joueur cherche à voir ses choix passés revenir des décennies plus tard et mesurer ce qu'ils ont coûté.

**Fonctionnement.** Le jeu enregistre chaque conséquence et fait évoluer une relation ou un lieu ; le joueur change d'identité, revisite un hub, transmet ou perd un savoir. La mécanique combine état, action et quantité. Les grands événements historiques ont lieu. Les choix modifient les survivants, les relations, les informations et les talents disponibles. À la fin de chaque acte, les Voies dominantes ont des conséquences définitives (voir la fiche Voies de l'âme). Entre deux actes, Aëlya rejoint un lieu de mémoire avant de découvrir ce qui a changé.

**Limites et retours.** Un échec ne modifie pas le destin documenté d'un personnage réel. Les conséquences doivent être annoncées ou rappelées pour rester compréhensibles après plusieurs heures de jeu. Les états s’enchaînent ainsi : choix enregistré → conséquence en attente → saut temporel → conséquence révélée → nouvel état du monde.

**Exemple.** À l'Acte II, Aëlya retrouve un lieu de mémoire. Un allié protégé à l'Acte I a vieilli et détient une clé ; celui qu'elle a trahi est mort, et sa famille la reconnaît.

*Priorité de production :* P3 Extension

### Économie et ressources

**Intention.** Le système vise à faire des deniers et des consommables des moyens de choisir une approche, sans installer une gestion lourde. Le joueur cherche à arbitrer ses deniers : chaque dépense ouvre une voie et en ferme une autre.

**Fonctionnement.** Le joueur gagne et dépense des deniers pour acheter une information, un passage, une ressource ou un silence ; il collecte et utilise plantes et poisons. La mécanique combine quantité, action et espace de stockage. Les deniers proviennent de sources cohérentes avec le statut et les activités d'Aëlya. Les prix doivent mettre en concurrence l'équipement, l'information et la réduction de Notoriété. Le modèle commercial reste un achat unique sans monétisation en jeu.

**Limites et retours.** Pas d'économie de RPG générique ajoutée sans rôle dans la boucle. Les sources de revenus, les prix, le stockage et le craft restent à définir au prototype économique. Les états s’enchaînent ainsi : disponible → dépensé → insuffisant. Pour les objets : au sol → collecté → stocké → utilisé ou perdu.

**Exemple.** Le garde d'un pont réclame un péage. Aëlya peut payer le passage ou acheter le silence d'un témoin, mais pas les deux : les deniers qui lui restent ne suffisent pas.

*Priorité de production :* P2 Essentiel

## Boucles de jeu

Chaque boucle suit la structure objectif, défi, récompense. Les échelles évitent de confondre l'objectif de toute la partie avec les actions répétées de quelques secondes.

### Boucle macro de la partie

| Objectif                                                                                | Défi                                                                                                                                                                                                                       | Récompense                                                                                             |
|-----------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| Retrouver la mémoire d'Aëlya, traverser 1209 à 1337 et faire tomber l'immortel infiltré | Les événements historiques sont inévitables ; les alliés meurent ; l'usage de l'Héritage expose Aëlya ; ses choix font pencher la balance Solitude / Amour (les Voies de l'âme), avancer la Mémoire et monter la Notoriété | Une identité reconstruite, le verdict d'une des deux fins et l'état du monde transmis au volet suivant |

### Boucle méso de zone

Durée cible indicative : environ vingt minutes. Explorer → observer → rencontrer → choisir et agir → se souvenir → assumer, puis la piste obtenue ouvre la zone suivante.

| Objectif                                              | Défi                                                                                                | Récompense                                                            |
|-------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| Résoudre l'objectif local et ouvrir la piste suivante | Comprendre les accès et témoins, choisir une voie adaptée aux capacités de l'acte et payer son coût | Information, souvenir, savoir, relation ou accès qui modifie la suite |

### Boucle méso de hub

| Objectif                                              | Défi                                                                                     | Récompense                                                                   |
|-------------------------------------------------------|------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| Préparer la prochaine zone et mesurer ce qui a changé | Répartir les ressources, choisir les apprentissages, gérer les relations et l'exposition | Nouvelle capacité, information, baisse de risque ou voie d'approche préparée |

### Boucles micro

| Boucle                  | Objectif                                    | Défi                                                       | Récompense                                                   |
|-------------------------|---------------------------------------------|------------------------------------------------------------|--------------------------------------------------------------|
| Observer                | Identifier un élément utile                 | Lire la catégorie et le contexte sans solution automatique | Indice, accès ou déclencheur                                 |
| S'infiltrer             | Atteindre une position sans être rattrapée  | Lignes de vue, bruit, suspicion et chemins de fuite        | Passage, information ou cible atteinte                       |
| Dialoguer               | Obtenir une information ou une autorisation | Choisir un levier disponible et en assumer le coût         | Accès, relation ou nouvelle option                           |
| Rencontrer une créature | Comprendre puis résoudre la rencontre       | Interpréter son comportement sans supposer le combat       | Bonus et état modifié de la zone                             |
| Combattre               | Neutraliser une menace et survivre          | Létalité, bruit, témoins et choix du style                 | Progression de la scène, jamais d'expérience par élimination |

## Difficulté et progression

| Acte                   | Capacités dominantes                                                                                                         | Difficulté                                                           | Progression                                                            |
|------------------------|------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|------------------------------------------------------------------------|
| I La Croisade          | Observer, parler, se cacher, distraire, fuir et se dégager                                                                   | Un coup suffit ; la détection et le terrain créent le danger         | Premiers souvenirs, premiers savoirs et maîtrise de la lecture du lieu |
| II L'Inquisition       | Dague, poison et réseau social                                                                                               | Un ennemi isolé peut tomber ; un groupe reste mortel                 | Nouvelles solutions létales et coût moral plus visible                 |
| III La Chute du Temple | Épée, arc à flèches comptées et combat ouvert ; finishers contextuels contre l'armure complète (paramètre réglable à tester) | La Notoriété devient plus dangereuse et le combat attire des témoins | Maîtrise accrue, sans invulnérabilité ni barre de vie démesurée        |

Les valeurs de santé, dégâts, endurance, suspicion et coût de Notoriété restent réglables. Le prototype doit d'abord vérifier la lisibilité et la tension du prologue et du réveil.

### Courbe de tension

La difficulté ne monte pas en ligne droite : chaque pic mécanique est suivi d'une respiration narrative, et les pics sont placés avant les scènes de perte pour que l'échec ne parasite pas l'émotion. La tension combine danger, charge de lecture et pression sociale. Les durées, indicatives, visent 4 à 5 heures d’histoire principale par acte (prologue compris dans l’Acte I), soit 12 à 15 heures pour la voie principale ; les quêtes annexes portent chaque acte à 5 à 7 heures.

Une courbe qualitative de progression et de difficulté suffit avant les premiers playtests ; les valeurs chiffrées ne sont pas obligatoires.

| Segment (niveau LDD)               | Durée  | Tension       | Nature du défi                                                          | Respiration                    |
|------------------------------------|--------|---------------|-------------------------------------------------------------------------|--------------------------------|
| Prologue · Béziers (0)             | 1 h    | 3/5           | Premier combat (armure, coup de maître), Héritage, choix de sauvetage   | La sidération de la Madeleine  |
| Hospice et Valcaire (1)            | 45 min | 2/5           | Lecture du lieu, premiers souvenirs                                     | Hub, dialogues                 |
| Béziers, les cendres (2)           | 45 min | 2/5           | Émotion, mémoire dense                                                  | Exploration sans menace forte  |
| Carcassonne, Muret, Toulouse (3)   | 1 h    | 3/5           | Premières approches complètes                                           | Négociations en coulisses      |
| L'Inquisition s'installe (4)       | 45 min | 4/5           | Pic mécanique : furtivité, témoins                                      | Placé avant Montségur          |
| Montségur (5)                      | 45 min | 3/5           | Décision et perte                                                       | Saut temporel                  |
| Routes du Nord (6)                 | 1 h 30 | 2/5           | Voyage, nouvelle identité, Jacobus                                      | Respiration de début d'Acte II |
| Commanderie templière (7)          | 2 h 30 | 4/5           | Assassinat, réseau social, Jacobus                                      | Hub et vie de la commanderie   |
| Paris et le Temple (8)             | 1 h 30 | 4/5           | Densité urbaine, Notoriété forte                                        | Marguerite Porete              |
| L'île aux Juifs (9)                | 1 h    | 5/5           | Climax : retenue, duel de dialogue, sans combat                         | Aucune                         |
| Les morts de 1314 et le seuil (10) | 2 h    | 3/5, puis 5/5 | L'acte irréparable, le retour, puis le duel final contre Jacobus (boss) | Hub de 1320–1326, puis 1337    |

**Plus forte, plus exposée.** La **difficulté absolue** est la force brute d’un obstacle ; la **difficulté relative** est cet obstacle rapporté à ce que le joueur sait faire. Aëlya gagne en puissance par paliers, avec une famille d’outils par acte, et chaque nouvel outil fait plus de bruit que le précédent. La fuite abandonne des gens, l’assassinat laisse des corps, le combat attire des témoins. Le danger quitte ainsi le corps pour la réputation : à Paris, les regards se multiplient et, après 1326, un même palier de Notoriété mène au bûcher. Aëlya gagne en force, et le monde gagne des yeux.

| Acte     | Capacités d’Aëlya                                                                  | Ce qui rend la situation difficile                                             | Moment pour souffler                                                   | Critère observable (cible)                                                             | Résultat mesuré                      |
|----------|------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|------------------------------------------------------------------------|----------------------------------------------------------------------------------------|--------------------------------------|
| Prologue | Entière : épée, coup de maître, dague, exécution, furtivité, Observation, Le Chœur | Cinq apprentissages en quarante minutes ; choix des trois groupes              | La sidération de la Madeleine                                          | Le testeur restitue l’ordre des apprentissages et ressent la perte sans se sentir puni | Non relevé : aucun playtest réalisé. |
| I        | Observer, parler, se cacher, distraire, fuir, se dégager                           | Un coup suffit ; détection et terrain                                          | Hospice et Valcaire, Béziers en cendres, saut temporel après Montségur | Après une détection, le testeur nomme la cause : regard, bruit ou distance             | Non relevé : aucun playtest réalisé. |
| II       | \+ dague, poison, réseau social ; points de vie                                    | Un groupe reste mortel ; Jacobus, adversaire social ; les corps restent        | Routes du Nord, vie de la commanderie                                  | Le testeur isole sa cible avant de frapper, sans consigne                              | Non relevé : aucun playtest réalisé. |
| III      | \+ épée, arc à flèches comptées, finishers (paramètre réglable à tester)           | Combat bruyant, donc témoins et Notoriété ; densité de Paris ; armure complète | Marguerite Porete, hub de 1320–1326                                    | Le testeur renonce au combat ouvert quand des témoins sont présents                    | Non relevé : aucun playtest réalisé. |

Lecture qualitative par acte (Proposition à valider) : les niveaux de 1 à 5 sont des hypothèses réglables.

**Valeurs cibles, variables à mesurer, résultats recueillis.** Ces trois notions restent séparées.

– **Valeurs cibles** (écrites, hypothèses réglables) : les durées et les notes de tension du tableau des segments, la lecture qualitative par acte et les critères observables du tableau par acte. Elles fixent une intention et ne prouvent rien.

– **Variables à mesurer** (définies, pas encore relevées) : le nombre de morts par zone et la cause que le testeur en donne ; le temps réel passé par segment ; le nombre de témoins présents lors des actions visibles ; les moments où le testeur dit souffler.

– **Résultats recueillis** (observations du premier playtest) : aucun à ce jour. La colonne « Résultat mesuré » du tableau par acte reste vide jusque-là.

**Proposition à valider :** un critère cible est atteint quand au moins quatre testeurs sur cinq le remplissent.

Les résultats seront renseignés après le premier playtest, une ligne par acte testé.

**Récompenses.** Un souvenir toutes les 20 à 30 minutes, au moins un talent appris par zone, une conséquence passée révélée à chaque hub. Aucune récompense ne vient d'une élimination.

**Renouveler la boucle.** Chaque acte change une variable de la même boucle. L'Acte I change la menace (un coup suffit, le terrain protège). L'Acte II change l'outil (dague, poison) et l'adversaire, qui devient social avec Jacobus. L'Acte III change l'échelle (ville dense, Notoriété qui mène au bûcher). L'Acte II, plus lent, tient par le fil de Jacobus : trois rencontres qui jalonnent soixante ans.

**Équilibrage.** Les seuils de suspicion, de Notoriété et de santé sont réglés au prototype sur un critère : un échec doit s'expliquer par une règle vue, jamais par une valeur cachée.

## Collectibles

| Élément              | Mode d'obtention                                                | Valeur pour le joueur                                                            |
|----------------------|-----------------------------------------------------------------|----------------------------------------------------------------------------------|
| Fragments de mémoire | Déclencheurs sensoriels placés dans les lieux et les rencontres | Histoire, information, branche de mémoire et parfois talent                      |
| Traités d'époque     | Exploration, récompense ou acquisition auprès d'un détenteur    | Technique compatible avec l'époque et discrète en public                         |
| Savoirs des maîtres  | Apprentissage avant leur disparition                            | Technique ou amélioration qui peut être perdue si elle n'est pas apprise à temps |

Les plantes sont des ressources de jeu et parfois des déclencheurs de mémoire ; elles ne sont pas collectionnées uniquement pour compléter une liste.

## Ressources

| Ressource          | Usage                                                            | Limite                                                                           |
|--------------------|------------------------------------------------------------------|----------------------------------------------------------------------------------|
| Deniers            | Acheter un passage, une information, une ressource ou un silence | Sources et prix à définir ; chaque dépense ferme une autre possibilité           |
| Savoir             | Débloquer puis apprendre des talents                             | Vient des souvenirs, traités et maîtres ; aucune expérience par élimination      |
| Notoriété          | Mesure l'exposition et déclenche les réactions du monde          | Ce n'est pas une monnaie à dépenser ; ses conséquences s'aggravent avec l'époque |
| Santé              | Mesure la survie à partir de l'Acte II                           | Absente à l'Acte I ; régénération lente hors combat                              |
| Plantes et poisons | Déclencheur, préparation ou approche d'assassinat                | Stockage, recettes et quantités à définir                                        |

## Tutoriel

Le prologue de Béziers est le tutoriel. Le joueur ne connaît rien du jeu : il apprend les contrôles, les sorts et les attaques avec une Aëlya entière, dans des situations qui exigent chaque capacité, sans fenêtre de tutoriel. L'hospice n'enseigne rien. Le joueur s'y débrouille avec ce que le prologue lui a appris, et découvre qu'Aëlya a tout perdu.

| Moment du prologue | Mécaniques introduites                                           | Transmission                                          | Validation                                    |
|--------------------|------------------------------------------------------------------|-------------------------------------------------------|-----------------------------------------------|
| 1 · La veille      | Déplacement, caméra, Observation                                 | Le pont, la porte, des gardes et des réfugiés à lire  | Lire les gardes et passer la porte            |
| 2 · Les consuls    | Dialogue à leviers : rang, deniers, empathie                     | Un consul refuse de parler de la liste                | Obtenir le nom de la guérisseuse              |
| 3 · La poterne     | Suspicion, cachette, distraction, dague, jusquiame               | Un garde barre la poterne                             | Passer le garde par l'une des trois solutions |
| 4 · La liste       | Roue d'Héritage, Le Chœur, choix des groupes                     | Trois groupes seulement peuvent sortir                | Faire sortir trois groupes                    |
| 5 · La sortie      | Esquive, parade, frappe, coup de maître, dague, lutte, exécution | Assaillants légers, puis un soldat en armure complète | Vaincre les deux rencontres                   |

**L'hospice, première autonomie.** Aucune consigne. Le joueur reprend la main sur une Aëlya diminuée : la barre de santé a disparu, les talents sont grisés, les commandes de combat échouent de façon diégétique (elle essaie, son corps ne suit pas). L'Observation s'active seule, puis la jusquiame bleutée déclenche le premier souvenir. La suite (premier garde, premier choix social, zone de Valcaire) relève du level design de l'Acte I, pas du tutoriel.

**But du jeu. Dès le réveil, Aëlya formule elle-même le but de la partie, inscrit en première page du journal : « Savoir qui je suis, et pourquoi je devrais être morte. » Chaque acte ajoute un objectif d'acte au journal : protéger qui peut l'être (I), comprendre Jacobus (II), faire tomber Jacobus et ceux qui ont brûlé Montségur (III). L'objectif local d'une zone est donné par un personnage, jamais par une icône.**

**Premier lancement et menus.** Avant le prologue : langue et sous-titres, calibrage de la luminosité (le jeu est sombre), choix du périphérique et préréglages d'accessibilité. « Nouvelle partie » lance directement le prologue. Les menus suivent la direction artistique : carnet, encre et parchemin, lisibles sans souris.

**Dans le prototype.** La tranche verticale (vertical slice : extrait jouable court) dure environ 5 à 6 minutes, en greybox (niveau de test en volumes simples, sans habillage). Elle suit Aëlya le 22 juillet 1209 en trois couches, chacune jouable avant de passer à la suivante : (1) la vie d'avant, avec la famille, un indice et un dialogue à deux choix ; (2) l'attaque et la fuite ; (3) la Madeleine (événement à commande, ou QTE), la ville qui brûle, un premier combat à l'épée ramassée au sol, le regard de Jacobus, puis l'écran noir et le réveil à l'hospice. Les cinématiques sont des séquences scriptées simples. Version de secours si le temps manque : couches 1 et 3 sans le combat.

**Tutoriel du prototype.** Chaque couche enseigne sa mécanique par la situation, sans fenêtre de tutoriel.

| Couche                               | Ce que le joueur apprend                                                                                                                         | Transmission                                                                              | Validation observable                                                                                                                                     |
|--------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 · La vie d'avant                   | Déplacement et caméra ; Observation (un indice repéré puis examiné) ; dialogue à deux choix ; conséquence locale                                 | La famille, la rue, un seul indice, un seul PNJ à deux réponses                           | Le joueur examine l'indice et ferme le dialogue sans blocage ; le choix modifie un détail visible plus tard                                               |
| 2 · L'attaque et la fuite            | Courir et esquiver                                                                                                                               | La ville bascule : cloches, cris, fumée ; le chemin ouvert dépend du choix de la couche 1 | Le joueur atteint la Madeleine sans être arrêté par l'interface                                                                                           |
| 3 · La Madeleine, la ville qui brûle | Événement à commande : maintenir pour tenir la main d'un enfant, déplacement bridé ; puis combat de base : une attaque, un ribaud, trois touches | La commande est donnée par la scène ; l'épée est ramassée au sol                          | Le joueur tient la main jusqu'au bout de la scène ; il vainc le ribaud en trois touches                                                                   |
| Fin du vertical slice                | Aucune commande                                                                                                                                  | Écran noir, puis réveil à l'hospice de Valcaire                                           | Le prototype s'arrête au réveil, avant la formulation du but du jeu mais sur le cliffhanger qu’elle n’a plus de souvenirs de ces derniers siècles passés. |

SCÈNE JOUABLE · COUCHE 1, LA VIE D’AVANT

**EXT. COUR DE LA MAISON DE VIDAL, BÉZIERS — MATIN DU 22 JUILLET 1209**

Une rumeur monte du camp croisé. Amat tient la barre de la porte qui donne sur les cours voisines. Dolça est assise sur une marche avec sa poupée. Vidal descend l’escalier.

*Action jouable :* le joueur s’approche d’Amat et appuie sur Interagir (E / A).

**AMAT**

Père dit de barrer la porte de la cour. Mais les voisins passent toujours par là…

**CHOIX 1 :** « Fais ce que dit ton père. Barre-la, c’est plus sûr. »

**CHOIX 2 :** « Laisse-la ouverte. Il faut nous entraider. »

*Feedback immédiat.*

Choix 1 : Amat pousse la barre en soupirant ; Vidal approuve d’un signe de tête.

Choix 2 : Amat cale la porte avec une pierre et sourit ; Dolça répète la phrase à sa poupée ; Vidal fronce les sourcils sans rien dire.

*Conséquence locale (couche 2).* Le choix fixe une variable « porte de la cour » à deux valeurs, barrée ou ouverte : en Blueprint (le système de programmation visuelle d’Unreal Engine), une variable booléenne, c’est-à-dire vrai ou faux.

Barrée : la fuite passe par la grand-rue, plus exposée à la fumée et aux assaillants.

Ouverte : la fuite emprunte le raccourci des cours, encombré de voisins qui fuient.

Dans le vertical slice, la seconde réponse n’influe pas sur la Voie de l’Amour ; cette influence est réservée au jeu complet.

## Économie

L'économie interne soutient les choix sociaux et la préparation. Les deniers permettent d'acheter une information, un passage, du matériel ou le silence d'un témoin. Le système doit éviter l'accumulation sans décision : revenus, prix et fréquence des dépenses seront définis après le prototype de la boucle principale.

Amarante repose sur une économie fermée à une seule monnaie, les deniers : les prix sont fixés par le jeu et les échanges se font avec des personnages non joueurs. Une **source** fait entrer une ressource ; une **dépense** la fait sortir. La tension vient d’un principe simple : il y a plus de choses à acheter que de deniers pour les payer.

**Exemple : la servante et le pont.** À Valcaire, Aëlya guérit trop vite devant une servante. Un peu plus loin, le garde du pont réclame un péage. Ses deniers couvrent une seule dépense.

– **Elle achète le silence de la servante.** La Notoriété reste au même palier. En contrepartie, elle traverse sans payer et revient aux outils de l’Acte I : se cacher, distraire, attendre le bon moment.

– **Elle paie le péage.** Le passage est immédiat. En contrepartie, la servante parle : la Notoriété monte d’un cran, des affiches apparaissent, puis un contrôle l’attend à la porte de la ville.

Boucle économique : les deniers ouvrent une approche, qui fait avancer l’objectif de zone et relance la boucle.

| Ressource                            | Sources                                                     | Dépenses et usages                                                      | Stockage                       | Conversions                                                     |
|--------------------------------------|-------------------------------------------------------------|-------------------------------------------------------------------------|--------------------------------|-----------------------------------------------------------------|
| Deniers                              | À définir (cohérentes avec le rang de dame)                 | Information, passage, matériel, silence d’un témoin, levier de dialogue | Une bourse ; plafond à définir | Deniers → accès ; deniers → Notoriété contenue                  |
| Plantes                              | Collecte dans les lieux                                     | Déclencheur de mémoire, préparation, assassinat                         | À définir                      | Plante + souvenir de recette → poison (jusquiame → somnifère)   |
| Poisons                              | Plantes ; savoir transmis par Jacobus (Acte II)             | Endormir un garde ; empoisonner Clément V                               | À définir                      | —                                                               |
| Savoir                               | Souvenirs, traités, maîtres d’armes                         | Apprendre un talent                                                     | Journal, arbre de talents      | Source de savoir + point → talent maîtrisé                      |
| Points de talent                     | Objectifs, souvenirs, découvertes ; jamais les éliminations | Maîtriser un talent                                                     | Arbre de talents               | Coût à définir                                                  |
| Notoriété (ce n’est pas une monnaie) | Un témoin qui comprend un acte anormal                      | Elle ne se dépense pas                                                  | —                              | Contenue par un silence acheté ou par l’oubli (durée à définir) |

Sources de deniers retenues : une dotation liée au rang de dame, des services ou informations échangés avec des PNJ, et des objets trouvés puis revendus. Ordre de prix relatif : le silence d’un témoin coûte plus cher que le péage.

Niveau de détail : le GDD garde le minimum (sources de deniers, ordre de prix relatif) ; le détail est renvoyé au prototype économique.

Le jeu est vendu 49,99 € en achat unique premium, en une seule sortie en jeu complet sur Steam, sans monétisation intégrée ni dépendance réseau.

# Contenu narratif et scénario

## Histoire

### Structure narrative

Trois actes, séparés par des décennies. Un seul mouvement émotionnel en trois temps : pour une immortelle, de 1209 à 1337, c'est une seule vie humaine. Elle le vit comme un traumatisme continu.

| Acte                     | Années    | Enjeu et état intérieur                                                                                                                                                |
|--------------------------|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| I · La Croisade          | 1209–1244 | Croisade albigeoise. Elle tente de protéger les Cathares et échoue. **Amour, impuissance, deuil fondateur.** La défaite est annoncée dès le début : Montségur tombera. |
| II · L'Inquisition       | 1244–1307 | Soixante ans de deuil froid. Réseaux secrets, troubadours, alchimistes, Templiers. **Vide, colère stratégique, décision froide.** Rythme lent et cérébral.             |
| III · La Chute du Temple | 1307–1337 | Elle contribue à la chute des Templiers. **Satisfaction, nausée, recommencement.** Tous les choix des deux actes précédents reviennent.                                |

**Question morale centrale.** Jusqu’où peut-elle utiliser le mal contre le mal ? Les Voies de l'âme en gardent la trace et décident si elle finit entière ou en Reine de Fer.

**Une chute par acte.** Chaque acte est une histoire complète, avec son climax et sa chute. À la fin d'un acte, les Voies dominantes ont des conséquences définitives. Exemple : un joueur qui a trahi les siens perd à l'Acte II des maîtres d'armes et des Parfaits cathares, donc des alliances, de la mémoire et des objets ; pour les retrouver, il faut refaire une partie. Proposition à valider.

EXEMPLE DE STRUCTURE : LE FIL GUILHABERT

*Les cinq étapes du chapitre 6 sont repérées en gras.*

**Incident déclencheur · Acte I.** La croisade fait de l’évêque Guilhabert un fugitif qui cherche refuge. Il voit quelque chose en Aëlya et ne lui pose pas de question.

**Complications · Acte I.** L’Inquisition s’installe (segment 4, 1233) : témoins, regards, et une Notoriété qui se paie à chaque geste visible. Aider l’évêque expose Aëlya.

**Crise · Acte I.** Elle le conduit, ou non, jusqu’au refuge de Montségur. Il y survit, comme dans l’Histoire. Le dilemme oppose deux biens qu’elle ne peut pas garder ensemble : protéger un évêque qui voit en elle quelque chose, ou rester invisible aux témoins. Proposition à valider.

**Climax · Entre-actes.** Elle dépose quelque chose sur une tombe. Ce que Guilhabert savait d’elle est conservé... ou perdu. Ce geste est l’action qui fait basculer le fil : il décide, sans retour possible, si le savoir de l’évêque est conservé ou perdu.

**Résolution · Acte III.** Ce qu’il lui a confié revient : une clé de mémoire sur sa propre nature, ou un silence. La conséquence est visible : le journal gagne un souvenir sur sa nature et la Mémoire progresse, ou rien ne s’ajoute. Or la fin de référence, L’Amarante, exige une Mémoire suffisante. Le destin historique du personnage n’a jamais changé.

Date retenue : Guilhabert de Castres s’installe à Montségur vers 1232 et y meurt vers 1240 (la plupart des sources ; une seule indique 1241). Par licence de fiction, l’escorte est placée au segment 4 (1233), sans ajouter de segment.

La crise du fil Guilhabert modifie l’accès à sa confidence ; le coût de l’escorte est la Notoriété.

**À DÉFINIR : ce qu’Aëlya dépose sur la tombe, l’action du joueur correspondante et la manière dont la conséquence réapparaît à l’Acte III.**

**Deux fins.** Elles sont déterminées par les Voies dominantes au terme des trois actes ; la Mémoire et la Notoriété modulent ce que le joueur voit et obtient en jeu (dialogues, alliés, talents, flashbacks), pas la fin elle-même. Le duel final contre Jacobus a deux issues. Issue 1 : Aëlya décapite Jacobus et gagne l'un de ses pouvoirs d'héritage, transmis au jeu suivant selon la sauvegarde. Issue 2 : Jacobus la capture et la garde enfermée jusqu'au jeu suivant, dont le début dépend de la fin sauvegardée. Le lien exact entre Voies et issue du duel est à régler aux tests. Le transfert de sauvegarde est une accroche vers la suite, hors du périmètre du prototype.

| Fin             | Condition                           | Verdict                                                         |
|-----------------|-------------------------------------|-----------------------------------------------------------------|
| L’Amarante      | Amour dominant, Mémoire suffisante  | Fin de référence : elle se lève en 1337, fatiguée mais entière. |
| La Reine de Fer | Solitude dominante, Notoriété basse | Elle a gagné, et elle est devenue aussi opaque que Philippe IV. |

L'état de l'héroïne en fin de partie pourrait être conservé pour débuter le jeu suivant de la saga.

### Scénario et progression

Scènes clés tirées de la bible de recherche du tome 2. Le colloque de Pamiers (1207) précède le début du jeu : il revient comme souvenir.

#### Prologue · Béziers, 1209

Le jeu s'ouvre sur une Aëlya entière : elle combat, se glisse, lit la ville et commande. Le joueur la joue en pleine possession de ses moyens pendant environ quarante minutes (environ une heure, cinématiques comprises), de sa journée du 21 juillet 1209 à Béziers jusqu'à la chute de la ville le 22. Une poutre l'abat à la fin : elle perd la mémoire et ses capacités. Ce choc de la perte est l'origine de l'amnésie. Le jeu commence réellement à l'hospice, au niveau 1, et le joueur sait ce qu'elle a perdu. Le prologue a deux fonctions : faire connaître Aëlya par ses actes, et faire ressentir la perte au lieu de l'expliquer. L'intensité d'une scène compte plus que sa durée.

#### Qui elle est à Béziers

**Pourquoi elle est là.** Aëlya vit depuis des années à Béziers, discrètement, avec Vidal, un petit chevalier biterrois veuf, vassal du vicomte Trencavel, et ses deux enfants, Amat et Dolça, qu'elle élève comme les siens. Les enfants la considèrent comme leur mère. La famille est noble et cathare, sans être Parfaite. Hors de Béziers, on la connaît comme dame de Valcaire. Sa vie à Béziers est réelle, pas une couverture. Elle a aussi un réseau de guérisseuses à rejoindre avant l'assaut.

**Pourquoi de ce côté.** Ses terres, ses gens et sa langue sont occitans. La croisade vient du Nord et dépossède les seigneurs qui tolèrent les hérétiques. Si Béziers tombe, Valcaire est la suivante. Son camp n'est pas celui d'une foi : noble, elle connaît l'Église, mais elle penche vers la spiritualité cathare, qui appuie une plus grande liberté pour les femmes. L'attaque est donc une surprise pour elle. Elle défend un monde où l'on peut penser autrement.

**Ce qu'elle montre.** Une autorité calme, froide et pragmatique. Elle traite avec les consuls sans élever la voix et son rang lui ouvre les portes. C'est le masque de façade, tel que la fiche personnage le décrit.

**Ce qu'elle cache.** Un réseau de guérisseuses qui abrite des Parfaits, des tatouages sous ses manches, une perception que personne d'autre n'a et une maîtrise des armes qu'une dame ne devrait pas avoir. Se faire voir se paie. La Notoriété est suspendue dans le prologue, mais la règle est déjà posée.

**Pour quoi elle se bat.** Pas pour une doctrine : pour les gens. Elle négocie, soigne et fait sortir ceux qu'elle peut, sans rien y gagner. « Elle ne défend pas une hérésie. Elle défend un monde. » La compassion perce sous la façade.

**Ce qu'elle doit rechercher.** La guérisseuse de son réseau, qui détient les noms des personnes cachées, puis une voie de sortie : la poterne. L'objectif est donné, la solution n'est pas imposée.

#### Déroulé et apprentissage

Le prologue est scénarisé : chaque moment enseigne une capacité dans une situation qui l'exige, sans fenêtre de tutoriel. Les capacités sont celles de l'arbre de talents. Aucune n'est inventée pour l'occasion. Les noms entre parenthèses sont des propositions à valider. Références de structure : le tutoriel en rêve de The Blood of Dawnwalker, les choix en dialogue de Kingdom Come: Deliverance II, le tutoriel suivi de la perte dans Clair Obscur: Expedition 33.

**1 · La veille (21 juillet, jour).** Le pont sur l'Orb, la porte, les réfugiés qui affluent : les gardes saluent la dame et la laissent passer sans fouille. Ce premier moment enseigne le déplacement, la caméra et l'Observation (F ou LB), pour lire les gardes, les réfugiés et les sons de la ville. Le joueur en retient qu'elle lit avant d'agir, et que son rang ouvre les portes.

**2 · Les consuls (soir).** Devant la maison commune, Aëlya livre les vivres. Un consul refuse de parler de la liste de noms que réclame l'évêque. Le dialogue et les leviers sociaux entrent en jeu (rang, deniers, empathie) : plusieurs voies mènent au nom de la guérisseuse. Le joueur comprend que chaque levier a un coût.

**3 · La poterne (nuit).** Un garde barre la poterne ; une jusquiame pousse au pied du mur. Le moment enseigne la furtivité (jauge de suspicion, cachette, distraction) et offre trois solutions : endormir le garde avec la plante, le neutraliser à la dague, ou contourner. Le joueur découvre qu'elle sait tuer en silence, mais que la voie douce reste possible.

**4 · La liste (nuit).** La guérisseuse cache plusieurs dizaines de personnes, des familles paniquées, et il ne reste du temps que pour faire sortir trois groupes. Le joueur choisit quels groupes évacuer, dans quel ordre et par quel chemin. Il découvre aussi l'Héritage : Le Chœur, lancé par la roue d'Héritage, calme un groupe entier pour qu'il avance sans bruit (animation mocap du geste). L'enjeu devient ce qu'elle sauve, et son influence dépasse la parole.

**5 · La sortie (matin du 22).** Des Biterrois sortent attaquer le camp ; les ribauds les repoussent jusque dans la ville et les portes cèdent. Aëlya escorte un groupe, d'abord face à des assaillants légers, puis face à un soldat en armure complète. Le combat s'apprend en trois temps : l'esquive, la parade et la frappe à l'épée, puis le coup de maître (nom à définir, mocap) ; la dague, selon l'ennemi ; enfin, contre l'armure complète où l'épée rebondit, esquiver, lutter au corps à corps et glisser la lame sous les points vitaux (exécution, mocap). Le joueur retient qu'elle domine un homme, jamais une foule, et que le bon outil dépend de l'ennemi.

**6 · La Madeleine (climax).** La famille fait partie de la foule : elle n'est dans aucun des trois groupes évacués et se réfugie dans l'église. Le feu prend, des poutres tombent. Vidal pousse Amat vers Aëlya puis tombe ; un pan de mur sépare le groupe. La famille est ensevelie sous ses yeux. L'incendie est historique, l'effondrement est une licence fictive. La vue reste à l'épaule et le déplacement est bridé : le joueur maintient une touche pour tenir la main de Dolça, appuie pour esquiver, puis les commandes ne servent plus à rien. Il comprend qu'elle ne peut pas les sauver, et que la faute en revient à l'Église.

**7 · La ville qui brûle.** Aëlya sort dans un massacre : tout la pousse à fuir. Un ribaud lui barre la route ; elle ramasse une épée tombée et il recule contre un pilier en feu. Dans la fumée, un moine en habit blanc, immobile et calme, les mains vides, la regarde deux à trois secondes : Jacobus. Le joueur court, esquive et porte une attaque. Il voit qu'elle sait se défendre ; lui reconnaîtra Jacobus plus tard, elle non.

**8 · La chute et le réveil.** Le dernier coup fait céder une poutre embrasée, qui l'abat. Écran noir. À l'hospice de Valcaire, elle ne reconnaît ni la guérisseuse, ni son reflet. Aucune capacité n'est enseignée : le joueur se débrouille avec ce que le prologue lui a appris. Le traumatisme devient amnésie, et le joueur sait ce qu'elle a perdu.

#### Ce que le prologue laisse derrière lui

- **Le HUD.** Une barre de santé est visible pendant tout le prologue. Au réveil, elle disparaît : à l'Acte I, un coup suffit. La fragilité se lit dans l'interface.

- **L'Héritage.** Le Chœur est perdu avec le reste à la chute. Proposition à valider : il revient à l'Acte I, au consolamentum clandestin, comme souvenir.

- **Les talents.** L'arbre apparaît au réveil avec les talents du prologue grisés. Chacun se réapprend par un souvenir, un traité ou un maître d’armes. Aucun système supplémentaire n'est nécessaire.

- **L'Observation.** Contrôlée dans le prologue, elle s'active seule à l'hospice, puis redevient contrôlée après le premier souvenir.

- **La jusquiame.** Elle est jaune orangé (présent) dans le prologue, bleutée (mémoire) à l'hospice. Le joueur voit l'oubli dans le code couleur : c'est lui qui s'en souvient.

- **Les survivants.** Les groupes sauvés au moment 4 déterminent qui arrive à Valcaire. Trois indicateurs oui ou non suffisent, repris par les conséquences entre les actes.

- **Le retour.** Le niveau 2 du LDD, Béziers après le massacre, reprend la même carte. Aëlya ne reconnaît rien ; le joueur reconnaît chaque rue.

- **L'épée.** Proposition à valider : quand l'épée lui revient à l'Acte III, un fragment du prologue est rejoué.

#### Garde-fous de production

- **Prototype. Le prologue est le cœur du prototype, mais seul un extrait d'environ 5 à 6 minutes en greybox est réalisé, le 22 juillet 1209, en trois couches (vie d'avant, attaque et fuite, Madeleine), puis le réveil à l'hospice. Le prologue complet (moments 1 à 5 jouables, puis Madeleine, ville qui brûle, chute, écran noir) reste le système cible. Le GDD décrit le système cible ; le vertical slice n'en réalise que trois couches de quelques minutes.**

- **Périmètre du combat (prologue complet).** Esquive, parade, frappe, coup de maître, dague contextuelle, lutte au corps à corps et exécution : deux rencontres scénarisées, des assaillants légers puis un soldat en armure complète. Pas d'arc au prologue (il arrive à l'Acte III), pas d'IA de combat avancée. Animations mocap à commander : coup de maître, lutte, exécution, geste du Chœur. Dans le vertical slice, le combat se réduit à une attaque, un ribaud et trois touches, avec une épée ramassée au sol.

- **Une seule carte.** Béziers existe en trois états : la veille, le massacre, les ruines. Éclairage, accessoires et présences changent ; la géométrie reste la même. L'église de la Madeleine est réutilisée à la place de celle du castrum.

- **Risque suivi.** Le prologue enseigne beaucoup de choses en quarante minutes, et les commandes de combat restent absentes pendant plusieurs heures ensuite. Elles répondent alors par un échec diégétique (Aëlya essaie, son corps ne suit pas) au lieu de ne rien faire. À tester dès le premier playtest : le joueur retient-il l'ordre des apprentissages, et ressent-il la perte sans se sentir puni ?

- Propositions à valider. Rythme : aucune cinématique de plus de 2 à 3 minutes sans reprise de contrôle, et chaque mécanique apprise sert immédiatement dans l'histoire. Entraînement : la scène est celle où Aëlya enseigne à un proche, et le joueur apprend les commandes en les transmettant (« geste partagé »).

- **Ton.** La Madeleine est le point le plus violent du jeu et justifie le PEGI 18. Elle montre la sidération, pas un spectacle : fumée, sons, hors-champ, corps. Le gore reste au service du poids de la scène.

- **Faits à vérifier.** Les documents du projet ne détaillent pas Béziers. Avant l'écriture : dates des 21 et 22 juillet, rôles de l'évêque, du légat Arnaud Amaury et des ribauds, absence du vicomte Trencavel. « Tuez-les tous » n'est jamais prononcé à l'écran : l'attribution au légat est incertaine, la phrase peut seulement circuler comme rumeur. À documenter aussi : une source historique pour le catharisme et le statut des femmes (éviter « matriarcat », préférer « plus grande liberté et pouvoir réel pour certaines femmes nobles »), et le déroulé du siège de Béziers (1209) pour la séquence de bascule.

#### Acte I · La Croisade (1209–1244)

- **Le réveil.** Aëlya se réveille dans l'hospice d'un logis seigneurial. Premiers déclencheurs : une plante dont elle connaît le nom dans une langue que personne ne parle, de l'occitan, les Pyrénées par une fenêtre.

- **Béziers après le massacre.** Elle traverse la ville où elle a combattu sans s'en souvenir. Le joueur, lui, reconnaît chaque rue. Les déclencheurs de mémoire y sont les plus denses du jeu.

- **Le consolamentum clandestin.** Dans une cave, le cercle, le silence et l'imposition des mains réveillent un souvenir antédiluvien. Un Parfait la regarde sans détourner les yeux : il sait quelque chose.

- **Carcassonne, Muret, Toulouse (1209–1218).** Elle négocie en coulisses, la ville tombe. Simon de Montfort meurt sous Toulouse en 1218, frappé par une pierre de catapulte.

- **L'Inquisition s'installe (1229–1233).** Traité de Paris, puis les Dominicains traquent les survivants. Ses réseaux s'effondrent.

- **Montségur, mars 1244.** Deux cents Cathares marchent vers le bûcher en chantant. Elle est là, immobile. Le deuil fondateur.

#### Acte II · L'Inquisition (1244–1307)

- **Le départ.** Elle quitte le Languedoc détruit, remonte vers le Nord, change d'identité. Rythme lent, pas de grande bataille.

- **La formule (vers 1265). Dans le Nord, un frère dominicain alchimiste la consulte : Jacobus, qui n'est encore qu'un frère prêcheur. Elle peut corriger une formule qui aurait tout brûlé. Il ne demande pas comment elle sait, mais il revient. Il parle déjà trop : le joueur choisit ce qu'elle lui répond.**

- **La chanson.** Vers 1270, dans une taverne du Nord, un jongleur chante une chanson écrite pour elle quarante ans plus tôt. La beauté comme blessure.

- **L'échange (vers 1280).** Jacobus lui enseigne le poison, source de savoir de l'Acte II, contre un morceau de ce qu'elle sait. Plus elle partage, plus il en apprend sur elle. Il se vante de son espèce « supérieure ».

- **Les Templiers.** Vers 1280, un Templier lui montre le Baphomet. Elle sourit pour la première fois depuis Montségur. Les Templiers ont refusé de participer à la croisade albigeoise : ils ont une ligne.

- **La proposition (vers 1300).** Devenu maître en théologie, il l'invite à Paris, près de la machine de Philippe le Bel, et lui offre de le rejoindre. C'est la question morale du jeu : utiliser le mal contre le mal. La réponse fait pencher la balance Solitude / Amour : accepter, c'est suivre la pente de Jacobus.

- **Le silence.** Vers 1305, elle comprend ce que Philippe le Bel prépare. Elle pourrait prévenir les Templiers. Elle tarde : cette décision est la plus importante du jeu.

#### Acte III · La Chute du Temple (1307–1337)

L'Acte III alterne trois registres : le gameplay pur, où le joueur décide ; les scènes à choix ; les cinématiques et QTE (une commande à exécuter au bon moment), où l'Histoire s'impose. Les événements documentés ont lieu quoi qu'il fasse. Il décide de ce qu'Aëlya sauve, de ce qu'elle révèle et de ce qu'elle devient. Les durées sont indicatives.

<table>
<colgroup>
<col style="width: 4%" />
<col style="width: 20%" />
<col style="width: 15%" />
<col style="width: 49%" />
<col style="width: 10%" />
</colgroup>
<thead>
<tr class="header">
<th>#</th>
<th>Scène</th>
<th>Registre</th>
<th>Ce que fait le joueur</th>
<th>Durée</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>1</td>
<td><p>12–13 octobre 1307</p>
<p>La nuit des arrestations</p></td>
<td>Gameplay pur (infiltration)</td>
<td>Faire sortir deux éléments sur trois : le Templier du Languedoc, les archives du commandeur, un témoin des interrogatoires. Le silence de 1305 décide de ce qu'il reste à sauver. Les arrestations ont lieu quoi qu'il fasse.</td>
<td>25 min</td>
</tr>
<tr class="even">
<td>2</td>
<td><p>1307–1310</p>
<p>Le Temple de Paris</p></td>
<td>Dialogue et infiltration</td>
<td>Entrer au donjon par les leviers sociaux, croiser Nogaret, retrouver Jacobus qui conseille l'Inquisition. Il se vante, répète sa proposition : ses répliques dépendent des Voies du joueur.</td>
<td>40 min</td>
</tr>
<tr class="odd">
<td>3</td>
<td><p>1310</p>
<p>Marguerite Porete</p></td>
<td>Scène à choix puis cinématique</td>
<td>Assister au procès de la prisonnière silencieuse. Dialogue à choix chronométré (5 secondes, à tester) : la défendre (Confiance : Notoriété qui monte, départ rapide en fuite courte), se taire par peur (Emprise de la société sur elle : capuchon, départ discret ; c'est le choix par défaut quand le temps est écoulé) ou appuyer la dénonciation (Pouvoir). Le verdict ne change pas. Recueillir un exemplaire du Miroir. Le bûcher est en cinématique : le livre survit, pas la femme.</td>
<td>15 min</td>
</tr>
<tr class="even">
<td>4</td>
<td><p>18 mars 1314</p>
<p>Le bûcher de Molay</p></td>
<td>Cinématique et QTE de retenue</td>
<td>Maintenir une touche pour qu'Aëlya se retienne d'intervenir. Relâcher la révèle devant témoins (Notoriété au maximum) sans sauver Molay. Elle attendait la satisfaction, elle ressent la nausée.</td>
<td>10 min</td>
</tr>
<tr class="odd">
<td>5</td>
<td><p>Nuit du 18 mars 1314</p>
<p>La nuit de l'île</p></td>
<td>Gameplay pur (climax)</td>
<td>Retrouver Jacobus dans la foule avec l'Observation. Duel de dialogue : il se croit vainqueur, menace de la dénoncer et répète sa proposition. Le joueur recueille des preuves et des révélations, sans l'affronter : Jacobus ne peut pas mourir ici. Aucun témoin.</td>
<td>40 min</td>
</tr>
<tr class="even">
<td>6</td>
<td><p>Avril 1314</p>
<p>Le pape à Roquemaure</p></td>
<td>Gameplay pur (assassinat)</td>
<td>Clément V, déjà malade, fait étape à Roquemaure, sur le Rhône, chez le chevalier Guillaume de Ricavi. Aëlya l'empoisonne avec un vieux poison indétectable, que tous prendront pour la maladie. Le joueur choisit l'approche et ce qu'il en coûte aux témoins. Le pape meurt le 20 avril.</td>
<td>30 min</td>
</tr>
<tr class="odd">
<td>7</td>
<td><p>Novembre 1314</p>
<p>La chasse du roi</p></td>
<td>Infiltration, cinématique et QTE</td>
<td>En forêt de Pont-Sainte-Maxence (Halatte), Philippe IV, qui la tient pour une alliée, chasse le Cerf sacré qu'elle protège. Elle provoque la chute de cheval. Ramené par Poissy à Fontainebleau, il y meurt le 29 novembre. Les chroniques hésitent entre l'accident et le mal : tout le monde y voit la malédiction de Molay. Elle seule sait.</td>
<td>30 min</td>
</tr>
<tr class="even">
<td>8</td>
<td><p>1320–1326</p>
<p>Le seuil change</p></td>
<td>Hub (exploration et dialogues), puis combat de boss</td>
<td>Revenir dans des lieux de l'Acte I : les alliés ont vieilli, les choix sont rendus. La magie devient hérésie : le même palier de Notoriété mène au bûcher. Le joueur apprend ce qu'est devenu Jacobus. Puis duel d'immortels, à la Highlander : Jacobus en phases, le poison ne fait que l'affaiblir. Le duel a lieu après les morts de 1314, loin de l'île.</td>
<td>1 h 45</td>
</tr>
<tr class="odd">
<td>9</td>
<td><p>1337</p>
<p>Elle se lève</p></td>
<td>Cinématique à deux variantes</td>
<td>Des soldats passent dans la rue : la guerre de Cent Ans commence. Elle reconnaît le mouvement et se lève quand même. La variante dépend de la fin atteinte.</td>
<td>10 min</td>
</tr>
</tbody>
</table>

**La chute de Jacobus. Les morts de Clément V et de Philippe IV, en 1314, lui retirent ses appuis : il perd son identité et sa place dans l'Église. Il ne meurt pas pour autant, et le poison ne peut que l'affaiblir. Aëlya le retrouve entre 1320 et 1326 : le duel final, immortel contre immortel, est un combat de boss. Ce que le joueur a appris et recueilli sur l'île (preuves, révélations) décide de l'état dans lequel il arrive au duel. Issue du duel : décapitation de Jacobus ou capture d'Aëlya (voir « Deux fins »).**

**L'acte irréparable.** Les morts de Clément V et de Philippe IV sont historiquement fixées. Le joueur ne choisit pas si elles arrivent, mais ce qu'Aëlya peut venger, ce qu'elle peut sauver, et ce qu'elle accepte d'y perdre : elle ne pourra pas tout faire.

### Fin de jeu et rejouabilité

La fin ne se contente pas de conclure : elle donne envie de découvrir qui est réellement Aëlya et quel sera son prochain fardeau, la guerre de Cent Ans. Le joueur ne la joue pas : il l'imagine, et le volet suivant dira ce qu'elle en a fait. Le dernier plan est un bref flashback vers l'âge du bronze, jamais vers l'Atlantide : il annonce le jeu suivant sans le dévoiler.

| Fin             | Plan de 1337                                                                    | Flashback de l'âge du bronze           |
|-----------------|---------------------------------------------------------------------------------|----------------------------------------|
| L’Amarante      | Elle se lève, fatiguée mais entière.                                            | Un rivage net, des voiles à l'horizon. |
| La Reine de Fer | Elle se lève sans émotion ; le monde la regarde comme il regardait Philippe IV. | Net mais bref, sans chaleur.           |

**Le clin d'œil.** La vision de L'Amarante évoque Jeanne d'Arc sans la nommer ni la montrer de face. Elle laisse le joueur imaginer une rencontre qu'aucun volet ne promet.

**Pistes de mémoire vers l'âge du bronze.** Le joueur ne voit jamais l'Atlantide. Cinq fragments sensoriels pointent vers l'âge du bronze, que le jeu suivant fera jouer :

- **L'hospice.** Un miroir de bronze patiné : le premier visage qu'elle reconnaît, et ce n'est pas le sien d'aujourd'hui.

- **Le consolamentum.** Une phrase dans une langue plus ancienne que l'occitan, que personne ne traduit.

- **La forge de la commanderie.** L'odeur du cuivre et de l'étain fondus ; sa main connaît le geste de la coulée.

- **La chanson.** « Des larmes de pierre » : l'image renvoie à un rivage qu'elle n'a jamais vu dans cette vie.

- **1337.** Le dernier plan, dont la netteté dépend de la Mémoire retrouvée.

**Récompenses de fin. Une chronique illustrée récapitule les personnes sauvées et perdues, les savoirs transmis et les révélations obtenues de Jacobus. L'état d'Aëlya (Voies dominantes, souvenirs, alliés vivants) est conservé pour le jeu suivant.**

**Rejouabilité. Le jeu reste un achat unique, sans cosmétique payant ni DLC (aucun n’est prévu). Les raisons de rejouer déjà établies sont les deux fins, les Voies de l'âme (balance cachée), les trois groupes de Béziers et les alliés fermés par les conséquences de chaque acte. Trois pistes s'y ajoutent après une première fin ; chacune est retenue, coût à chiffrer.**

| Piste                        | Ce que le joueur gagne                                                                  | Coût de production et statut |
|------------------------------|-----------------------------------------------------------------------------------------|------------------------------|
| Nouvelle Partie+             | Les souvenirs déjà retrouvés reviennent comme réminiscences : le joueur sait, Aëlya non | Retenu, coût à chiffrer      |
| Choix de chapitre par acte   | Rejouer un acte avec d'autres Voies                                                     | Retenu, coût à chiffrer      |
| Difficulté « Immarcescible » | Aucun point de reprise au milieu des zones                                              | Retenu, coût à chiffrer      |

## Personnages

### Aëlya

**Origine.** Immortelle antédiluvienne, issue d'une civilisation qui a modifié son génome. Elle ne vieillit pas et peut mourir de tout sauf de vieillesse ; elle guérit plus vite et se montre plus solide qu'un humain, rien de plus. Pas de magie : une perception et une influence hors du commun, que le Moyen Âge prend pour de la sorcellerie. Avant Béziers, elle sait qui elle est : le choc de la perte provoque l'amnésie. Elle perd sa famille au début, puis, à travers les siècles, ceux qu'elle aime ; c'est une immortelle esseulée qui doit trouver du sens pour ne pas sombrer. Inspirations : Highlander, La Traversée des temps (É.-E. Schmitt), la mythologie d'un peuple antédiluvien.

**Apparence.** Fine et athlétique, cheveux longs sombres, yeux clairs, tatouages tribaux dissimulés sous les manches. Environ 36 ans d'âge apparent en 1209.

**Statut au départ.** Elle est reconnue comme dame de haut rang sans savoir pourquoi. Ce rôle lui ouvre des portes et l'expose.

**Désir, besoin, peur.** Elle veut retrouver qui elle était. Inconsciemment, elle veut faire payer l'Église et la couronne pour Montségur. Elle a besoin de répondre de ses actes et de ses silences. Elle a peur que se souvenir la détruise.

**Façade et vérité.** Froide, pragmatique, distante en public ; sensible à la souffrance, incapable de ne pas s'attacher, hantée par ce qu'elle n'a pas su protéger. Sa signature est l'inaction : subie à l'Acte I, choisie à l'Acte II, jusqu'à l'acte irréparable de 1314.

**Entre les actes.** Elle disparaît et revient sous une autre identité. Sa Notoriété redescend au palier 1, mais la légende de la dame qui ne vieillissait pas peut ressurgir.

**Capacités.** Voir 3.3 (Characters), 4.1.6 (Talents et progression), 4.1.8 (Héritage) et 4.1.10 (Approches et combat).

### Évolution d'Aëlya

| Acte | Ce qu'elle perd                                        | Ce qu'elle apprend                                  | Ce qui change en jeu                       |
|------|--------------------------------------------------------|-----------------------------------------------------|--------------------------------------------|
| 0    | Sa mémoire et ses capacités, sous les murs de Béziers  | Qu'une seule personne ne peut pas arrêter une foule | Combat et furtivité maîtrisés, puis perdus |
| I    | Sa naïveté sur la foi sincère, un monde qu'elle aimait | Que l'Histoire arrive quoi qu'elle fasse            | Aucun point de vie, ruse seule             |
| II   | Le deuil devient colère, son innocence morale          | La méthode froide, le réseau                        | Dague et poison, points de vie             |
| III  | Ses certitudes sur sa propre différence                | Que le mal utilisé contre le mal a un prix          | Épée et arc, Notoriété plus dangereuse     |

### Personnages fictifs

**Le Parfait qui la reconnaît.** 50–60 ans. Il assiste au consolamentum où Aëlya est présente et la regarde sans détourner les yeux. Il sait qu'elle n'est pas ce qu'elle prétend être.

**Le Templier du Languedoc.** Sa famille était cathare. Il porte deux deuils : Montségur et la vulnérabilité de son ordre. C'est lui qui lui montre le Baphomet.

**La noble occitane complice.** Veuve, petite noblesse, terres entre Carcassonne et Toulouse. Elle aide Aëlya à organiser les fuites des Cathares.

**Jacobus.** Le Néphilim, un immortel d'une autre lignée antédiluvienne, infiltré dans l'Église : moine cistercien en 1209, frère dominicain alchimiste ensuite, maître en théologie et conseiller de l'Inquisition à l'Acte III. Il nourrit la croisade puis l'Inquisition. Bavard, il se vante de son espèce « supérieure ». Il pressent qu'Aëlya est plus qu'humaine et veut se l'attacher pour qu'elle lui enseigne ce qu'il ignore de son propre passé.

**Les maîtres d'armes (à créer).** Personnages inventés, inspirés des traités d'escrime médiévaux (le manuscrit I.33, vers 1300). Leur destin est modifiable par le joueur. Exemple : un maître promis à la corde pour détournement de fonds, dans l'esprit du destin de Paulus Hector Mair au XVIe siècle.

**Vidal.** Petit chevalier biterrois veuf, vassal du vicomte Trencavel, cathare sans être Parfait. Compagnon d'Aëlya depuis des années. Il pousse son fils vers elle avant de tomber à la Madeleine.

**Amat.** Enfant du père, qui considère Aëlya comme sa mère. Il survit un instant à la Madeleine, puis disparaît sous les décombres.

**Dolça.** Enfant du père, qui considère Aëlya comme sa mère. Elle s'accroche à sa main pendant l'incendie.

#### Jacobus, l'immortel bavard

**Son nom.** « Jacobus » renvoie à Jacques, l'apôtre que l'Évangile appelle « fils du tonnerre » : il demande la première place auprès de Jésus et veut faire tomber le feu du ciel sur un village. En France, les Dominicains sont surnommés les Jacobins. Le nom est un masque parmi d'autres ; son vrai nom reste inconnu. Il n'a aucun lien avec Jacques de Molay, personnage historique distinct.

**Son statut monte avec les actes.** Moine sans nom (I), frère prêcheur (II), maître en théologie proche du pape et du roi (III). Son ambition est la puissance par l'Église : chaque acte le rapproche du sommet.

**Son mystère. Son espèce, ses capacités et ses faiblesses ne sont jamais expliquées. Le joueur les découvre au fil des dialogues, orientés par ses Voies, et par l'observation. Ce qui n'a pas été percé reste pour les volets suivants.**

Proposition à valider. Jacobus est un miroir d'Aëlya : il a vécu les mêmes pertes et en a tiré l'autre conclusion : sa Solitude n'a jamais été guérie et a tourné à l'ego (Vengeance, Pouvoir, Emprise).

**Ses faiblesses sont narratives.** Au début du jeu, il remarque à peine Aëlya. Au milieu, elle lui dit quelque chose ; les années passent et elle ne vieillit pas : cela le trouble et force des choix narratifs. À la fin, deux immortels s'affrontent en duel, à la Highlander, et le joueur le vit comme un combat de boss. Le poison l'affaiblit sans jamais le tuer. Au moins une de ses failles n'est jamais dite et seulement observable ; la bible la précisera.

### Personnages historiques

| Personnage                                | Documenté (à respecter)                                                                        | Ce que le jeu en fait                                                             | Relation avec Aëlya                              |
|-------------------------------------------|------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|--------------------------------------------------|
| Esclarmonde de Foix (v. 1151 – v. 1215)   | Veuve en 1200, consolamentum en 1204, humiliée au colloque de Pamiers en 1207.                 | Une alliée qu'Aëlya protège ; sa mort et son rôle à Montségur restent libres.     | Admiration sans réserve.                         |
| Simon IV de Montfort (v. 1160 – 1218)     | Chef de la croisade, vainqueur de Muret (1213), tué sous Toulouse par une pierre de catapulte. | Un croyant sincère qu'on ne peut pas haïr simplement.                             | Horreur mêlée d'une compréhension refusée.       |
| Raymond VI de Toulouse (1156 – 1222)      | Tolérant envers les Cathares, excommunié, fouetté à Saint-Gilles en 1209.                      | Un allié politique qui peut faire d'Aëlya son informatrice.                       | Compréhension pragmatique.                       |
| Guilhabert de Castres (v. 1165 – v. 1240) | Évêque cathare de Toulouse, réfugié à Montségur, mort avant la chute de 1244.                  | Il voit quelque chose et ne pose pas de question ; son savoir revient ou se perd. | Respect.                                         |
| Jacques de Molay (v. 1244 – 1314)         | Dernier grand maître du Temple, arrêté en 1307, brûlé le 18 mars 1314 sur l'île aux Juifs.     | Elle ne peut pas le sauver : le joueur choisit de se retenir ou de se révéler.    | Admiration et honte.                             |
| Philippe IV le Bel (1268 – 1314)          | Roi de France, arrestation des Templiers en 1307, mort le 29 novembre 1314.                    | Il la tient pour une alliée ; sa mort est son œuvre à elle.                       | Fascination inquiète : elle se reconnaît en lui. |
| Guillaume de Nogaret (v. 1260 – 1313)     | Garde du Sceau, organisateur d'Anagni (1303) et des arrestations de 1307.                      | Un converti radical : il brûle ce qu'il a été.                                    | Compréhension clinique.                          |
| Marguerite Porete (? – 1310)              | Béguine, auteure du Miroir des âmes simples et anéanties, brûlée le 1er juin 1310.             | Le livre survit, pas la femme.                                                    | Deuil tardif.                                    |

### Schéma de relations

Schéma des relations d'Aëlya au tome 2

### Évolution des comportements

Le comportement des personnages principaux envers Aëlya change avec les décennies et avec les choix du joueur. Les personnages réels gardent leur trajectoire documentée. Les Voies dominantes à la fin d'un acte décident qui reste : les Parfaits cathares, le bestiaire folklorique et les maîtres d'armes pour l'Amour, Jacobus pour la Solitude.

| Personnage               | Acte I                                                                                        | Acte II                                                                                                                                                              | Acte III                                                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Jacobus                  | Moine cistercien sans nom dans l'escorte du légat. Il remarque à peine Aëlya.                 | Frère dominicain curieux, généreux en savoir, vantard. Il veut l'attacher à lui. Elle ne vieillit pas : il s'interroge et le joueur doit choisir ce qu'elle lui dit. | Conseiller de l'Inquisition, sûr de lui, puis menaçant. Tombe quand ses appuis meurent, puis affronte Aëlya en duel d'immortels. |
| Philippe IV              | —                                                                                             | Roi opaque et distant (1285). Il observe Aëlya sans la lire.                                                                                                         | La tient pour une alliée, presque une égale. Froid jusqu'à sa mort en 1314.                                                      |
| Guillaume de Nogaret     | —                                                                                             | Juriste montant, zélé, Anagni (1303). Il brûle ce qu'il a été.                                                                                                       | Rédige les arrestations (1307), conduit les interrogatoires. Meurt en 1313.                                                      |
| Le Templier du Languedoc | —                                                                                             | Méfiant, puis allié : le Baphomet, la confiance.                                                                                                                     | Arrêté ou sauvé selon la nuit de 1307. Il sait ce qu'elle n'a pas dit.                                                           |
| La noble occitane        | Complice active des fuites, la seule à qui Aëlya laisse entendre qu'elle n'est pas ordinaire. | Vieillie, ou morte selon les choix de l'Acte I.                                                                                                                      | Une descendante qui reconnaît la dame qui ne vieillit pas.                                                                       |
| Guilhabert de Castres    | Contact spirituel. Il voit quelque chose et ne pose pas de question.                          | Mort vers 1240. Ce qu'il savait d'elle est conservé ou perdu.                                                                                                        | Son savoir revient, ou un silence.                                                                                               |

## Univers et lore

### L'univers

Repères historiques de 1209 à 1337

**Géographie.** Le Languedoc est une civilisation avant d'être une région : de Toulouse à Montségur, de Béziers aux grottes des Pyrénées, puis vers le Nord et Paris au temps des Templiers.

**Société.** Dans les villes occitanes, juifs, musulmans et chrétiens coexistent, les femmes héritent, dirigent et prêchent, et chacun connaît son voisin : cacher quelqu'un y est un acte collectif.

**Politique.** Raymond VI de Toulouse joue de ses suzerains jusqu'au traité de Paris (1229), qui scelle la fin de l'indépendance occitane ; au Nord, Philippe IV, premier roi moderne, gouverne par ses légistes et par Nogaret.

**Religion.** L'Église romaine, le catharisme (dualisme, Parfaits, consolamentum, prédication en occitan) et l'Inquisition dominicaine (1233) se disputent les âmes, jusqu'à la bascule de 1320–1326 sur la sorcellerie.

**Économie.** Toulouse, carrefour du commerce aussi puissant que Venise et Marseille au XIIe siècle, côtoie l'ordre du Temple, dont la puissance financière attise la convoitise de la Couronne.

**Technologie et savoirs.** Le savoir de l'époque tient dans les plantes qui soignent, l'alchimie, les traités d'escrime et la géométrie des bâtisseurs gothiques ; les armes sont l'arc, la dague et l'épée.

**Faune et flore.** Armoise, valériane, mélisse, mandragore et jusquiame bordent les chemins, tandis que les créatures du folklore (Drac, Hadas, hommes sauvages, Cerf sacré, Chauchevieille) hantent les eaux, les grottes et les forêts.

# Son

Dans Amarante, on entend le danger avant de le voir, et on entend ce qu'on a oublié avant de s'en souvenir. Le son sert la crédibilité du Languedoc des XIIIe et XIVe siècles (1209–1337), la lisibilité des actions du joueur et l'arrivée progressive du surnaturel. Les matières sont réelles (bois, pierre, terre, végétation, eau, métal, feu, tissu) ; le surnaturel les déforme sans les trahir.

**Silence.** Le vide fait partie du rythme : après un siège, une ville sans ennemi vivant et presque sans bruit.

**Perception.** Dans le mode Observation, les sons ressortent en vert : le joueur entend à travers les murs avec la clairaudience.

**Mémoire.** Un chant, une langue, un rythme déclenchent un souvenir : l'oreille est le sens le plus résistant à l'oubli.

**Langue.** L'occitan est la langue d'Aëlya à cette époque ; le latin habite l'Église ; le surnaturel parle en syllabes que personne ne traduit.

**Menace.** Le danger s'entend avant de se voir : l'alerte sonore progresse avec la jauge de suspicion.

## Musique

La musique transpose au XIIIe siècle la méthode de Clair Obscur: Expedition 33 (Lorien Testard, 2025) : des thèmes récurrents attachés aux personnages et aux événements, et la voix au centre. Elle n'en copie pas l'esthétique Belle Époque et reste sobre, jamais héroïque. Palette : voix féminine expressive, chœurs, vièle à archet, vielle à roue, flûtes de bois, psaltérion, harpe et petites percussions. Cordes graves, bourdons, dissonances et textures discrètement contemporaines apportent le dark fantasy. La musique reste rare : le silence et les sons du monde donnent leur force à ses apparitions. Le projet cherche un compositeur passionné. Le ton émotionnel visé est proche de Clair Obscur, mais plus sombre et plus historique.

Un leitmotiv, c'est-à-dire un court thème musical associé à un personnage ou à une idée, suit Aëlya et se transforme selon la situation :

| Situation    | Transformation du thème                 |
|--------------|-----------------------------------------|
| Scène intime | Fragile, voix seule.                    |
| Exploration  | Incomplet : la phrase ne se résout pas. |
| Lieu sacré   | Religieux, modal.                       |
| Surnaturel   | Dissonant.                              |
| Affrontement | Plus rythmé.                            |

**Propositions à valider.** Le thème d'exploration se complète à mesure qu'Aëlya retrouve sa mémoire, pour que le joueur entende ce qu'il retrouve. Jacobus reçoit son propre thème : une psalmodie grave, déformée.

## Sound design

Chaque son important existe en plusieurs variations pour éviter la répétition perceptible. Le son rend les déplacements lisibles, matérialise les actions et renforce l'atmosphère sans surcharger l'espace sonore. Le surnaturel réutilise des matières réelles (souffle, bois, pierre, voix, animaux, métal), transformées pour inquiéter sans rompre la cohérence du monde.

**Déplacement.** Pas sur terre sèche, boue, herbe, feuilles, bois, pierre et eau peu profonde ; réception de chute, glissade, frottement des vêtements, équipement porté, respiration selon l'effort. Accroupie, Aëlya s'entend moins loin des gardes (à valider au prototype).

**Esquive et course rapide.** Impulsion, déplacement d'air, frottement des vêtements, pas ou réception ; variations pour une esquive réussie et pour une collision ou une interruption.

**Furtivité.** Soupçon et alerte des gardes : la montée sonore précède la jauge visible.

**Observation et Héritage.** Chaque catégorie d'indice a son timbre. Le Chœur est une voix collective qui s'étend ; un sens perçu est un son filtré.

**Créatures.** Chaque créature a sa matière : l'eau du Drac, la grotte des Hadas, la forêt du Cerf sacré.

**Environnements.** Vent dans les arbres et les bâtiments ; pluie légère et forte ; feu, torches et foyers ; rivière, flaques et puits ; portes, volets, planchers et charrettes ; chevaux, chiens, oiseaux, insectes et animaux d'élevage ; forge, outils et activités artisanales ; marché et conversations éloignées ; cloches et intérieur d'église ; forêt de jour et de nuit ; ruines, souterrains et espaces de pierre ; une ambiance propre à chaque zone.

**Interface et menus.** Navigation, validation et annulation, ouverture et fermeture des menus, changement d'onglet, sélection indisponible, acquisition ou utilisation d'un objet, mise à jour d'un objectif, sauvegarde et chargement, mort, échec et reprise, alerte de santé ou de menace. Des sons courts et discrets, inspirés du parchemin, du bois, du métal, du verre et des objets religieux.

## Armes et combats

**Épée.** Dégainement et rengainement ; frappe légère en trois variations ; frappe lourde ; coup critique ; enchaînement de trois coups ; parade. Cette liste sera ajustée quand le moveset (l'ensemble des attaques et mouvements du personnage) sera arrêté.

**Coup de maître et exécution.** Le coup de maître (nom à définir) et l'exécution sous les points vitaux ont chacun une signature, conçue avec la capture de mouvement. La lutte au corps à corps se lit au souffle et au frottement des tissus.

**Dague, arc et poison.** Une signature par arme : dague tirée du fourreau, tension de corde, flèche qui part ou qui manque, fiole et liquide pour le poison.

**Armure complète.** L'épée rebondit avec un son net et métallique : le joueur comprend, avant tout texte, qu'il faut esquiver, lutter et achever à la dague.

**Impacts.** Chair ; bouclier de bois ; objet de bois ; bouclier métallique ; objet métallique ; pierre ; arme contre arme ; arme lâchée ou tombant au sol.

Les attaques importantes s'annoncent par une anticipation sonore avant leur impact. Les coups critiques combinent le mouvement de l'arme, l'impact et une accentuation grave très courte : ils disent la puissance sans rompre la crédibilité du monde.

## Voix

Les dialogues ne sont pas doublés intégralement, pour tenir le périmètre du prototype tout en gardant une présence humaine. Les personnages se caractérisent par des vocalisations courtes et expressives : salutations, hésitations, douleur, effort, peur, colère et réactions contextuelles. Quelques passages narratifs majeurs peuvent recevoir une voix off en français. Les chants et murmures emploient l'occitan, le latin ou des syllabes antédiluviennes volontairement difficiles à comprendre. Les sous-titres (chapitre 7, Accessibilité) portent tout le dialogue.

# Direction artistique

## Ton et mots-clés

**Dark fantasy historique sincère.** Le Moyen Âge du jeu est sale, malade, violent et sincèrement croyant. La noirceur vient de l'époque avant de venir des créatures folkloriques.

|           |                                              |
|-----------|----------------------------------------------|
| Mots-clés | Sale, croyant, cendre, pierre, clair-obscur. |

### Environnements

Ambiance : le siège de Suchdol, Filip Štorch, Kingdom Come: Deliverance II (Warhorse Studios)

Intention de gameplay : infiltration au crépuscule, caméra à l'épaule, une seule source de lumière. Réf. : A Plague Tale: Requiem (Asobo Studio, 2022)

## Personnages et créatures

Les créatures restent anatomiquement crédibles, jamais colorées ni décoratives. Références d'ambiance pour le Drac et les Hadas :

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p></p>
<p>Le Drac. Alexis Marchois</p></td>
<td><p></p>
<p>Les Hadas. Beatrice Pelagatti (Varhode)</p></td>
</tr>
</tbody>
</table>

## Palette

|     |              |          |                                  |
|-----|--------------|----------|----------------------------------|
|     | Pierre grise | \#6E6A64 | Pierre, murs, surfaces neutres   |
|     | Plomb        | \#4A5059 | Ciel, métal, ombres froides      |
|     | Cendre       | \#22201E | Fonds, suie, nuit                |
|     | Os           | \#E8E1D5 | Texte, lumière chaude, linge     |
|     | Ocre brûlé   | \#B07A3F | Torche, feu, accents             |
|     | Rouge rare   | \#8E1B16 | Sang, signal. Rare et signifiant |

## Lumière et interdits

**Lumière.** Clair-obscur travaillé : torche, lune, lueur d'un feu. Il révèle juste assez l'échelle et la menace d'une créature pour que le joueur comprenne ce qu'il affronte. Jouable avec Lumen sous UE5.

**Interdits.** Aucun effet lumineux flottant, aucune rune brillante, aucune particule dorée : la magie ne scintille jamais.

## UI et UX

Le schéma de transitions entre écrans et le photomontage de l’interface sont produits dans le Level Design Document ; le parcours utilisateur, écran par écran, est détaillé dans Figma.

Le LDD v2.2 présente le jeu complet sous forme de hiérarchie synthétique organisée par acte et réserve la fiche technique détaillée à Béziers, le 22 juillet 1209. Le parcours entre les écrans reste destiné à Figma. Chaque acte se joue sur une carte compacte et dense (une ville et ses abords), sur le modèle de Baldur’s Gate 3 mis à l’échelle d’un RPG de 15 à 20 heures : la densité de contenu prime sur la surface de la carte.

Carte de chaque acte : Béziers et ses abords pour l’Acte I, la commanderie templière et ses abords pour l’Acte II, Paris et ses abords pour l’Acte III. Les lieux éloignés (Carcassonne, Muret, Toulouse, Montségur, routes du Nord) sont des scènes ou des transitions, pas des cartes à explorer.

Chiffrage avant blockout : de simples fourchettes suffisent (temps de traversée de la carte, densité d’ennemis par zone).

**Principe.** Une interface minimale, diégétique quand c'est possible. La Notoriété se lit dans le monde (regards, rumeurs entendues, affiches de l'Inquisition), pas dans une barre. Les Voies de l'âme ne sont jamais affichées : ni chiffre ni jauge, seulement la réaction des personnages.

**HUD.** Jauge de suspicion lisible en furtivité. Aucune barre de vie à l'Acte I. HUD de la mémoire envisagé en cortex dont les points forment une constellation, ou en brin d'ADN (lié au gène manipulé des antédiluviens).

**Roue d'Héritage.** Menu radial qui ralentit le temps sans l'arrêter.

**Journal de mémoire.** Un carnet : souvenirs classés par sens et par époque.

**Carte.** Style manuscrit, sans icônes d'objectifs envahissantes.

**Menu principal.** Un carnet ouvert sur une table, à la lueur d'une chandelle. Nouvelle partie, Continuer, Chapitres (après la première fin), Options.

**Options.** Commandes, image, son, sous-titres et accessibilité. Accessibles à tout moment depuis la pause.

## Accessibilité

L'accessibilité est prévue dès le prototype, car plusieurs systèmes reposent sur la couleur et le son :

- **Observation sans la couleur seule.** Chaque catégorie a aussi une forme : spirale pour la mémoire, ondes pour le son, griffe pour les créatures, œil pour le présent. Mode daltonien avec palettes alternatives.

- **Sous-titres.** Taille réglable, fond opaque, nom du locuteur, et sous-titres des sons importants (pas, alerte, chant) puisque le son est un indice.

- **Commandes.** Remappage complet, maintien remplaçable par une bascule (Observation, accroupi, QTE de retenue), sensibilités et zones mortes réglables.

- **Rythme.** Option de durée allongée pour les QTE et les jauges de détection ; ralentissement de la roue d'Héritage réglable.

- **Confort.** Réduction du flou de mouvement et des secousses de caméra, avertissement de contenu au premier lancement.

# Annexes

## Game Concept

Voir : 00_Dylan_Boiteux_Amarante_Annexe_01_Game_Concept

## Histoire

Voir :

- 00_Dylan_Boiteux_Amarante_Annexe_02_Fiche_Personnage_Aelya

- 00_Dylan_Boiteux_Amarante_Annexe_03\_ Narrative_Voice_Focus

- 00_Dylan_Boiteux_Amarante_Annexe_04_Bible_Des_Personnages

- 00_Dylan_Boiteux_Amarante_Annexe_05_Bestiaire_Medieval_Folklorique

- 00_Dylan_Boiteux_Annexe_06_Environnement_Amarante

## LDD

Voir :

- 03_Dylan_Boiteux_Level_Design_Document_Amarante

- Parcours utilisateur : Figma (lien à insérer).

## Technologie et prototype

**Unreal Engine 5.** Blueprint par défaut, C++ seulement si une raison technique apparaît (Notoriété, mémoire et déclencheurs, IA de détection).

**Périmètre du prototype (au moins six mécaniques, dans un espace délimité ; le minimum de certification est de trois) :**

| Mécanique                                 | Ce que le prototype teste                                                           |
|-------------------------------------------|-------------------------------------------------------------------------------------|
| Observation                               | Un indice repéré dans la rue puis examiné ; l'état « indice trouvé » est mémorisé.  |
| Dialogue à choix                          | Un PNJ, deux réponses ; le dialogue s'ouvre et se ferme sans blocage.               |
| Conséquence locale                        | Le choix modifie un détail visible (par exemple le chemin ouvert pendant la fuite). |
| Fuite                                     | Courir et esquiver dans une ville livrée au massacre.                               |
| Événement à commande (QTE) à la Madeleine | Maintenir pour tenir la main d'un enfant ; déplacement bridé ; le joueur subit.     |
| Combat de base                            | Une seule attaque, un seul ennemi (un ribaud), trois touches pour le vaincre.       |

Héritage, mémoire et furtivité restent hors périmètre sauf si le temps le permet. Risque de charge : le cahier du 30/10 prévoit environ 70 h pour trois mécaniques ; la charge est à recalculer pour une équipe de 10 à 12 personnes (à confirmer par Dylan).

**Pourquoi ces choix.** Unreal Engine 5 offre le rendu réaliste et l'éclairage dynamique (Lumen) qu'exige le clair-obscur, sans précalculer la lumière à chaque changement de décor. Blueprint, le système de programmation visuelle du moteur, permet d'itérer vite sur les systèmes sans maîtriser le C++. Le C++ n'intervient que si un système devient trop lourd ou trop complexe à maintenir en Blueprint.

## Voies, Mémoire et Notoriété

Chaque choix majeur joue sur trois repères, deux cachés et un visible. Le système des Voies de l'âme est détaillé dans sa fiche, au chapitre Gameplay. Ensemble, ils déterminent les dialogues disponibles, la fidélité des alliés, les talents accessibles et la fin obtenue. Le jeu prévoit deux fins. Il n'utilise ni alignement à la Donjons & Dragons ni vertus affichées. Référence : Ultima IV, pour les penchants mesurés.

| Repère                            | Visibilité | Ce qu’il mesure                                                                                                                                                                                                                        |
|-----------------------------------|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Voies de l'âme (Solitude / Amour) | Caché      | Ce qu'elle incarne. Aucun chiffre à l'écran. La Solitude non guérie ferme des dialogues, éloigne des alliés et pousse vers la fin « La Reine de Fer » ; les Voies dominantes ont des conséquences définitives à la fin de chaque acte. |
| Mémoire                           | Caché      | Ce qu’elle a retrouvé d’elle-même                                                                                                                                                                                                      |
| Notoriété                         | Visible    | L’attention que le monde lui porte. Elle ne part jamais de zéro. Elle se lit dans les regards, les rumeurs entendues et les affiches de l’Inquisition                                                                                  |

## Fonctions de soutien

| Fonction             | Rôle                                               | Règle principale                                                                                                                                                                           |
|----------------------|----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Journal de mémoire   | Retrouver les fragments acquis                     | Classement par sens et par époque                                                                                                                                                          |
| Carte                | Relire les zones et annotations                    | Pas d'icônes d'objectifs envahissantes                                                                                                                                                     |
| Checkpoints          | Limiter la répétition après une mort               | Deux à trois minutes perdues au maximum                                                                                                                                                    |
| Roue d'Héritage      | Choisir une capacité d'influence                   | Ralentit le temps sans l'arrêter                                                                                                                                                           |
| Sauvegarde           | Conserver la progression                           | Sauvegarde automatique à chaque checkpoint et entrée de zone, trois emplacements manuels hors combat et hors poursuite. Pas de sauvegarde pendant une scène de choix : la décision compte. |
| Dialogues de Jacobus | Orienter les échanges avec Jacobus selon les Voies | Comme pour tout PNJ, les répliques proposées dépendent des Voies choisies par le joueur. Les échanges pèsent sur l'histoire, les révélations et les fins.                                  |

## Références

Références classées par type, avec titre original, auteur ou équipe, date de sortie et critère de choix.

| Type             | Titre original                                               | Auteur / équipe                          | Date                      | Pourquoi cette référence                                                                                                                                                                                                                                                                                                               |
|------------------|--------------------------------------------------------------|------------------------------------------|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Jeu vidéo        | A Plague Tale: Requiem                                       | Asobo Studio                             | 2022                      | Infiltration et vulnérabilité : une héroïne qui se cache et fuit avant de combattre. Caméra à l'épaule, lumière unique. Référence de périmètre : narratif et délimité, sans monde ouvert. Côté musique : bande originale d'Olivier Derivière, pour la tension organique, la voix et le rapport entre musique, environnement et menace. |
| Jeu vidéo        | Kingdom Come: Deliverance II                                 | Warhorse Studios                         | 2025                      | Le médiéval réaliste et sale, sans fantasy gratuite. Références visuelles du siège et de la matière. Échelle AAA à ne pas imiter : seule la matière est reprise.                                                                                                                                                                       |
| Jeu vidéo        | The Blood of Dawnwalker                                      | Rebel Wolves                             | 2026                      | Dark fantasy historique solo sous UE5 au XIVe siècle, avec choix moraux. Comparable direct.                                                                                                                                                                                                                                            |
| Jeu vidéo        | The Witcher 3: Wild Hunt                                     | CD Projekt RED                           | 2015                      | Le mode de perception qui met en surbrillance les indices.                                                                                                                                                                                                                                                                             |
| Jeu vidéo        | Cyberpunk 2077                                               | CD Projekt RED                           | 2020                      | Même principe de perception, autre habillage visuel.                                                                                                                                                                                                                                                                                   |
| Musique          | Clair Obscur: Expedition 33 (bande originale)                | Lorien Testard, Sandfall Interactive     | 2025                      | Leitmotifs attachés aux personnages, voix au centre, variations émotionnelles.                                                                                                                                                                                                                                                         |
| Musique          | Codex de Montpellier                                         | Compositeurs anonymes                    | fin XIIIe s. (à vérifier) | Motets, voix et polyphonies médiévales.                                                                                                                                                                                                                                                                                                |
| Musique          | Chansonnier du Roi                                           | Trouvères anonymes                       | XIIIe s. (à vérifier)     | Mélodies profanes et instruments d'époque.                                                                                                                                                                                                                                                                                             |
| Essai historique | La Vie quotidienne des Cathares du Languedoc au XIIIe siècle | René Nelli                               | 1969                      | Source principale sur le catharisme vécu de l'intérieur.                                                                                                                                                                                                                                                                               |
| Essai historique | L'Épopée des Cathares                                        | Michel Roquebert                         | 1970–1998                 | Récit exhaustif de la croisade albigeoise.                                                                                                                                                                                                                                                                                             |
| Biographie       | Jacques de Molay                                             | Alain Demurger                           | 2002                      | Biographie de référence : Molay comme stratège, pas comme symbole.                                                                                                                                                                                                                                                                     |
| Roman historique | Les Rois maudits                                             | Maurice Druon                            | 1955–1977                 | Philippe le Bel, Nogaret et la malédiction. Ton de la saga.                                                                                                                                                                                                                                                                            |
| Série TV         | Les Rois maudits                                             | Claude Barma (1972) ; Josée Dayan (2005) | 1972 ; 2005               | Incarnation de Philippe le Bel et de la cour.                                                                                                                                                                                                                                                                                          |
| Manuscrit        | Walpurgis (manuscrit I.33)                                   | Anonyme (clerc)                          | vers 1300                 | Plus ancien traité d'escrime européen connu, qui inspire les traités des maîtres d'armes.                                                                                                                                                                                                                                              |
| Texte médiéval   | Miroir des âmes simples et anéanties                         | Marguerite Porete                        | vers 1290                 | Texte d'une figure de résistance spirituelle brûlée en 1310.                                                                                                                                                                                                                                                                           |
| Illustration     | Le siège de Suchdol                                          | Filip Štorch, Warhorse Studios           | 2025                      | Ambiance des environnements : boue, fumée, foule. Fixe le niveau de réalisme visé par la direction artistique.                                                                                                                                                                                                                         |
| Illustration     | Le Drac                                                      | Alexis Marchois                          | À vérifier                | Créature anatomiquement crédible, jamais décorative : référence pour les espèces anciennes.                                                                                                                                                                                                                                            |
| Illustration     | Les Hadas                                                    | Beatrice Pelagatti (Varhode)             | À vérifier                | Ambiguïté entre femme cachée et espèce ancienne, sans effet lumineux.                                                                                                                                                                                                                                                                  |
| Jeu vidéo        | Ultima IV: Quest of the Avatar                               | Origin Systems (Richard Garriott)        | 1985                      | Choix moraux mesurés par des penchants, sans alignement à la D&D.                                                                                                                                                                                                                                                                      |
| Jeu vidéo        | Baldur's Gate 3                                              | Larian Studios                           | 2023                      | Dialogues à choix conditionnels et structure de cartes denses ; principes adaptés à un RPG de 15–20 h, sans l'ampleur ni les jets de dés.                                                                                                                                                                                              |
| Jeu vidéo        | Assassin's Creed II (Ezio)                                   | Ubisoft Montréal                         | 2009                      | Dague et poison : référence de l'Acte II.                                                                                                                                                                                                                                                                                              |
| Film             | Highlander                                                   | Russell Mulcahy                          | 1986                      | Immortels qui s'affrontent : duel final contre Jacobus.                                                                                                                                                                                                                                                                                |
| Roman            | La Traversée des temps                                       | Éric-Emmanuel Schmitt                    | À vérifier                | Vie d'une immortelle à travers les siècles.                                                                                                                                                                                                                                                                                            |
| Pratique         | AMHE (arts martiaux historiques européens)                   | Pratique de l'auteur ; manuscrit I.33    | Vers 1300 pour le I.33    | Source des finishers contextuels et du réalisme du combat en armure.                                                                                                                                                                                                                                                                   |

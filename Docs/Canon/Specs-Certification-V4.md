Ouvre la prochaine fiche, regarde le passage indiqué, fais la manipulation dans Unreal et joue le test. Commence à **A-001**. Le document peut se suivre dans l’ordre, avec Claude Code en appui sur les tâches que tu veux lui déléguer.

## Périmètre du prototype

Une tranche de cinq à six minutes à Béziers le 22 juillet 1209. Le parcours traverse la rue de la famille, l’attaque et la fuite, puis la Madeleine, la chute et le réveil à l’hospice de Valcaire.

Je vise une build Windows rejouable avec trois mécaniques démontrées. Observation d’un indice, fuite avec furtivité simple sur deux voies, et souvenir qui rend la perte des capacités compréhensible. Le dialogue d’Amat, le QTE, l’esquive et le combat rejoignent la cible du GDD après validation de ce noyau.

Je garde L_Prototype_Certification dans le projet actuel. Je travaille d’abord avec les mannequins et les volumes Unreal. Un pack d’environnement déjà disponible peut être testé après un premier parcours jouable. La comparaison avec un projet Third Person vierge se fait au lot A si le packaging révèle un blocage persistant.

## Organisation des séances

Je construis et je valide les tâches que je veux apprendre. Pour une tâche technique déléguée, je peux ouvrir Docs/Specs/Prototype-Production.md et copier le préambule et le prompt portant le même identifiant. Je garde la décision de design et le verdict en jeu. Les tâches que le formateur demande d’effectuer personnellement restent manuelles.

Si je bloque 45 minutes, je note l’étape, le message exact et le résultat attendu. À la fin de la séance, je garde une capture ou une note de test, j’enregistre le projet et je note la prochaine fiche dans le relais. Le Planning Amarante Suivi actif porte les dates et la capacité. La V3 indique le **28 février 2027** pour le prototype, à rapprocher du suivi actif.

## Accès aux lots

[<u>A Projet</u>](#a-sécuriser-le-projet) · [<u>B Parcours</u>](#b-construire-le-parcours-en-volumes-simples) · [<u>C Joueur</u>](#c-prendre-en-main-le-personnage) · [<u>D Observation</u>](#d-rendre-lobservation-jouable) · [<u>E Garde</u>](#e-fuir-et-se-cacher) · [<u>F Réveil</u>](#f-madeleine-chute-et-réveil)

[<u>H Accessibilité</u>](#h-commandes-et-accessibilité) · [<u>I Playtest</u>](#i-premier-playtest-et-build-complète) · [<u>G Options</u>](#g-dialogue-et-scène-de-la-madeleine) · [<u>H Ambiance</u>](#h-ambiance-du-niveau) · [<u>I Rendu</u>](#i-build-finale-et-dossier-de-certification) · [<u>Plugins</u>](#choix-des-plugins)

# A Sécuriser le projet

## A-001 Carte de certification et point de retour

**À regarder** [<u>Your First Hour in Unreal Engine 5.7 — Unreal Engine</u>](https://www.youtube.com/watch?v=b37Z9l-_g7c) pour te repérer dans le Navigateur de contenu, ouvrir un niveau et retrouver l’Outliner. Pour vérifier le suivi des .umap et .uasset, utilise en complément le [<u>guide Git LFS</u>](https://docs.github.com/en/repositories/working-with-files/managing-large-files/configuring-git-large-file-storage). Applique ces gestes à la carte existante et aux chemins identifiés par le ticket.

**À faire dans Unreal** Ouvre L_Prototype_Certification depuis le Navigateur de contenu (*Content Browser*). Repère le PlayerStart dans l’Outliner, enregistre tout, ferme et rouvre la carte. Prends une capture du nom de la carte et de l’Outliner. Fais le commit ciblé après avoir vérifié sa liste de fichiers.

**À câbler ou à déléguer** Dans Git, contrôle la carte et ses dossiers External Actors et External Objects avec les attributs LFS. Vérifie les fichiers sélectionnés avant de faire le commit depuis ton outil Git.

**Terminé quand** la carte se rouvre avec ses acteurs et possède un point de retour dont les chemins et les attributs LFS sont vérifiés. Consigne la marche à suivre pour retrouver le commit. Vérifie la récupération dans une copie de test si elle doit être démontrée à la certification.

## A-002 Démarrage et contrôleur Third Person

**À regarder** [<u>Le rôle des classes principales — Leeranger, FR</u>](https://www.youtube.com/watch?v=-zfMeJh9SbY) pour distinguer GameMode, Controller et Character. Ouvre ensuite Cartes et modes et Paramètres du monde pour comparer les classes réellement utilisées par ta carte. [<u>Guide Epic du Player Start</u>](https://dev.epicgames.com/documentation/en-us/unreal-engine/player-start-actor-in-unreal-engine) pour vérifier le point de départ.

**À faire dans Unreal** Dans Paramètres du projet (*Project Settings*) → Cartes et modes (*Maps & Modes*), fixe la carte de l’éditeur et la carte par défaut du jeu sur la certification après A-001. Dans Paramètres du monde (*World Settings*), regarde si un GameMode local supplante la valeur du projet. Lance Jouer trois fois et regarde où apparaît le mannequin.

**À câbler ou à déléguer** Dans chaque lancement, contrôle le point d’apparition et les entrées caméra et déplacement. Note le GameMode retenu.

**Terminé quand** les trois essais lancent le mannequin contrôlable au bon endroit, dont un après réouverture.

## A-003 Première build Windows et décision sur le projet

**À regarder** [<u>Packaging Your Project — vidéo Unreal Engine</u>](https://www.youtube.com/watch?v=-OyVWhP2ekk) et [<u>guide Epic UE 5.8</u>](https://dev.epicgames.com/documentation/en-us/unreal-engine/packaging-your-project). Prends les étapes Game Default Map, Windows, configuration Development et lancement de l’exécutable. En cas d’échec, utilise le journal de packaging avant une nouvelle tentative.

**À faire dans Unreal** Ouvre le menu Plateformes (*Platforms*), sélectionne Windows puis le packaging en configuration Development. Choisis un dossier de sortie distinct du projet. Lance l’exécutable, bouge, quitte et relance. Garde l’erreur exacte si la build échoue.

**À câbler ou à déléguer** Si le journal nomme une dépendance, vérifie son usage dans la carte et teste sur une copie. Si le blocage persiste, package un projet Third Person vierge dans la même version et compare les deux journaux.

**Terminé quand** l’exécutable s’ouvre sur la bonne carte et se relance. Si le blocage a été isolé, applique le test de décision de l’introduction avant de continuer.

# B Construire le parcours en volumes simples

## B-001 Relier les trois couches

**À regarder** [<u>Creating a UE5 Environment from Scratch: The Blockout — UNF Games</u>](https://www.youtube.com/watch?v=6X7wFPo7FmU). Regarde le passage où les grandes formes sont posées. Reproduis le geste avec les sols et murs de tes trois zones. Le [<u>guide Epic UE 5.8</u>](https://dev.epicgames.com/documentation/unreal-engine/designer-01-project-setup-and-level-blockout-in-unreal-engine?lang=en-US) complète sur l’échelle et la grille.

**À faire dans Unreal** Sur la carte de certification, pose sols et murs avec les formes de base et active l’alignement sur la grille. Fais trois groupes dans l’Outliner. Zone 1 rue et cour de la famille. Zone 2 carrefour, grand-rue et cours. Zone 3 Madeleine, rues en feu, pilier, point de vue de Jacobus, réveil. Parcours d’abord la version la plus courte en jeu.

**À câbler ou à déléguer** Ajoute un PlayerStart si la carte n’en a pas. Utilise les points de vue joueur pour régler l’échelle et la largeur des passages.

**Terminé quand** tu peux aller du départ au réveil provisoire avec le mannequin, sans sortir de la carte ni traverser un mur.

## B-002 Deux voies et repères de gameplay

**À regarder** Reprends [<u>la vidéo Blockout d’UNF Games</u>](https://www.youtube.com/watch?v=6X7wFPo7FmU) pour régler les ouvertures et volumes. Dans le [<u>guide Epic UE 5.8</u>](https://dev.epicgames.com/documentation/unreal-engine/designer-01-project-setup-and-level-blockout-in-unreal-engine?lang=en-US), regarde les exemples de portes et d’approches distinctes. Adapte-les à la grand-rue et aux cours du LDD, puis mesure les deux parcours à hauteur du mannequin.

**À faire dans Unreal** Au carrefour, construis une grand-rue directe avec une protection latérale, et des cours plus sinueuses avec des couvertures. Fais rejoindre les deux au parvis. Pose des TargetPoint nommés ANCHOR_CERT\_\* au départ, à l’entrée de chaque branche, au parvis, au pilier, au point de vue du moine et au réveil. Fais trois passages par branche et mesure le temps brut.

**À câbler ou à déléguer** Place les Target Points via Placer des acteurs (Place Actors). Garde une entrée distincte par voie et une sortie commune. Pose un repère de lumière ou de forme avant la jonction.

**Terminé quand** les deux branches convergent au même parvis, sont lisibles par leur forme et restent jouables au pas et en course.

# C Prendre en main le personnage

## C-001 Caméra déplacement course et accroupissement

**À regarder** [<u>Gorka Games, épisode 2 — Locomotion et accroupissement</u>](https://www.youtube.com/watch?v=WcDj4uZygyE), tourné sous UE 5.1. Prends le passage sur l’accroupissement. Dans Amarante, garde le Character Third Person et vérifie Character Movement et Spring Arm avec la [<u>référence Third Person d’Epic</u>](https://dev.epicgames.com/documentation/en-us/unreal-engine/third-person-template-in-unreal-engine). Les changements d’animations et l’inclinaison procédurale peuvent attendre.

**À faire dans Unreal** Ouvre le Blueprint Third Person et localise Character Movement et le bras de caméra (*Spring Arm*). Repère le contexte de commandes (*Input Mapping Context*). Fais un aller-retour devant deux angles de mur et sous une ouverture basse. Règle une valeur de caméra ou de vitesse à la fois et garde celle que tu préfères.

**À câbler ou à déléguer** Lie la course à un changement de vitesse et l’accroupissement à Crouch et UnCrouch. Contrôle le déplacement du mannequin sous une ouverture basse avant de régler les animations.

**Terminé quand** la caméra et la locomotion restent fiables sur les deux voies, et la capsule reste accroupie sous un plafond bas.

## C-002 Deux actions compréhensibles

**À regarder** [<u>Introduction to Enhanced Input Action Mapping — Unreal Engine</u>](https://www.youtube.com/watch?v=TiDo_J4VOFA). Regarde la création d’une Input Action et son ajout dans un Mapping Context. Fais l’exercice avec IA_Observe et IA_Interact, puis vérifie clavier et manette avec les commandes prévues par la fiche.

**À faire dans Unreal** Dans le Navigateur de contenu, crée ou retrouve IA_Observe et IA_Interact, puis ouvre le contexte d’entrée. Associe Observation à F et LB, Interaction à E et au bouton bas Xbox A, selon le GDD. Regarde si le saut hérité occupe ce bouton. Teste un appui, un maintien et le relâchement.

**À câbler ou à déléguer** Dans le Blueprint du personnage, vérifie que l’événement Started de l’interaction se produit une fois et qu’Observation distingue le début et la fin du maintien.

**Terminé quand** clavier et manette produisent les mêmes actions, avec un seul événement d’interaction par pression.

# D Rendre l’observation jouable

## D-001 Cibler et examiner un objet

**À regarder** [<u>Interaction simple 100 % Blueprint — Leeranger, FR</u>](https://www.youtube.com/watch?v=bZZaezfx9vs). Si tu as le template Leeranger, regarde d’abord la vidéo incluse et identifie son interface BPI_Interact et son acteur d’exemple. [<u>MakeCodeSimple, épisode 3 — interaction avec un objet</u>](https://www.youtube.com/watch?v=eRwDfVEF9ak) donne un second exemple. Applique le principe à tes deux cubes et vérifie la portée et l’obstruction.

**À faire dans Unreal** Dans la rue, place un cube visible et un second derrière un mur pour le test. Joue, vise chaque cube à différentes distances et tourne la caméra. Vérifie le libellé « Examiner ».

**À câbler ou à déléguer** Trace un rayon depuis la caméra jusqu’à une distance fixe. Si le premier acteur touché implémente ton interface, montre son invite et lance son action sur Interagir. Efface l’invite quand la cible disparaît.

**Terminé quand** seul l’acteur visible et à portée annonce une action, et l’interaction ne traverse pas le mur.

## D-002 Indice de la rue et retour d’observation

**À regarder** [<u>MakeCodeSimple, épisode 40 — invite d’interaction</u>](https://www.youtube.com/watch?v=sk-vgs6SuQs). Reprends seulement l’apparition et la disparition de l’invite. Branche-la sur ton indice et utilise la même interaction que D-001 pour produire une confirmation visible une seule fois. Le [<u>tutoriel Trace, interface et UMG</u>](https://dev.epicgames.com/community/learning/tutorials/xdwZz/prototyping-a-reusable-interaction-system-in-unreal-engine) est annoncé pour UE 5.7 à 5.9.

**À faire dans Unreal** Place un indice sur la route entre le départ et Amat. Utilise un objet simple avec une silhouette identifiable. En jeu, repère-le en maintenant Observation, puis examine-le. Vérifie que le passage latéral reste reconnaissable par l’architecture et l’éclairage.

**À câbler ou à déléguer** Dans le Blueprint de l’indice, prévois une variable « déjà examiné ». Montre l’indice à portée pendant Observation, puis confirme et mémorise l’examen à la première activation.

**Terminé quand** le joueur distingue le repérage de l’examen, obtient une confirmation unique et comprend le chemin sans marqueur flottant permanent.

# E Fuir et se cacher

## E-001 Bascule et garde en patrouille

**À regarder** [<u>Ali Elzoheiry, épisode 2 — Patrolling & States</u>](https://www.youtube.com/watch?v=WFV5IewGks8) pour comprendre la ronde et les points de passage. La vidéo utilise un Behavior Tree. Pour l’implémentation StateTree du backlog, prends le Move To et le schéma d’IA dans [<u>Your First 60 Minutes with StateTree</u>](https://dev.epicgames.com/community/learning/tutorials/lwnR/unreal-engine-your-first-60-minutes-with-statetree). Teste d’abord deux points de patrouille.

**À faire dans Unreal** Au carrefour, place un déclencheur, une source sonore temporaire si disponible, deux points de patrouille et un Nav Mesh Bounds Volume autour de la zone. Vérifie la surface de navigation avec P dans le viewport. Regarde la ronde depuis chaque branche.

**À câbler ou à déléguer** Fais déclencher une fois le signal au carrefour. Dans le garde, assigne un AI Controller et fais alterner les deux cibles de patrouille avec Move To. Le StateTree peut porter cette alternance.

**Terminé quand** le signal d’attaque arrive une fois et le garde effectue trois rondes sans blocage.

## E-002 Détection perte de vue et retour à la ronde

**À regarder** [<u>Ali Elzoheiry, épisode 3 — Perception</u>](https://www.youtube.com/watch?v=gsyZdKYAT_4). Regarde la configuration de la vue et la lecture des événements de perception. Câble la perte de vue et le retour dans ton StateTree avec le [<u>tutoriel Epic StateTree</u>](https://dev.epicgames.com/community/learning/tutorials/lwnR/unreal-engine-your-first-60-minutes-with-statetree). L’audition et les distractions restent des extensions.

**À faire dans Unreal** Entre dans le champ du garde, coupe sa vue avec un mur, puis refais le test accroupi. Ajuste les couvertures et la durée de la fenêtre de réaction en regardant la scène à hauteur de joueur.

**À câbler ou à déléguer** Ajoute AI Perception avec le sens Sight au contrôleur du garde. Envoie l’état de visibilité à l’IA. À la perte de vue, démarre un délai, puis fais revenir le garde à sa ronde.

**Terminé quand** une exposition déclenche la poursuite, un écran opaque permet de semer le garde, et les deux routes sont passables.

## E-003 Échec et reprise de la fuite

**À regarder** [<u>Leeranger, épisode 1 — Santé, Game Over & HUD</u>](https://www.youtube.com/watch?v=qjLlkxod44I). Cible le lien entre l’échec et l’interface. Dans Amarante, utilise la capture par le garde comme déclencheur et fais reprendre au dernier repère. Vérifie séparément le retour du contrôle et la remise à zéro du garde.

**À faire dans Unreal** Pose le repère de reprise avant le carrefour. Provoque trois captures, puis réussis le trajet. Regarde si la porte, le garde et l’état de l’indice reviennent comme prévu.

**À câbler ou à déléguer** Déclenche l’écran d’échec à la capture. Sur Reprendre, replace le joueur, réinitialise la ronde et l’alerte, puis redonne les commandes. Le redémarrage complet réinitialise aussi les choix et les indices.

**Terminé quand** trois captures et reprises successives rendent le contrôle sans état résiduel, et le joueur peut terminer par l’une ou l’autre voie dans le noyau.

# F Madeleine chute et réveil

## F-001 Madeleine et perte de contrôle

**À regarder** [<u>Faire un plan cinématique pas à pas — cours UE 5.6</u>](https://dev.epicgames.com/community/learning/tutorials/maXB/step-by-step-making-a-cinematic-shot-in-unreal-engine-5-6) pour créer une Level Sequence et placer ses premières clés. Puis [<u>jouer une cinématique depuis un Blueprint — Epic UE 5.8</u>](https://dev.epicgames.com/documentation/unreal-engine/play-cinematics-from-blueprints-in-unreal-engine?lang=en-US) pour la déclencher en entrant à la Madeleine et rendre les commandes en sortie.

**À faire dans Unreal** Pose trois mannequins ou silhouettes pour Vidal, Amat et Dolça. Marque une séparation par un volume représentatif, puis place la sortie vers la rue. Dans Sequencer, crée une piste simple pour prévisualiser la séparation. Vérifie que le cadrage rend le geste compréhensible à hauteur d’Aëlya.

**À câbler ou à déléguer** Depuis le volume d’entrée, lance une seule fois la Level Sequence. Limite le mouvement pendant le passage clé et rends les commandes à la fin. Le fondu, le texte et le son peuvent servir de version simple.

**Terminé quand** les deux routes lancent la même scène, la séparation familiale est visible et le joueur ressort sans perdre ses commandes.

## F-002 Regard de Jacobus chute et réveil

**À regarder** Reprends [<u>le cours vidéo de plan cinématique UE 5.6</u>](https://dev.epicgames.com/community/learning/tutorials/maXB/step-by-step-making-a-cinematic-shot-in-unreal-engine-5-6) pour cadrer et chronométrer le regard, puis utilise [<u>les événements Sequencer — Epic UE 5.8</u>](https://dev.epicgames.com/documentation/unreal-engine/trigger-level-blueprint-events-from-sequencer-in-unreal-engine?lang=en-US) pour comprendre le passage de la séquence au gameplay. Le test d’Amarante reste le regard, le noir et la reprise au repère d’hospice.

**À faire dans Unreal** Pose le mannequin blanc à distance, un volume pour la poutre et le point de réveil. Depuis la vue de jeu, vérifie que le moine reste visible environ deux à trois secondes et hors du passage. Place une lumière plus calme dans l’espace de réveil.

**À câbler ou à déléguer** Marque les événements de la séquence qui provoquent l’écran noir et le transfert vers le point de réveil. Utilise un état déjà joué pour empêcher un second passage.

**Terminé quand** le joueur voit la cause de la chute, retrouve le contrôle à l’hospice et ne redéclenche aucune scène en reculant.

## F-003 Souvenir jouable et fin relançable

**À regarder** [<u>MakeCodeSimple, épisode 40 — invite d’interaction</u>](https://www.youtube.com/watch?v=sk-vgs6SuQs) pour le retour à l’examen du repère. [<u>Première interface avec UMG</u>](https://dev.epicgames.com/community/learning/tutorials/72wz/build-your-first-interface-in-unreal-engine-with-umg) pour afficher le texte et créer le bouton Recommencer. Réutilise le point d’observation testé en D-002 et vérifie que le fragment ne se répète pas dans une même partie.

**À faire dans Unreal** Place un repère sensoriel à portée au réveil. Teste Observation avant la chute puis dans l’hospice. Fais lire le retour à un joueur et demande-lui ce qu’Aëlya a perdu. Termine puis recommence une partie complète.

**À câbler ou à déléguer** Réutilise le Blueprint d’observation pour déclencher le fragment une seule fois. Affiche le retour quand le joueur essaie Observation au réveil. Fais recharger la carte depuis Recommencer.

**Terminé quand** le joueur déclenche le fragment une seule fois, peut expliquer la perte et rejoue depuis le début. Le souvenir sensoriel à l’hospice est ici une adaptation courte de la V3.

# H Commandes et accessibilité

## H-001 Pause commandes et accessibilité du parcours

**À regarder** [<u>Série Menus UE5 — Leeranger, FR</u>](https://leeranger.com/pages/series-youtube-unreal-engine), rubrique « Créer des menus complets », pour la pause et la navigation clavier/manette. La [<u>référence Enhanced Input d’Epic</u>](https://dev.epicgames.com/documentation/en-us/unreal-engine/input-overview-in-unreal-engine) complète pour le remappage. Dans Amarante, teste d’abord ouverture de la pause, focus et restitution du contrôle.

**À faire dans Unreal** Joue au clavier AZERTY puis à la manette. Ouvre la pause en exploration, après une capture et au réveil. Vérifie focus, contraste, durée de lecture et retour au jeu. Essaie les invites sans le son et teste un changement de touche.

**À câbler ou à déléguer** Dans un widget UMG, prépare Reprendre, Recommencer et Quitter. Assigne le focus à un bouton à l’ouverture et redonne le mode d’entrée au jeu à la fermeture. Teste remappage et maintien ou bascule.

**Terminé quand** les deux périphériques permettent de finir et de naviguer dans les menus. Un réglage modifié se reflète dans l’invite. Ni un son ni une couleur seuls ne sont nécessaires pour comprendre la prochaine action.

# I Premier playtest et build complète

## I-001 Playtest du parcours et noyau certifiable

**À regarder** [<u>Packaging Your Project — Unreal Engine</u>](https://www.youtube.com/watch?v=-OyVWhP2ekk) pour préparer l’exécutable à donner. Pour la conduite du test, utilise les critères déjà écrits dans cette fiche et chronomètre un premier parcours sans aide. La vidéo couvre la build, la fiche couvre le protocole.

**À faire dans Unreal** Package une première build du parcours entier. Fais jouer au moins une personne sans donner les commandes oralement. Note durée, indice trouvé, voie choisie, détection/reprise et compréhension du réveil. Demande « Quel était ton objectif ? » et « Qu’est-ce qu’Aëlya a perdu ? ». Rejoue toi-même l’autre branche et les deux périphériques.

**À câbler ou à déléguer** Utilise une feuille avec une ligne par passage. Note le périphérique, la durée, les hésitations et le premier blocage. Rejoue chaque correction dans le même scénario.

**Terminé quand** un joueur extérieur trouve un indice, traverse, atteint le réveil et sait recommencer sans guidage oral. La build démontre les trois mécaniques du noyau. Note la durée mesurée et corrige la lisibilité ou le rythme si le parcours s’éloigne du créneau 5–6 minutes.

# G Dialogue et scène de la Madeleine

Ouvre les fiches G après un parcours complet, un premier playtest et une build Windows. L’ordre recommandé est G-001, G-003, G-002, puis G-004.

## G-001 Amat deux réponses et une conséquence

**À regarder** [<u>MakeCodeSimple, épisode 41 — Dialogue System</u>](https://www.youtube.com/watch?v=s648Md4SXy8). Regarde l’ouverture du dialogue par interaction et la bifurcation de la conversation. Pour Amat, connecte les deux boutons à l’état de la porte et joue chaque conséquence au carrefour. Les quêtes et le framework complet peuvent attendre.

**À faire dans Unreal** Place Amat près de la porte dans la cour. Fais un signe visuel pour l’état barré et l’état ouvert. Joue deux parties. À chaque fois, observe la réaction immédiate, puis suis le passage correspondant au carrefour.

**À câbler ou à déléguer** À l’interaction, ouvre un widget à deux boutons. Renseigne « porte ouverte » ou « porte barrée », puis applique l’état à la collision et à la signalétique. Sans réponse, la grand-rue reste praticable.

**Terminé quand** les deux réponses changent un détail visible puis le chemin réellement accessible. Le joueur qui ignore Amat peut aussi finir.

## G-003 Tenir la main de Dolça

**À regarder** [<u>Introduction à Enhanced Input — Unreal Engine</u>](https://www.youtube.com/watch?v=TiDo_J4VOFA) pour la création de l’action. Le [<u>déclencheur Hold — Epic UE 5.8</u>](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/EnhancedInput/UInputTriggerHold) précise la durée de maintien. Mets le même geste au service de F-001, puis teste maintien, relâchement et bascule dans la scène.

**À faire dans Unreal** Place Dolça dans le champ du joueur et règle la durée de lecture de « Tenir la main ». Essaie la commande en maintien, en bascule et en l’ignorant. Vérifie que la scène garde le rythme et que la sortie reste possible.

**À câbler ou à déléguer** Associe une action Enhanced Input au maintien et une option à la bascule. À la fin ou si le joueur ne participe pas, conserve la sortie prévue par F-001.

**Terminé quand** chaque variante se termine, le joueur distingue maintien et relâchement et comprend que la séparation est scénarisée.

# G Esquive et combat de base

## G-002 Esquive courte pour la fuite

**À regarder** [<u>Gorka Games, épisode 12 — Target Lock and Dodge Roll</u>](https://www.youtube.com/watch?v=VNRUdCEYl68). Cible le passage sur l’esquive et son déclenchement. Garde la caméra et le déplacement d’Amarante. Fais le test près d’un mur et valide la fin de l’esquive avant d’enchaîner.

**À faire dans Unreal** Prépare un passage avec un obstacle bien visible. Teste une esquive en mouvement, à l’arrêt et près d’un mur. Ajuste distance et récupération dans le Blueprint avec les champs exposés.

**À câbler ou à déléguer** Lie une action d’esquive à un déplacement bref dans la direction actuelle. Vérifie les collisions et expose la durée et le délai de récupération avant de régler le ressenti.

**Terminé quand** l’esquive est lisible, le joueur ne traverse pas un mur, et la récupération lui rend les commandes.

## G-004 Épée au sol et combat de base

**À regarder** [<u>Gorka Games, épisode 9 — Combat</u>](https://www.youtube.com/watch?v=sWpENaVGj2M) pour le lien entre commande et attaque. Essaie également Lvl_Combat, la variante Epic déjà présente dans le projet. Pour Amarante, réduis le montage à un ramassage, une attaque et trois touches, avec la sortie de secours du ticket. [<u>Documentation du modèle Combat</u>](https://dev.epicgames.com/documentation/en-us/unreal-engine/third-person-template-in-unreal-engine).

**À faire dans Unreal** Place une forme qui représente l’épée au pied du pilier et un mannequin pour le ribaud. En jeu, repère l’épée, ramasse-la, puis teste trois touches à bonne distance et un coup hors portée. Vérifie que le regard de Jacobus puis la chute arrivent au bon moment.

**À câbler ou à déléguer** Réutilise l’interaction pour ramasser l’épée. Déclenche une attaque avec un retour lisible et valide une touche à portée par frappe. Au troisième coup, déclenche la suite de F-002.

**Terminé quand** le joueur comprend le ramassage et les trois touches, puis atteint la même fin avec la variante de secours.

# H Ambiance du niveau

## H-002 Une passe d’ambiance réversible

**À regarder** Reprends la vidéo [<u>The Blockout — UNF Games</u>](https://www.youtube.com/watch?v=6X7wFPo7FmU) pour préserver les silhouettes lisibles, puis adapte le [<u>guide d’éclairage et d’effets UE 5.8 d’Epic</u>](https://dev.epicgames.com/documentation/en-us/unreal-engine/how-to-add-lighting-and-effects-to-a-scene) au carrefour ou à la Madeleine. Compare une capture avant/après depuis la vue joueur et vérifie que le garde et le passage se lisent toujours.

**À faire dans Unreal** Compare d’abord lumière, couleurs et volumes natifs sur le carrefour ou la Madeleine. Si le lieu manque de lisibilité, choisis dans les assets déjà disponibles un seul pack dont tu as vérifié les conditions d’usage, adapté au lieu. Teste un petit groupe de meshes dans la carte de test avant de l’intégrer en décor. Joue les deux voies après l’ajout.

**À câbler ou à déléguer** Garde les collisions du greybox pour le parcours. Compare d’abord l’éclairage et les volumes natifs. Note l’origine et les conditions d’usage du décor si tu ajoutes un pack.

**Terminé quand** la direction du trajet se lit mieux, les collisions et alertes sont inchangées en jeu et le build passe. Si ces critères sont déjà atteints en greybox, note H-002 comme facultatif écarté.

# I Build finale et dossier de certification

## I-002 Candidate Windows et régression

**À regarder** Revois [<u>Packaging Your Project — Unreal Engine</u>](https://www.youtube.com/watch?v=-OyVWhP2ekk) pour le paquet final, puis contrôle la carte par défaut et le journal selon le [<u>guide Epic UE 5.8</u>](https://dev.epicgames.com/documentation/en-us/unreal-engine/packaging-your-project). Rejoue la liste de régression depuis le dossier extrait.

**À faire dans Unreal** Package la version retenue dans un nouveau dossier et lance-la hors éditeur. Teste les deux voies, l’échec et la reprise, pause, fin et trois redémarrages. Rejoue au moins une partie avec l’autre périphérique. Si le dialogue est actif, vérifie les deux choix et l’ignorance du PNJ.

**À câbler ou à déléguer** Consigne la configuration de build et les résultats de chaque scénario. Si une option provoque une régression, reteste la version de secours avec les trois mécaniques de base.

**Terminé quand** une installation extraite dans un dossier neuf s’ouvre, se joue et se relance. Les résultats et la configuration sont consignés.

## I-003 Captures vidéo et dossier de certification

**À regarder** [<u>Enregistrer un jeu dans OBS — tutoriel vidéo</u>](https://www.youtube.com/watch?v=lavMNgYb2yI) et [<u>guide officiel OBS Game Capture</u>](https://obsproject.com/kb/game-capture-setup-guide). Sélectionne la fenêtre de la build, valide 15 secondes d’image et de son, puis enregistre le parcours et relève les temps des preuves demandées.

**À faire dans Unreal** Enregistre avec OBS un parcours continu de la build. Capture le repérage et l’examen de l’indice, les deux voies et l’alerte/reprise, puis le souvenir et la fin. Prends aussi une capture du HUD en jeu et des Blueprints que tu sais expliquer. Prépare la build et une courte fiche commandes, version et mécaniques démontrées.

**À câbler ou à déléguer** Dans la fiche du rendu, associe un ticket et un temps vidéo à chaque mécanique. Vérifie la présence du fichier exécutable, des commandes et des preuves avant le dépôt.

**Terminé quand** chacune des trois mécaniques peut être vérifiée avec une preuve et une autre personne peut lancer l’exécutable en suivant la fiche. Dyllan prononce le verdict final.

# Choix des plugins

Pour la première build, je garde un dialogue à deux réponses en UMG et un garde avec AI Perception et StateTree. Je reviens sur un plugin quand une tâche de production exige une fonction qu’il apporte.

## Dialogue et quêtes

Pour plusieurs dialogues à embranchements, **Not Yet DlgSystem** apporte un graphe, des conditions et des événements utilisables en Blueprint. Son dépôt est sous licence MIT et le mainteneur annonce UE 5.8. La version source gratuite demande une compilation. Je la teste d’abord dans une copie et je vérifie le packaging Windows. [<u>Dépôt Not Yet DlgSystem</u>](https://github.com/NotYetGames/DlgSystem)

Si le projet doit produire des **quêtes liées aux dialogues** avec objectifs, suivi et sauvegarde, **Quest & Dialogue System** peut remplacer DlgSystem. C’est une extension payante annoncée pour UE 5.6 à 5.8. Je choisirais un seul des deux pour piloter les dialogues. [<u>Fiche Fab Quest & Dialogue System</u>](https://www.fab.com/listings/8bcac035-c764-4695-9f78-80f9c12f7b16)

## Perception du garde

Pour E-002, commence avec le rayon de vue, l’angle périphérique et la perte de vue d’AI Perception. Joue trois situations sur les deux voies. Aëlya visible, Aëlya derrière un mur et Aëlya qui rompt la ligne de vue. [<u>Documentation Epic AI Perception</u>](https://dev.epicgames.com/documentation/en-us/unreal-engine/ai-perception-in-unreal-engine)

Si « Smarter AI Perception » désigne **Advanced Perception System**, l’éditeur annonce une suspicion progressive, plusieurs points de visibilité par cible et une sensibilité à la lumière. La description cite des tests sous UE 5.2 et 5.3. La compatibilité effective sous 5.8.4 reste à vérifier. Fab indique « Autoriser l’utilisation avec IA : Non ». Garde les Blueprints de ce pack hors des missions Claude. Pour le garde unique du prototype, je conserve la perception native. [<u>Fiche Fab Advanced Perception System</u>](https://www.fab.com/listings/1e73ed78-a0e0-4a13-a82c-62fd1bc0fed7?lang=en)

## Sources et suivi

GDD V4.9, LDD V2.2, spécifications humaines de certification V3 et backlog de production du 30 novembre 2026. Pour le calendrier et le résultat du dernier ticket, consulte le Planning Amarante Suivi actif et le relais du projet. Vérifie les éventuelles règles de contribution avec le formateur.

Le [<u>template Third Person de Leeranger</u>](https://leeranger.com/products/ue5-third-person-template-enhanced-input-interaction) annonce UE 5.6.1 ou version compatible ultérieure et inclut une vidéo de prise en main. Teste le déplacement et l’interaction dans une copie ouverte sous 5.8.4 avant de reprendre des Blueprints.

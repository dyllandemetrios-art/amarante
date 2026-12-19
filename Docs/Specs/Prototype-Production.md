# Amarante — Backlog de production du prototype

29 novembre 2026 · Unreal Engine 5.8.4 · Prototype de certification Windows

Repères vidéos ajoutés le 30 novembre 2026.

Le premier ticket est **A-001**. Les cases ci-dessous sont des tâches à vérifier ou à réaliser. Le journal Unreal montre un chargement de la carte de certification, mais aucun verdict de packaging ou de playtest n’a été établi pour ce backlog.

## Projet et périmètre

- Garde **Amarante_AshesAwaken** et la carte `/Game/Amarante/Maps/Prototype/L_Prototype_Certification`. Elle existe avec ses acteurs et objets externes, et le journal du 27 novembre montre son chargement sous UE 5.8.4. Le démarrage du projet pointe encore sur la carte Third Person. Git montre que la carte et ses fichiers externes sont hors du commit initial. A-001 les sécurise avant toute modification.
- Pour la première version jouable, utilise les volumes Unreal, les mannequins du modèle Third Person et quelques couleurs. Budget d’achat de **0 €**. Les cartes Tutoriel, Hospice et Test Assets servent de références. La production reste sur une seule carte, avec un petit espace d’hospice isolé visuellement pour le réveil.
- On compare à un nouveau projet seulement si A-003 révèle une dépendance ou une erreur bloquante qui se reproduit après une correction ciblée. Crée alors un projet Third Person Blueprint 5.8.4 séparé, variante standard, puis package-le. Si le projet témoin échoue aussi, corrige d’abord l’environnement de build. S’il réussit et que l’actuel reste bloqué, teste la migration de la seule carte nécessaire depuis l’éditeur, en vérifiant ses références et ses acteurs externes. Rejoue les tests avant de changer de projet de production.
- L’habillage peut utiliser **un seul pack d’environnement déjà disponible**, sur un segment court, après validation du greybox et de la build. Le pack est choisi à H-002. Garde une géométrie de gameplay indépendante de ses meshes. Les systèmes Bitpart, d’inventaire, de quêtes génériques, de talents et de Notoriété du jeu complet restent hors du prototype.

### Ce que doit raconter la build

Le 22 juillet 1209 à Béziers, Aëlya commence rue de la famille, près d’Amat, Dolça et Vidal. Elle remarque un indice. L’attaque la pousse vers le carrefour puis vers la Madeleine par la grand-rue ou le raccourci des cours. Après la Madeleine viennent la rue en feu, le regard du moine en blanc, la chute, le noir et le réveil à l’hospice de Valcaire. Le joueur contrôle suffisamment Aëlya pour ressentir la perte et peut recommencer. Cible de **5 à 6 minutes** à mesurer sur un premier parcours sans aide.

Le **GDD V4.9**, sections *Tutoriel* et *Technologie et prototype*, liste une cible de six mécaniques. Le **LDD V2.2**, sections *Carte d’intention micro*, *Expérience utilisateur et commandes* et *Priorité de prototype*, fixe notamment les six repères, les deux routes et la fin. La **V3 de certification**, sections 1, 2, 4 et 7, retient trois mécaniques prioritaires différentes. Le backlog applique la V3 comme plancher de travail et conserve les six mécaniques du GDD comme cible. C’est un arbitrage de production proposé pour avancer, à rapprocher de la grille et du retour du formateur avant le rendu. Le Planning Amarante Suivi actif porte les dates et capacités.

| Exigence ou intention | Tickets qui la prouvent |
| --- | --- |
| V3 · Observation qui révèle et confirme un indice | C-002, D-001, D-002 |
| V3 · Furtivité simple avec plusieurs voies et une reprise | B-002, E-001 à E-003 |
| V3 · Souvenir et preuve jouable de la perte | F-001 à F-003 |
| GDD · Observation, dialogue à deux réponses et conséquence locale | D-002, G-001. Sans G-001, les deux voies restent accessibles |
| GDD · Fuite et esquive | C-001, B-002, E-001 à E-003. Premier passage en course, esquive courte en G-002 |
| GDD · QTE de la Madeleine et combat à l’épée | G-003, G-004. La scène et sa fin existent déjà avec F-001 et F-002 |
| LDD · Lecture du niveau, commandes et interface | B-001/B-002, C-001/C-002, H-001, I-001 |
| V3 · Build rejouable et preuves extérieures | A-003, I-001 à I-003 |

## Comment prendre un ticket

1. Ouvre le [relais de session](../AI/Relais-Codex-Claude.md). Travaille sur le premier ticket ouvert dont les prérequis sont satisfaits. Fais la partie **Dyllan** avant de lancer le prompt, sauf si la fiche indique l’inverse.
2. Pour Claude, colle le **préambule commun**, puis le **prompt du ticket**. Une fois la mission terminée, joue toi-même le test de la fiche. Pour un problème visuel, une capture ciblée de la vue de jeu ou du panneau concerné suffit pour le diagnostic.
3. Garde une preuve courte et note dans le relais le ticket, la capture ou le résultat, le blocage éventuel et la prochaine action. Le rapport peut être une entrée dans `Docs/Reports/<ID>-report.md`. Sépare le test technique de Claude de ton verdict en jeu. Si tu bloques 45 minutes sur une manipulation, note les étapes et l’erreur exacte.

### Préambule commun à coller dans Claude Code

> Travaille sur le ticket que je colle après ce préambule. Lis `CLAUDE.md`, `AGENTS.md`, `Docs/Specs/Prototype-Production.md` et `Docs/AI/Relais-Codex-Claude.md`. Confirme le projet ouvert, la carte, le ticket et l’état Git avant toute écriture. Je réalise les étapes Dyllan et je valide le résultat en jeu. Tu peux réaliser les actions explicitement déléguées dans ce prompt via Unreal MCP/VibeUE. Si la connexion manque, donne les étapes manuelles en français avec les noms de menus anglais entre parenthèses. Préserve les changements existants et les autres cartes. Avec des imports, utilise seulement les ressources dont l’usage dans la mission est établi. Compile les Blueprints touchés et lance le test ciblé si l’éditeur le permet. Indique les assets modifiés, le test réellement exécuté, le résultat PASS, FAIL ou BLOQUÉ, et la vérification que je dois faire. Reste sur ce ticket. Je fais les commits et les décisions de design.

### Séquence de production

**A** sécuriser et vérifier la build → **B** parcourir la carte brute → **C–D** jouer et observer → **E** passer par deux voies et reprendre après un échec → **F** jouer jusqu’au réveil → **H-001 et I-001** valider le minimum → **G-001, G-003, G-002, G-004** ajouter les options du GDD → **H-002** habiller si utile → **I-002 et I-003** vérifier et livrer. Si une option fait régresser le test complet, reviens au dernier état jouable. Le joueur conserve toujours un chemin jusqu’à la fin.

## A — Sécuriser le projet

### A-001 · Carte de certification et point de retour [ ]

**Tutoriel du ticket** — [Your First Hour in Unreal Engine 5.7 — Unreal Engine](https://www.youtube.com/watch?v=b37Z9l-_g7c) pour te repérer dans le Navigateur de contenu, ouvrir un niveau et retrouver l’Outliner. Pour vérifier le suivi des `.umap` et `.uasset`, utilise en complément le [guide Git LFS](https://docs.github.com/en/repositories/working-with-files/managing-large-files/configuring-git-large-file-storage). Applique ces gestes à la carte existante et aux chemins identifiés par le ticket.

**Dyllan** — Ouvre `L_Prototype_Certification` depuis le Navigateur de contenu (*Content Browser*). Repère le `PlayerStart` dans l’Outliner, enregistre tout, ferme et rouvre la carte. Prends une capture du nom de la carte et de l’Outliner. Fais le commit ciblé après avoir vérifié sa liste de fichiers.

**Prompt Claude** — « A-001 en lecture seule. Vérifie avec l’éditeur que la carte existe et relève ses références pertinentes si l’outil est disponible. Dans Git, vérifie l’état de la `.umap`, de ses External Actors/Objects et les attributs LFS. Donne le périmètre exact du point de retour sans inclure les packs ou modifications indépendantes. »

**Terminé quand** la carte se rouvre avec ses acteurs et possède un point de retour dont les chemins et les attributs LFS sont vérifiés. Consigne la marche à suivre pour retrouver le commit. Vérifie la récupération dans une copie de test si elle doit être démontrée à la certification. **Ressource** [R1](#ressources).

### A-002 · Démarrage et contrôleur Third Person [ ]

**Tutoriel du ticket** — [Le rôle des classes principales — Leeranger, FR](https://www.youtube.com/watch?v=-zfMeJh9SbY) pour distinguer GameMode, Controller et Character. Ouvre ensuite Cartes et modes et Paramètres du monde pour comparer les classes réellement utilisées par ta carte. [Guide Epic du Player Start](https://dev.epicgames.com/documentation/en-us/unreal-engine/player-start-actor-in-unreal-engine) pour vérifier le point de départ.

**Dyllan** — Dans Paramètres du projet (*Project Settings*) → Cartes et modes (*Maps & Modes*), fixe la carte de l’éditeur et la carte par défaut du jeu sur la certification après A-001. Dans Paramètres du monde (*World Settings*), regarde si un GameMode local supplante la valeur du projet. Lance Jouer trois fois et regarde où apparaît le mannequin.

**Prompt Claude** — « A-002 en lecture seule. Vérifie la cohérence Startup Map, Game Default Map, GameMode, classe du joueur et PlayerStart. Explique chaque écart et quel réglage je dois vérifier dans l’éditeur. »

**Terminé quand** les trois essais lancent le mannequin contrôlable au bon endroit, dont un après réouverture. **Ressource** [R1](#ressources).

### A-003 · Première build Windows et décision sur le projet [ ]

**Tutoriel du ticket** — [Packaging Your Project — vidéo Unreal Engine](https://www.youtube.com/watch?v=-OyVWhP2ekk) et [guide Epic UE 5.8](https://dev.epicgames.com/documentation/en-us/unreal-engine/packaging-your-project). Prends les étapes Game Default Map, Windows, configuration Development et lancement de l’exécutable. En cas d’échec, utilise le journal de packaging avant une nouvelle tentative.

**Dyllan** — Ouvre le menu Plateformes (*Platforms*), sélectionne Windows puis le packaging en configuration Development. Choisis un dossier de sortie distinct du projet. Lance l’exécutable, bouge, quitte et relance. Garde l’erreur exacte si la build échoue.

**Prompt Claude** — « A-003 en diagnostic. Lis les réglages et le journal de packaging fourni. Sépare les dépendances requises par la carte, les outils d’éditeur et les packs de test. Identifie le premier blocage concret et propose un seul test réversible. Si le blocage persiste, indique les étapes de comparaison avec un Third Person 5.8.4 vierge. »

**Terminé quand** l’exécutable s’ouvre sur la bonne carte et se relance. Si le blocage a été isolé, applique le test de décision de l’introduction avant de continuer. **Ressource** [R8](#ressources).

## B — Construire le parcours en greybox

### B-001 · Relier les trois couches [ ]

**Tutoriel du ticket** — [Creating a UE5 Environment from Scratch: The Blockout — UNF Games](https://www.youtube.com/watch?v=6X7wFPo7FmU). Regarde le passage où les grandes formes sont posées. Reproduis le geste avec les sols et murs de tes trois zones. Le [guide Epic UE 5.8](https://dev.epicgames.com/documentation/unreal-engine/designer-01-project-setup-and-level-blockout-in-unreal-engine?lang=en-US) complète sur l’échelle et la grille.

**Dyllan** — Sur la carte de certification, pose sols et murs avec les formes de base et active l’alignement sur la grille. Fais trois groupes dans l’Outliner. Zone 1 rue et cour de la famille. Zone 2 carrefour, grand-rue et cours. Zone 3 Madeleine, rues en feu, pilier, point de vue de Jacobus, réveil. Parcours d’abord la version la plus courte en jeu.

**Prompt Claude** — « B-001 en lecture seule. Contrôle mes repères par la capture ou via l’éditeur. Liste les points de collision, de visée caméra ou de guidage à vérifier entre départ, carrefour, Madeleine et hospice. Donne un ordre de correction et laisse le placement à Dyllan. »

**Terminé quand** tu peux aller du départ au réveil provisoire avec le mannequin, sans sortir de la carte ni traverser un mur. **Ressource** [R2](#ressources).

### B-002 · Deux voies et repères de gameplay [ ]

**Tutoriel du ticket** — Reprends [la vidéo Blockout d’UNF Games](https://www.youtube.com/watch?v=6X7wFPo7FmU) pour régler les ouvertures et volumes. Dans le [guide Epic UE 5.8](https://dev.epicgames.com/documentation/unreal-engine/designer-01-project-setup-and-level-blockout-in-unreal-engine?lang=en-US), regarde les exemples de portes et d’approches distinctes. Adapte-les à la grand-rue et aux cours du LDD, puis mesure les deux parcours à hauteur du mannequin.

**Dyllan** — Au carrefour, construis une grand-rue directe avec une protection latérale, et des cours plus sinueuses avec des couvertures. Fais rejoindre les deux au parvis. Pose des `TargetPoint` nommés `ANCHOR_CERT_*` au départ, à l’entrée de chaque branche, au parvis, au pilier, au point de vue du moine et au réveil. Fais trois passages par branche et mesure le temps brut.

**Prompt Claude** — « B-002. Vérifie en lecture seule les repères, noms et accès. Signale le premier problème de collision, caméra ou cul-de-sac par branche. Pour les futurs systèmes, référence les acteurs posés dans la carte plutôt que des coordonnées en dur. »

**Terminé quand** les deux branches convergent au même parvis, sont lisibles par leur forme et restent jouables au pas et en course. **Ressource** [R2](#ressources).

## C — Prendre en main le personnage

### C-001 · Caméra, déplacement, course et accroupissement [ ]

**Tutoriel du ticket** — [Gorka Games, épisode 2 — Locomotion et accroupissement](https://www.youtube.com/watch?v=WcDj4uZygyE), tourné sous UE 5.1. Prends le passage sur l’accroupissement. Dans Amarante, garde le Character Third Person et vérifie `Character Movement` et `Spring Arm` avec la [référence Third Person d’Epic](https://dev.epicgames.com/documentation/en-us/unreal-engine/third-person-template-in-unreal-engine). Les changements d’animations et l’inclinaison procédurale peuvent attendre.

**Dyllan** — Ouvre le Blueprint Third Person et localise `Character Movement` et le bras de caméra (*Spring Arm*). Repère le contexte de commandes (*Input Mapping Context*). Fais un aller-retour devant deux angles de mur et sous une ouverture basse. Règle une valeur de caméra ou de vitesse à la fois et garde celle que tu préfères.

**Prompt Claude** — « C-001. Réutilise le personnage Third Person. Ajoute course et accroupissement avec Enhanced Input et Character Movement dans le périmètre Amarante. Expose les vitesses et vérifie la remontée sous plafond. Conserve le déplacement et la caméra du modèle, puis encadre le saut libre de façon à préserver les limites du parcours. Donne-moi les propriétés à régler. »

**Terminé quand** la caméra et la locomotion restent fiables sur les deux voies, et la capsule reste accroupie sous un plafond bas. **Ressources** [R1, R3](#ressources).

### C-002 · Deux actions compréhensibles [ ]

**Tutoriel du ticket** — [Introduction to Enhanced Input Action Mapping — Unreal Engine](https://www.youtube.com/watch?v=TiDo_J4VOFA). Regarde la création d’une Input Action et son ajout dans un Mapping Context. Fais l’exercice avec `IA_Observe` et `IA_Interact`, puis vérifie clavier et manette avec les commandes prévues par la fiche.

**Dyllan** — Dans le Navigateur de contenu, crée ou retrouve `IA_Observe` et `IA_Interact`, puis ouvre le contexte d’entrée. Associe Observation à `F` et `LB`, Interaction à `E` et au bouton bas Xbox `A`, selon le GDD. Regarde si le saut hérité occupe ce bouton. Teste un appui, un maintien et le relâchement.

**Prompt Claude** — « C-002. Vérifie mon contexte Enhanced Input. Branche Observation au début et à la fin du maintien, et Interaction à un événement par pression. Résous le conflit avec le saut hérité selon le périmètre C-001. Pose le minimum nécessaire pour D-001, avec un retour de test temporaire. »

**Terminé quand** clavier et manette produisent les mêmes actions, avec un seul événement d’interaction par pression. **Ressource** [R3](#ressources).

## D — Rendre l’observation jouable

### D-001 · Cibler et examiner un objet [ ]

**Tutoriel du ticket** — [Interaction simple 100 % Blueprint — Leeranger, FR](https://www.youtube.com/watch?v=bZZaezfx9vs). Si tu as le template Leeranger, regarde d’abord la vidéo incluse et identifie son interface `BPI_Interact` et son acteur d’exemple. [MakeCodeSimple, épisode 3 — interaction avec un objet](https://www.youtube.com/watch?v=eRwDfVEF9ak) donne un second exemple. Applique le principe à tes deux cubes et vérifie la portée et l’obstruction.

**Dyllan** — Dans la rue, place un cube visible et un second derrière un mur pour le test. Joue, vise chaque cube à différentes distances et tourne la caméra. Vérifie le libellé « Examiner ».

**Prompt Claude** — « D-001. Fais la version minimale d’une interface Blueprint d’interaction, d’un rayon depuis la caméra avec distance et occlusion, et d’une invite UMG contextuelle. L’invite disparaît hors portée, derrière une obstruction et quand le joueur détourne la caméra. Utilise les actions C-002. Donne-moi comment créer un acteur de test à partir du Blueprint. »

**Terminé quand** seul l’acteur visible et à portée annonce une action, et l’interaction ne traverse pas le mur. **Ressources** [R4, R5](#ressources).

### D-002 · Indice de la rue et retour d’observation [ ]

**Tutoriel du ticket** — [MakeCodeSimple, épisode 40 — invite d’interaction](https://www.youtube.com/watch?v=sk-vgs6SuQs). Reprends seulement l’apparition et la disparition de l’invite. Branche-la sur ton indice et utilise la même interaction que D-001 pour produire une confirmation visible une seule fois. Le [tutoriel Trace, interface et UMG](https://dev.epicgames.com/community/learning/tutorials/xdwZz/prototyping-a-reusable-interaction-system-in-unreal-engine) est annoncé pour UE 5.7 à 5.9.

**Dyllan** — Place un indice sur la route entre le départ et Amat. Utilise un objet simple avec une silhouette identifiable. En jeu, repère-le en maintenant Observation, puis examine-le. Vérifie que le passage latéral reste reconnaissable par l’architecture et l’éclairage.

**Prompt Claude** — « D-002. Crée un point d’observation configurable qui devient visible en mode Observation à portée. L’examen affiche un retour court et inscrit l’état d’indice trouvé une fois par partie. Pour un indice de mémoire, utilise un accent bleuté et une forme ou un texte lisible sans la couleur. Réinitialise cet état au redémarrage complet. »

**Terminé quand** le joueur distingue le repérage de l’examen, obtient une confirmation unique et comprend le chemin sans marqueur flottant permanent. **Ressources** [R4, R5](#ressources).

## E — Fuir et se cacher

### E-001 · Bascule et garde en patrouille [ ]

**Tutoriel du ticket** — [Ali Elzoheiry, épisode 2 — Patrolling & States](https://www.youtube.com/watch?v=WFV5IewGks8) pour comprendre la ronde et les points de passage. La vidéo utilise un Behavior Tree. Pour l’implémentation StateTree du backlog, prends le `Move To` et le schéma d’IA dans [Your First 60 Minutes with StateTree](https://dev.epicgames.com/community/learning/tutorials/lwnR/unreal-engine-your-first-60-minutes-with-statetree). Teste d’abord deux points de patrouille.

**Dyllan** — Au carrefour, place un déclencheur, une source sonore temporaire si disponible, deux points de patrouille et un `Nav Mesh Bounds Volume` autour de la zone. Vérifie la surface de navigation avec `P` dans le viewport. Regarde la ronde depuis chaque branche.

**Prompt Claude** — « E-001. Câble le passage au carrefour pour modifier une fois le signal de scène et l’objectif de fuite. Ajoute un garde mannequin avec un AI Controller et une patrouille entre les points posés, via NavMesh et StateTree si utilisable. Expose la vitesse. Teste la patrouille seule. »

**Terminé quand** le signal d’attaque arrive une fois et le garde effectue trois rondes sans blocage. **Ressources** [R5, R6](#ressources).

### E-002 · Détection, perte de vue et retour à la ronde [ ]

**Tutoriel du ticket** — [Ali Elzoheiry, épisode 3 — Perception](https://www.youtube.com/watch?v=gsyZdKYAT_4). Regarde la configuration de la vue et la lecture des événements de perception. Câble la perte de vue et le retour dans ton StateTree avec le [tutoriel Epic StateTree](https://dev.epicgames.com/community/learning/tutorials/lwnR/unreal-engine-your-first-60-minutes-with-statetree). L’audition et les distractions restent des extensions.

**Dyllan** — Entre dans le champ du garde, coupe sa vue avec un mur, puis refais le test accroupi. Ajuste les couvertures et la durée de la fenêtre de réaction en regardant la scène à hauteur de joueur.

**Prompt Claude** — « E-002. Branche AI Perception pour la vue du garde. Fais Patrouille → Alerte/Poursuite → Retour après perte de vue, avec délai et dernière position réglables. Ajoute un retour visuel lisible qui distingue la détection de la poursuite. Expose distance et délai. Garde audition, distraction et recherche avancée pour une itération ultérieure. »

**Terminé quand** une exposition déclenche la poursuite, un écran opaque permet de semer le garde, et les deux routes sont passables. **Ressource** [R6](#ressources).

### E-003 · Échec et reprise de la fuite [ ]

**Tutoriel du ticket** — [Leeranger, épisode 1 — Santé, Game Over & HUD](https://www.youtube.com/watch?v=qjLlkxod44I). Cible le lien entre l’échec et l’interface. Dans Amarante, utilise la capture par le garde comme déclencheur et fais reprendre au dernier repère. Vérifie séparément le retour du contrôle et la remise à zéro du garde.

**Dyllan** — Pose le repère de reprise avant le carrefour. Provoque trois captures, puis réussis le trajet. Regarde si la porte, le garde et l’état de l’indice reviennent comme prévu.

**Prompt Claude** — « E-003. Déclenche un échec lisible si le garde rattrape le joueur. Au bouton Reprendre, replace le joueur au point de reprise et réinitialise alerte, ronde et interface transitoire. Préserve l’état de l’indice et la décision de porte si le dialogue G-001 existe. Au redémarrage complet, efface ces deux états. Utilise un état de session simple en mémoire. »

**Terminé quand** trois captures et reprises successives rendent le contrôle sans état résiduel, et le joueur peut terminer par l’une ou l’autre voie dans le noyau. **Ressources** [R5, R6](#ressources).

## F — Madeleine, chute et réveil

### F-001 · Madeleine et perte de contrôle [ ]

**Tutoriel du ticket** — [Faire un plan cinématique pas à pas — cours UE 5.6](https://dev.epicgames.com/community/learning/tutorials/maXB/step-by-step-making-a-cinematic-shot-in-unreal-engine-5-6) pour créer une Level Sequence et placer ses premières clés. Puis [jouer une cinématique depuis un Blueprint — Epic UE 5.8](https://dev.epicgames.com/documentation/unreal-engine/play-cinematics-from-blueprints-in-unreal-engine?lang=en-US) pour la déclencher en entrant à la Madeleine et rendre les commandes en sortie.

**Dyllan** — Pose trois mannequins ou silhouettes pour Vidal, Amat et Dolça. Marque une séparation par un volume représentatif, puis place la sortie vers la rue. Dans Sequencer, crée une piste simple pour prévisualiser la séparation. Vérifie que le cadrage rend le geste compréhensible à hauteur d’Aëlya.

**Prompt Claude** — « F-001. Branche le volume d’entrée de la Madeleine à une séquence unique, avec déplacement brièvement limité puis contrôle rendu à la sortie. Prévois le passage sans QTE, avec fondu, texte ou son si la séquence bloque. Garde la caméra à l’épaule si la scène se lit ainsi. »

**Terminé quand** les deux routes lancent la même scène, la séparation familiale est visible et le joueur ressort sans perdre ses commandes. **Ressource** [R7](#ressources).

### F-002 · Regard de Jacobus, chute et réveil [ ]

**Tutoriel du ticket** — Reprends [le cours vidéo de plan cinématique UE 5.6](https://dev.epicgames.com/community/learning/tutorials/maXB/step-by-step-making-a-cinematic-shot-in-unreal-engine-5-6) pour cadrer et chronométrer le regard, puis utilise [les événements Sequencer — Epic UE 5.8](https://dev.epicgames.com/documentation/unreal-engine/trigger-level-blueprint-events-from-sequencer-in-unreal-engine?lang=en-US) pour comprendre le passage de la séquence au gameplay. Le test d’Amarante reste le regard, le noir et la reprise au repère d’hospice.

**Dyllan** — Pose le mannequin blanc à distance, un volume pour la poutre et le point de réveil. Depuis la vue de jeu, vérifie que le moine reste visible environ deux à trois secondes et hors du passage. Place une lumière plus calme dans l’espace de réveil.

**Prompt Claude** — « F-002. Relie sortie de la Madeleine, point de vue de Jacobus, chute, écran noir et transfert au repère de réveil. Le regard reste bref et le moine hors d’atteinte. Dans le noyau, déclenche la chute par un volume après le regard. Expose un événement de fin de confrontation pour que G-004 puisse appeler la même suite. Empêche les doubles déclenchements. »

**Terminé quand** le joueur voit la cause de la chute, retrouve le contrôle à l’hospice et ne redéclenche aucune scène en reculant. **Ressources** [R5, R7](#ressources).

### F-003 · Souvenir jouable et fin relançable [ ]

**Tutoriel du ticket** — [MakeCodeSimple, épisode 40 — invite d’interaction](https://www.youtube.com/watch?v=sk-vgs6SuQs) pour le retour à l’examen du repère. [Première interface avec UMG](https://dev.epicgames.com/community/learning/tutorials/72wz/build-your-first-interface-in-unreal-engine-with-umg) pour afficher le texte et créer le bouton Recommencer. Réutilise le point d’observation testé en D-002 et vérifie que le fragment ne se répète pas dans une même partie.

**Dyllan** — Place un repère sensoriel à portée au réveil. Teste Observation avant la chute puis dans l’hospice. Fais lire le retour à un joueur et demande-lui ce qu’Aëlya a perdu. Termine puis recommence une partie complète.

**Prompt Claude** — « F-003. Au réveil, montre que l’Observation active ne répond plus comme avant, avec un retour contextuel à la première tentative. Fais écho à l’indice ou à un son de la rue avec un bref souvenir déclenché par l’examen du repère au réveil. Réutilise D-002 autant que possible, avec un filet de fin accessible si le joueur ne trouve pas l’objet. Termine sur l’amnésie à l’hospice, sans lancer l’Acte I. Le bouton Recommencer recharge la carte et remet les états à zéro. »

**Terminé quand** le joueur déclenche le fragment une seule fois, peut expliquer la perte et rejoue depuis le début. Le souvenir sensoriel à l’hospice est ici une adaptation courte de la V3. **Ressources** [R4, R5, R7](#ressources).

## G — Compléter la cible du GDD

Ouvre ces tickets après le parcours complet du minimum, le test I-001 et une build Windows jouable. Priorité au dialogue et à sa conséquence, puis à l’événement de la Madeleine. G-002 est une amélioration de la fuite qui peut attendre le QTE. G-004 vient en dernier.

### G-001 · Amat, deux réponses et une conséquence [ ]

**Tutoriel du ticket** — [MakeCodeSimple, épisode 41 — Dialogue System](https://www.youtube.com/watch?v=s648Md4SXy8). Regarde l’ouverture du dialogue par interaction et la bifurcation de la conversation. Pour Amat, connecte les deux boutons à l’état de la porte et joue chaque conséquence au carrefour. Les quêtes et le framework complet peuvent attendre.

**Dyllan** — Place Amat près de la porte dans la cour. Fais un signe visuel pour l’état barré et l’état ouvert. Joue deux parties. À chaque fois, observe la réaction immédiate, puis suis le passage correspondant au carrefour.

**Prompt Claude** — « G-001. Réutilise l’interaction de D-001 pour Amat. Il dit “Père dit de barrer la porte de la cour. Mais les voisins passent toujours par là…” Réponses du GDD : “Fais ce que dit ton père. Barre-la, c’est plus sûr.” et “Laisse-la ouverte. Il faut nous entraider.” Pilote les repères et la collision de la porte avec un booléen, avec un retour local simple. Barrée, grand-rue. Ouverte, raccourci des cours. Fais converger les deux parcours au parvis. Si l’interaction est ignorée, grand-rue disponible par défaut. Rends la main après sélection et vérifie le focus clavier et manette. Garde la décision après Reprendre et efface-la avec Recommencer. »

**Terminé quand** les deux réponses changent un détail visible puis le chemin réellement accessible. Le joueur qui ignore Amat peut aussi finir. **Ressources** [R4, R5](#ressources).

### G-002 · Esquive courte pour la fuite [ ]

**Tutoriel du ticket** — [Gorka Games, épisode 12 — Target Lock and Dodge Roll](https://www.youtube.com/watch?v=VNRUdCEYl68). Cible le passage sur l’esquive et son déclenchement. Garde la caméra et le déplacement d’Amarante. Fais le test près d’un mur et valide la fin de l’esquive avant d’enchaîner.

**Dyllan** — Prépare un passage avec un obstacle bien visible. Teste une esquive en mouvement, à l’arrêt et près d’un mur. Ajuste distance et récupération dans le Blueprint avec les champs exposés.

**Prompt Claude** — « G-002. Ajoute une esquive courte dans la direction du déplacement, avec volume de collision respecté et récupération réglable. Utilise une commande libre sur clavier et manette et affiche-la au bon moment. La course seule doit encore permettre de finir les deux voies. »

**Terminé quand** l’esquive est lisible, le joueur ne traverse pas un mur, et la récupération lui rend les commandes. **Ressources** [R1, R3](#ressources).

### G-003 · Tenir la main de Dolça [ ]

**Tutoriel du ticket** — [Introduction à Enhanced Input — Unreal Engine](https://www.youtube.com/watch?v=TiDo_J4VOFA) pour la création de l’action. Le [déclencheur Hold — Epic UE 5.8](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/EnhancedInput/UInputTriggerHold) précise la durée de maintien. Mets le même geste au service de F-001, puis teste maintien, relâchement et bascule dans la scène.

**Dyllan** — Place Dolça dans le champ du joueur et règle la durée de lecture de « Tenir la main ». Essaie la commande en maintien, en bascule et en l’ignorant. Vérifie que la scène garde le rythme et que la sortie reste possible.

**Prompt Claude** — « G-003. Ajoute à F-001 une seule action maintenir pour tenir la main de Dolça, avec variante bascule et invite lisible. Tant que la scène joue, limite le déplacement selon F-001. S’il relâche ou ignore la commande, donne un retour différent et laisse la scène atteindre la même fin. Rends les commandes en sortie et en reprise. »

**Terminé quand** chaque variante se termine, le joueur distingue maintien et relâchement et comprend que la séparation est scénarisée. **Ressources** [R3, R5, R7](#ressources).

### G-004 · Épée au sol et combat de base [ ]

**Tutoriel du ticket** — [Gorka Games, épisode 9 — Combat](https://www.youtube.com/watch?v=sWpENaVGj2M) pour le lien entre commande et attaque. Essaie également `Lvl_Combat`, la variante Epic déjà présente dans le projet. Pour Amarante, réduis le montage à un ramassage, une attaque et trois touches, avec la sortie de secours du ticket. [Documentation du modèle Combat](https://dev.epicgames.com/documentation/en-us/unreal-engine/third-person-template-in-unreal-engine).

**Dyllan** — Place une forme qui représente l’épée au pied du pilier et un mannequin pour le ribaud. En jeu, repère l’épée, ramasse-la, puis teste trois touches à bonne distance et un coup hors portée. Vérifie que le regard de Jacobus puis la chute arrivent au bon moment.

**Prompt Claude** — « G-004. Ajoute un ramassage via D-001 et un seul type d’attaque, contre le ribaud uniquement. Trois coups distincts à portée font céder la confrontation. Aucun doublon de dégâts pour une frappe. Termine via l’événement commun de F-002. Préserve une variante sans combat où le passage déclenche la chute, et documente comment la sélectionner pour la build de secours. »

**Terminé quand** le joueur comprend le ramassage et les trois touches, puis atteint la même fin avec la variante de secours. **Ressources** [R3, R4, R7](#ressources).

## H — Lisibilité et ambiance

### H-001 · Pause, commandes et accessibilité du parcours [ ]

**Tutoriel du ticket** — [Série Menus UE5 — Leeranger, FR](https://leeranger.com/pages/series-youtube-unreal-engine), rubrique « Créer des menus complets », pour la pause et la navigation clavier/manette. La [référence Enhanced Input d’Epic](https://dev.epicgames.com/documentation/en-us/unreal-engine/input-overview-in-unreal-engine) complète pour le remappage. Dans Amarante, teste d’abord ouverture de la pause, focus et restitution du contrôle.

**Dyllan** — Joue au clavier AZERTY puis à la manette. Ouvre la pause en exploration, après une capture et au réveil. Vérifie focus, contraste, durée de lecture et retour au jeu. Essaie les invites sans le son et teste un changement de touche.

**Prompt Claude** — « H-001. Fais une pause UMG minimale Reprendre, Recommencer, Quitter. Harmonise les invites d’action et le retour d’échec. Expose taille des sous-titres ou textes, sensibilité de caméra, remappage des actions essentielles et maintien/bascule pour Observation et, quand présent, le QTE. Utilise focus clavier/manette et Enhanced Input. Garde le périmètre aux actions jouables et vérifie que les réglages d’entrée survivent à une reprise et à une relance si tu les persistes. »

**Terminé quand** les deux périphériques permettent de finir et de naviguer dans les menus. Un réglage modifié se reflète dans l’invite. Ni un son ni une couleur seuls ne sont nécessaires pour comprendre la prochaine action. **Ressources** [R3, R5, R9](#ressources).

### H-002 · Une passe d’ambiance réversible [ ]

**Tutoriel du ticket** — Reprends la vidéo [The Blockout — UNF Games](https://www.youtube.com/watch?v=6X7wFPo7FmU) pour préserver les silhouettes lisibles, puis adapte le [guide d’éclairage et d’effets UE 5.8 d’Epic](https://dev.epicgames.com/documentation/en-us/unreal-engine/how-to-add-lighting-and-effects-to-a-scene) au carrefour ou à la Madeleine. Compare une capture avant/après depuis la vue joueur et vérifie que le garde et le passage se lisent toujours.

**Dyllan** — Compare d’abord lumière, couleurs et volumes natifs sur le carrefour ou la Madeleine. Si le lieu manque de lisibilité, choisis dans les assets déjà disponibles un seul pack dont tu as vérifié les conditions d’usage, adapté au lieu. Teste un petit groupe de meshes dans la carte de test avant de l’intégrer en décor. Joue les deux voies après l’ajout.

**Prompt Claude** — « H-002. Sur mes captures, relève ce qui améliore l’orientation et ce qui masque le garde ou le passage. Si je fournis des preuves de références et collisions autorisées, vérifie que la carte ne dépend que du décor retenu. Donne les réglages à appliquer manuellement pour retrouver le passage et la silhouette du garde. »

**Terminé quand** la direction du trajet se lit mieux, les collisions et alertes sont inchangées en jeu et le build passe. Si ces critères sont déjà atteints en greybox, note H-002 comme facultatif écarté. **Ressources** [R2, R7, R8](#ressources).

## I — Jouer, corriger et rendre

### I-001 · Playtest du parcours et noyau certifiable [ ]

**Tutoriel du ticket** — [Packaging Your Project — Unreal Engine](https://www.youtube.com/watch?v=-OyVWhP2ekk) pour préparer l’exécutable à donner. Pour la conduite du test, utilise les critères déjà écrits dans cette fiche et chronomètre un premier parcours sans aide. La vidéo couvre la build, la fiche couvre le protocole.

**Dyllan** — Package une première build du parcours entier. Fais jouer au moins une personne sans donner les commandes oralement. Note durée, indice trouvé, voie choisie, détection/reprise et compréhension du réveil. Demande « Quel était ton objectif ? » et « Qu’est-ce qu’Aëlya a perdu ? ». Rejoue toi-même l’autre branche et les deux périphériques.

**Prompt Claude** — « I-001 en diagnostic. Prépare une fiche d’une page à partir de ces scénarios. À partir des notes et journaux que je fournis, classe les problèmes dans blocage, compréhension et finition. Propose un seul correctif ciblé à valider par un nouveau test, avec ticket et reproduction. »

**Terminé quand** un joueur extérieur trouve un indice, traverse, atteint le réveil et sait recommencer sans guidage oral. La build démontre les trois mécaniques du noyau. Note la durée mesurée et corrige la lisibilité ou le rythme si le parcours s’éloigne du créneau 5–6 minutes. **Ressources** [R5, R8](#ressources).

### I-002 · Candidate Windows et régression [ ]

**Tutoriel du ticket** — Revois [Packaging Your Project — Unreal Engine](https://www.youtube.com/watch?v=-OyVWhP2ekk) pour le paquet final, puis contrôle la carte par défaut et le journal selon le [guide Epic UE 5.8](https://dev.epicgames.com/documentation/en-us/unreal-engine/packaging-your-project). Rejoue la liste de régression depuis le dossier extrait.

**Dyllan** — Package la version retenue dans un nouveau dossier et lance-la hors éditeur. Teste les deux voies, l’échec et la reprise, pause, fin et trois redémarrages. Rejoue au moins une partie avec l’autre périphérique. Si le dialogue est actif, vérifie les deux choix et l’ignorance du PNJ.

**Prompt Claude** — « I-002. Contrôle les réglages de packaging, la carte cuisinée et les dépendances de la candidate. Analyse les journaux fournis et donne un verdict distinct pour compilation, lancement et scénarios réellement testés. Indique si une option G doit être retirée pour restaurer la build jouable. »

**Terminé quand** une installation extraite dans un dossier neuf s’ouvre, se joue et se relance. Les résultats et la configuration sont consignés. **Ressource** [R8](#ressources).

### I-003 · Captures, vidéo et dossier de certification [ ]

**Tutoriel du ticket** — [Enregistrer un jeu dans OBS — tutoriel vidéo](https://www.youtube.com/watch?v=lavMNgYb2yI) et [guide officiel OBS Game Capture](https://obsproject.com/kb/game-capture-setup-guide). Sélectionne la fenêtre de la build, valide 15 secondes d’image et de son, puis enregistre le parcours et relève les temps des preuves demandées.

**Dyllan** — Enregistre avec OBS un parcours continu de la build. Capture le repérage et l’examen de l’indice, les deux voies et l’alerte/reprise, puis le souvenir et la fin. Prends aussi une capture du HUD en jeu et des Blueprints que tu sais expliquer. Prépare la build et une courte fiche commandes, version et mécaniques démontrées.

**Prompt Claude** — « I-003. Relis les preuves que je fournis et prépare l’index mécanique → ticket → résultat attendu → capture ou passage vidéo. Distingue les résultats mesurés et les lacunes. Ajoute les options réellement présentes. Vérifie la correspondance avec la grille de certification que je te fournis, sans inventer de conformité ni déposer le dossier. »

**Terminé quand** chacune des trois mécaniques peut être vérifiée avec une preuve et une autre personne peut lancer l’exécutable en suivant la fiche. Dyllan prononce le verdict final.

## Ressources

Commence par le **tutoriel du ticket actif**. Regarde le passage utile, reproduis le geste sur ton objet ou ta carte de test et joue le critère « Terminé quand ». Les repères R1 à R9 ci-dessous servent de références complémentaires.

Playlists principales : [Leeranger · RPG UE 5.6, en français](https://www.youtube.com/playlist?list=PL8hhU9oNR0aiOlPyqJ-lI1pP0ecYw4mxX), [Gorka Games · RPG UE5](https://www.youtube.com/playlist?list=PLiSlOaRBfgkcPAhYpGps16PT_9f28amXi) et [MakeCodeSimple · RPG UE5](https://www.youtube.com/playlist?list=PLSlqYLeUnVzAwJas9ayXZSMKCWV7rdGrB).

Si tu utilises le [Third-Person Template de Leeranger](https://leeranger.com/products/ue5-third-person-template-enhanced-input-interaction), commence par sa vidéo de prise en main incluse. La fiche annonce UE 5.6.1 ou version ultérieure compatible. Le projet exact de la playlist RPG et un test du template sous 5.8.4 restent à confirmer. Dans une copie ouverte sous 5.8.4, vérifie déplacement, caméra et interaction avec un objet avant de réutiliser des Blueprints.

Pour une page Epic qui s’ouvre sur une version plus récente, sélectionne **5.8** dans la documentation. Pour un épisode tourné sous une autre version d’UE5, garde le principe et vérifie les menus, les nœuds ou les dénominations dans ton éditeur.

- **R1 · Prise en main.** [Your First Hour in Unreal Engine 5.7 — vidéo](https://www.youtube.com/watch?v=b37Z9l-_g7c) pour les gestes de base de l’éditeur. [Référence Epic des modèles Unreal 5.8](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-templates-reference) pour Third Person.
- **R2 · Greybox.** [Project Setup and Level Blockout — guide Epic UE 5.8](https://dev.epicgames.com/documentation/unreal-engine/designer-01-project-setup-and-level-blockout-in-unreal-engine?lang=en-US), sections relatives à l’échelle et aux formes simples.
- **R3 · Commandes.** [Introduction to Enhanced Input Action Mapping — vidéo Unreal Engine](https://www.youtube.com/watch?v=TiDo_J4VOFA), exercice sur Input Actions et Mapping Contexts. Reprends les noms du ticket dans Amarante.
- **R4 · Interaction.** [Prototyping a Reusable Interaction System — tutoriel annoté 5.7–5.9](https://dev.epicgames.com/community/learning/tutorials/xdwZz/prototyping-a-reusable-interaction-system-in-unreal-engine). Garde le rayon, l’interface, l’invite et une primitive à la place des assets de l’exercice.
- **R5 · Interface.** [Your First 5 Minutes in UMG — vidéo intégrée au tutoriel](https://dev.epicgames.com/community/learning/tutorials/72wz/build-your-first-interface-in-unreal-engine-with-umg). Le tutoriel utilise 5.6 et les gestes montrés sont la création d’un Widget Blueprint, l’ajout de texte et son affichage. Vérifie les libellés dans 5.8.
- **R6 · Garde.** [Basic Navigation](https://dev.epicgames.com/documentation/en-us/unreal-engine/basic-navigation-in-unreal-engine), [AI Perception](https://dev.epicgames.com/documentation/en-us/unreal-engine/ai-perception-in-unreal-engine) et [Your First 60 Minutes with StateTree](https://dev.epicgames.com/community/learning/tutorials/lwnR/unreal-engine-your-first-60-minutes-with-statetree) pour NavMesh, vue du garde et transitions. Sur le tutoriel StateTree, reprends le principe de la patrouille et des événements de perception. Vérifie les noms de schéma dans 5.8.
- **R7 · Séquences.** [Sequencer Basics — UE 5.8](https://dev.epicgames.com/documentation/en-us/unreal-engine/how-to-make-movies-in-unreal-engine) et [Cinematics and Sequencer](https://dev.epicgames.com/documentation/unreal-engine/cinematics-and-movie-making-in-unreal-engine), création d’une séquence, pistes, lecture et déclenchement depuis le gameplay.
- **R8 · Build.** [Packaging Your Project — guide Epic UE 5.8](https://dev.epicgames.com/documentation/unreal-engine/packaging-your-project?lang=en-US), `Game Default Map`, configuration Windows, lancement de l’exécutable et journal d’erreurs.
- **R9 · Réglages des commandes.** [Input Overview — documentation Epic](https://dev.epicgames.com/documentation/en-us/unreal-engine/input-overview-in-unreal-engine), section Enhanced Input. Rouvre sur 5.8 avant de choisir les nœuds Blueprint du remappage.

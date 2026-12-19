# Amarante — Backlog du prototype de certification

Version : 1.0  
Date : 24 novembre 2026  
Statut : **Historique du 24 novembre 2026**  
Moteur : Unreal Engine 5.8.4

Le [backlog de production du 29 novembre](Prototype-Production.md) fournit l’ordre actuel, les actions manuelles, les prompts et les critères de fin. Les identifiants ci-dessous se rapportent à la version historique. Le Planning Amarante conserve les dates et la capacité. Le GDD et le LDD conservent le design et le récit.

## Légende

- **H** : action manuelle réalisée par Dyllan dans Unreal.
- **C** : action réalisée par Claude Code avec Unreal MCP et VibeUE.
- **M** : action mixte ; Claude prépare ou câble, Dyllan place, règle ou valide.
- **V** : validation humaine obligatoire.
- `[ ]` à faire, `[~]` en cours, `[x]` terminé, `[!]` bloqué.
- **CORE** : indispensable au rendu.
- **OPTION** : supprimable sans empêcher le rendu.

## Règles du workflow

1. Une seule fiche est active à la fois.
2. Une fiche suit `READY → IN_PROGRESS → TECH_PASS → HUMAN_PASS → DONE`.
3. Codex prépare la fiche, les décisions et le prompt de mission.
4. Claude lit `AGENTS.md`, `CLAUDE.md`, ce backlog, la fiche active et `Docs/AI/Relais-Codex-Claude.md`.
5. Claude utilise Unreal MCP et VibeUE pour les maps, Blueprints et assets. Il ne lit ni ne modifie directement les fichiers `.uasset` ou `.umap`.
6. Toute action **H** est réalisée par Dyllan. Claude peut fournir les étapes exactes et vérifier ensuite.
7. Dyllan et Claude ne modifient jamais simultanément la même map ou le même Blueprint.
8. Une seule instance Unreal travaille sur le projet.
9. Avant chaque mission : état Git, travail préexistant et point de retour sont consignés.
10. Après chaque mission : compilation, test ciblé, preuve moteur, rapport Markdown et commit limité au ticket.
11. Claude s'arrête devant une décision structurante, un travail Git inattendu ou un besoin hors périmètre.
12. Le ticket suivant ne commence qu'après mise à jour du relais Markdown.
13. Aucun framework générique n'est créé pour le jeu complet. Chaque solution sert la tranche jouable de cinq à six minutes.

## Communication Codex ↔ Claude

- Relais vivant : `Docs/AI/Relais-Codex-Claude.md`.
- Fiches exécutables : `Docs/Specs/<ID>-<nom>.md`.
- Rapports : `Docs/Reports/<ID>-report.md`.
- Codex écrit : intention, périmètre, décisions validées, actions H/C/M, critères d'acceptation et prochaine mission autorisée.
- Claude écrit : état Git observé, assets modifiés, tests réellement exécutés, preuves, limites, blocages et prochaine action proposée.
- Dyllan écrit ou dicte : décisions, résultat des manipulations humaines et verdict de feeling.
- Un chat n'est jamais la seule preuve d'une décision ou d'un résultat.

## Socle actuel à préserver

| Élément | État |
| --- | --- |
| Projet | Blueprint uniquement, aucun dossier `Source` |
| Référence technique | `/Game/ThirdPerson/Lvl_ThirdPerson` |
| Maps existantes | `L_Prototype_Tutorial`, `L_Prototype_Hospice`, `L_Test_Assets` |
| Map de production | `L_Prototype_Certification`, créée manuellement, non commitée au dernier contrôle |
| Greybox documenté | Tutoriel et hospice validés techniquement le 8 octobre 2026 |
| Personnage | Third Person Template |
| Git | Branche `main`, commit initial `6387a45` |
| Accès agent | `unreal-mcp` et VibeUE 5.0 configurés |
| Cible | Windows, clavier/souris prioritaire, manette à vérifier |

## Fonctionnalités Unreal à privilégier

| Besoin | Système Unreal |
| --- | --- |
| Contrôles | Enhanced Input |
| Interaction | Blueprint Interface, Actor Component, Line Trace |
| Interface | UMG |
| Garde | NavMesh, AI Controller, AI Perception, StateTree |
| Déclencheurs narratifs | Trigger Volumes, Blueprint Interfaces, Level Sequencer |
| Données répétées | Data Assets ou Data Tables seulement si plusieurs instances le justifient |
| États partagés | Enum/Struct ; Gameplay Tags seulement si plusieurs systèmes les consomment |
| Réinitialisation | GameMode, PlayerController et reset ciblé |
| Vérification | PIE, Functional Tests rentables, captures VibeUE, build Windows |
| Maps | Outils Unreal/VibeUE et External Actors existants |

Hors périmètre par défaut : Gameplay Ability System, CommonUI, Mass, inventaire générique, système de quêtes complet et BitpartAI comme dépendance centrale.

## Porte globale du prototype

Le prototype est livrable quand :

- une personne extérieure peut lancer, commencer, terminer et recommencer ;
- le parcours dure environ cinq à six minutes sans explication orale ;
- les trois couches sont lisibles : vie avant, attaque et fuite, Madeleine et chute ;
- au moins trois mécaniques sont démontrées : observation, furtivité à plusieurs voies, souvenir et capacités perdues ;
- les commandes et retours indispensables sont compréhensibles ;
- aucune erreur bloquante ne subsiste après relance ;
- une build Windows et une vidéo OBS prouvent le fonctionnement ;
- Dyllan prononce le PASS feeling et le PASS certification.

## Lot A — Adoption et sécurité

| ID | État | Prio | Resp. | Action | Terminé si |
| --- | --- | --- | --- | --- | --- |
| A-001 | [~] | CORE | M | Ouvrir, inspecter et sécuriser `L_Prototype_Certification` sans la recréer | La map se rouvre et possède un commit de sécurité limité |
| A-002 | [ ] | CORE | M | Confirmer Startup Map, Game Default Map, GameMode, Pawn, Controller et HUD | Play ouvre la bonne map avec le bon personnage trois fois |
| A-003 | [ ] | CORE | C | Classer les plugins en requis, test, outil éditeur ou candidat à désactivation | Aucun plugin n'est désactivé sans décision |
| A-004 | [ ] | CORE | C | Faire un premier smoke test de packaging Windows | Une build démarre ou un blocage reproductible est isolé |

## Lot B — Colonne vertébrale et zones

| ID | État | Prio | Resp. | Action | Terminé si |
| --- | --- | --- | --- | --- | --- |
| B-001 | [ ] | CORE | H+C | Organiser `ZONE_01_VieAvant`, `ZONE_02_AttaqueFuite`, `ZONE_03_MadeleineChute` | Les trois zones sont lisibles dans le viewport et l'Outliner |
| B-002 | [ ] | CORE | M | Créer un parcours continu, corriger collisions, chutes et passages étroits | Le personnage termine sans commande spéciale ni blocage |
| B-003 | [ ] | CORE | H | Construire deux voies obligatoires dans la poterne, troisième voie seulement si lisible | Chaque voie rejoint le même objectif |
| B-004 | [ ] | CORE | M | Créer les `ANCHOR_CERT_*` pour départ, transitions, garde, souvenir et fin | Aucun futur système ne dépend de coordonnées codées en dur |
| B-005 | [ ] | CORE | V | Jouer cinq parcours et valider orientation, échelle, rythme et durée brute | Dyllan prononce HUMAN_PASS ou ouvre une correction ciblée |

Les maps sources et tous les `ANCHOR_TUT_*` restent intacts.

## Lot C — Joueur et contrôles

| ID | État | Prio | Resp. | Action | Unreal | Terminé si |
| --- | --- | --- | --- | --- | --- | --- |
| C-001 | [ ] | CORE | C | Créer un Character Amarante seulement si le template doit diverger | Character BP, GameMode | Pawn, Controller et GameMode sont identifiés et compilent |
| C-002 | [ ] | CORE | H+C | Créer/vérifier Move, Look, Jump, Interact, Crouch, Pause et Restart | Enhanced Input | Aucune touche n'a deux usages contradictoires |
| C-003 | [ ] | CORE | V | Régler vitesse, accélération, rotation, caméra et saut | Character Movement | Dyllan valide le feeling dans les trois zones |
| C-004 | [ ] | CORE | M | Ajouter accroupissement et état de mouvement lisible par l'IA | Character Movement | Accroupissement et retour debout sont fiables |

## Lot D — Interaction et observation

| ID | État | Prio | Resp. | Action | Unreal | Terminé si |
| --- | --- | --- | --- | --- | --- | --- |
| D-001 | [ ] | CORE | C | Définir disponibilité, libellé et exécution d'une interaction | Blueprint Interface | Un objet répond au contrat sans cast spécifique |
| D-002 | [ ] | CORE | C | Détecter la cible depuis la caméra | Actor Component, Line Trace | La bonne cible est stable et filtrée |
| D-003 | [ ] | CORE | H+C | Créer `IA_Interact`, lier `E`, puis câbler l'exécution | Enhanced Input | Une pression produit un seul événement |
| D-004 | [ ] | CORE | C | Afficher touche et action dans une zone stable | UMG | L'invite est lisible en 1920×1080 |
| D-005 | [ ] | CORE | C | Créer `BP_ObservationPoint` configurable et observé une seule fois | Blueprint, données exposées | Un indice donne un retour visible et mémorise son état |
| D-006 | [ ] | CORE | H | Placer et cadrer les indices indispensables | Editor placement | Dyllan trouve et comprend le premier indice sans aide |

## Lot E — Furtivité et garde

| ID | État | Prio | Resp. | Action | Unreal | Terminé si |
| --- | --- | --- | --- | --- | --- | --- |
| E-001 | [ ] | CORE | H+C | Placer et vérifier la navigation de la zone 2 | NavMesh | Toutes les voies prévues sont navigables |
| E-002 | [ ] | CORE | C | Créer Character, AI Controller, perception et StateTree du garde | AI Perception, StateTree | Le garde exécute son StateTree |
| E-003 | [ ] | CORE | H+C | Placer deux à quatre points et implémenter la patrouille | Target Points, Move To | La patrouille boucle sans blocage |
| E-004 | [ ] | CORE | C | Implémenter Patrol, Suspicious, Chase, Search et Return | StateTree | Les cinq transitions sont reproductibles |
| E-005 | [ ] | CORE | C | Gérer échec et reprise de la zone | GameMode, checkpoints ciblés | Trois échecs se réinitialisent sans état résiduel |
| E-006 | [ ] | CORE | V | Tester chaque voie et régler perception, vitesses et couvertures | Playtest | Deux voies sont viables et compréhensibles |

## Lot F — Souvenir et capacités perdues

| ID | État | Prio | Resp. | Action | Unreal | Terminé si |
| --- | --- | --- | --- | --- | --- | --- |
| F-001 | [ ] | CORE | H+C | Placer le déclencheur et lancer le souvenir une seule fois | Trigger Volume | Aucun double déclenchement |
| F-002 | [ ] | CORE | V+C | Décider puis représenter les capacités disponibles/perdues | Enum/Struct | Une capacité devient indisponible de façon explicable |
| F-003 | [ ] | CORE | M | Construire la séquence Madeleine et chute | Level Sequencer | La séquence joue, rend la main et ne bloque pas |
| F-004 | [ ] | CORE | C | Informer lors d'une tentative de capacité perdue | UMG/feedback | Le joueur comprend l'indisponibilité |
| F-005 | [ ] | CORE | C | Marquer la fin et réinitialiser tout le prototype | GameMode, reset | Cinq cycles complets se relancent proprement |

## Lot G — Fonctionnalités optionnelles

Ces tickets restent bloqués tant que B à F n'ont pas leur PASS.

| ID | État | Prio | Action | Limite |
| --- | --- | --- | --- | --- |
| G-001 | [!] | OPTION | Dialogue à deux choix | UMG et données simples, aucun framework |
| G-002 | [!] | OPTION | QTE | Une action et une fenêtre temporelle |
| G-003 | [!] | OPTION | Combat de base | Un coup et une conséquence simple |
| G-004 | [!] | OPTION | PNJ Bitpart d'ambiance | Un PNJ en salle test, aucune dépendance CORE |

Ordre de suppression en cas de risque : combat, QTE, dialogue, PNJ Bitpart.

## Lot H — Interface, accessibilité et présentation

| ID | État | Prio | Resp. | Action | Terminé si |
| --- | --- | --- | --- | --- | --- |
| H-001 | [ ] | CORE | C | HUD minimal : interaction, objectif court, furtivité seulement si utile | Aucun HUD permanent inutile |
| H-002 | [ ] | CORE | C | Pause, reprendre, recommencer et quitter | Tous les Input Modes reviennent correctement |
| H-003 | [ ] | CORE | M | Sous-titres, tailles, contraste et durées | Dyllan valide la lisibilité |
| H-004 | [ ] | CORE | M | Vérifier clavier/souris puis manette | Toutes les invites correspondent au périphérique |
| H-005 | [ ] | CORE après gameplay | H | Remplacer seulement les volumes utiles à l'orientation ou au récit | Aucun habillage ne casse le gameplay |
| H-006 | [ ] | CORE après gameplay | M | Ajouter pas, interaction, alerte, souvenir et fin | Les sons sont choisis par Dyllan et câblés proprement |

## Lot I — Validation, build et certification

| ID | État | Prio | Resp. | Action | Terminé si |
| --- | --- | --- | --- | --- | --- |
| I-001 | [ ] | CORE | C | Compiler les Blueprints et créer seulement les tests fonctionnels rentables | Aucun nouveau défaut technique |
| I-002 | [ ] | CORE | V | Playtest interne sans console ni aide | Durée et compréhension sont consignées |
| I-003 | [ ] | CORE | V | Playtest extérieur sans guidage oral | Les blocages réels deviennent des fiches ciblées |
| I-004 | [ ] | CORE | M | Passe finale accessibilité | Sous-titres, contraste, commandes et invites sont vérifiés |
| I-005 | [ ] | CORE | C | Produire et tester la build Windows candidate | Début à fin, quitter et relancer hors éditeur |
| I-006 | [ ] | CORE | M | Préparer captures, Blueprints commentés et vidéo OBS | Au moins trois mécaniques sont prouvées |
| I-007 | [ ] | CORE | V | Verdict final | Technique, compréhension, feeling, build et preuves sont PASS |

## Prochaine séquence autorisée

1. `A-001` — sécuriser la map déjà créée.
2. `A-002` — confirmer map, GameMode et démarrage.
3. `B-001` — Dyllan construit les trois zones avec assistance.
4. `B-002` à `B-005` — parcours et PASS humain du greybox.
5. `C-001` — seulement après validation du parcours.

Le prochain ticket autorisé est **A-001**.

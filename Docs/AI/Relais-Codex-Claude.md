# Relais Codex ↔ Claude — Prototype Amarante

Dernière mise à jour : 29 novembre 2026  
Ticket actif : **A-001 — Point de départ de la map de certification**  
Responsable de la prochaine action : **Dyllan puis Claude**

Ce fichier est le relais vivant entre les sessions. Il ne remplace ni le backlog, ni les fiches, ni les rapports. Il indique seulement l'état utile pour reprendre correctement.

## Sources à lire dans cet ordre

1. `AGENTS.md`
2. `CLAUDE.md`
3. `Docs/Specs/Prototype-Production.md`, préambule et fiche du ticket actif
4. Ce relais et le dernier rapport du ticket s’il existe sous `Docs/Reports`

## État connu

- Projet Unreal : `D:\GameDev\Projects\Unreal\Amarante_AshesAwaken`
- Unreal : 5.8.4
- VibeUE : 5.0
- Branche observée : `main`
- Dernier commit connu : `6387a45`
- Map de production : `/Game/Amarante/Maps/Prototype/L_Prototype_Certification`
- Le journal Unreal du 27 novembre montre le chargement de cette map. Au contrôle du 29 novembre, la map et ses External Actors/Objects sont non suivis par Git. La carte par défaut reste Third Person. Aucun test de build n’a été réalisé pour ce backlog.
- Ce travail appartient à Dyllan et doit être préservé.
- Ne jamais recréer ou supprimer la map pour simplifier une opération.

## Décisions validées

- Le prototype utilise une map de certification distincte.
- Dyllan lance les missions Claude après les étapes manuelles. Il fait les commits et valide le résultat en jeu.
- Les fonctions natives Unreal sont privilégiées.
- Les maps et assets Unreal sont manipulés par Unreal MCP/VibeUE, jamais comme fichiers binaires.
- L'observation, la furtivité à plusieurs voies et le souvenir/capacités perdues forment le noyau.
- Dialogue, QTE et combat complètent la cible GDD après validation du noyau. Bitpart reste hors du périmètre de production.
- Aucun achat. Le greybox utilise d’abord les ressources natives. L’éventuel pack d’environnement intervient au ticket H-002.
- Dyllan conserve les décisions de design, le placement sensible, le réglage du feeling et le verdict humain.

## Travail préexistant à préserver

- `L_Prototype_Tutorial`
- `L_Prototype_Hospice`
- `L_Test_Assets`
- `L_Prototype_Certification`
- Tous les `ANCHOR_TUT_*`
- Les documents `Docs/Prototype-Environments.md` et `Docs/Asset-Audit-Prototype.md`

## Prochaine action humaine

1. Ouvrir `L_Prototype_Certification`.
2. Repérer le PlayerStart, tout enregistrer et rouvrir la carte.
3. Capturer le nom de la carte et l’Outliner.
4. Coller le préambule et le prompt A-001 dans Claude Code. Faire le commit ciblé après contrôle du périmètre.

## Prochaine mission Claude autorisée

Ticket **A-001 en lecture seule**, selon le prompt du backlog de production. Relever la carte, ses fichiers externes et la couverture LFS. Les autres changements Git font partie de l’état initial et restent séparés du point de retour. Le résultat du contrôle peut être consigné sous `Docs/Reports/A-001-report.md`. A-002 s’ouvre après la réouverture de la carte et le point de retour réalisé par Dyllan.

## Résultats

### 30 novembre 2026 : A-001 (ticket ouvert)

- État Git initial : branche `chore/a-001-point-de-retour`, dernier commit `6387a45`, 44 fichiers de la carte préparés, aucun distant. Autres changements laissés à part.
- Map réellement ouverte : `L_Prototype_Certification`.
- Assets/fichiers observés : 28 acteurs, `PlayerStart_Prototype`, base du tutoriel, 28 External Actors et 15 External Objects.
- Modifications effectuées : aucun asset ni Blueprint. Rapport et cette section seulement.
- Tests exécutés : réouverture de la carte (journal et éditeur), empreintes inchangées, 44 pointeurs LFS conformes. Pas de PIE ni de build.
- Captures/preuves : voir `Docs/Reports/A-001-report.md`.
- Résultat : PASS technique. Ticket ouvert.
- Travail humain nécessaire : commit des 44 fichiers préparés, puis contrôle du nombre.
- Décision demandée : verdict de Dyllan sur A-001.
- Prochaine action proposée : après commit et verdict, A-002 sur demande « ticket suivant ».

### 30 novembre 2026 : verdict A-001

- Verdict de Dyllan : A-001 validé.
- Contrôle Git : commit absent, dernier commit `6387a45`, 44 fichiers seulement préparés.
- Travail humain nécessaire : créer le commit avant de fermer A-001.

### 30 novembre 2026 : A-002 BLOQUÉ (ticket ouvert)

- Dyllan reporte le commit A-001 et demande de continuer.
- Deux écritures des cartes de démarrage par VibeUE : succès annoncé, `DefaultEngine.ini` inchangé. Arrêt.
- Pas de PIE. Aucun asset, Blueprint ou réglage modifié sur le disque.
- Détail : `Docs/Reports/A-002-report.md`.

### 30 novembre 2026 : A-002 PASS technique (ticket ouvert)

- Dyllan a réglé les deux cartes de démarrage. Seules ces deux lignes de `Config/` changent.
- Trois PIE conformes, dont un après réouverture de la carte. Déplacement avec W simulé.
- Travail humain : fermer et rouvrir Unreal, jouer, donner le verdict.
- Verdict de Dyllan : A-002 validé. Claude enchaîne sur A-003 (Dyllan demande de l'autonomie).

### 30 novembre 2026 : A-003 BLOQUÉ (ticket ouvert)

- Essai 1 : Live Coding actif. Essai 2 sans compilation de l'éditeur : fichier `AshesAwakenEditor.target` introuvable au cook.
- Aucune build produite. Aucun asset ou plugin modifié.
- Prochaine action : Unreal fermé, relancer le premier essai. Détail : `Docs/Reports/A-003-report.md`.

### 30 novembre 2026 : A-003 PASS technique (ticket ouvert)

- Unreal fermé par Claude à la demande de Dyllan. Build Windows réussie.
- Exécutable lancé et relancé sur la carte de certification, sans ligne `Error:` au journal du jeu.
- Plugins : classement proposé dans le rapport, aucun changement.
- Travail humain : jouer l'exécutable et donner le verdict. Ensuite B-001.
- Verdict de Dyllan : A-003 validé. Claude enchaîne sur B-001.

### 30 novembre 2026 : B-001 PASS technique (ticket ouvert)

- 74 volumes `GB_CERT_*` en trois zones, PlayerStart déplacé. Base du tutoriel préservée.
- Marche automatique en PIE du départ au réveil sans blocage.
- Point de retour : version préparée des 44 fichiers. Ne pas lancer `git add` sur la carte avant le verdict. Aucun commit.
- Travail humain : jouer le parcours et donner le verdict. Ensuite B-002.
- Détail : `Docs/Reports/B-001-report.md`.

### 30 novembre 2026 : B-002 PASS technique (ticket ouvert, B-001 aussi)

- Dyllan reporte ses tests. Deux voies, couvertures et 7 `ANCHOR_CERT_*`.
- Trois marches automatiques par voie sans blocage : A 14,5 s, B 17,6 s. La voie « raccourci » est plus longue : à arbitrer.
- Copie de sauvegarde bloquée par une règle d'interdiction. Point de retour : version préparée dans Git, d'avant B-001.
- Détail : `Docs/Reports/B-002-report.md`. Aucun commit.

### 30 novembre 2026 : C-001 PASS technique (ticket ouvert, B-001 et B-002 aussi)

- `BP_AmaranteCharacter` (course en maintenant, accroupi en maintenant) et `BP_AmaranteGameMode`, enfants des Blueprints Third Person. La carte de certification utilise ce mode de jeu.
- `IMC_Default` : Maj gauche et C ajoutés, avec les équivalents manette.
- Piège : BitpartAI contient aussi `IA_Sprint`. L'action du projet est `IA_AmaranteSprint`.
- Non testés : caméra, manette, clavier physique, build. Z et Q (AZERTY) non ajoutés.
- Détail : `Docs/Reports/C-001-report.md`. Aucun commit.

### 30 novembre 2026 : C-002, D-001, D-002 PASS technique (tickets ouverts)

- C-002 : F / LB observer, E / A interagir, saut manette déplacé sur Y (choix provisoire).
- D-001 : interface `BPI_AmaranteInteract`, rayon caméra, invite. Libellé fixe ; position bas-centre non vérifiée à l'image. Cube `TEST_Interact_Cache` à retirer après test.
- D-002 : `CERT_Indice_Rue` (`BP_AmaranteObservationPoint`).
- Dyllan a demandé de faire tout ce qui est possible. Tickets ouverts : B-001, B-002, C-001, C-002, D-001, D-002. Prochain : E-001.
- Aucun commit : tout le travail depuis A-001 n'a pas de point de retour Git.
- Détails : `Docs/Reports/`.

### 30 novembre 2026 : E-001 PASS technique (ticket ouvert)

- Garde `CERT_Garde` en ronde Blueprint sur NavMesh (sans StateTree), signal d'attaque unique au carrefour avec objectif à l'écran.
- 7 arrivées sans blocage ; signal compté une fois après deux entrées.
- Affichage, animation et gêne dans le carrefour non vérifiés.
- Prochain : E-002 (vue du garde, poursuite, retour). Aucun commit.

### 30 novembre 2026 : nettoyage des Blueprints

- Interaction dans `BP_AmaranteInteractionComponent` ; `BP_AmaranteIndice` hérite de `BP_AmaranteInteractable` et remplace `BP_AmaranteObservationPoint`.
- Graphes rangés et commentés, invite liée à `GetPromptText`. Tests rejoués : voir `Docs/Reports/Nettoyage-Blueprints-report.md`.
- Copies à supprimer après verdict : `/Game/Amarante/Sauvegarde_AvantNettoyage/`.
- Les rapports C-002, D-001 et D-002 décrivent l'état d'avant ce nettoyage.

### 30 novembre 2026 : E-002 BLOQUÉ (ticket ouvert)

- Deux échecs pour créer l'appel à un événement personnalisé dans `BP_AmaranteGardeController`. Arrêt.
- Contrôleur incomplet et non utilisé ; le garde posé garde `AIController`. Ronde non retestée.
- Piste : remplacer les événements par des fonctions. Détail : `Docs/Reports/E-002-report.md`. Aucun commit.

### 30 novembre 2026 : E-002 PASS technique partiel (ticket ouvert)

- Reprise avec des fonctions. AI Perception et énumération d'états en Blueprint, signes `?`, `!`, `...`.
- Testés : alerte, poursuite, perte hors de portée, recherche, retour à la ronde.
- Non prouvé : perte de vue derrière un mur proche, couvertures, deux voies avec le garde, signes à l'image.
- Prochain : E-003 (échec et reprise). Aucun commit.

### 30 novembre 2026 : E-003 PASS technique (ticket ouvert)

- `BP_AmaranteReprise` et `WBP_AmaranteEchec`. Capture à moins de 150 cm, reprise au repère avant le carrefour, indice conservé.
- Correction : le garde se tourne vers le joueur en alerte (sinon aucune capture au premier essai).
- Trois captures et reprises, deux voies atteintes. Vrai clic, focus clavier et manette non testés.
- Prochain dans l'ordre : F-001 (Madeleine). Aucun commit.

### 30 novembre 2026 : mandat autonome de Dyllan

- Valable jusqu'au **mardi 1er décembre à 16 h**. Dyllan testera tout à ce moment.
- Continuer le backlog sans demande bloquante. Redémarrer Unreal s'il plante.
- Blueprints et documents lisibles à l'œil.
- Hors mandat : commit, push, plugins, achats. Les choix de design restent provisoires.

### 30 novembre 2026, nuit : F-001 à F-003, H-001 (partiel), build candidate

- Dossiers rangés par rôle. Ce rangement avait cassé des liens : **réparé**, voir `Docs/Reports/Build-Candidate-1130-report.md`.
- F-001, F-002, F-003 PASS technique. H-001 partiel. Z et Q ajoutés.
- Build candidate : 0 erreur, deux lancements.
- Incident : un matériau du moteur réécrit (voir F-002).
- Options G non ouvertes : le backlog les place après le playtest I-001.
- Entrée pour Dyllan : `Docs/A_TESTER_MARDI.md`.

### 1er décembre, soir : avenant (voir `Docs/AI/Avenant-1201.md`)

- Fiabilité : voie B, pause et mur devant le garde vérifiés.
- G-001 PASS technique, build `Lot-G001`.
- G-004 PASS technique, deux variantes testées, build `Lot-G004`.
- Prochain lot : E-004.
- E-004 PASS technique (essai provisoire), build `Lot-E004`. Détour commun avant le parvis, désactivable.
- Fausse alerte sur le souvenir après combat : touche non relâchée par le pilote de test.
- Prochain lot : fin de H-001.

## Format de retour obligatoire de Claude

- État Git initial :
- Map réellement ouverte :
- Assets/fichiers observés :
- Modifications effectuées :
- Tests exécutés :
- Captures/preuves :
- Résultat : PASS / FAIL / BLOCKED
- Travail humain nécessaire :
- Décision demandée :
- Prochaine action proposée :

## Règles de mise à jour

- Claude met à jour la partie résultats et le rapport, jamais les décisions de Dyllan.
- Codex met à jour le ticket actif, la prochaine mission autorisée et les décisions validées.
- Dyllan peut corriger directement une décision ou un verdict.
- Les anciens rapports ne sont pas réécrits ; une correction crée une nouvelle entrée datée.
- Si l'état Git ou la map diffère de ce fichier, la réalité observée gagne et le relais est corrigé avant de continuer.

## 1/12 soir : H-001 terminé (sauf remappage)
- Réglages enregistrés (sensibilité, taille du texte), invite [A]/[E]. Testé en jeu simulé. Rapport : `Reports/H-001-report.md`.
- Prochain : G-003 + G-002, un seul lot.

## 6/12 : G-003 et G-002 faits (un lot)
- G-003 : `BP_AmaranteMain`, touche G. Même fin de scène dans tous les cas. Rapport : `Reports/G-003-report.md`.
- G-002 : esquive V/B, bloquée par les murs, invite au carrefour. Pas d'obstacle préparé (à Dyllan). Rapport : `Reports/G-002-report.md`.
- Build : `Lot-G003G002`. Aucun commit, aucun push.


## 7/12 : mandat global, lots 0 à 3
- Lot 0 : conformité au GDD (lecture). Lot 1 : lisibilité. Lot 2 : réveil à l'hospice. Lot 3 : Madeleine et moine.
- Rapports : `Reports/Lot0-conformite-GDD.md`, `Lot1-lisibilite-report.md`, `Lot2-reveil-report.md`, `Lot3-madeleine-report.md`.
- Dernière build : `Mandat-Lot3`. Aucun commit, aucun push (`gh` absent).
- Nouvelle organisation (CLAUDE.md) : auteur, puis QA `qa-amarante`. La QA n'a pas encore passé le lot 3.
- QA du lot 3 : deux défauts (chute de Vidal, marche pendant le réveil). Corrigés, build `Mandat-Lot3b`. QA à repasser.

## 7/12 : lot 4, combat au pilier
- Lot 3 et correctif : validés par la QA (`Reports/QA-Lot3b.md`).
- Lot 4 fait : réactions du ribaud, Aëlya se tourne, poutre dans le cadre, texte de l hospice. Rapport `Reports/Lot4-combat-report.md`.
- Build `Mandat-Lot4`. QA du lot 4 à passer. Aucun commit.

## 7/12 : lot 5, poursuite
- QA du lot 4 : un FAIL (texte de l'hospice), corrigé dans la build du lot 5 (`Reports/QA-Lot4.md`).
- Lot 5 fait : le garde poursuit, caméra devant, course automatique (classique en réglage). Rapport `Reports/Lot5-poursuite-report.md`.
- Build `Mandat-Lot5`. QA du lot 5 à passer. Aucun commit.


## 7/12 — Épée du prototype et audit des packs

- Dyllan écarte `EuropeanBeech` et `Bitpart-Medieval` du prototype. Le registre d'assets rattache les références externes des deux packs à `L_Test_Assets` uniquement. Aucun retrait effectué.
- Pour préparer le retrait des packs, traiter les 11 acteurs de `L_Test_Assets` après validation de Dyllan : quatre hêtres, un étal, un puits, une forge, une enclume, une table de forgeron, une marmite et le tavernier.
- Import du GLB `Content/free_medieval_sword.glb` dans `/Game/Amarante/Art/Epee/free_medieval_sword` : un Static Mesh, une instance de matériau et trois textures. `VisuelEpee` dans `BP_AmaranteEpee` utilise le mesh importé. Sur `CERT_Epee` dans `L_Prototype_Certification`, le modèle est posé au sol et le cube invisible conserve la collision de ramassage.
- Vérification dans l'éditeur et en PIE : appel direct à `Examine` réussi, `bAEpee` passe à vrai, l'acteur se masque et sa collision se désactive. Touche E à valider manuellement. Capture locale : `Saved/VibeUE/Captures/capture-editor-20261207-205901.png`.


## 7/12 — Retrait des packs approuvé par Dyllan

- Les 11 acteurs approuvés ont été retirés de `L_Test_Assets` dans Unreal. La carte enregistrée et rouverte contient 64 acteurs. `L_Prototype_Certification` se rouvre aussi avec `CERT_Epee` et son mesh.
- `/Game/EuropeanBeech` est supprimé. Les assets de `/Game/Bitpart-Medieval` ont été retirés du registre Unreal. L’entrée de la table Bitpart a aussi été retirée de `Config/DefaultGameplayTags.ini`.
- État du dernier fichier : `Content/Bitpart-Medieval/DataAssets/Bitpart-MedievalTags.uasset` est verrouillé par Unreal. L’éditeur attend la confirmation de fermeture pour libérer ce fichier. Une fois fermé, retirer ce fichier et les sous-dossiers vides, puis rouvrir le projet avec MCP sur la carte de certification.
- Pour la suite, auditer les autres maps et dossiers via VibeUE. Mentionner les références, les fichiers de configuration et l’état Git. Grouper les propositions de suppression ou de déplacement pour validation de Dyllan.

## 7/12 : correctif du lot 5
- QA du lot 5 : FAIL, 5 points (`Reports/QA-Lot5.md`). Les 5 sont corrigés et testés par l'auteur.
- Contournement fermé, course tenue sur le trajet, garde renversé sous les blocs, « Recommencer » rend la main, ligne « Objectif » masquée.
- Build `Mandat-Lot5b`. QA à repasser. Aucun commit. Épée et retrait des packs (Codex) inchangés.

## 7/12 : audit d'allègement (lecture seule, à valider par Dyllan)

Rien n'a été supprimé ni déplacé. Seule cette entrée est écrite.

### À savoir d'abord
- La carte de certification charge un acteur d'essai cassé : `TMP_pose1`. Il pointe vers `AS_AmaranteChocRibaud`, qui n'existe plus (erreur de chargement au journal).
- `Config/DefaultGameplayTags.ini` ligne 10 cite ENCORE la table Bitpart. L'entrée du 7/12 qui la dit retirée est fausse. La table part aussi dans le build.
- Presque tout `Content/Amarante` (Blueprints, récit, art) n'est PAS dans Git. Une suppression y serait définitive.
- Cartes de démarrage et build : seulement `L_Prototype_Certification` (commande avec `-map`, contrôlé dans la liste de cuisson). Pause et Fin ne rouvrent qu'elle.
- Aucun réglage de packaging dans `DefaultGame.ini`. Un packaging par le menu d'Unreal : NON VÉRIFIÉ.

### Lot unique proposé (dans cet ordre)

« Git » = dans le commit `6387a45`, copie LFS locale vérifiée, donc récupérable. Aucun dépôt distant.

1. Table Bitpart : **supprimer**
   - `Content/Bitpart-Medieval/DataAssets/Bitpart-MedievalTags.uasset` (moins de 0,1 Mo, Git)
   - Usage : la ligne de config seulement.
   - D'abord retirer la ligne : Paramètres du projet (Project Settings) > GameplayTags > Gameplay Tag Table List. Ensuite l'asset.
2. Acteur `TMP_pose1` dans `L_Prototype_Certification` : **supprimer**
   - Fichier : `Content/__ExternalActors__/Amarante/Maps/Prototype/L_Prototype_Certification/7/T6/25ENSS8JKUW2FM2EK9X0C4.uasset` (4 Ko)
   - Usage : mannequin d'essai, visible, vers X -2830 / Y -3000. Fichier local, PAS dans Git : suppression définitive.
3. `/Game/Amarante/Maps/Prototype/L_Prototype_Tutorial` : **supprimer**
4. `/Game/Amarante/Maps/Prototype/L_Prototype_Hospice` : **supprimer**
5. `/Game/Amarante/Maps/Prototype/L_Test_Assets` : **supprimer**
   - Cartes 3 à 5 : aucune transition, aucune référence, hors build. 0,7 Mo avec leurs acteurs externes. Git.
   - Attention : le backlog les range dans « Socle actuel à préserver ». Ton oui est nécessaire. Le gain est surtout la clarté.
   - Les `GB_TUT_*` et `ANCHOR_TUT_*` présents DANS la certification restent.
   - `L_Test_Assets` a un changement non commité (11 acteurs retirés).
6. `Content/PWL_Light_Manager` : **supprimer** (246 Mo, Git, aucun usage)
7. `Content/FogArea` : **supprimer** (29 Mo, Git, aucun usage)
8. `Content/DayNightCycle` : **supprimer** (7 Mo, Git, aucun usage)
   - 6 à 8 : l'audit du 8/10 les gardait « à tester ». C'est ton choix d'ambiance.
9. `Content/MSPresets` : **supprimer** (12 Mo, Git, aucun usage ; contient `MSAssets.db`)
10. `Content/Variant_Combat` + `Content/__ExternalActors__/Variant_Combat` + `Content/__ExternalObjects__/Variant_Combat` : **supprimer** (5 Mo, Git)
    - Usage : démo du modèle Epic. Le combat du prototype ne la référence pas.
11. `Content/__ExternalActors__/LocomotionAnimPack` + `Content/__ExternalObjects__/LocomotionAnimPack` : **supprimer** (1,5 Mo, 352 fichiers, Git)
    - Usage : restes orphelins. Le pack et sa carte n'existent plus.
12. Démo de FreeAnimationLibrary : **supprimer** (5 Mo, Git)
    - `Content/FreeAnimationLibrary/Demo/Map`, `Demo/LevelPrototyping`, `Demo/Sponsored`
    - `Content/FreeAnimationLibrary/Animations/Climbing_Animations/Climbing/anim_Climbing_Down_Right.fbx`
    - `Content/FreeAnimationLibrary/Animations/Climbing_Animations/Climbing/anim_Climbing_Up_Left.fbx`
13. `Content/free_medieval_sword.glb` : **déplacer** vers `D:\GameDev\Library\Assets\3D` (6,7 Mo, local, PAS dans Git)
    - Usage : source de l'épée, déjà importée. Licence absente de `LICENSES.csv` : à noter.

Gain dans `Content` : environ 310 Mo. Le dossier `.git` ne maigrit pas.

### À garder
- `L_Prototype_Certification` et ses dépendances.
- `Content/FreeAnimationLibrary/Demo/Characters` (145 Mo, Git) : mannequin de `CERT_Aelya_Allongee`, `CERT_Aelya_Assise`, `CERT_Vidal_ATerre`. Doublon possible avec `Characters`, remplacement NON VÉRIFIÉ.
- `Content/FreeAnimationLibrary/Animations` (Git) : `AS_Sit_01` et `AS_Sleep_01` servent.
- Même dossier, depuis le lot 11b : `anim_Crouch_Idle`, `AS_Sleep_02` et `AS_Sleep_03` servent aussi.
- `Content/Characters` (126 Mo, Git), `Content/Input` (Git, `IMC_Default` modifié) : utilisés.
- `Content/ThirdPerson` (Git) : le mode de jeu et le personnage d'Amarante en héritent. `Lvl_ThirdPerson` : référence technique du backlog.
- `Content/LevelPrototyping` (3 Mo, Git) : utilisé par `Lvl_ThirdPerson`.
- `Content/Essential_Foosteps_SK` (49 Mo) et `Content/UltimateUIMenusSFX` (37 Mo), Git : aucun usage aujourd'hui, gardés pour le son.
- `Content/Amarante/Sauvegarde_AvantNettoyage` (0,6 Mo, local) : aucun usage. Garder jusqu'à ton verdict en jeu.
- `Content/Amarante/Blueprints` (6 redirecteurs, local) : aucun référenceur. Garder avec la sauvegarde ci-dessus.
- `TEST_Interact_Cache` : masquage par réglage prévu, ne pas toucher.
- `Content/Variant_Combat/Lvl_Combat.ini` part avec le point 10.
- Chemins absents dans `DefaultEditor.ini` et `DefaultEditorPerProjectUserSettings.ini` : restes du modèle, sans effet constaté. Garder.
- Plugins (dont BitpartAI) : aucun changement.

### Hors lot (décisions à part)
- `D:\GameDev\Builds\Amarante` : 14 builds, environ 25 Go. C'est le plus gros gain. Suppression définitive.
- `Intermediate` : 5,8 Go, régénéré par Unreal (à vider Unreal fermé).

### Après le lot : vérifications
- Faire d'abord une copie de sécurité du projet, ou le commit.
- Supprimer et enregistrer dans Unreal, puis le fermer et le rouvrir.
- Journal : plus de `LoadErrors`, rien sur `Bitpart` ni `AS_AmaranteChocRibaud`.
- Compiler les Blueprints, rejouer la voie A et la voie B.
- Nouvelle build dans un nouveau dossier, deux lancements sans erreur.
- `git status` : seules les suppressions prévues.

### Ton test manuel
1. Ouvre le projet : la carte de certification s'affiche sans message d'erreur.
2. Joue du départ à l'écran de fin : épée, personnages assis et couchés visibles, rien de rose ou manquant.
3. Fais « Recommencer » : le jeu repart au début.

## 7/12 : lot 6, esquive (G-002), fait par l'auteur, QA à passer

- Cause : le petit saut (`LaunchCharacter`) puis le freinage de marche. En mouvement, l'esquive freinait.
- Correction dans `BP_AmaranteCharacter` seul : élan d'environ 3 m en 0,25 s (provisoire). Ancien saut gardé derrière `bAncienneEsquive`.
- Voies A et B finies sans esquive. Build `Mandat-Lot6`.
- À décider par Dyllan : bouton B manette partagé avec l'accroupi ; esquive inactive en poursuite automatique.
- Rapport : `Docs/Reports/Lot6-esquive-report.md`.

## 8/12 : lot 7, touches du GDD et esquive à la Madeleine, fait par l'auteur, QA à passer

- Espace / A esquive, Ctrl / B accroupit, E / X interagit, clic gauche / RT frappe. Saut libre coupé (`JumpMaxCount` = 0).
- Madeleine : « Esquive ! » à 4,6 s, réglages sur `CERT_Main_Dolca`.
- Build `Mandat-Lot7`. Rapport : `Docs/Reports/Lot7-touches-report.md`.

## 8/12 : lot 8, hospice, feu et dialogue, fait par l'auteur, QA à passer

- Souvenir remis : `CERT_Souvenir_Jusquiame` (jusquiame bleutée), après qu'Aëlya s'est levée. Fin seule si on l'ignore.
- Panneau F masqué, reflet visible, fin sur les « derniers siècles ».
- Pilier et poutre en feu ; la poutre abat Aëlya, aussi sans combat. Dialogue d'Amat à la ligne.
- À décider par Dyllan : contenu du souvenir (GDD « Mémoire et savoir »), contradiction C2.
- Build `Mandat-Lot8`. Rapport : `Docs/Reports/Lot8-hospice-feu-report.md`.

## 8/12 : correctif 8b, fait par l'auteur, QA à passer

- Sous-titres à la ligne, ligne de F en haut, invite retirée après le souvenir.
- Poutre posée, jusquiame sous le miroir, vue à l'épaule à l'hospice, reflet éclairé (`CERT_Lumiere_Reflet`).
- Voies A et B finies dans l'éditeur. Build `Mandat-Lot8b`.
- Rapport : `Docs/Reports/Lot8-hospice-feu-report.md`, section « Correctif 8b ».

## 8/12 : lot 9, écrans de cinématique, saisie du garde, poutre, réveil, fait par l'auteur, QA à passer

- Quatre écrans noirs « Cinématique prévue » (`CERT_Cinematiques`, coupés par `bEcransActifs`).
- Saisie du premier garde (`CERT_QTE_Garde`, 8 appuis E / X en 8 s, coupée par `bQTEActif`). Ajout hors canon décidé par Dyllan.
- Noir à l'impact de la poutre. Aëlya sur le dos au réveil.
- Voies A et B, sans combat, échec puis Reprendre, Recommencer : joués dans l'éditeur.
- Build `Mandat-Lot9`. Rapport : `Docs/Reports/Lot9-cinematiques-qte-report.md`.

## 8/12 : correctif 9b, fait par l'auteur, QA à passer

- Saisie : maintenir E / X réussit aussi (`bMaintienActif`, `DureeMaintien` 3 s). Invite mise à jour, vouvoiement gardé.
- Sans combat : plus d'écran « Le dernier coup… », le noir reste (`bEcranPoutreSansCombat`).
- Pas d'option « QTE allongés » dans le menu : écart GDD « Accessibilité » noté.
- Build `Mandat-Lot9b`. Rapport : `Docs/Reports/Lot9-cinematiques-qte-report.md`, section « Correctif 9b ».

## 8/12 : lot 10, la famille fuit ensemble, et correctif 9c, fait par l'auteur, QA à passer

- `CERT_Famille_Fuite` : Vidal porte Dolça, Amat suit Aëlya (`bFamilleSuit`). Deux textes de narration en haut de l'écran.
- 9c : invite de la saisie cachée en pause ; garde de ronde en retrait 5 s après la saisie (`DelaiGardeAuSol`).
- Voies A et B finies dans l'éditeur. Build `Mandat-Lot10`.
- Rapport : `Docs/Reports/Lot10-famille-report.md`.

## 8/12 : lot 11a, rue et cour, fait par l'auteur, QA à passer

- Rue allongée (départ à -1850), quatre voisins, cour avec Vidal et Dolça, voisin derrière la porte, tour repère.
- Nouveau `BP_AmaranteVieAvant` (réglage `bPNJAjoutes`). `BP_AmaranteFamille` : réglage `bPasDeDepartDansLaCour`.
- Rapport : `Docs/Reports/Lot11a-rue-cour-report.md`.

## 8/12 : correctif du lot 11a (après QA FAIL), fait par l'auteur, QA à repasser

- Départ de la famille verrouillé, barre visible avec « barrer », voisin visible. Build `Mandat-Lot11a-c`.

## 8/12 : lot 11b, décors le long de la fuite, fait par l'auteur, QA à passer

- Fuyards, hommes armés au loin, foule, formes au sol, fumée. Réglage `CERT_DecorsFuite` / `bDecorsFuite`.
- « Parler à Amat » ne s'affiche plus à sa place vide.
- Build `Mandat-Lot11b`. Rapport : `Docs/Reports/Lot11b-decors-fuite-report.md`.

## 8/12 : correctif du lot 11b (après relecture), fait par l'auteur, QA à passer

- Fumée dans la nef quand le feu prend ; foule de la nef masquée à l'écran de l'effondrement (provisoire, réglage `bFouleNefResteVisible`).
- Build `Mandat-Lot11b-b`.

- Correctif après QA : la foule qui gêne la vue est masquée (`CERT_Foule`), la caméra traverse `Mur_30` pendant l'attaque. Build `Mandat-Lot11b-c`.

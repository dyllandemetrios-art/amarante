# Reprise de session

## ÉTAT ACTUEL

Ce bloc est réécrit à chaque lot. Ne pas le compléter.

### Dernier lot fini

- Lot 18, le 20 décembre 2026 : 18A (ensevelissement du poursuivant, Madeleine guidée en marche forcée), 18B (suite V4 de « Vidal ? » à l'hospice, réglage `bSuiteV4`), 18C (combat V2).
- **Combat : autorisé et refait au lot 18C**, dossier `Content/Amarante/CombatV2/`, acteur `CERT_CombatV2`. Ancien combat gardé : décocher `bCombatV2` (dans la carte, pas en jeu).
- QA du lot 18 : PASS, aucun défaut bloquant. Ancien combat (`bCombatV2` décoché) non vérifié par la QA, vérifié par l'auteur. Rapports : `Docs/Reports/Lot18A.md`, `Lot18B.md`, `Lot18C.md`, `QA-Lot18.md`. À tester : `Docs/A_TESTER_LOT18.md`.
- Codex (19 h 38 à 19 h 47) : matériaux sur le parcours, 254 acteurs de décor `MV_Ville_` / `MV_Rives_`, exposition manuelle du PostProcessVolume global. Conservé.
- Git : rien n'est commité depuis `lot17c`. Le dépôt public exige d'exclure `Content/MedievalVillage` et `Content/Imports_A_Valider` (non encore dans `.gitignore`) ; la carte y fait référence.
- Aucune copie de sauvegarde de la carte (copie de `Content/` interdite par règle). Seules des empreintes sha1 existent.

### Build

- `D:\GameDev\Builds\Amarante\Mandat-Lot18` : 0 erreur, deux lancements sans erreur. Les builds précédentes sont dépassées. Ne jamais écraser une build.

### Non vérifié

- Combat à la main et à la manette, ressenti, son ; rue en feu très orangée ; détection des coups du croisé si le jeu tombe sous ~3 images/s ; 2 parades précoces sur 3 sans effet (QA, cause inconnue).

### Travail de Codex du 7 décembre (à préserver)

- Nouvelle épée : `BP_AmaranteEpee` (`VisuelEpee`), acteur `CERT_Epee`, dossier `Content/Amarante/Art/Epee`. Source : `Content/free_medieval_sword.glb`.
- Packs retirés (accord de Dyllan) : `EuropeanBeech` et `Bitpart-Medieval`, 11 acteurs de `L_Test_Assets`. `Config/DefaultGameplayTags.ini` modifié.
- Un fichier Bitpart reste : `Content/Bitpart-Medieval/DataAssets/Bitpart-MedievalTags.uasset`. Ne pas y toucher sans Dyllan.

### Prochain lot

- Aucun lot ouvert. Attendre les retours de Dyllan sur `Docs/A_TESTER_LOT18.md`. Codex peut reprendre, un seul agent dans Unreal à la fois.
- Mandat canon : `Docs/Canon/Canon-Prototype.md` et protocole en mémoire.

### Décisions en attente de Dyllan

- Lot 18 : commit et tag du lot 18 ? Dépôt public : exclure MedievalVillage et Imports_A_Valider d'abord.
- Lot 18C : le GDD dit « une attaque, un ennemi, trois touches » ; le combat V2 demande deux parades avant. Garder ?
- Lot 18C : gestes de lance pour l'épée, débris et croix en cubes, barre de santé cachée (`bAfficherSante`). Remplacer ?
- Lot 18C : `Reglages.sav` a gardé une ligne de plus (touche d'esquive remise sur Espace).
- Lot 18B : coup du débris surtout raconté au noir, fondus courts, la femme sans geste ni voix.

- Lot 17C : esquive bloquée pendant tout le prologue ; invites en dur qui ne suivent pas les touches ; noms de touches en anglais ; remappage manette ?
- Lot 17A : l'écran de départ attend un clic ; « QTE allongés » raccourcit la pierre. Garder ?
- Dépôt public : garder public (travail seul) ou passer en privé pour y mettre les packs ?

- Lot 16 : « Sensibilite » sans accent dans le menu pause (pause protégée) ; autoriser la correction ?
- Lot 16 : « Trencavel » non affiché ; pensée « Dieu reconnaîtra les siens… » sans marque d'Aëlya.
- Lot 15 : la poussée de Vidal convient-elle, ou Dyllan la refait à la main ?
- Lot 15 : à l'hospice, seul E avance (clic, Espace, Entrée, A inactifs). Garder ?
- Lot 14 : « barrer » reste proposé à la porte. Garder ?
- Lot 14 : comptine fabriquée par script (`S_Comptine_Provisoire`). Fournir un vrai chant ?
- Lot 14 : difficulté des obstacles et visibilité du ribaud, à juger en jeu.
- Lot 14 : durée 4 min 05 par script. Allonger ?
- Les points plus anciens ci-dessous concernent l'ancien parcours ou le jeu entier.
- Lot 11b : foule de la nef masquée à l'effondrement, formes au sol, hommes armés, enfants, lances, barricade (rapport).
- Lot 11a : la famille part après la réponse à Amat (`bDepartApresChoixAmat`), à confirmer.
- Lot 11a : garder la tour, la façon dont Vidal et Dolça disparaissent, un geste de salut des voisins (rapport du lot 11a).
- Lot 10 : lieu du départ de la famille (`LigneDepartX`), deux textes ensemble pendant la saisie, délai du garde (`DelaiGardeAuSol` 5 s).
- Lot 9 : saisie du garde toujours au début de la fuite (actuel), ou seulement quand il te rattrape.
- Lot 9 : 8 appuis en 8 secondes, ou 3 secondes de maintien (`DureeMaintien`), à juger.
- Lot 9 : pas d'option « QTE allongés » dans le menu (écart GDD « Accessibilité »). La veux-tu dans un lot ?
- Lot 9 : l'invite de la saisie vouvoie, celle de la main tutoie. Choisir.

- Audit d'allègement : attend ta validation (dans `Docs/AI/Relais-Codex-Claude.md`, section du 7/12). Rien n'est supprimé.
- Madeleine (canon muet) : moment et sens de l'esquive, invite après l'esquive. Options dans le rapport du lot 7.
- Canon : la scène de la couche 1 écrit « E / A », le tableau écrit « E / X » (tableau retenu).
- Esquive inactive pendant la poursuite en course automatique. La veux-tu ?
- Esquive : régler `VitesseEsquive` (1200), `DureeEsquive` (0,25) et `Recuperation` (0,6).
- Git : installer `gh` (`winget install --id GitHub.cli`), faire `gh auth login`, retirer les 4 lignes `git commit` et `git push` de `.claude/settings.json`, puis dire « Git prêt ».
- Contenu de l'indice du début : deux options dans `Docs/Reports/Lot1-lisibilite-report.md`.
- Réécrire les textes au sol marqués « à réécrire par Dyllan ».
- Hospice : le souvenir passe par la jusquiame (lot 8). L'ancien cube est masqué.
- Contenu du souvenir : phrase d'Amat, ou somnifère (GDD « Mémoire et savoir ») ?
- Contradiction C2 (aucune commande au réveil) : à trancher.
- Barre de santé au prologue : en attente.
- Ligne « Objectif » masquée (`bAfficherObjectif` décoché). Cela te convient ?
- Poursuite : le garde ne capture pas pendant la fuite. On le garde ainsi ?
- Poursuite : course automatique par défaut. Essayer aussi `bCourseAutomatique` décoché.
- Poursuite : chute du garde sous les blocs (`bChuteRagdoll`). À juger en jeu.

### Pièges actifs

- Lot 14 : scripts `lot14*` dans le même dossier `942139754568\scratchpad\outils\`. Désenregistrer les ticks de test après usage (journal gonflé une fois).
- Lot 13 : scripts `lot13*.py` dans `C:\Users\Boite\AppData\Local\Temp\claude\s\942139754568\scratchpad\outils\` (dossier temporaire).
- Lot 13 : ne pas capturer après avoir réduit puis restauré la fenêtre en jeu (deuxième plantage).
- Lot 11b : les 138 ajouts (étiquette `CERT_Fuite`) sont « cachés en jeu » dans la carte ; `CERT_DecorsFuite` les montre. `GB_CERT_02_Mur_30` est masqué pendant l'attaque (collision gardée).
- Lot 11b, tests : `lot11b_run.py` (`builtins.lancer11b("A" ou "B")`, puis `bilan11b()`), `lot11b_t2.py` (Amat, Reprendre, Recommencer), `lot11b_vues.py` (captures), `lot11b_carte.py` (carte), `lot11b_correctif.py` (nef), `lot11b_camera.py` et `lot11b_vue_foule.py` (foule devant la caméra).
- Lot 11b : ne pas relancer `lot11b_carte.py` seul. Il efface l'étiquette `CERT_FouleNef`.
- Famille : le départ est verrouillé jusqu'à la Madeleine. Avant l'attaque, il faut une réponse à Amat (le pilote la donne par le dialogue ou par `Choisir`).
- **Script sur un acteur déjà enregistré : appeler `a.modify(True)` (et sur ses composants) avant de le déplacer.** Sinon la modification est perdue au redémarrage, sans message.
- Départ du joueur à X -1850 (lot 11a). Le pilote complet est `lot11run.py` : après `run.py` et `lot10run.py`, `builtins.lancer11("A" ou "B")`. Carte du lot : `lot11a_carte.py`, contrôle : `lot11a_verif.py`.
- Le jeu simulé n'avance qu'entre deux appels Python. Ne jamais attendre avec `time.sleep` dans Unreal.
- Touches simulées : `InputService.inject_key("E","down")` puis `"up"`. Toujours relâcher.
- `inject_key` remet le focus sur le jeu : il ne teste pas les boutons des menus. Utiliser `touche-reelle.ps1` (clavier seulement).
- Touches actuelles : Espace/A esquive, Ctrl/B accroupi, E/X interagir, clic/RT attaque. Sauts coupés (`JumpMaxCount` 0).
- Tests du lot 7 : `lot7.py`, `mad.py`, `menus.py` ; pilote combat réglable par `builtins.k_prendre` et `builtins.k_attaque`.
- Tests du lot 9 : `lot9.py` et `lot9b.py` après `run.py` ; `builtins.q_maintien = True` pour réussir la saisie au maintien.
- Un texte écrit dans une broche de Blueprint ne se modifie pas par script : brancher une variable.
- Textes officiels : `Docs/Canon/` (ne pas modifier).
- Ne pas capturer d'écran quand la fenêtre d'Unreal est réduite : un plantage a eu lieu.
- Aides de test et de build : `C:\Users\Boite\AppData\Local\Temp\claude\s\002790971664\scratchpad\outils\` (`aides.py`, `run.py`, `voieb.py`, `attendre.ps1`, `restart.ps1`, `lot-build.ps1`, `scen.py`, `lat.py`, `walk.py`, `recom.py`, `esq.py`, `lot6.py`). Dossier temporaire : il peut disparaître.
- Voie A : exécuter `run.py` dans Unreal, puis `builtins.lancer("A")`, puis `attendre.ps1`, puis `builtins.stop()`.
- Voie B : `run.py`, puis `voieb.py`, puis `builtins.lancer_b()`. La voie B est fermée sans le choix « porte ouverte » d'Amat (voulu), et le pilote doit attendre le garde.
- `builtins.lancer_b()` laisse le pilote de la voie B en place : avant une voie A, remettre `builtins.pilote_extra = builtins.pilote_combat`.
- Mesure d'esquive : un garde peut capturer et mettre le jeu en pause si l'on teste au carrefour. Les mesures valent alors 0.
- Poursuite décochée : mettre `builtins.detour = False` pour que le pilote prenne l'ancien trajet.
- Le jeu simulé peut avancer lentement quand l'éditeur est en arrière-plan : attendre le résultat, pas une durée.
- Après un déplacement d'asset : redémarrer Unreal, rejouer, builder. `rename_asset` n'a pas toujours laissé de renvoi.
- La recherche de nœuds VibeUE se fait par nom : noms uniques.
- Relancer Unreal avec `-ModelContextProtocolStartServer`.
- Position monde en cm : X = X local × 100 ; Y = 15000 + Y local × 100.
- Ne pas modifier la pause. Ne rien supprimer : masquer par un réglage.
- Lot 8 : le pilote vise `CERT_Souvenir_Jusquiame` après le retour des commandes. `builtins.sans_souvenir = True` pour tester le filet.
- Pendant le jeu, `get_all_level_actors` ne voit pas la carte de l'éditeur : remettre les réglages de test après `builtins.stop()`.
- Après un redémarrage d'Unreal, `builtins` est vide : relancer `run.py`.
- L'outil Python de l'éditeur enregistre les fichiers modifiés avant chaque appel : toujours remettre les réglages de test, puis vérifier.
- Après `builtins.stop()`, attendre l'appel suivant avant de toucher la carte.
- Textes : la taille choisie agrandit chaque élément (`AppliquerEchelle`). Garder une marge de 150 % dans les largeurs.
- Lot 8b : aides `lot8b.py` et `attendre-flag.ps1` (pause du jeu au bon moment pour capturer).
- Lot 9 : après `run.py`, exécuter `lot9.py` (puis `voieb.py`), lancer, puis `builtins.arme9(builtins.pilote_combat)` (ou `arme9` du pilote B). Sans cela le pilote échoue à la saisie.
- Lot 9 : un écran noir met le jeu en pause ; `DureeEcran` se règle sur l'acteur de la partie pour avoir le temps de capturer.
- Variables non « instance editable » : `set_editor_property` échoue en jeu (ex. `TailleTexte` : appeler `CyclerTaille`, puis remettre `Reglages.sav`).
- Lot 10 : après `run.py`, exécuter `lot10run.py` puis `builtins.lancer10("A" ou "B", [])`. Ne pas réutiliser la variable `F` dans les scripts : `run.py` s'en sert pour `fini.txt`.
- Lot 10 : `CERT_Famille_Fuite` déplace les silhouettes de la Madeleine ; elles reprennent leur place à `CERT_Scene_Madeleine`.
- Fenêtre « Save Content » à la fermeture : Python ne répond plus. Enregistrer (`builtins.save_safe()`) avant `restart.ps1`.

### Où trouver quoi

- Fiches : `Docs/Specs/Prototype-Production.md`
- Rapports : `Docs/Reports/`
- Carte : `/Game/Amarante/Maps/Prototype/L_Prototype_Certification`
- Blueprints : `/Game/Amarante/`, un dossier par rôle.

---

## Historique (ne pas lire en premier)

Ancienne fiche, dernière mise à jour le 1er décembre 2026. Son contenu peut être périmé.

### Mandat du 30 novembre (expiré le 1er décembre à 16 h)

- Continuer le backlog sans demande bloquante. Si Unreal plante : le fermer et le redémarrer.
- Blueprints et documents très lisibles : l'essentiel en haut, listes courtes, pas de tableaux.
- Interdits : commit, push, plugins, achats, suppression du travail existant, contournement d'une règle de blocage.
- Choix de design : valeur provisoire, notée pour mardi.

### Mise à jour du 1er décembre au soir

- `Docs/AI/Avenant-1201.md` : ordre et texte de E-004 (remplacé depuis par le mandat global).
- Faits : fiabilité, G-001, G-004, E-004, H-001 (sauf remappage), G-003, G-002. Build `Lot-G003G002`.
- Reste alors : I-001 (Dyllan), puis H-002, I-002, I-003.
- Retour de Dyllan sur E-004 : il veut le ressenti de A Plague Tale (marée de rats, fuite).
- Le tracé a un détour avant le parvis ; les points de test sont dans `aides.py` (`DETOUR`).
- Dossiers ajoutés : `Dialogue` (Amat), `Combat` (épée, combat).
- Commande de build : `Docs/Reports/A-003-report.md`.

### État du 30 novembre

- Validés par Dyllan : A-002, A-003. A-001 validé, mais son commit n'existe pas.
- Faits, à tester par Dyllan : B-001, B-002, C-001, C-002, D-001, D-002, E-001, E-002, E-003, nettoyage des Blueprints.
- Faits aussi : F-001, F-002, F-003, H-001 (partiel), build `Candidate-1130`.
- Journal des décisions : `Docs/AI/Relais-Codex-Claude.md`.

### Dossiers de Blueprints

- `Joueur` : personnage, mode de jeu
- `Interaction` : interface, composant, objet, indice, invite
- `Garde` : garde, contrôleur, états
- `Fuite` : signal d'attaque, reprise, écrans
- `Recit` : scène réutilisable `BP_AmaranteScene`, sous-titre, cinématiques
- `Input` : actions
- `Blueprints` : anciens renvois seulement, ne pas supprimer par script
- `Sauvegarde_AvantNettoyage` : copies, à supprimer après le verdict

### Pièges anciens de VibeUE

- Appeler une fonction d'un Blueprint : `build_graph` avec `function_call` et la classe `NomDuBP_C`. La création par clé échoue.
- Variables vrai/faux : le nom du nœud perd le `b`.
- Lancer `discover_nodes` avant `create_node_by_key`.
- Nouvelle fonction : `BlueprintEditorLibrary.add_function_graph`.
- Ne pas modifier les valeurs par défaut en direct : `BlueprintService.set_property`.
- `ProjectSettingsService` annonce un succès sans écrire le fichier.
- `StartPIE` absent : `LevelEditorSubsystem.editor_request_begin_play()`.
- `default_value` d'une broche de classe s'affiche vide même quand elle est bonne.
- 30 novembre : déplacement d'assets sans renvoi, build en échec. Corrigé.
- La base du tutoriel (`GB_TUT_*`, `ANCHOR_TUT_*`) reste intacte.
- Cube de test `TEST_Interact_Cache` : masqué par réglage depuis le lot 1.

### Git

- Aucun commit depuis le commit initial `6387a45`. Aucun dépôt distant.
- Branche `chore/a-001-point-de-retour`. 44 fichiers préparés : la carte d'avant B-001.

# A-003 : première build Windows

## 30 novembre 2026

Résultat : **BLOQUÉ**. Ticket ouvert. Arrêt après deux échecs.

### Réglages de l'essai
- `RunUAT BuildCookRun`, Win64, Development, avec `-build -cook -stage -pak -archive`.
- Carte demandée : `/Game/Amarante/Maps/Prototype/L_Prototype_Certification`. Elle est passée en paramètre ; les réglages du projet n'ont pas changé.
- Sortie prévue : `D:\GameDev\Builds\Amarante\A-003` (non créée).
- Unreal restait ouvert.

### Essai 1
- Échec à la compilation (code 6) : `Unable to build while Live Coding is active. Exit the editor and game, or press Ctrl+Alt+F11 if iterating on code in the editor or game`.

### Essai 2, avec `-skipbuildeditor`
- Compilation : réussie (`Result: Succeeded`, `BUILD COMMAND COMPLETED`).
- Cook : échec au démarrage (code 1). `Could not find file '...\Binaries\Win64\Amarante_AshesAwakenEditor.target'`.
- Lecture : l'outil attend ce fichier, produit par la compilation de l'éditeur du projet. L'option essayée la saute.
- Les assets n'ont pas été préparés. Aucun verdict sur les packs, les plugins au cook ou `BP_Lighting_Manager`.

### Plugins (classement partiel)
- Activés par le `.uproject` : `ModelingToolsEditorMode`, `GameplayStateTree`, `VibeUE`, `GlobalSearchPro`, `AdaptivePathfindingSystem`, `AnimGenExample`, `MotionWarping`, `SmartObjects`, `GameplayBehaviorSmartObjects`, `MetaHuman`, `BitpartAI`.
- Le classement requis / outil / test reste à faire. Aucun plugin modifié.

### Modifications
- Aucun asset, Blueprint ou plugin modifié. Blueprints touchés : aucun.
- Statut Git hors documents : pas de changement dû à la build. `Binaries/` est apparu (ignoré par Git).

### Test suivant, non exécuté
- Enregistrer, fermer Unreal, puis relancer la commande de l'essai 1. L'hypothèse est que Live Coding ne bloquera plus. Son succès n'est pas garanti.
- Unreal fermé, MCP ne répondra plus. La build en ligne de commande n'en a pas besoin.

## 30 novembre 2026 : essai 3, Unreal fermé

Résultat : **PASS technique**. Ticket ouvert jusqu'au verdict de Dyllan.

- Dyllan demande à Claude de fermer Unreal. Rien n'était à enregistrer. Fermeture par MCP.
- Même commande que l'essai 1 : `BUILD SUCCESSFUL`, code 0. Cook : 0 erreur, 0 avertissement. Aucune ligne `Error:` ni `Warning:` trouvée dans le journal principal de build.
- Sortie : `D:\GameDev\Builds\Amarante\A-003\Windows\Amarante_AshesAwaken.exe` (dossier d'environ 1,8 Go).
- Deux lancements : fenêtre qui répond après 40 secondes, `L_Prototype_Certification` chargée avec `BP_ThirdPersonGameMode`, aucune ligne `Error:` au journal du jeu, puis fermeture par demande de fermeture de la fenêtre.
- Non testés : image à l'écran, déplacement, caméra, commande pour quitter dans le jeu, autre PC.
- La commande ne cuit que la carte demandée (paramètre `-map`). Un packaging par le menu d'Unreal peut préparer un autre ensemble de cartes. `BP_Lighting_Manager` n'apparaît pas dans les alertes de cette build, ce qui ne prouve pas qu'il est corrigé.
- Fichiers apparus, non suivis par Git : `Build/Windows/FileOpenOrder/` (journaux générés). `Binaries/` est ignoré. Rien à ajouter à un commit sans décision.
- Unreal : réouverture demandée après les tests, non vérifiée.

### Plugins : classement proposé, sans changement
Il vient des références d'assets et des usages prévus. Aucun plugin n'a été désactivé pour le vérifier. Décision à Dyllan.
- Références vues depuis la carte (hors liste du `.uproject`) : `ControlRig`, `ACLPlugin`.
- Outils d'éditeur : `ModelingToolsEditorMode`, `VibeUE`, `GlobalSearchPro`.
- Prévu pour le garde (E-001) : `GameplayStateTree`.
- Liés aux essais Bitpart : `BitpartAI`, `MotionWarping`, `SmartObjects`, `GameplayBehaviorSmartObjects`. La configuration des Gameplay Tags pointe vers un fichier Bitpart.
- Usage pour la carte non établi : `AnimGenExample`, `AdaptivePathfindingSystem`, `MetaHuman`.

### Test de Dyllan
- Lancer l'exécutable : le mannequin apparaît, bouge et la caméra répond.
- Quitter (Alt+F4), relancer, vérifier à nouveau.

## 30 novembre 2026 : verdict de Dyllan
- **A-003 validé.** Ticket fermé. Le classement des plugins reste une proposition, sans changement.

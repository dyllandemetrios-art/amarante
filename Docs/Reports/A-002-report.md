# A-002 : démarrage et contrôleur Third Person

## 30 novembre 2026

Résultat : **BLOQUÉ**. Ticket ouvert. Arrêt après deux échecs.

### Départ
- Lancé par Dyllan. Le commit A-001 est reporté : dernier commit `6387a45`, 44 fichiers de la carte préparés.
- Carte ouverte : `L_Prototype_Certification`, sans changement non enregistré. `Config/` sans changement Git.

### Constaté
- Mode de jeu du projet et de la carte : `BP_ThirdPersonGameMode`.
- Personnage : `BP_ThirdPersonCharacter`. Contrôleur : `BP_ThirdPersonPlayerController`. HUD : HUD de base du moteur.
- Carte de démarrage de l'éditeur et carte par défaut du jeu : `Lvl_ThirdPerson`.

### Essais
1. VibeUE `ProjectSettingsService.set_ini_value` puis `save_config("DefaultEngine.ini")` : succès annoncé, fichier inchangé.
2. Même service avec le chemin complet du fichier : succès annoncé, fichier inchangé.
- Contrôle : statut Git, lignes du fichier et date de modification.
- Limite : les valeurs ont pu changer en mémoire dans la session d'Unreal. Les revérifier dans le fichier après la fermeture de l'éditeur.

### Non fait
- Les trois lancements en PIE et la réouverture.

### Modifications
- Aucun asset, Blueprint ou fichier de configuration modifié sur le disque.
- Blueprints touchés : aucun. Le mode de jeu a seulement été lu : il choisit le personnage, le contrôleur et le HUD.

### Pour débloquer
- Dans **Paramètres du projet (Project Settings) > Cartes et modes (Maps & Modes)**, choisir `L_Prototype_Certification` comme carte de démarrage de l'éditeur et comme carte par défaut du jeu.
- Ensuite : trois lancements en PIE, dont un après réouverture.

## 30 novembre 2026 : reprise après le réglage manuel

Résultat : **PASS technique**. Ticket ouvert jusqu'au verdict de Dyllan.

### Réglages
- Dyllan a choisi `L_Prototype_Certification` comme carte de démarrage de l'éditeur et comme carte par défaut du jeu.
- Contrôle Git de `Config/` : seules ces deux lignes de `DefaultEngine.ini` changent. Pas de commit.

### Trois lancements en PIE
- À chaque lancement : `BP_ThirdPersonGameMode`, `BP_ThirdPersonPlayerController` et `BP_ThirdPersonCharacter`.
- Apparition au PlayerStart : X -6800, Y 0. La hauteur Z vaut 92,15 en jeu (PlayerStart à 120, personnage posé au sol).
- Déplacement : touche W simulée par VibeUE, le personnage avance en X à chaque essai. Vitesse relevée au premier essai : 600.
- Le troisième lancement suit une réouverture de la carte (passage par `Lvl_ThirdPerson`).
- Journal : trois créations de PIE sur la carte. Aucune ligne d'erreur trouvée depuis le premier des trois.
- Capture du premier lancement : `capture-game-20261130-201155.png`, dans `%LOCALAPPDATA%\UnrealEngine\5.8\Saved\VibeUE\Captures`.

### Limites
- Non testés : caméra, saut, autres touches, clavier physique, manette.
- Non testés : ouverture automatique de la carte après fermeture complète d'Unreal, et carte par défaut dans une build (A-003). Le PIE lance la carte ouverte.
- L'outil `StartPIE` indiqué par `AGENTS.md` n'est pas enregistré. La commande native `editor_request_begin_play` a été utilisée.

### Modifications
- Aucun asset, Blueprint ou carte modifié par Claude. Blueprints touchés : aucun.

### Test de Dyllan
- Fermer puis rouvrir Unreal : la carte de certification doit s'ouvrir seule.
- Lancer Jouer : le mannequin apparaît au départ, bouge et la caméra répond.

## 30 novembre 2026 : verdict de Dyllan
- **A-002 validé.** Ticket fermé. La modification de `DefaultEngine.ini` n'est pas commitée.

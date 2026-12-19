# Nettoyage des Blueprints (avant E-002)

## 30 novembre 2026

Résultat : **PASS technique** sur les tests rejoués. Demandé par Dyllan.

### Copie de secours
- `/Game/Amarante/Sauvegarde_AvantNettoyage/` : 6 copies `_AVANT`, faites par Unreal. Ce sont des copies à consulter : certaines références pointent encore vers les originaux, une restauration directe n'est pas testée.
- À supprimer après ton verdict. Aucun commit.

### Changements
- **Actor Component** (bloc réutilisable) `BP_AmaranteInteractionComponent` : il porte le rayon, la cible, l'invite et l'examen. Le personnage ne fait qu'appeler `TryInteract`. Son graphe passe de 49 à 16 nœuds.
- **Invite** : le texte vient de `GetPromptText` de l'objet visé. « [E] » est un second texte fixe.
- **Héritage** : `BP_AmaranteIndice` est un enfant de `BP_AmaranteInteractable`. Il hérite du cube, du texte d'invite et de l'interface, appelle l'examen du parent, puis ajoute son effet. `BP_AmaranteObservationPoint` est supprimé. Le cône est réglé sur l'acteur posé dans la carte (`CERT_Indice_Rue`) : l'outil a refusé de le régler dans le Blueprint. Un nouvel indice posé aurait donc un cube.
- Messages de test et événements inutilisés retirés. Variables inutilisées du personnage retirées.
- Graphes rangés de gauche à droite, un commentaire par bloc (sauf les petites fonctions `GetPromptText`).

### Les Blueprints en une ligne
- `BP_AmaranteCharacter` : course, accroupi, observer, interagir.
- `BP_AmaranteInteractionComponent` : trouve la cible, affiche l'invite, déclenche l'examen.
- `BP_AmaranteInteractable` : objet examinable de base, compte les examens.
- `BP_AmaranteIndice` : indice visible en observant, trouvé une fois.
- `BP_AmaranteGarde` : ronde entre deux points.
- `BP_AmaranteSignalAttaque` : signal unique et objectif.

### Contrôles
- Par les données des graphes : 0 liaison vers l'arrière, 0 nœud isolé, 0 `PrintString` dans les graphes audités. Compilations à jour (le personnage a été recompilé à la fin).
- À l'écran : **une partie seulement** du graphe du personnage a été vue. La lisibilité complète reste à juger par Dyllan.

### Tests rejoués (un seul PIE, touches simulées, mannequin déplacé par script)
- Marche 600, course 800, accroupi 300 (demi-hauteur 40), retour debout.
- Interaction : visé à portée oui ; trop loin, dos tourné, derrière le mur non. Le cube caché reste à 0 examen.
- Indice : visible avec F près, caché avec F loin ou relâché ; E le trouve, le texte change et reste.
- Signal : 1 seul après deux entrées. Garde : le compteur d'arrivées passe de 4 à 15.
- Images : invite « [E] Examiner » en bas au centre et objectif en haut au centre, vus.
- Aucune ligne `Error:` depuis ce lancement.
- Non rejoués : plafond bas, saut, voies A et B, build.

### Piège rencontré deux fois
La recherche de nœuds de VibeUE se fait par nom. Elle a lié la course à une action de BitpartAI, puis des variables du nouvel indice à l'ancien. Les références ont été contrôlées et corrigées.

### Ce qui reste
- La visée, l'affichage de l'indice et la ronde utilisent encore `Tick` (exécution à chaque image).
- StateTree n'est pas utilisé. À reprendre en E-002.
- L'invite affiche « [E] » même à la manette (ticket H-001).
- Le mannequin masque en partie le texte de l'indice sous certains angles.

# D-002 : indice de la rue et retour d'observation

## 30 novembre 2026

Résultat : **PASS technique**. Ticket ouvert.

### Assets
- Nouveau : `BP_AmaranteObservationPoint`.
- Carte : `CERT_Indice_Rue` posé dans la rue, entre le départ et la cour. Le cube de test visible de D-001 est remplacé.

### Le Blueprint expliqué
- Un cône (forme provisoire) avec un halo bleu et un texte, cachés au départ.
- À chaque image : halo et texte sont visibles si Observer est tenu **et** que le joueur est à moins de `ObserveRange` (600 cm), ou si l'indice est déjà trouvé.
- `Examine` : la première fois, il note `bClueFound` et remplace « INDICE ? » par « INDICE TROUVE ». Les fois suivantes, il ne change rien.
- Un texte accompagne la couleur bleue : la couleur seule n'est pas nécessaire.
- L'état vit dans la carte : relancer le jeu l'efface.

### Tests (PIE)
- Près sans observer : caché. F tenu près : visible. F tenu à 7 m : caché. F relâché : caché.
- E en visant le cône de près : trouvé, « INDICE TROUVE », qui reste visible de loin. Second E : même état.
- Nouveau lancement du jeu : indice non trouvé et caché.
- Aucune ligne `Error:` sur les derniers lancements.
- Un premier essai d'examen n'avait rien donné : le script visait au-dessus du cône. La visée du test a été corrigée, pas le Blueprint.

### Limites
- Il faut viser le cône lui-même, qui est petit.
- La valeur par défaut `PromptText` de ce Blueprint n'a pas pu être réglée par l'outil. L'invite à l'écran n'en dépend pas.
- Texte et forme provisoires. Lisibilité à l'écran et orientation du texte non vérifiées à l'image.
- Non testés : « Recommencer » (pas encore de menu), manette, build.

### Test de Dyllan
- Trouver l'indice en maintenant F, l'examiner avec E, vérifier que le texte se lit et que le chemin reste clair.

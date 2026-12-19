# E-001 : bascule et garde en patrouille

## 30 novembre 2026

Résultat : **PASS technique**. Ticket ouvert.

### Assets
- Nouveaux : `BP_AmaranteGarde`, `BP_AmaranteSignalAttaque`, `WBP_AmaranteObjectif`.
- Carte : `NAV_CERT_Zone2`, `ANCHOR_CERT_Patrouille_A` et `_B`, `CERT_Garde`, `CERT_SignalAttaque`.

### Les Blueprints expliqués
- `BP_AmaranteGarde` (enfant de `BP_ThirdPersonCharacter`, pour reprendre le mannequin) :
  - au démarrage, il prend la vitesse `PatrolSpeed` et vise `PointA` ;
  - à chaque image : arrivé à moins de 150 cm du point visé, il compte une arrivée et vise l'autre point ;
  - s'il est immobile, il redemande un déplacement vers son point.
  - Il marche avec un **AI Controller** (le pilote d'un personnage non joueur) sur le **NavMesh** (la surface où il peut marcher).
  - `PointA` et `PointB` désignent des acteurs posés dans la carte, sans coordonnées écrites dans le Blueprint.
- `BP_AmaranteSignalAttaque` : une zone à l'entrée du carrefour. Au premier passage du joueur, `bAttaqueDeclenchee` passe à vrai et l'objectif « Objectif : fuir vers la Madeleine » s'affiche. Les passages suivants ne font rien.

### Choix technique
- La ronde est faite en Blueprint simple. **StateTree n'est pas utilisé** à ce ticket. La question revient en E-002, avec la poursuite.

### Réglage
- `PatrolSpeed` : 200.

### Tests (PIE)
- Navigation : 5 points projetés avec succès (carrefour, grand-rue, cours). Cela ne prouve pas que toutes les voies sont continues pour l'IA.
- Garde : 7 arrivées, une toutes les 2,2 s environ, soit plus de 3 rondes sans blocage. Vitesse maximale relevée 200.
- Il parcourt environ 4 m (Y 14796 à 15203) : il fait demi-tour à 150 cm de chaque point.
- Signal : 0 avant la zone, 1 après la première entrée, toujours 1 après sortie et seconde entrée. Un seul message au journal. Aucune ligne `Error:`.

### Non vérifié
- Affichage de l'objectif à l'image, animation et allure du garde, ronde vue depuis chaque branche.
- Gêne du garde pour le joueur dans le carrefour : les deux voies n'ont pas été reparcourues avec lui.
- Son temporaire : aucun ajouté. Remise à zéro après échec : ticket E-003.
- Manette, clavier physique, build.

### Test de Dyllan
- Entrer dans le carrefour : l'objectif apparaît. Regarder la ronde depuis les deux voies et passer à côté du garde.

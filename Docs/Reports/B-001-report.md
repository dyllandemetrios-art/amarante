# B-001 : relier les trois couches

## 30 novembre 2026

Résultat : **PASS technique**. Ticket ouvert jusqu'au verdict de Dyllan.

### Départ
- Carte `L_Prototype_Certification`, sans changement non enregistré, 28 acteurs, aucun acteur `CERT`.
- Point de retour : la version des 44 fichiers **préparée** dans Git (pas de commit). Ne pas lancer `git add` sur la carte avant le verdict : cela remplacerait ce point de retour. `git commit` prendrait la version préparée, d'avant B-001.
- Unreal avait été fermé pour A-003. Relancé avec `-ModelContextProtocolStartServer` pour retrouver MCP, sans changer de réglage. Il s'est ouvert sur la carte de certification, ce qui confirme le réglage d'A-002.

### Construit
- 74 cubes natifs (`/Engine/BasicShapes/Cube`), collision `BlockAll` : 15 sols, 58 murs de 4 m et 1 pilier.
- Dossiers `Greybox/Certification/` : `ZONE_01_VieAvant` (14), `ZONE_02_AttaqueFuite` (20), `ZONE_03_MadeleineChute` (40).
- Nouveau parcours décalé de Y +15000 pour ne pas toucher la base du tutoriel.
- `PlayerStart_Prototype` déplacé de (-6800, 0, 120) à (200, 15000, 120), orienté vers +X.
- Dimensions **provisoires**, reprises de la mission précédente de Dyllan : rue 30 x 5 m, cour 8 x 8 m, carrefour 10 x 10 m, grand-rue 40 x 6 m, parvis 15 x 15 m, nef 20 x 15 m, rue en feu 35 x 5 m, place du pilier 12 x 12 m, bout de rue 20 x 5 m, réveil 8 x 8 m.
- Choix provisoires de Claude : grand-rue en trois tronçons décalés (angles droits, pas de courbes), liaison à pied de 7 m vers le réveil.
- Préservés : 12 `GB_TUT_*`, 5 `ANCHOR_TUT_*`, `NAV_Tutorial`.

### Pas fait (hors B-001)
- Raccourci des cours, couvertures, obstacles de la rue en feu, `ANCHOR_CERT_*` (B-002).
- Emplacements d'Amat, de l'indice et de Jacobus. Navigation (NavMesh).

### Tests exécutés
- Marche automatique en PIE (script qui envoie un mouvement au personnage vers 17 points) : arrivée au réveil, aucun blocage.
- Durée brute : environ 33 secondes en ligne quasi directe, à la vitesse du modèle. La cible de 5 à 6 minutes n'est pas mesurée par ce test.
- Hauteur du personnage constante (Z 92,15) : aucune chute sur ce trajet.
- Mur : poussé 3 secondes contre un mur du réveil, le personnage reste à l'intérieur. **Les autres murs n'ont pas été poussés.** Leur collision est réglée sur `BlockAll`.
- Réouverture de la carte : 102 acteurs, dont 74 `GB_CERT_*`.
- Journal : aucune ligne `Error:` depuis ce PIE.
- Non testés : caméra contre les murs, saut, confort, orientation, clavier physique, manette, nouvelle build.

### Fichiers
- Par rapport au point de retour : 1 fichier modifié, 78 nouveaux, 0 supprimé.
- Aucun autre fichier de `Content/` suivi n'est modifié. Blueprints touchés : aucun.
- Capture de dessus : `Saved/VibeUE/Captures/capture-editor-20261130-204052.png`.

### Test de Dyllan
- Jouer, aller du départ au réveil sans aide, longer les murs avec la caméra, essayer de sortir en sautant.
- Juger les largeurs, les distances et l'orientation.

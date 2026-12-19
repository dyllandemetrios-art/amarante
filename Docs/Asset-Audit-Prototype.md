# Audit des assets — Prototype Amarante

Date : 8 octobre 2026  
Projet : Amarante_AshesAwaken — Unreal Engine 5.8.3  
Carte de test : `/Game/Amarante/Maps/Prototype/L_Test_Assets`

## Statut synthétique

| Pack | Contenu observé | Statut prototype | Décision actuelle |
|---|---:|---|---|
| European Beech | 34 meshes, 89 matériaux, 100 textures, 1 Asset Zoo | Exploitable | Retenu pour les extérieurs et la forêt |
| Bitpart Medieval + SDK Bitpart AI 0.4.0 | 27 meshes, 152 animations, 6 archétypes de PNJ, 7 cartes | Fonctionnel sous conditions | Évaluer sur 1 ou 2 PNJ d’ambiance ; ne pas en faire encore le socle de l’IA |
| Free Animation Library | 129 animations, squelette mannequin UE | Exploitable avec retargeting à vérifier | Retenu comme source d’animations temporaires |
| Essential Footsteps SK | 520 sons | À écouter et à router | Retenu pour test audio |
| Ultimate UI Menus SFX | 210 sons | À écouter | Retenu pour UI temporaire |
| Day Night Cycle | 12 assets, 1 carte | À comparer au système natif | Ne pas intégrer avant test |
| Fog Area | 27 assets, 1 carte | À tester | Candidat pour l’atmosphère locale |
| PWL Light Manager | 56 assets, 1 carte | À tester | Candidat, sans dépendance au gameplay |

## European Beech

Quatre représentants ont été placés dans `L_Test_Assets`. Les matériaux s’affichent sans rose ni texture manquante.

- Arbres adultes : 7 LOD, Nanite actif.
- Jeune arbre testé : 4 LOD, Nanite actif.
- Collisions : réglage par défaut du mesh ; validation en jeu encore nécessaire.
- Dimensions observées : arbres adultes d’environ 24 à 48 m de hauteur totale selon la variante, ce qui impose de choisir les silhouettes avec soin.

## Bitpart Medieval et Bitpart AI

Le SDK Bitpart AI 0.4.0 est installé et monté avec Motion Warping, Smart Objects et Gameplay Behavior Smart Objects. Le Blueprint `BP_NPC_Barkeep` compile, possède une classe générée valide et peut être placé dans `L_Test_Assets` sous le nom `AUDIT_NPC_Barkeep`.

La carte de démonstration officielle du Barkeep confirme le fonctionnement du système : domaine enregistré, 29 tâches, 109 méthodes et 19 actions ; le PNJ s’enregistre, lance une session de planification, choisit l’action `pick up` et tente de l’exécuter.

L’exécution échoue ensuite sur certains objets parce que les entrées de slots Smart Object ne sont pas navigables et que les chemins de navigation doivent être reconstruits. Le test signale aussi l’absence d’entité joueur en mode simulation. Dans `L_Test_Assets`, le GameMode Third Person ne contient pas le composant de gestion Bitpart requis.

Conclusion : le pack est utilisable pour évaluer des activités d’ambiance dans le prototype, à condition de créer un GameMode de prototype compatible, poser un NavMesh et configurer les slots Smart Object. Cette dépendance alpha ajoute un coût d’intégration ; elle n’est pas encore retenue comme architecture principale des PNJ.

## Galerie de test

`L_Test_Assets` contient quatre hêtres, six accessoires médiévaux et le PNJ Barkeep, tous préfixés `AUDIT_`. Ce préfixe permet de les retirer ou de reconstruire la galerie sans toucher aux autres acteurs.

## Prochaines validations

1. Tester les collisions European Beech en jeu.
2. Écouter un petit échantillon des deux banques audio et choisir leurs catégories.
3. Tester Fog Area, Day Night Cycle et PWL Light Manager séparément ; ne conserver qu’un seul responsable de l’éclairage temporel.
4. Si Bitpart est retenu pour l’hospice, créer une salle test avec un seul PNJ, un NavMesh et deux interactions Smart Object, puis mesurer stabilité et coût CPU.

## Limite QA

Cet audit valide la présence des assets et une partie de leur chargement dans l’éditeur. Il ne constitue pas un PASS gameplay : collisions, animation en jeu, navigation, coûts GPU/CPU et feeling restent à vérifier.

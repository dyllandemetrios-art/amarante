# Lot 17B · Béziers · UE 5.8
Branche `agrandissement-carte` issue de `lot17-conformite` (6c47f83). Aucun changement au combat, à la pause, aux textes ou aux déclencheurs.
Départ reculé de 54,2 m, rue élargie de 5 à 8,8 m, place de 26 × 23 m et deux impasses de 3,9 m. Sol et murs contrôlés par traces.
Façades à étage, puits, étals, chariots, tonneaux, silhouettes, bannières, pavés, éclairage, clocher et arcades. Fumée Niagara existante active après le cri.
`Docs/Assets-Inventaire.md` absent. Décor créé dans Unreal sans ajout de pack. Référence résiduelle aux tags Bitpart neutralisée par réglage.
Chrono en éditeur du premier écran au titre de fin, pilote sans saut de dialogue hors hospice, huit appuis de passage. Même ordre des neuf scènes.
Avant sur lot 16 **9 min 48,2 s**. Après sur 17B **10 min 14,5 s** (+26,3 s). Départ validé vers 2,2 s. Cible 8–15 min atteinte.
Le rejeu local inclut les raccourcis 17C (H/J), exclus du build. Dernières retouches de matériaux après le chrono. Relevés locaux sous `Saved/Lot17B/{avant,rejeu}/tests`.
Poursuite de 9,44 à 9,32 s, caméra à 12 m, quatre obstacles, zéro mort sur chaque essai automatisé. Cadrage serré en portrait.
Build Windows `D:\GameDev\Builds\Amarante\Mandat-Lot17B` lancé en 1280 × 720, carte chargée. Cuisson finale sans erreur ni avertissement.
À tester à la main dans le build complet, surtout manette, échec et reprise, collisions du petit décor et fluidité. Voir `Docs/A_TESTER_LOT17B.md`.
Avertissements au lancement : `[VSM] Non-Nanite Marking Job Queue overflow. Performance may be affected. This occurs when many non-nanite meshes cover a large area of the shadow map.`
`SpawnMissingNavigationData: No saved navigation data found for 'Default' in level 'PersistentLevel'. Spawning and rebuilding at runtime to recover - this has a performance cost. Rebuild navigation`
Blocages résolus en réutilisant l’éditeur compilé : `Unable to build while Live Coding is active. Exit the editor and game, or press Ctrl+Alt+F11 if iterating on code in the editor or game`
`System.IO.FileNotFoundException: Could not find file 'D:\GameDev\Builds\Amarante\Sources-Lot17B\Binaries\Win64\Amarante_AshesAwakenEditor.target'.`
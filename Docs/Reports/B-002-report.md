# B-002 : deux voies et repères de gameplay

## 30 novembre 2026

Résultat : **PASS technique**. Ticket ouvert. B-001 est aussi ouvert : Dyllan fera ses tests plus tard et demande de continuer.

### Point de retour
- La copie de la carte hors du projet, prévue avant B-002, a été **bloquée par une règle d'interdiction** (`.claude/settings.json` protège `Content/`). La modification par Unreal MCP, lancée en même temps, s'est faite. L'état exact de B-001 n'a **pas** de copie.
- Reste disponible : la version préparée dans Git, d'avant B-001. Aucun commit. Aucun `git add` lancé depuis.

### Construit
- Voie A, grand-rue : 3 tronçons de 6 m de large, 3 protections latérales (1,2 m de haut).
- Voie B, cours : 5 tronçons de 3 m de large, 4 virages à angle droit, 4 couvertures (1,2 m de haut). Elle rejoint le parvis par le côté.
- Murs `GB_CERT_*_Mur_*` supprimés puis recalculés pour ouvrir les passages. Total : 96 volumes `GB_CERT_*`, collision réglée sur `BlockAll`.
- 7 `TargetPoint` dans `Prototype/GameplayAnchors/Certification` : `ANCHOR_CERT_Depart`, `Entree_A`, `Entree_B`, `Parvis`, `Pilier`, `PointDeVueMoine`, `Reveil`.
- Placement et dimensions provisoires.

### Tests exécutés
- Marche automatique en PIE, 3 passages par voie, du départ au parvis, puis un trajet parvis-réveil. Aucun blocage.
- Temps départ-parvis : voie A 14,5 s (3 fois). Voie B 17,6 s (3 fois). Parvis-réveil : 18,2 s.
- Le script suit des points choisis qui évitent les couvertures. Ce ne sont pas des temps de joueur.
- Hauteur du personnage minimale 92,15 : aucune chute.
- Réouverture : 131 acteurs, 96 `GB_CERT`, 7 `ANCHOR_CERT`, 12 `GB_TUT`, 5 `ANCHOR_TUT`.
- Journal : aucune ligne `Error:` depuis le PIE.
- Non testés : choix au pas ou en course (la course arrive en C-001), caméra dans les cours, saut, collisions de chaque mur et couverture, lisibilité, nouvelle build.

### Constat à arbitrer
- La voie B, pensée comme raccourci, est **plus longue d'environ 3 s** que la grand-rue sur ce test. Décision de design à Dyllan.

### Fichiers
- Carte seulement : par rapport au point de retour, 1 fichier modifié, 108 nouveaux, 0 supprimé. Blueprints touchés : aucun.
- Capture de dessus : `Saved/VibeUE/Captures/capture-editor-20261130-204907.png`.

### Test de Dyllan
- Faire les deux voies jusqu'au réveil. Vérifier la caméra dans les cours, la lisibilité du carrefour et la différence entre les voies.

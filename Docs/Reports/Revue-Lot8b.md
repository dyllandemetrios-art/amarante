# Revue du correctif 8b (8 décembre 2026)

Complément à `Relecture-conformite-0812.md`. Écrit à part : le relecteur n'a pas d'outil d'ajout, et n'a pas voulu réécrire ce fichier à la main.

Sur pièces, sans ouvrir Unreal. Captures `01` à `05` de `Saved/Lot8b/` regardées. Les captures `06` à `11` ne l'ont pas été.

## Écarts, par gravité

### Moyen

- **Poutre, voie A.** La capture `01` ne montre pas la poutre posée sur le bassin d'Aëlya. Le corps semble couché devant elle. La capture `02` (sans combat) la montre bien en travers du corps. Source : rapport, « Correctif 8b », point 4. À revoir en jeu.

### Petit

- **Caméra à l'épaule.** Le décalage de côté suit le GDD, « Camera ». Mais la vue est haute et montre le corps entier (`04`, `05`), alors que le GDD dit « assez proche ». La distance reste à régler sur le prototype (même section). CONFORME à nuancer.
- **Statue Jacobus, forme.** Un mannequin sur un socle, sans fumée. Le GDD, « Déroulé et apprentissage », moment 7, décrit un moine en habit blanc dans la fumée. La durée de 2 à 3 secondes (LDD, « Carte d'intention micro ») est NON VÉRIFIÉE.
- **Jusquiame qui pulse (lot 8).** Pas un écart établi. À surveiller au regard du GDD, « Lumière et interdits » (« la magie ne scintille jamais »).

## « Référence canon » du correctif 8b

- LDD, « Interface principale », sous-titres : CONFORME pour les captures vues (`03`, `05`), dans la fenêtre testée.
- LDD, « Interface principale », interaction : CONFORME (« [E] Sentir la jusquiame », une seule invite). Manette NON VÉRIFIÉE.
- GDD, « Camera » : CONFORME à nuancer (voir plus haut).
- GDD, « Déroulé et apprentissage », moment 8 : reflet CONFORME en formes simples. Poutre : voir l'écart moyen.
- GDD, « Tutoriel », « Aucune commande » : ÉCART justement déclaré (C2).
- « Aucun texte ni contenu narratif ajouté » : rien de nouveau repéré.

## Les deux verdicts corrigés du lot 8

- **Jusquiame : juste.** GDD, « Tutoriel » (arrêt au réveil) et « Technologie et prototype » (mémoire hors périmètre). C2 et C8 sont bien cités.
- **Souvenir : juste.** GDD, « Mémoire et savoir » : le somnifère est sous « Exemple ». Le contenu du premier souvenir reste NON DÉFINI AU CANON.
- Précision : « écho à l'indice ou à un son de la rue » vient de `Docs/Specs/Prototype-Production.md`, F-003. La fiche F-003 des Specs V4 ne le dit pas.

## Choix non définis au canon (à valider par Dyllan)

- La lumière `CERT_Lumiere_Reflet`.
- Les valeurs de la caméra (`CapCameraReveil`, `DecalageEpaule`) et son orientation vers la jusquiame.
- La place de la jusquiame, sous le miroir.
- La poutre penchée, un bout au sol.
- La ligne de F en haut de l'écran.
- Les textes marqués provisoires restent hors canon.

## Statue Jacobus visible sans combat

**Pas de contradiction.**

- GDD, « Tutoriel » : la version de secours retire le combat, pas le regard de Jacobus.
- LDD, « Priorité de prototype » : le regard est en P1. La P0 ne le demande pas et ne l'interdit pas.
- LDD, « Carte d'intention micro » : il ne se bat pas et reste hors d'atteinte.

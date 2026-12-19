# F-002 : Jacobus, la chute, le réveil

**Verdict technique : PASS** (jeu simulé). Ticket ouvert.

## À tester mardi
1. Va au bout de la rue : vois-tu le moine blanc assez longtemps ?
2. Avance : la poutre, le noir, le réveil.
3. Vérifie que la cause de la chute se comprend.

## Ce qui a été fait
- Jacobus sur un socle. Il disparaît après 3 s (`LS_Jacobus`).
- `BP_AmaranteChute` : la chute, une seule fois.
- `LS_Chute` : la poutre qui tombe.
- Réveil au repère `ANCHOR_CERT_Reveil` (déplacé en hauteur et tourné).
- Lumière chaude dans l'hospice.

## Ordre de la chute
- Blocage du déplacement, poutre.
- 1,5 s, puis fondu au noir.
- 2 s de noir, transfert à l'hospice, retour de l'image.
- Observation perdue, commandes rendues.
- L'événement `DeclencherChute` pourra servir au combat (G-004).

## Bug trouvé et corrigé
- Le déplacement restait libre pendant la chute.
- Cause : la scène de Jacobus levait **tous** les blocages en se terminant.
- Correction : une scène ne lève que son propre blocage.

## Erreur de ma part à connaître
- J'ai d'abord donné à Jacobus un matériau **du moteur**. Mon enregistrement a réécrit le fichier `Engine/Content/BasicShapes/BasicShapeMaterial.uasset` (30/11, 22 h 45).
- Probable cause : Unreal y a ajouté l'option d'usage sur un squelette.
- Jacobus utilise maintenant `M_AmaranteBlanc`, dans le projet.
- Pour remettre le moteur d'origine : Epic Games Launcher, UE 5.8, **Vérifier** (libellé à confirmer). Je ne l'ai pas fait.

## Pas vérifié
- L'aspect à l'écran du moine, du noir et de la lumière.
- La build.

## Provisoire (à décider)
- Textes, durées, placement.

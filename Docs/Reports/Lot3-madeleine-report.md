# Lot 3 : Madeleine et moine (7 décembre 2026)

Tout est provisoire. **La QA n'a pas encore passé ce lot.**

## Ce qui est modifié

### Madeleine (nouvelle version, 7 secondes)

- Dolça vient vers Aëlya. La famille approche.
- La touche G maintenue tient la main, comme avant.
- Vidal pousse Amat vers Aëlya, puis tombe.
- Une poutre balaie la famille.
- Un pan de mur tombe et sépare le groupe. Des décombres ensevelissent la famille.
- Le chemin vers la nef reste libre.
- Sous-titre : « Dolça vient vers toi. (provisoire) »
- Nouveaux : séquence `LS_Madeleine_V2`, Blueprint `BP_AmaranteMadeleine`, dossier de carte `CERT_Madeleine`.

### Moine blanc (Jacobus)

- Déplacé au bout de la rue, devant la barrière de flammes. Immobile, mains vides.
- Il apparaît à la première touche et reste 2,5 secondes.
- Son socle est masqué (pas supprimé).
- Ancienne position : 11170, 9850, 120. Nouvelle : 10780, 9850, 0.

## Où régler

- Acteur `CERT_Madeleine_Reglage`, réglage `bNouvelleVersion`. Décoché : l'ancienne scène de 4 secondes.
- `DureeNouvelle` : durée du blocage et de la main (7). La séquence elle-même dure 7 secondes.
- `TexteNouveau` : sous-titre de la nouvelle version.
- Pour retoucher les mouvements : ouvrir `LS_Madeleine_V2` dans le Séquenceur (Sequencer).

## Testé par l'auteur

- PASS : parcours voie A après redémarrage d'Unreal, jusqu'à l'écran de fin.
- PASS : parcours voie B, jusqu'à l'écran de fin.
- PASS : mur levé, famille ensevelie, joueur libre après la scène.
- PASS : moine visible puis parti après environ 2,5 s. Vu sur capture en jeu.
- PASS : `bNouvelleVersion` décoché joue l'ancienne séquence.
- PASS : `bCombatActif` décoché, le moine du combat est caché.
- PASS : build `Mandat-Lot3`, 0 erreur, 2 lancements sans erreur.

## Limites du test de la voie B

- La porte des cours a été « laissée ouverte » directement par le test. Le dialogue avec Amat n'a pas été joué.
- Le pilote automatique attend que le garde s'éloigne, puis court. Sans cela, il est capturé à chaque essai.

## Non vérifié

- Le ressenti « j'ai essayé, ça n'a pas marché » : à juger par Dyllan.
- La touche G tenue pendant la nouvelle scène (la mécanique n'a pas changé).
- La scène dans la build, à l'œil.
- Parcours complet avec `bCombatActif` décoché.
- Un petit déplacement de Dolça (pour qu'elle ne soit pas cachée par Aëlya) a été fait après les parcours. La build le contient.

## Vu en passant

- `PWL_Light_Manager/BP_Lighting_Manager` (pack externe) affiche deux erreurs de compilation dans le journal de l'éditeur. La build passe. Non modifié.

## Correctif après la QA (7 décembre, build `Mandat-Lot3b`)

### Problème

- Vidal tombait, se relevait, retombait : l'animation de mort bouclait.
- Les animations de mort du mannequin s'arrêtent à 85 cm du sol. Elles ne suffisent pas pour rester à terre.

### Correction

- La chute se joue une fois, puis Vidal est remplacé par un mannequin couché : `CERT_Vidal_ATerre`.
- Ce mannequin vient du pack `FreeAnimationLibrary` (pose couchée). Il reste sous le sol avant la chute.
- Les autres animations de la séquence (marche, course, attente) bouclent normalement.

### Testé par l'auteur

- PASS voies A et B : tête de Vidal à 24 cm de 4,1 s à 6,1 s, puis ensevelissement.
- PASS : build `Mandat-Lot3b`, 0 erreur, 2 lancements sans erreur.

### Non vérifié

- Le passage « il tombe » vers « il est couché », vu à l'œil en jeu. La QA n'a pas repassé le correctif.

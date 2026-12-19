# Lot 4 : combat au pilier (7 décembre 2026)

Tout est provisoire. **La QA n'a pas encore passé ce lot.**

## Ce qui est modifié

- À chaque touche, Aëlya se tourne vers le ribaud.
- Le ribaud encaisse (il se plie), puis recule en glissant vers le pilier.
- À la troisième touche, la caméra se relève un peu. La poutre tombe sur Aëlya, dans le cadre. Puis noir et réveil.
- La poutre suit Aëlya pendant sa chute (l'attaque la fait avancer).
- Le texte « F : tu essaies d'observer » de l'hospice est déplacé, agrandi et noirci. Il est entier à l'image.
- Blueprint : `Combat/BP_AmaranteCombat`, deux fonctions ajoutées, `ReagirTouche` et `AnimerRibaud`.

## Où régler

Acteur `CERT_Combat` :
- `bCombatActif` : décoché, il n'y a plus de combat.
- `Recul` : distance de recul à chaque touche.
- `VitesseRecul` : vitesse du recul.
- `DureeChoc` : durée de la réaction (0,35 s).
- `AnimChoc`, `AnimAttente` : animations du ribaud.
- `HauteurPoutre`, `VitessePoutre`, `ArretPoutre` : la chute de la poutre.
- `InclinaisonCamera` : angle de la caméra à la troisième touche.

## Testé par l'auteur

- PASS : voie A avec combat, jusqu'à l'écran de fin.
- PASS : voie B avec combat, jusqu'à l'écran de fin.
- PASS : voie A sans combat (réglage coupé pendant le jeu), jusqu'à l'écran de fin. Ni ribaud, ni moine, ni poutre.
- PASS : trois touches, Aëlya tournée vers le ribaud, recul jusqu'au pilier.
- PASS : poutre visible à l'image au-dessus d'Aëlya (captures en jeu).
- PASS : moine visible après la première touche, parti ensuite.
- PASS : build `Mandat-Lot4`, 0 erreur, 2 lancements sans erreur.

## À savoir

- Un premier essai de la voie B n'a pas obtenu la capture forcée du garde au début. Le second essai est passé. Cause non cherchée.
- La réaction du ribaud reprend le début d'une animation de mort : les réactions de coup du mannequin sont faites pour se superposer à une autre pose.
- Le pilier n'a qu'une lumière orange, pas de vraies flammes. Non modifié.

## Correctif après la QA (texte de l'hospice)

- La QA a donné FAIL : seconde ligne hors écran, première illisible.
- Corrigé : texte en blanc sur un panneau sombre, face à la caméra du réveil, et exposition de cette caméra baissée.
- Vérifié par capture en jeu : les deux lignes sont entières et lisibles.
- Livré dans la build `Mandat-Lot5` (pas dans `Mandat-Lot4`).

## Non vérifié

- Le ressenti du combat joué à la main, et à la manette.
- La poutre et les réactions dans la build, à l'œil.
- Une touche donnée de côté par rapport à l'angle limite.

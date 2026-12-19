# Lot 2 : réveil à l'hospice (7 décembre 2026)

Tout est provisoire.

## Ce qui est modifié

- Un lit, un drap, un oreiller.
- Une guérisseuse debout à côté (mannequin, pas de dialogue).
- Un miroir de bronze qui reflète vraiment la scène.
- Un mur ferme la vue sur le couloir.
- Une courte scène : Aëlya est allongée (6 s), assise (4 s), puis debout.
- Le joueur ne bouge pas et ne tourne pas la caméra pendant la scène.
- Aucune barre de santé, aucune capacité. Le prototype s'arrête à l'écran de fin.
- Un texte au sol « à réécrire par Dyllan ».
- Lumière de l'hospice baissée (1500 vers 500).

## Textes changés (provisoires)

- Message du réveil : « Tu ne reconnais ni cette femme, ni ton reflet. »
  - Avant : « Hospice de Valcaire. Combien de temps ? »
- Message de fin : « Tu ne sais plus rien de ces dernières années. »
  - Avant : la voix lointaine qui dit « Les voisins passent toujours par là… »

## Le mannequin sur socle du couloir

- C'est Jacobus. Il vient du GDD.
- Il est conservé. Le nouveau mur le cache depuis l'hospice.

## Où régler

- Acteur `CERT_Reveil_Allonge`, réglage `bReveilAllonge`.
  - Décoché : la scène allongée ne joue pas.
  - Si tu le décoches, remets aussi `CERT_Fin` > `AttenteMax` à 45 (elle est à 13).
- `DureeAllongee` et `DureeAssise` : durées des deux poses.

## Testé

- PASS : parcours complet après redémarrage d'Unreal, jusqu'à l'écran de fin.
- PASS : la scène allongée, assise, debout se joue.
- PASS : aucune erreur de Blueprint dans le journal.
- PASS (vue éditeur) : lit, pose couchée, pose assise, guérisseuse, reflet du miroir.

## Non vérifié

- Le cadrage de la caméra vu par un joueur.
- Le reflet du miroir dans la build.
- La touche F pendant le réveil.

## Origine des animations

- Poses couchée et assise : pack `FreeAnimationLibrary`, déjà présent dans le projet.

## Correctif après la QA (7 décembre, build `Mandat-Lot3b`)

- Problème : on pouvait marcher pendant le réveil. La ligne « le joueur ne bouge pas » était fausse.
- Cause : `BP_AmaranteChute` annulait tous les blocages 0,8 s après la téléportation.
- Correction : la chute ne retire plus que son propre blocage.
- PASS : voies A et B, joueur bloqué et immobile de 1,5 s à 11 s après le réveil, puis écran de fin.
- PASS : `bReveilAllonge` décoché, le joueur marche après la chute.
- Non vérifié : la QA n'a pas repassé le correctif.

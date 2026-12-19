# Lot 6 : esquive (G-002), correctif du déplacement

7 décembre 2026. Rapport de l'auteur. **La QA n'a pas encore passé ce lot.**

## En bref

- L'esquive fait maintenant un élan net d'environ **3 m en 0,25 s**.
- Elle ne fait plus le petit saut. Elle s'arrête contre les murs.
- Tout est **provisoire**. Tes réglages sont sur le personnage, bloc « Esquive ».

## À tester (par toi)

1. Dans la première rue, à l'arrêt, appuie sur **V** : Aëlya avance d'environ 3 m.
2. En marchant puis en courant (Maj), appuie sur **V** : tu dois voir un à-coup vers l'avant, puis un court arrêt.
3. En tenant une direction (côté ou arrière), appuie sur **V** : l'élan suit cette direction.
4. Face à un mur, appuie sur **V** : elle s'arrête contre lui.
5. Juge la distance et l'arrêt qui suit.

## Le défaut mesuré avant correction

- À l'arrêt : 212 cm. L'élan existait.
- En marche : 212 cm à 0,6 s, contre 360 cm sans esquive.
- En course : 212 cm à 0,6 s, contre 480 cm sans esquive.
- Donc en mouvement, l'esquive **freinait** au lieu d'avancer.
- Le personnage passait en état « chute » : l'animation de saut jouait.
- Je n'ai pas reproduit un déplacement totalement nul.

## La cause

- `LaunchCharacter` (lancer le personnage) le met en chute un court instant.
- Au sol, le freinage de marche (`Braking Deceleration Walking` = 2000) coupe vite l'élan.
- Les commandes restaient ensuite bloquées jusqu'à la fin de la récupération.
- La piste « friction au sol » n'était pas la bonne : la friction de freinage vaut 0.

## La correction

- Un seul fichier modifié : `Content/Amarante/Joueur/BP_AmaranteCharacter`.
- Pendant `DureeEsquive` : vitesse fixée à `VitesseEsquive`, freinage mis à 0.
- Ensuite : freinage remis, personnage arrêté, commandes rendues après `Recuperation`.
- Je n'ai pas utilisé `AddActorWorldOffset` (déplacer l'acteur à la main). Le composant de marche gère déjà les murs.
- L'ancien saut n'est pas supprimé : coche `bAncienneEsquive` pour le retrouver (décoché). Remets alors `VitesseEsquive` à 900.

## Réglages provisoires

- `VitesseEsquive` : **1200** (avant : 900). À 900, l'élan se voyait à peine en course.
- `DureeEsquive` : 0,25 s. Cette variable existait mais ne servait pas.
- `Recuperation` : 0,6 s, inchangée.
- Distance = vitesse × durée.

## Mesures après correction (jeu simulé)

- Arrêt, marche, course, recul : 300 cm en 0,25 s.
- Aucun passage en chute.
- Accroupi (C tenu) : 300 cm aussi.
- Face à un mur à 110 cm : arrêt au contact (115 cm parcourus).
- Collé au mur : 15 cm, aucune traversée.
- Course vers le mur du carrefour : arrêt au contact.
- En biais à 45 degrés : elle glisse le long du mur.
- Freinage revenu à 2000 après l'esquive.

## Parcours complet (après redémarrage d'Unreal)

- Voie A, course tenue, sans esquive : écran de fin atteint.
- Voie B, course tenue, sans esquive : écran de fin atteint, avec **une capture** au passage du garde, puis réussite.
- Voie B avec le pilote habituel (course au carrefour) : écran de fin, sans autre capture que celle forcée par le test.
- Le choix « porte ouverte » d'Amat est appliqué par le test, sans le dialogue.
- Journal de l'éditeur : aucune erreur de Blueprint.

## Build

- `D:\GameDev\Builds\Amarante\Mandat-Lot6`
- Windows Development : réussie, 0 erreur, 0 avertissement.
- Deux lancements : carte de certification chargée, aucune erreur dans le journal.

## Points à décider (rien n'a été changé)

- **Manette, bouton B** : il sert à l'esquive **et** à s'accroupir. Un appui fait les deux. Choix possible : mettre l'accroupi sur le clic du stick droit (libre).
- **Pendant la poursuite en course automatique**, V ne fait rien : les commandes sont bloquées. C'était déjà le cas avant. Veux-tu l'esquive à ce moment ?
- **Récupération** : sur 1 s, marcher avec une esquive fait 418 cm, sans esquive 595 cm. L'esquive coûte du terrain. Baisse `Recuperation` (par exemple 0,35) si c'est trop lourd.

## Pas vérifié

- Vrai clavier, vraie manette, sensation à l'écran.
- Image de l'élan : il n'y a pas d'animation d'esquive.
- Esquive dans la build : elle n'a été lancée que pour vérifier le démarrage.
- Pentes et marches.

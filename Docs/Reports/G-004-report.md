# G-004 : épée au sol et combat de base

**Verdict technique : PASS** (jeu simulé). Ticket ouvert. Autorisé avant I-001 par ton avenant.

## À tester
1. Au pilier : vise l'épée, **E**.
2. Frappe le ribaud 3 fois : **clic gauche** (manette : X).
3. **Ressenti :** chaque attaque fait avancer Aëlya d'environ 1,5 m. Acceptable ?
4. Vois-tu Jacobus après la 1re touche ? La poutre te tombe-t-elle dessus ?

## Revenir à la version sans combat
- Dans la carte, sélectionne `CERT_Combat` et décoche **`bCombatActif`**.
- L'épée, le ribaud et la barrière disparaissent. La chute se déclenche au bout de la rue, comme avant.
- La build fournie a le combat **activé**.

## Ce qui a été fait
- Une barrière de flammes ferme la sortie de la place du pilier.
- Une seule attaque. Une touche si le ribaud est à portée (2,3 m) et devant. 0,8 s entre deux touches.
- Il recule vers le pilier à chaque touche.
- 1re touche : Jacobus apparaît 2,5 s.
- 3e touche : poutre, puis la chute habituelle (noir, réveil).
- Aucun autre pouvoir.

## Blueprints
- `Combat/BP_AmaranteCombat` : `AppliquerMode`, `PrendreEpee`, `Attaquer`.
- `Combat/BP_AmaranteEpee` : enfant de l'objet examinable.
- Personnage : un bloc « Attaquer ».

## Ressources utilisées (déjà dans le projet)
- Animation `MM_Attack_01` et `MM_Idle` : mannequin du modèle Third Person / Combat d'Epic.
- Mannequins Manny et Quinn.

## Provisoire
- L'épée et la poutre sont des cubes. Les flammes sont un bloc et une lumière orange.
- Le ribaud n'a aucune réaction animée : il glisse en arrière. Il n'attaque pas.

## Testé
- Sans épée, hors de portée, de dos : aucune touche.
- Double clic rapide : une seule touche.
- 3 touches, recul, Jacobus, poutre, noir, réveil, observation perdue.
- Variante **sans** combat : parcours complet jusqu'à la fin.
- Variante **avec** combat : parcours joué jusqu'au réveil. L'examen du souvenir après combat est validé en test isolé.
- Dans le parcours avec combat, mon script n'a pas réussi à examiner le souvenir. La cause exacte dans le script n'est pas identifiée.
- Aucune ligne d'erreur au journal.

## Pas vérifié
- Le combat joué par une personne, la manette, l'animation à l'écran.

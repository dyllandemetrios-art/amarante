# F-001 : la Madeleine

**Verdict technique : PASS** (jeu simulé). Ticket ouvert.

## À tester mardi
1. Entre dans la nef.
2. Regarde la poutre tomber et Dolça s'éloigner.
3. Vérifie que le geste se comprend, puis que tu repars.

## Ce qui a été fait
- `BP_AmaranteScene` : un bloc **réutilisable** pour les moments racontés.
- `LS_Madeleine` : une **Level Sequence** (cinématique). La poutre tombe, Dolça recule.
- Trois mannequins : Vidal, Amat, Dolça.
- Sous-titre : « La foule se referme. La main de Dolça lâche la tienne. »

## Comment marche `BP_AmaranteScene`
- Une seule fois, quand le joueur entre dans sa zone.
- Bloque le déplacement, si la case est cochée.
- Affiche le sous-titre et joue la cinématique, s'il y en a une.
- Après `Duree`, retire le sous-titre et lève **son** blocage.

## Testé
- Pendant la scène : déplacement bloqué, sous-titre, poutre au sol.
- Après : le personnage avance. La scène ne se rejoue pas.
- Ces essais datent d'avant la correction du blocage (voir F-002). Le parcours complet les rejoue.

## Pas vérifié
- Le cadrage et la lisibilité à l'écran.
- La caméra reste celle du joueur : aucun plan cinématique.
- La poutre n'a pas de collision.

## Provisoire (à décider)
- Texte, placement, durée de 4 s.

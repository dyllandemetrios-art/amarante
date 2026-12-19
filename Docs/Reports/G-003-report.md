# G-003 : tenir la main de Dolça

**Verdict technique : PASS** (jeu simulé). Ticket ouvert.

## À tester
1. Va à la scène de la Madeleine. Une ligne apparaît : « Maintiens G (ou la gâchette droite) : tiens la main de Dolça ».
2. **Maintiens G** (ou la gâchette droite) pendant les 4 s : « Tu serres sa main jusqu'au bout. La foule l'emporte quand même. »
3. **Ne fais rien** (ou relâche tôt) : « Ta main s'ouvre. La foule l'emporte. »
4. Dans la pause, mets « Observer » en **bascule** : un appui suffit pour tenir la main (même réglage, noté dans le menu).
5. Dans les trois cas : même scène, même fin, même suite du parcours.

## Ce qui a été fait
- Action `IA_AmaranteMain` : G au clavier, gâchette droite à la manette. Dans `IMC_Default`.
- Personnage : variable `bMainTenue` (maintien, ou bascule si l'option est active).
- `Recit/BP_AmaranteMain` : placé sur `CERT_Main_Dolca`, même zone que `CERT_Scene_Madeleine`.
  - Durée `Duree` = 4 s, seuil `Seuil` = 0,6 (60 % du temps tenu).
  - Textes réglables : `TexteTenu`, `TexteLache`.
- `Recit/WBP_AmaranteMain` : la ligne à l'écran.
- **La scène F-001 n'est pas modifiée** : le blocage du déplacement et la séparation restent les siens.

## Testé (jeu simulé)
- Maintien 3,8 s : 3,7 s tenues, retour « tenu ».
- Rien : 0 s tenue, retour « lâché ».
- Bascule : un appui, puis relâché, la main reste tenue jusqu'à la fin.
- La ligne disparaît après le retour (2,5 s).

## Pas vérifié
- Vrai clavier et manette, lisibilité de la ligne à l'écran, chevauchement avec le sous-titre de la scène.
- Le rythme de 4 s : valeur provisoire.
- Pas d'animation de main : provisoire, texte seul.

# E-003 : échec et reprise de la fuite

## 30 novembre 2026

Résultat : **PASS technique** en jeu simulé. Ticket ouvert.

### Assets
- Nouveaux : `BP_AmaranteReprise`, `WBP_AmaranteEchec`.
- Modifiés : `BP_AmaranteGardeController`.
- Carte : `CERT_Reprise`, `ANCHOR_CERT_Reprise` (avant le carrefour).

### Les Blueprints expliqués
- `BP_AmaranteReprise` (le **gestionnaire de reprise**, posé dans la carte, qui désigne le garde et le point de reprise) :
  - au démarrage, il mémorise la place du garde ;
  - `Echec`, une seule fois : écran d'échec, curseur, bouton sélectionné, jeu en **pause** ;
  - `Reprendre` : fin de pause, écran retiré, commandes rendues au jeu, joueur au point de reprise, garde à sa place, alerte effacée, ronde relancée. Il ne touche pas à l'indice.
- `WBP_AmaranteEchec` : « Un garde vous a rattrapee. » et le bouton Reprendre, qui appelle le gestionnaire.
- `BP_AmaranteGardeController` : en poursuite, si le joueur est vu à moins de `DistanceCapture` (150 cm), il déclenche `Echec`. En passant en alerte, le garde se tourne maintenant vers le joueur.

### Défaut trouvé et corrigé
- Au premier essai, aucune capture : le garde restait en alerte au bout de sa ronde.
- Interprétation : il s'arrêtait en plein demi-tour, le joueur au bord de son champ de vision. La correction d'E-002 ne traitait que le clignotement du signe.
- Correction : il se tourne vers le joueur en entrant en alerte. Les captures ont ensuite fonctionné.

### Tests (PIE, déplacements par script, bouton actionné par script)
- Trois cycles : capture (après 1,9 s, 4,3 s et 4,3 s), jeu en pause, un écran, curseur visible. Après Reprendre : écran retiré, pause levée, joueur à (2700, 15000), garde en patrouille sans signe, indice toujours trouvé, et le personnage avance de 178 à 180 cm en 0,5 s.
- Deux voies avec le garde actif : arrivée au parvis sans capture en course (A 7,9 s, B 10,4 s) et en marche (A 10,3 s, B 13,4 s). En marche sur B, le garde a poursuivi sans rattraper. Un seul essai par cas, trajet idéal.
- Écran d'échec vérifié à l'image : message et bouton lisibles.
- Aucune ligne `Error:` au journal.

### Non vérifié
- **Vrai clic ou touche** sur le bouton : le script a déclenché son événement directement. Focus clavier et manette non testés.
- Difficulté et ressenti : le garde n'a rattrapé aucun passage automatique.
- Objectif de fuite : il reste affiché après la reprise (le signal d'attaque n'est pas remis à zéro, c'est voulu).
- Redémarrage complet par un bouton (pas encore de menu). Relancer le jeu efface l'indice.
- Décision de porte (G-001, pas commencé). Build Windows.

### Test de Dyllan
- Se faire prendre trois fois, cliquer sur Reprendre, puis refaire avec Entrée ou la manette. Réussir ensuite par chaque voie.

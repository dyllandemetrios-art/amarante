# G-002 : esquive courte pour la fuite

**Verdict technique : PASS** (jeu simulé). Ticket ouvert.

## À tester
1. **V** (clavier) ou **B** (manette) : Aëlya fait un élan court. Environ **2 m**.
2. En mouvement : l'élan suit la direction que tu tiens. À l'arrêt : devant elle.
3. Près d'un mur : elle s'arrête contre lui, elle ne le traverse pas.
4. Pendant l'élan puis la récupération (0,6 s), les déplacements sont bloqués. Puis tout revient.
5. Sans jamais esquiver, la course seule finit toujours les deux voies.
6. L'invite « Esquive : V (ou B à la manette) » s'affiche **une fois**, à l'entrée du carrefour, 5 s.

## Ce qui a été fait
- Action `IA_AmaranteEsquive` : V et bouton B de la manette (dans `IMC_Default`).
- Personnage, bloc « ESQUIVE » :
  - `VitesseEsquive` = 900 (distance de l'élan), `Recuperation` = 0,6 s. Les deux sont réglables.
  - Impossible pendant une scène (déplacement déjà bloqué) ou pendant une esquive.
- `Recit/BP_AmaranteInviteEsquive`, placé sur `CERT_Invite_Esquive` (x = 3400, avant le garde).
- Réutilise `WBP_AmaranteMain` pour la ligne affichée.

## Testé (jeu simulé)
- À l'arrêt : avance d'environ 210 cm devant elle, puis le blocage tombe.
- Contre le mur nord du carrefour : arrêtée à 36 cm du mur (le rayon du personnage).
- L'invite apparaît à l'entrée de sa zone.

## Pas fait
- **Pas d'obstacle bien visible** : à toi de préparer le passage (la fiche te le confie). L'esquive ne contourne aucun obstacle pour l'instant.
- Pas d'animation d'esquive : provisoire, glissement du mannequin.

## Pas vérifié
- En mouvement avec une vraie touche, manette, sensation à l'écran.
- Esquive pendant la poursuite scénarisée : non rejouée.
- `DureeEsquive` est une variable restée inutilisée sur le personnage : à ignorer.

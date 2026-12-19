# F-003 : souvenir et fin relançable

**Verdict technique : PASS** (jeu simulé). Ticket ouvert.

## À tester mardi
1. Au réveil, maintiens F : une explication s'affiche.
2. Trouve le cube à examiner.
3. Fais dire à quelqu'un ce qu'Aëlya a perdu.
4. Clique sur **Recommencer**.

## Ce qui a été fait
- Après la chute, F ne révèle plus rien. Une ligne l'explique, une fois.
- `CERT_Souvenir_Hospice` : un objet à examiner (« Écouter »).
- `BP_AmaranteFin` : attend cet examen, ou **45 s** au plus.
- Puis le fragment, 6 s, l'écran de fin et la pause.
- **Recommencer** recharge la carte.

## Testé
- Observation inactive après la chute, explication affichée.
- Examen du souvenir, fragment, écran de fin, jeu en pause.
- Après Recommencer : départ, indice, signal, chute et fin remis à zéro.
- Le bouton a été actionné par script.

## Pas vérifié
- Le délai de secours de 45 s.
- Un vrai clic, le clavier, la manette.

## Provisoire (à décider)
- Le texte du souvenir reprend une phrase d'Amat citée au backlog.
- Le cube est une forme d'attente.

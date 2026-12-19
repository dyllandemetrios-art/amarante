# H-001 : pause, commandes et accessibilité

**Verdict technique : PASS** (jeu simulé), sauf le remappage. Ticket ouvert.

## À tester
1. **P** ouvre la pause (Échap aussi, dans la build).
2. Boutons : Reprendre, Observer, **Sensibilité**, **Texte**, Recommencer, Quitter.
3. Sensibilité : 1,0 → 1,25 → 1,5 → … (la caméra tourne plus vite).
4. Texte : 1,0 → 1,25 → … (tous les écrans grossissent).
5. Ferme le jeu, relance : les réglages sont **gardés**.
6. À la manette : l'invite passe de **[E]** à **[A]**, et revient au clavier.

## Ce qui a été fait
- Pause, bascule d'observation (déjà là).
- **Réglages enregistrés** : slot `Reglages` (`BP_AmaranteReglages`), chargés au démarrage.
- **Sensibilité** : variable du personnage, appliquée au contrôleur.
- **Taille des textes** : chaque écran réduit/agrandit ses enfants (`AppliquerEchelle`).
- **Invite** : le personnage retient le dernier appareil (`bManette`). L'invite écrit [A] ou [E].

## Testé (jeu simulé)
- Pause ouverte, deux appuis sur Sensibilité (1,5), un sur Texte (1,25), Reprendre.
- Relance du jeu : 1,5 et 1,25 retrouvés.
- Touche manette : `bManette` vrai. Touche clavier : faux.

## Pas fait
- **Remappage des touches** : demande un écran de capture et les réglages utilisateur d'Enhanced Input. Pas fait proprement, donc pas fait.

## Pas vérifié
- Quitter, vrai clic, focus clavier et manette réels.
- L'invite [A] vue à l'écran (seule la variable est testée).
- Z et Q sont maintenant ajoutés (voir le tableau des touches).
- Les réglages de mon test restent dans le slot de l'éditeur (1,5 / 1,25).

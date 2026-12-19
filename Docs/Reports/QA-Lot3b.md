# QA du lot 3b : contre-vérification du correctif (7 décembre 2026)

## Verdict

**PASS sur les trois points demandés.**

- Vidal tombe une seule fois et reste à terre.
- Le réveil bloque la marche et la caméra.
- Voies A et B jusqu'à l'écran de fin, sans erreur de Blueprint.

Deux choses à juger par Dyllan (voir « À regarder ») : le remplacement de Vidal et l'hospice très blanc.

## Conditions du test

- Jeu lancé dans l'éditeur (PIE, « jouer dans l'éditeur »), pas dans la build.
- Avant le test : aucun fichier non enregistré, jeu arrêté. Dernier fichier modifié à 18:15.
- Trois parcours : voie A, voie B, puis voie A avec `bReveilAllonge` décoché.
- Touches simulées : E, G (non tenue ici), Z, Q, D, Maj gauche, clic gauche. Souris simulée par les actions `IA_Look` et `IA_MouseLook`.

## 1. Vidal : PASS

- **PASS, une seule chute.** Position lue à chaque image (463 à 472 images par parcours, 3 parcours).
  - La tête de Vidal descend de 158 à 102 cm. La plus grande remontée est de 10 cm (sa marche).
  - Ordre unique : Vidal debout, puis mannequin couché `CERT_Vidal_ATerre`, puis plus rien. Aucun retour.
- **PASS, il reste à terre.** Tête à 25 cm d'environ 4,1 s à 6,5 s. Il descend sous le sol à 6,5 s, quand les décombres tombent.
- **PASS, passage de la chute au couché.**
  - Vers 3,85 s, les deux mannequins sont échangés. Dans la séquence, l'échange dure 3 images (0,1 s, images 114 à 117).
  - Captures : `02` (penché à 3,5 s, absent à 3,7 s, couché à 3,9 s).
- Captures de la scène : `01` (caméra tournée vers Vidal), `02` (zoom), `03` (caméra par défaut).

## 2. Réveil à l'hospice : PASS

### Scène allongée (réglage enregistré)

- **Témoin au début de partie.** Les mêmes commandes déplacent le joueur de 200,15000 à 468,15133 et tournent la caméra de 0 à 52 degrés (voie B).
- **PASS, marche bloquée.** Z, D et Q essayées à 0,2 s, 1,2 s, 3 s, 5 s et 8 s après le réveil. Position fixe : 12000,7875.
- **PASS, caméra bloquée.** Souris poussée aux mêmes moments. Direction fixe (-20, 30) et position fixe (11720, 7640, 240).
- Résultat identique en voie A et en voie B. Capture `04`.
- À savoir : à 11 s (Aëlya debout), le joueur est **toujours bloqué**, jusqu'à l'écran de fin.

### `bReveilAllonge` décoché

- Réglage changé seulement dans le monde de jeu. `AttenteMax` mis à 45, aussi seulement en jeu.
- **PASS.** À chute + 5 s, la touche Q déplace le joueur de 12000,7875 à 11844,8128 (environ 3 m). La caméra tourne.
- Avant cela (chute + 1,5 s), la marche est bloquée par la chute. C'est normal.
- Capture `05`.
- Limite : réglage changé après le démarrage. Le cube à écouter est resté caché, donc **NON VÉRIFIÉ** : l'ancien souvenir avec ce réglage.

## 3. Parcours et journaux : PASS

- **PASS, voie A.** Écran de fin à 79 s : « Fin du prologue. Aelya ne se souvient plus. » Capture `06`.
- **PASS, voie B.** Même écran à 98 s. Captures `07`, `08`.
  - Dialogue d'Amat joué : touche E, puis « Laisse-la ouverte ». Porte ouverte.
  - Une capture par le garde à 20 s, puis « Reprendre » et réussite.
- **PASS, parcours sans la scène allongée.** Écran de fin à 112 s (attente réglée à 45).
- **PASS, journaux.** `Saved/Logs/Amarante_AshesAwaken.log` :
  - lignes ajoutées pendant la QA : aucune ligne avec « Error », « Accessed None » ou « Blueprint Runtime Error » ;
  - journal entier : aucun « Accessed None » ni « Blueprint Runtime Error ».

## À regarder (hors des trois points)

- **Remplacement de Vidal.** Il n'atteint pas le sol en tombant : il est encore penché (tête à 1 m), puis il est couché d'un coup, jambes levées. Vu de près, cela peut se voir comme un saut.
- **Caméra par défaut.** Vidal à terre est petit et en partie caché par les autres (capture `03`).
- **Hospice très blanc** (captures `04`, `07`). Le sous-titre et le texte de fin se lisent mal. Vu dans l'éditeur seulement.
- **Texte coupé en bas** à l'hospice : « F : tu essaies d'observer. » est à moitié hors de l'écran (capture `07`).
- « Objectif : fuir vers la Madeleine » reste affiché jusqu'à la fin (déjà signalé).

## NON VÉRIFIÉ

- La build `Mandat-Lot3b` : non lancée par la QA.
- `bCombatActif` et `bPoursuiteActive` : non retestés (hors de cette contre-vérification). PASS dans `QA-Lot3.md`, avant le correctif de `BP_AmaranteChute`.
- Manette, vraie souris, touche G tenue.
- Le ressenti des scènes : à juger par Dyllan.

## Limites

- Un pilote automatique joue. Les longs trajets ne passent pas par ZQSD.
- Les boutons (dialogue, Reprendre) sont déclenchés sans clic.
- Le pilote téléporte le personnage à certains endroits (capture forcée, Amat, combat).

## Fichiers

- Captures : `Saved/QA-Lot3b/` (8 images, non suivies par Git).
- Aucun asset, carte ou Blueprint modifié. Rien enregistré. `git status` identique avant le rapport.

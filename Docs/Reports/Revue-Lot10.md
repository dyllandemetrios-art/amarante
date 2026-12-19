# Revue du lot 10 et du correctif 9c (8 décembre 2026)

## L'essentiel

- **Aucun écart bloquant.**
- **Les deux textes de narration sont ceux de la fiche, mot pour mot, sans autre contenu.**
- Les références citées existent au canon. Deux sont à nuancer (points 1 et 2).
- Quelques points non définis au canon ne sont pas notés (point 5).
- Revue en lecture seule : Unreal n'a pas été ouvert, rien n'a été rejoué.

## Textes de narration : conformes

- Départ et garde : identiques à la fiche, « Les textes à lire pendant la démo ».
- Vu sur les captures `Saved/Lot10/01`, `08`, `11`.
- Vu aussi dans le journal `Saved/Logs/Amarante_AshesAwaken-backup-2026.12.08-10.43.03.log` (lignes 95506 et 95508).
- Quand les deux sont affichés ensemble, seule une ligne vide les sépare.
- Église : la phrase de la fiche est celle de l'écran du lot 9 (`Prologue-Decoupage-Lot9.md`, étape 5). La QA du lot 9 l'a lue dans le jeu.

## Référence canon, ligne par ligne

- GDD, moment 6, « se réfugie dans l'église » : référence exacte. CONFORME pour le texte, **partiel pour la mise en scène** (point 2).
- GDD, moment 6, Vidal pousse Amat et main de Dolça : référence exacte. La poussée est décrite dans le rapport du lot 3. « Scène inchangée » n'a pas été revérifié dans Unreal.
- Qui porte qui : NON DÉFINI AU CANON, bien noté.
- Moment et lieu du départ : **à nuancer** (point 1).
- Textes à l'écran, « sans fenêtre de tutoriel » : référence exacte (GDD, « Tutoriel » et « Déroulé et apprentissage »). Les textes n'enseignent aucune commande.

## Écarts, du plus grave au moins grave

### Moyens

**1. Le canon dit quelque chose sur le début de la fuite.**
- Source : LDD, « Carte d'intention micro », repère « Le carrefour » : « Bascule […] début de la fuite ».
- Le rapport écrit « Moment et lieu du départ de la maison : NON DÉFINI AU CANON ».
- Le départ de la maison n'est pas défini. Le début de la fuite, lui, est placé au carrefour.
- Le choix actuel (vers le carrefour) ne semble pas contredire le LDD. À citer avant que Dyllan décide d'un départ plus tôt.

**2. La famille ne se réfugie pas à l'image.**
- Sources : GDD, moment 6 ; LDD, « Parvis et nef de la Madeleine : refuge ».
- Le rapport, « À savoir » : la famille attend devant l'église, la scène ne la montre pas entrer.
- La ligne « Référence canon » écrit pourtant CONFORME. Seul l'écran noir raconte le refuge.

**3. Textes sans fond, non signalé.**
- Source : GDD, « Accessibilité » : sous-titres avec taille réglable, **fond opaque**, nom du locuteur.
- La taille est réglable. Il n'y a pas de fond (captures `01`, `08`, `11`). Le blanc passe sur le ciel.
- Une narration n'est pas forcément un sous-titre : à signaler, sans trancher.

**4. Correctif 9c : risques de régression non couverts.**
- Source : rapport du lot 9, « Correctif 9c », « Testé par l'auteur ».
- Seuls testés : pause pendant la saisie, et avancée tout droit après la saisie.
- Non testés, et non listés en « Non vérifié » :
  - rester immobile après les 5 secondes (le garde peut-il reprendre Aëlya ?) ;
  - pause, Reprendre ou Recommencer pendant le délai ;
  - la collision du garde bien rétablie ensuite (Aëlya passe à travers lui pendant le délai).
- La section n'a pas de ligne « Référence canon ».

### Faibles

**5. Points non définis au canon, pas notés.**
- Dolça posée à terre à l'église (décidé par la fiche).
- La place d'Amat et de Vidal pendant la saisie. Vidal n'intervient pas.
- « Elle défend son fils » est raconté seulement : rien ne le montre en jeu, hors Amat à côté d'elle.
- Référence utile absente : GDD, « Qui elle est à Béziers » (les enfants la considèrent comme leur mère). Elle appuie le mot « fils ».

**6. Réglages absents de « Où régler ».**
- Source : script de construction `lot10b.py` (dossier temporaire), à confirmer dans Unreal.
- Réglables mais non cités : `CourY`, `PorteDepart`, `VitesseSuivi`, `DistanceMasquage`, `RayonVue`.
- Écrits en dur : la limite X de la cour (1900) et la distance à la porte (700).
- Si la carte change au lot 11, ces valeurs peuvent casser le départ.

**7. Noms ambigus.**
- `DelaiGardeAuSol` : il retarde le garde de ronde, qui reste debout. Le garde au sol est un autre mannequin.
- `DureeLectureDepart` : c'est le seuil sous lequel les deux textes sont montrés ensemble. Le rapport ne l'explique pas.

**8. Dépendances des textes, non documentées.**
- Source : même script, fonction `Narrer`.
- Le texte du garde ne part qu'avec la saisie. Avec `bQTEActif` décoché, il ne devrait pas apparaître.
- Avec `bFamilleSuit` décoché, le texte dit toujours qu'ils fuient ensemble (le rapport dit « Les textes restent »).

**9. Lisibilité du portage.**
- Capture `01` : Dolça paraît flotter derrière Vidal, près du mur.
- Le rapport dit déjà qu'il n'y a pas d'animation. À juger par Dyllan.

## Assets déplacés

- Aucun déplacement signalé. Deux assets nouveaux dans `Content/Amarante/Recit/` : `BP_AmaranteFamille` et `WBP_AmaranteNarration` (présents sur le disque).

## Vérifié aussi

- Pause à 150 % : menu libre (capture `09`).
- Journaux de `Saved/Logs/` : aucun « Accessed None » ni « Blueprint Runtime Error ».

## Non vérifié par cette revue

- Contenu réel des Blueprints et de la carte.
- La build, les touches réelles, le ressenti.

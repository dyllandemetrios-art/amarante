# Lot 10 : la famille fuit ensemble (8 décembre 2026)

Tout est provisoire. **La QA n'a pas encore passé ce lot.**

## L'essentiel

- Vidal (avec Dolça dans les bras) et Amat partent avec Aëlya et suivent son chemin.
- Deux textes de narration, en haut de l'écran, mot pour mot.
- À la Madeleine, chacun reprend sa place : la scène et ses QTE ne changent pas.
- Les deux défauts du lot 9 sont corrigés (rapport du lot 9, « Correctif 9c »).

## Ce qui est modifié

1. **Nouveau `BP_AmaranteFamille`** (dossier `Recit`), acteur `CERT_Famille_Fuite`.
   - Il réutilise les trois silhouettes de la Madeleine. Aucun mannequin ajouté.
   - Départ : quand Aëlya dépasse la cour, vers le carrefour.
   - Sans collision, sans IA.
   - L'Amat de la cour est caché pendant la fuite : pas de double.
   - Au garde : Amat se tient juste à côté d'elle.
   - Un suiveur qui gênerait la caméra est caché un instant.
2. **Nouveau `WBP_AmaranteNarration`** : copie du sous-titre, placée en haut. Suit la taille des textes. Caché en pause.
3. Carte : un acteur ajouté. Rien n'est supprimé.

## Où régler (`CERT_Famille_Fuite`)

- `bFamilleSuit` : décoché, la famille ne bouge pas. Les textes restent.
- `bNarrationActive`, `TexteDepart`, `TexteGarde`, `DureeNarration` (8 s), `DureeLectureDepart` (5 s).
- `LigneDepartX` (1550) : l'endroit où la famille part.
- Placement : `RetardVidal`, `CoteVidal`, `RetardAmat`, `CoteAmat`, `AmatAuGarde`, `DecalageDolca`, `TailleDolcaPortee`.

## Testé par l'auteur (éditeur, parcours pilotés par script, touches simulées)

Après redémarrage d'Unreal :

- PASS : voie A jusqu'à l'écran de fin, famille comprise.
- PASS : voie B jusqu'à l'écran de fin (choix d'Amat appliqué par script).
- PASS : saisie à 100 %, puis pause : le menu est libre.
- PASS : 0 « Accessed None » dans les journaux.

Avant redémarrage, avec les mêmes Blueprints :

- PASS : textes à 125 % et 150 %, sans toucher l'invite.
- PASS : saisie ratée, puis Reprendre : famille replacée, texte du garde revenu.
- PASS : Recommencer pendant la saisie : tout revient au départ.
- PASS : retour à la maison avant l'attaque : la famille reprend sa place, l'Amat de la cour revient.
- PASS : dans la cour sans avoir choisi, l'Amat de la cour est là pour le dialogue.
- PASS : `bFamilleSuit` décoché : parcours complet, personne ne bouge.
- PASS : poursuite décochée : parcours complet, la famille suit.
- Réglages de test remis. `Reglages.sav` remis à son état d'origine.

## Captures (`Saved/Lot10/`)

- `01`, `07` : le départ (100 %, 150 %).
- `08`, `11` : au garde (150 %, 100 %).
- `09`, `12` : pause pendant la saisie (150 %, 100 %).
- `03` : marche libre après la saisie. `04`, `05` : la poursuite.
- `06` : à l'église, Dolça à terre. `10` : sans poursuite (125 %).
- `02` et `03` datent d'avant le dernier réglage de la place de Dolça.

## À savoir

- Dolça est un mannequin debout posé contre le bras de Vidal. Il n'y a pas d'animation de portage.
- Au garde, Dolça est en partie cachée derrière Vidal.
- Comme le départ est proche de l'attaque (environ 2 à 3 secondes en marchant), les deux textes s'affichent souvent ensemble pendant la saisie.
- Dans un virage serré, ou près d'un mur, un suiveur peut sortir du cadre, disparaître un instant ou frôler le mur.
- À la Madeleine, le changement de place se fait sous l'écran noir. Écrans coupés : il se voit.
- La famille attend devant l'église à ses places d'avant : la scène ne la montre pas entrer.
- Après la Madeleine, l'Amat de la cour reste caché.

## Non vérifié

- Build jouée à la main, vrai clavier, vraie manette, écran 16:9.
- Le dialogue d'Amat joué à la main.
- Écrans noirs coupés et variante sans combat avec la famille.
- Le ressenti : place de la famille, lisibilité du « portage », temps de lecture.

## Référence canon

- GDD V4.9, « Déroulé et apprentissage », moment 6 (la famille se réfugie dans l'église) : CONFORME. Fuir ensemble est compatible.
- GDD, moment 6, Madeleine (Vidal pousse Amat, la main de Dolça) : CONFORME, scène inchangée.
- Qui porte qui pendant la fuite : NON DÉFINI AU CANON : décision de Dyllan (Vidal porte Dolça, Aëlya protège Amat).
- Moment et lieu du départ de la maison : NON DÉFINI AU CANON : décision de Dyllan (choix provisoire : après la cour).
- Textes de narration à l'écran : ajout hors canon décidé par Dyllan. GDD « Tutoriel », « sans fenêtre de tutoriel » : ils racontent, ils n'enseignent aucune commande.

## Décisions pour toi

- La famille doit-elle partir ici, ou plus tôt (par exemple après la discussion avec Amat) ?
- Deux textes ensemble pendant la saisie : on garde, ou un seul ?
- Délai du garde après la saisie : 5 secondes, trop ou pas assez ?

## Build

- `D:\GameDev\Builds\Amarante\Mandat-Lot10` : Windows Development réussie, 0 erreur, 0 avertissement.
- Deux lancements : la carte se charge, 0 erreur, 0 « Accessed None ».
- Aucune partie jouée dans la build.

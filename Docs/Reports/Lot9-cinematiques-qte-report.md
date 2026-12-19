# Lot 9 : écrans de cinématique, saisie du garde, poutre, réveil (8 décembre 2026)

Tout est provisoire. **La QA n'a pas encore passé ce lot.**

## L'essentiel

- Quatre écrans noirs « Cinématique prévue » racontent ce qui sera filmé.
- Nouveau : le premier garde attrape Aëlya. En 8 secondes : 8 appuis sur E, ou E maintenu environ 3 secondes (manette X).
- La poutre tombe sur elle, puis noir tout de suite.
- Au réveil, Aëlya est allongée sur le dos.

## Ce qui est modifié

1. **Écrans noirs** (nouveaux `BP_AmaranteCinematiques` et `WBP_AmaranteCinematique`, dans `Recit`)
   - Acteur `CERT_Cinematiques` dans la carte.
   - Emplacements : début de l'attaque, entrée à la Madeleine, fin de la scène de la main, impact de la poutre.
   - Textes de la fiche, mot pour mot.
   - Ils passent seuls après 6 secondes, ou avec E / manette X.
   - Le jeu est en pause pendant l'écran : personne ne bouge, personne n'est rattrapé.
2. **Saisie du garde** (nouveau `BP_AmaranteSaisie`, dans `Fuite`)
   - Acteurs `CERT_QTE_Garde` et `CERT_Garde_Saisie` (un mannequin de plus, qui ne sert qu'à cette scène).
   - Le garde de ronde est figé pendant la saisie, puis reprend sa ronde. La poursuite n'est pas touchée.
   - Réussi : elle le pousse, il tombe au sol et y reste.
   - Raté : l'écran d'échec habituel, puis Reprendre, et la saisie recommence.
3. **Poutre** : noir à l'impact. `BP_AmaranteChute` : le fondu qui suit part du noir (`bNoirDejaFait`).
4. **Réveil** : `CERT_Aelya_Allongee` tournée sur le dos, pose debout au repos couchée à plat. L'ancienne animation de sommeil `AS_Sleep_01` n'est plus utilisée (elle reste dans le projet).

Rien n'est supprimé. Le QTE de la main, l'esquive et le menu pause ne sont pas modifiés.

## Où régler

- `CERT_Cinematiques`
  - `bEcransActifs` : décoché, aucun écran (le noir de la poutre reste).
  - `DureeEcran` (6), `DelaiAvantPasser` (0,6), les quatre textes.
- `CERT_QTE_Garde`
  - `bQTEActif` : décoché, pas de saisie.
  - `NombreAppuis` (8), `DureeQTE` (8 s), les deux textes de l'invite.
  - Mise en scène : `AngleCamera`, `DistanceSaisie`, `VitessePoussee`, animations.

## Testé par l'auteur (éditeur, après redémarrage d'Unreal)

Parcours pilotés par script, touches simulées.

- PASS : voie A jusqu'à l'écran de fin, écrans qui passent seuls, textes à 125 %.
- PASS : voie B jusqu'à l'écran de fin, textes à 150 %.
- PASS : variante sans combat (`bCombatActif` décoché avant le lancement), puis réglage remis.
- PASS : écrans coupés (`bEcransActifs`) : aucun écran, noir à l'impact, fin atteinte.
- PASS : saisie ratée (3 appuis), écran d'échec, Reprendre, saisie recommencée, réussie, puis marche libre.
- PASS : Recommencer après la fin et après une saisie : tout est remis à zéro.
- PASS (avant redémarrage) : E passe un écran ; pause pendant la saisie, le temps est arrêté ; Reprendre, puis Recommencer pendant la saisie.
- PASS : aucun « Accessed None » dans le journal.
- `Reglages.sav` remis à son état d'origine.

## Captures (dans `Saved/Lot9/`, fenêtre de jeu 1430 x 1222)

- `00` : ancien réveil. `13`, `14` : sur le dos, puis assise.
- `01` à `03` : écran de l'attaque à 125 %, 150 %, 100 %.
- `04` à `06` : saisie, garde au sol, échec.
- `07`, `08`, `11` : les trois autres écrans (125 %).
- `09`, `10`, `12` : poutre en chute, noir à l'impact, noir après l'écran.

## À savoir

- P ne fait rien pendant un écran noir (6 s au plus), comme sur l'écran d'échec.
- Le noir arrive quand la poutre atteint la hauteur de la tête, au plus une image après.
- Après l'écran de la poutre, il reste quelques secondes de noir avant le réveil.
- Sans combat, l'écran « Le dernier coup fait céder… » ne s'affiche plus (correctif 9b). Le noir à l'impact reste.
- Avec `bAbattreAelya` décoché (ancienne version), il n'y a ni ce noir ni ce quatrième écran.
- L'écran de la famille arrive avant la ligne « la foule l'emporte » de la scène de la main.
- Qui ne peut pas appuyer vite peut maintenir E / X (correctif 9b). Il n'y a pas d'option « QTE allongés » dans le menu.

## Non vérifié

- Jouer la build à la main, vraie manette (dont X), vrai clavier.
- Le ressenti : durée des écrans, nombre d'appuis, lisibilité de la poussée en mouvement.
- Écran 16:9 et autres formes de fenêtre.
- L'invite de la saisie en version manette à l'écran.
- La voie B applique le choix d'Amat par script. Le dialogue d'Amat n'est pas rejoué.

## Référence canon

- GDD V4.9, « Déroulé et apprentissage », moment 5 (texte de l'attaque) : CONFORME (phrase reprise ; le moment 5 jouable n'est pas dans le prototype).
- GDD, « Déroulé et apprentissage », moment 6 (écrans de l'église et de la famille) : CONFORME. La phrase de l'église est raccourcie, comme dans la fiche.
- GDD, « Déroulé et apprentissage », moment 8 (poutre, écran noir, réveil) : CONFORME en formes simples, avec et sans combat (sans combat, pas de quatrième écran).
- GDD, « Tutoriel », « sans fenêtre de tutoriel » : CONFORME. Les écrans « Cinématique prévue » racontent, ils n'enseignent aucune commande. Provisoires.
- GDD, « Accessibilité » (option de durée allongée pour les QTE) et LDD, « Critères UX des commandes » : ÉCART. Aucune option en jeu pour allonger la durée. Le maintien (correctif 9b) évite les appuis répétés, mais ne remplace pas cette option.
- Saisie du premier garde : ÉCART. Ajout hors canon décidé par Dyllan (dans le prologue, le GDD ne place un QTE qu'à la Madeleine). Sa place (toujours, au début de la fuite) est un choix provisoire.
- GDD, « Controls », interagir E / X : CONFORME (contradiction C1 avec « E / A » : Dyllan a choisi le tableau).

## Décisions pour toi

- La saisie : toujours au début de la fuite (actuel), ou seulement quand le garde te rattrape.
- 8 appuis en 8 secondes, ou 3 secondes de maintien : trop facile, trop dur ?
- Une option « QTE allongés » dans le menu pause : à faire dans un autre lot ?
- L'invite vouvoie, celle de la main tutoie : choisir.

## Build

- `D:\GameDev\Builds\Amarante\Mandat-Lot9` : Windows Development réussie, 0 erreur, 0 avertissement.
- Deux lancements : la carte se charge, 0 erreur, 0 « Accessed None ».
- Aucune partie jouée dans la build.

## Correctif 9b (8 décembre 2026)

Deux points tirés de `Revue-Lot9.md`. Tout reste provisoire. **La QA n'a pas encore passé.**

### Ce qui est modifié

1. **Saisie : maintenir marche aussi.** Garder E ou la manette X enfoncé fait avancer le compteur. Les appuis répétés marchent toujours.
   - L'invite dit les deux façons et cite la manette X. Elle est un peu remontée à l'écran.
   - Le vouvoiement est gardé : Dyllan n'a pas encore choisi. Textes provisoires.
2. **Sans combat : plus d'écran « Le dernier coup… ».** Le noir à l'impact reste. Rien n'est supprimé.

### Réglages ajoutés

- `CERT_QTE_Garde`
  - `bMaintienActif` (coché) : décoché, seuls les appuis comptent.
  - `DureeMaintien` (3 s) : temps de maintien pour réussir.
  - `TexteInviteSansMaintien` : invite utilisée quand le maintien est décoché.
  - `DureeQTE` (8 s) reste réglable.
- `CERT_Cinematiques`
  - `bEcranPoutreSansCombat` (décoché) : coché, le quatrième écran revient sans combat.

Il n'y a **pas d'option « QTE allongés » dans le menu**. La durée se règle dans l'éditeur seulement.

### Testé par l'auteur (éditeur, après redémarrage d'Unreal, touches simulées)

- PASS : appuis, voie A jusqu'à l'écran de fin, avec les quatre écrans.
- PASS : maintien de E, et maintien de la manette X : saisie réussie, puis marche libre.
- PASS : E qui passe le premier écran ne compte pas dans la saisie.
- PASS : 3 appuis puis rien : écran d'échec, Reprendre, saisie recommencée, réussie.
- PASS : sans combat, parcours complet au maintien : noir à l'impact, aucun quatrième écran, fin atteinte.
- PASS : aucun « Accessed None ». `bCombatActif` recoché et sauvegardé. `Reglages.sav` remis à son état d'origine.

Captures : `Saved/Lot9/15_saisie_maintien_150.png` et `16_sans_combat_noir.png`.

### Non vérifié

- Vraie manette et vrai clavier, build jouée à la main.
- Pause pendant un maintien.
- Les réglages `bMaintienActif` décoché et `bEcranPoutreSansCombat` coché.
- Le ressenti des 3 secondes de maintien.

### Build

- `D:\GameDev\Builds\Amarante\Mandat-Lot9b` : Windows Development réussie, 0 erreur, 0 avertissement.
- Deux lancements : la carte se charge, 0 erreur, 0 « Accessed None ». Aucune partie jouée dans la build.

## Correctif 9c (8 décembre 2026, avec le lot 10)

Deux défauts relevés par `QA-Lot9.md`. Tout reste provisoire. **La QA n'a pas encore passé.**

### Ce qui est modifié

1. **Pause pendant la saisie** : l'invite est cachée tant que le jeu est en pause. Le menu pause n'est pas modifié.
   - `BP_AmaranteCinematiques`, fonction `CacherInvitePendantPause`.
2. **Après la saisie réussie** : le garde de ronde reste en retrait, puis reprend sa ronde. La poursuite n'est pas changée.
   - `BP_AmaranteSaisie`, événement `ReprendreRondeApresSaisie`.
   - Pendant ce délai, Aëlya passe à travers lui sans buter.
   - Saisie ratée : comme avant.

### Réglage ajouté

- `CERT_QTE_Garde`, `DelaiGardeAuSol` (5 secondes).

### Testé par l'auteur

- PASS : pause pendant la saisie à 100 % et 150 %, « Quitter » est libre.
- PASS : après la saisie, en avançant tout droit, aucune reprise (voies A et B).

### À savoir

- Le garde poussé au sol et le garde de ronde sont deux mannequins différents. Pendant le délai, le garde de ronde reste debout, immobile.

# Lot 7 : touches du GDD et esquive à la Madeleine

8 décembre 2026. Rapport de l'auteur. **La QA n'a pas encore passé ce lot.** Tout est provisoire.

## En bref

- Les touches suivent le tableau « Controls » du GDD.
- Le saut libre est coupé.
- À la Madeleine : maintenir la main, puis « Esquive ! ». La fin ne change pas.
- Build : `D:\GameDev\Builds\Amarante\Mandat-Lot7` (Windows Development réussie, 0 erreur, 2 lancements sans erreur).

## À tester (par toi)

1. Dans la rue, appuie sur Espace : Aëlya s'élance, sans sauter.
2. Maintiens Ctrl et marche avec Z Q S D : elle avance accroupie.
3. À la Madeleine, tiens G, puis appuie sur Espace quand « Esquive ! » s'affiche : elle s'écarte d'environ 3 m.
4. Recommence sans appuyer : la scène finit pareil.
5. À la manette : A esquive, B accroupit, X parle, RT frappe.

## Les touches (maintenant, et avant)

- Esquiver : Espace / A. Avant : V / B.
- S'accroupir : Ctrl (gauche) / B. Avant : C / B.
- Interagir : E / X. Avant : E / A.
- Attaquer : clic gauche / RT. Avant : clic gauche / X.
- Courir (Maj / L3), Observer (F / LB), Caméra : déjà conformes.
- Se déplacer : Z Q S D et stick gauche, conformes. W, A et les flèches restent aussi (non touchés).
- Tenir la main : G / RT, inchangé.
- Pause : non touchée.

## Ce qui est modifié

- `Content/Input/IMC_Default` : les touches ci-dessus. C, V et les anciens boutons sont retirés.
- `BP_AmaranteCharacter` : réglage `JumpMaxCount` = **0** (avant : 1). Remettre 1 rend le saut, mais Espace fera alors saut et esquive.
- `BP_AmaranteInteractionComponent` : `ToucheManette` = [X].
- `BP_AmaranteCombat` : `TexteAideEpee` = « Clic gauche (ou RT à la manette) ».
- `BP_AmaranteMain` : `TexteInvite` (avec « gâchette » corrigé) et le bloc d'esquive.
- `BP_AmaranteMadeleine` : ancienne version = pas d'esquive.
- Invite d'esquive du carrefour : Espace / A.
- Textes au sol (carrefour, grand-rue, cours) : Ctrl et Espace.
- Commentaires des Blueprints mis à jour.
- `Docs/A_TESTER_MERCREDI.md` : touches mises à jour.

## Réglages de l'esquive à la Madeleine

Acteur `CERT_Main_Dolca`, bloc « Esquive de la scene » :

- `bEsquiveDansLaScene` : coché. Décoché = pas d'esquive.
- `InstantEsquive` : 4,6 s après l'entrée.
- `FenetreEsquive` : 1,6 s.
- `TexteEsquive` : « Esquive ! Espace (ou A à la manette) ».
- `DirectionEsquive` : vers le côté opposé au pan de mur.
- Vitesse et durée : celles du personnage (`VitesseEsquive`, `DureeEsquive`).

## Testé dans l'éditeur (touches simulées)

- PASS : Espace et A esquivent (environ 3 m), sans saut.
- PASS : Ctrl et B accroupissent. B n'esquive plus.
- PASS : V, C et Y ne font rien.
- PASS : Ctrl maintenu avec Z, Q, S, D et avec Espace.
- PASS : Maj, F, LB, G, RT.
- PASS : invite [E] au clavier, [X] à la manette.
- PASS : ramasser avec E puis frapper au clic (voie A). Ramasser avec X puis frapper avec RT (voie B).
- PASS : Madeleine avec Espace et avec A. Un seul élan, le second appui ne fait rien.
- PASS : Madeleine sans appui. Même fin, aucun blocage.
- PASS : appui avant l'invite : rien.
- PASS : près d'un mur de la nef, elle s'arrête contre lui.
- PASS : `bEsquiveDansLaScene` décoché, et `bNouvelleVersion` décoché : pas d'invite.
- PASS : l'esquive normale revient après la scène.
- PASS : Espace sur un bouton (Amat, échec, pause, Recommencer) valide, sans esquive derrière. Messages clavier Windows envoyés à l'éditeur.
- PASS : Amat ouvert avec X, flèche bas puis Espace : porte ouverte.
- PASS : voies A et B jusqu'à l'écran de fin, après redémarrage d'Unreal.
- PASS : 32 Blueprints d'Amarante compilés.

## Non vérifié

- Vrai clavier AZERTY et vraie manette.
- Valider un bouton avec **A** à la manette : la simulation n'atteint pas les menus.
- La build jouée à la main.
- Voie B : le choix d'Amat est appliqué par le test, pas par le dialogue.

## Référence canon

- GDD V4.9, « Controls » : touches **CONFORME**. Remappage, réglages de zones mortes et de vibrations : **ÉCART** (déjà connu, hors lot).
- GDD V4.9, « Déroulé et apprentissage », moment 6 : maintenir, esquiver, puis commandes inutiles : **CONFORME**.
- LDD v2.2, « Carte d'intention micro » : invite claire à la Madeleine : **CONFORME** dans l'éditeur. « Rues en feu : courir, esquiver » : **ÉCART** (esquive inactive en course automatique, inchangé).
- GDD V4.9, « Détection et furtivité » : aucun saut libre : **CONFORME**.
- GDD V4.9, scène jouable de la couche 1 : elle écrit « Interagir (E / A) ». Le tableau écrit X. Tu as choisi le tableau : **ÉCART** à l'intérieur du canon, à corriger par toi si tu veux.
- GDD V4.9, « Controls » : G est prévu pour la distraction. Ici G tient la main : **ÉCART** gardé à ta demande (la distraction n'existe pas).

## NON DÉFINI AU CANON : décision de Dyllan

### Moment et sens de l'esquive à la Madeleine

- Option A (en place) : quand le pan de mur tombe, elle s'écarte du mur.
- Option B : plus tôt, quand la poutre descend, elle recule vers l'entrée.

### Après l'esquive

- Option A (en place) : l'invite de la main revient jusqu'à la fin. Les commandes ne changent rien à l'issue.
- Option B : plus aucune invite à l'écran.

## À savoir

- RT sert à la main et à l'attaque. Pas de conflit vu : la main compte seulement à la Madeleine, l'attaque seulement après l'épée.
- En mode bascule, un appui sur G ou RT avant la Madeleine compte déjà comme « main tenue » (comportement d'avant).
- Les textes au sol citent seulement le clavier.
- Copie des fichiers d'avant le lot : `C:\Users\Boite\AppData\Local\Temp\claude\s\002790971664\scratchpad\avant-lot7` (temporaire).
- Les erreurs de `PWL_Light_Manager` dans le journal existaient déjà.

# Lot 8 : hospice, feu et dialogue (8 décembre 2026)

Tout est provisoire. **La QA n'a pas encore passé ce lot.**

## L'essentiel

- Après s'être levée, Aëlya reprend la main et peut sentir la jusquiame bleutée. Le souvenir se joue, puis la fin.
- Le grand panneau « F » est masqué. F donne une ligne courte, une seule fois.
- Le reflet se voit dans le miroir.
- Le pilier et la poutre brûlent. La poutre abat Aëlya, puis noir.

## Ce qui est modifié

1. **Souvenir à l'hospice**
   - Nouvel objet `CERT_Souvenir_Jusquiame` : pot, tiges, feuilles, quatre fleurs en cornet à cœur sombre. Les fleurs pulsent.
   - Invite : « Sentir la jusquiame ».
   - Texte du souvenir (ancien texte repris tel quel) : « Une voix, très loin : « Les voisins passent toujours par là… » Puis plus rien. »
   - 2 s après s'être levée, le joueur retrouve les commandes.
   - Sans examen, la fin arrive seule (40 s après le réveil).
   - L'ancien cube est masqué, pas supprimé.
2. **Retour sur F**
   - Panneau et texte `CERT_Texte_Hospice_*` masqués (repère renommé `CERT_Repere_Masque`).
   - Ligne à la première tentative, 4 s, accents ajoutés : « Tu cherches à voir comme avant. Rien ne se révèle. »
3. **Miroir**
   - Miroir et cadre agrandis, reflet éclairci et resserré.
   - La caméra du réveil garde sa largeur de champ dans toutes les formes de fenêtre.
   - Nouveau `CERT_Exposition_Hospice` : la lumière reste douce quand le joueur reprend la main.
4. **Texte de fin** : « Tu ne sais plus rien de ces derniers siècles. (texte provisoire) »
5. **Feu**
   - Pilier : 19 flammes en cônes et braises (`CERT_Flamme_Pilier_*`).
   - Poutre : braises, 5 flammes, une lueur.
   - La « barrière de flammes » existante est un simple bloc, sans effet de feu. Elle n'est pas modifiée.
6. **Chute**
   - La poutre frappe, Aëlya tombe à terre, la poutre se pose sur ses jambes, puis noir.
   - Le noir arrive 0,5 s plus tard qu'avant.
7. **Variante sans combat** : la même poutre tombe sur elle. L'ancienne poutre `CERT_Poutre_Chute` est masquée.
8. **Dialogue d'Amat** : la phrase d'Amat passe à la ligne. Le menu pause n'est pas touché.

## Où régler

- `CERT_Reveil_Allonge` : `bControleApresLever` (décoché : ancien réveil, sans commandes), `DureeDebout`.
  - Décoché : remettre `CERT_Fin` > `AttenteMax` à 13.
- `CERT_Fin` : `TexteFragment`, `DureeFragment`, `TexteSouvenir` (message de fin), `AttenteMax`.
- `CERT_Combat`, catégorie Chute :
  - `bAbattreAelya` : décoché, ancien comportement (elle reste debout, ancienne poutre visible).
  - `AnimATerre`, `AvancePoutre`, `ArretAuSol`, `InclinaisonChute`.
- `CERT_Chute` > `DureeAvantNoir` : 2,0 s (avant 1,5).

## Testé par l'auteur (éditeur, après redémarrage d'Unreal)

- PASS : voie A et voie B jusqu'à l'écran de fin, avec impact, souvenir et message de fin.
- PASS : variante sans combat (`bCombatActif` décoché avant le lancement), avec impact et poutre sur elle.
- PASS : sans toucher la jusquiame, la fin arrive seule.
- PASS : Recommencer remet à zéro (position, souvenir, poutre, observation, fin).
- PASS : les deux réglages « ancien comportement » décochés, la partie finit.
- PASS : dialogue entier à 125 % de taille de texte.
- PASS : aucun « Accessed None » dans le journal.
- Les réglages de test ont été remis et enregistrés.

## Captures (dans `Saved/Lot8/`)

- `01` à `04` : réveil allongée, assise, debout, puis commandes rendues, en 1920 x 1080 sans interface. Reflet et tête de la guérisseuse visibles.
- `05` : pilier en feu.
- `06` : dialogue à 125 %.
- `07` : ligne du retour F.
- `08` : invite de la jusquiame.
- `09` et `10` : sans combat, poutre en chute puis Aëlya à terre.

## Non vérifié

- Jouer la build à la main, et la manette.
- Le dialogue à 150 %.
- Le ressenti de la chute et de la recherche de la jusquiame.
- Quand le joueur vise la jusquiame, Aëlya peut la cacher à l'écran. L'invite reste affichée.
- Les voies de test sont pilotées : la voie B applique le choix d'Amat sans le dialogue.

## Référence canon

- GDD V4.9, « Tutoriel » (« déclenche le premier souvenir ») et « Ce que le prologue laisse derrière lui », jusquiame bleutée : conforme au jeu complet et à la fiche F-003 seulement. ÉCART avec le périmètre du prototype (arrêt au réveil, « Tutoriel » ; mémoire hors périmètre, « Technologie et prototype » ; C2 et C8). Verdict corrigé après relecture.
- GDD, « Mémoire et savoir » : le somnifère n'est qu'un exemple. Contenu du premier souvenir : NON DÉFINI AU CANON, décision de Dyllan (voir Décisions). La phrase d'Amat répond à la fiche F-003. Verdict corrigé après relecture.
- GDD, « Ce que le prologue laisse derrière lui », « L'Observation s'active seule » : ÉCART, non fait (contradiction C2).
- GDD, « Tutoriel » (« Aucune commande ») contre fiche F-003 (examiner un repère) : contradiction **C2**, signalée, non tranchée. Le lot suit ta décision du 8/12.
- Fiche F-003, retour à la première tentative et filet de fin : CONFORME.
- GDD, « Déroulé et apprentissage », moment 8 (reflet non reconnu) : CONFORME.
- GDD, « Tutoriel », fin sur les « derniers siècles » : CONFORME.
- GDD, moments 7 et 8, et LDD, « Carte d'intention micro » (pilier en feu, poutre embrasée qui l'abat) : CONFORME en formes simples.
- LDD, « Priorité de prototype » P0 (poutre sans combat) : CONFORME.
- LDD, « Interface principale », sous-titres lisibles : CONFORME à 125 %.
- LDD et GDD, barre de santé au prologue : ÉCART, laissé en attente de ta décision.

## Décisions pour toi

- **Contenu du souvenir.** Deux options : garder la phrase d'Amat ; ou un souvenir sur le somnifère (GDD « Mémoire et savoir »), à écrire par toi.
- **Observation à l'hospice (C2).** NON DÉFINI AU CANON pour le prototype : décision de Dyllan. Options : F reste sans effet avec sa ligne ; ou l'Observation s'allume seule avant le souvenir.
- **Forme de la chute.** NON DÉFINI AU CANON : décision de Dyllan. Options : à terre sous la poutre (actuel) ; ou ancien comportement.

## Vu en passant (non modifié)

- Écran de fin : « Aelya » sans tréma.
- L'invite « [E] » peut rester derrière les boutons du dialogue (QA lot 7).
- Aëlya couchée et assise n'a pas la même apparence qu'Aëlya debout.

## Build

- `D:\GameDev\Builds\Amarante\Mandat-Lot8` : Windows Development réussie, 0 erreur, 0 avertissement.
- Deux lancements : la carte se charge, 0 erreur, 0 « Accessed None ».
- Aucune partie jouée dans la build.

## Correctif 8b (8 décembre 2026)

Deuxième et dernière tentative. Tout est provisoire. **La QA n'a pas encore passé ce correctif.**

### Modifié

1. **Sous-titres coupés** : `WBP_AmaranteSousTitre` > `Ligne`, retour à la ligne automatique, largeur de 20 % à 80 % de l'écran. La marge laisse la place au texte à 150 %.
2. **Ligne de F** : affichée en haut de l'écran, elle ne touche plus l'invite (`BP_AmaranteCharacter`).
3. **Invite après le souvenir** : quand la fin démarre, la jusquiame reçoit l'étiquette `Epuise` (`BP_AmaranteFin`). La visée l'ignore (`BP_AmaranteInteractionComponent`).
4. **Poutre** : penchée de 10 degrés. Un bout touche le sol, le milieu repose sur le bassin d'Aëlya, l'autre bout est en l'air. `CERT_Combat`, catégorie Chute : `InclinaisonPoutre` 10, `ArretAuSol` 52 (avant 70), `AvancePoutre` 5 (avant 45).
5. **Jusquiame** : déplacée sous le miroir. Au retour des commandes, la caméra la regarde, en vue à l'épaule. `CERT_Reveil_Allonge` : `CapCameraReveil` -44, `DecalageEpaule` (0, 90, 30).
6. **Reflet** : nouvelle petite lumière `CERT_Lumiere_Reflet` près du miroir. La masquer rend l'ancien rendu.

Rien n'est supprimé.

### Testé par l'auteur (éditeur, fenêtre de jeu 1430 x 1222, captures regardées dans `Saved/Lot8b/`)

- PASS : phrase du souvenir entière à 125 % et 150 % (`06`, `08`).
- PASS : texte de fin entier à 150 % (`07`).
- PASS : autres sous-titres à 125 % : poursuite, Madeleine, épée (`09` à `11`) ; réveil à 150 % (`03`).
- PASS : ligne de F en haut, invite lisible (`05`, `08`).
- PASS : plus d'invite après le souvenir, ni après la fin automatique.
- PASS : poutre posée, avec et sans combat (`01`, `02`).
- PASS : jusquiame et miroir entiers au retour des commandes ; plante dégagée quand on la vise (`04`, `05`).
- PASS : reflet éclairé, on voit les personnages (`03`, `04`).
- PASS : après redémarrage d'Unreal, voies A et B jusqu'à l'écran de fin, jusquiame examinée sans bouger.
- PASS : Recommencer remet la jusquiame, la poutre et la caméra à zéro.
- PASS : aucun « Accessed None » dans le journal.
- Réglages de test remis (`bCombatActif` coché, `Reglages.sav` identique à avant).

### Non vérifié

- Jouer la build à la main, vraie manette, vraie souris.
- Écran 16:9 et autres formes de fenêtre.
- La variante sans combat est testée depuis la zone de chute, pas sur le parcours entier.
- La voie B applique le choix d'Amat par script. Le dialogue d'Amat n'est pas modifié ni rejoué.
- Le ressenti de la chute et de la nouvelle caméra : à toi de juger.

### Référence canon

- LDD v2.2, « Interface principale », sous-titres lisibles : CONFORME à 125 % et 150 % dans la fenêtre testée.
- LDD, « Interface principale », interaction (à portée, une seule priorité) : CONFORME.
- GDD V4.9, « Camera », vue à l'épaule : CONFORME à l'hospice.
- GDD, « Déroulé et apprentissage », moment 8 (poutre qui l'abat, reflet non reconnu) : CONFORME en formes simples.
- GDD, « Tutoriel », « Aucune commande » au réveil : ÉCART inchangé (contradiction C2).
- Aucun texte ni contenu narratif ajouté.

### Vu en passant (non modifié)

- Sans combat, la statue `CERT_Silhouette_Jacobus` sur son socle se voit au bout de la rue pendant la chute.

### Build

- `D:\GameDev\Builds\Amarante\Mandat-Lot8b` : Windows Development réussie, 0 erreur, 0 avertissement.
- Deux lancements : la carte se charge, 0 erreur, 0 « Accessed None ».
- Aucune partie jouée dans la build.

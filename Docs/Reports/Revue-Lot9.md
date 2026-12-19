# Revue du lot 9 (lecture seule, 8 décembre 2026)

Sources lues : le rapport du lot, la fiche, les sections citées du canon, les captures `Saved/Lot9/` 01, 04, 06, 07, 08 et 11.

Non fait : Unreal n'a pas été ouvert, rien n'a été rejoué. Les réglages et les Blueprints ne sont connus que par le rapport.

## Verdict

- Textes des quatre écrans noirs : **conformes à la fiche**, mot pour mot. Aucun contenu narratif ajouté.
- QTE du garde : **bien noté hors canon**, décision de Dyllan.
- Un écart majeur d'accessibilité n'apparaît pas dans la ligne « Référence canon ».

## Écarts, par gravité

### Majeur

**M1. La saisie bloque la partie pour qui ne peut pas appuyer vite.**
- Constat : le rapport le dit (« À savoir ») mais ne le classe pas en écart. Aucune option en jeu pour allonger la durée.
- Source : GDD, « Accessibilité », « Rythme : option de durée allongée pour les QTE ». LDD, « Critères UX des commandes », « Accessibilité ».
- `DureeQTE` et `bQTEActif` se règlent dans l'éditeur seulement. Le joueur de la build n'y a pas accès.
- Le manque d'option de durée était déjà signalé (`Relecture-conformite-0812.md`, G6). Le lot 9 le rend bloquant sur un nouveau passage obligé.

### Moyen

**Y1. Sans combat, l'écran de la poutre raconte un coup qui n'a pas eu lieu.** Détail plus bas, question 1.
- Source : GDD, « Déroulé et apprentissage », moment 8 ; GDD, « Tutoriel », version de secours.

**Y2. La ligne « Référence canon » est incomplète.**
- Il manque GDD « Accessibilité » (voir M1).
- La ligne « Tutoriel » n'a pas de verdict (CONFORME ou ÉCART).
- La ligne du moment 8 dit CONFORME sans réserve pour la variante sans combat.

### Mineur

**m1. « Le GDD ne place un QTE qu'à la Madeleine » est trop large.**
- C'est vrai pour le prologue et le prototype (GDD, « Tutoriel » et « Technologie et prototype »).
- C'est faux pour le jeu complet : le GDD prévoit d'autres QTE à l'Acte III, dont un « QTE de retenue ».
- À corriger dans le rapport et dans la fiche : « dans le prologue ».

**m2. Citation approchée.** « Aucune fenêtre de tutoriel » est la formule du digest `Canon-Prototype.md`. Le GDD écrit « sans fenêtre de tutoriel ».

**m3. Contradiction C1 non rappelée.** E / X est conforme au tableau « Controls ». La scène de la couche 1 du GDD écrit E / A. Dyllan a choisi le tableau (`Canon-Prototype.md`, C1).

**m4. La saisie n'est pas dans la liste « Provisoire » de `Canon-Prototype.md`, section 4.** Elle est notée dans la fiche, le rapport et le relais.

**m5. Textes d'interface hors fiche.**
- « Un garde vous saisit ! Appuyez plusieurs fois sur E » : texte ajouté, à marquer provisoire. Il vouvoie ; l'invite de la main tutoie (`G-003-report.md`).
- Après un échec : « Un garde vous a rattrapee. », sans accent. Déjà signalé, hors lot (`QA-Lot7.md`).

## Référence canon, vérifiée à la source

- **Moment 5, texte de l'attaque : exact.** Phrase identique au GDD. Le moment 5 jouable appartient au système cible (« Garde-fous de production »).
- **Moment 6, église et famille : exact.** L'écran de la famille est identique. La phrase de l'église est bien raccourcie : « fait partie de la foule : elle n'est dans aucun des trois groupes évacués » est retiré.
- **Moment 8, poutre, noir, réveil : exact avec combat.** Réserve sans combat (Y1). Cette revue ne juge pas la guérisseuse ni le reflet, hors lot.
- **« Tutoriel », fenêtres : section exacte**, citation approchée (m2), verdict absent (Y2). Un écran qui raconte n'enseigne pas de commande : pas d'écart vu.
  - La même section dit : « Les cinématiques sont des séquences scriptées simples. » Les écrans noirs n'en tiennent lieu que provisoirement.
- **Saisie du garde, ÉCART : justifié** (portée à préciser, m1).
- **« Controls », E / X : exact** (m3).

## Textes des écrans noirs

- Attaque (capture 01) : identique à la fiche et au GDD.
- Église (07) : identique à la fiche.
- Famille (08) : identique à la fiche et au GDD.
- Poutre (11) : identique à la fiche et au GDD.
- Habillage : « Cinématique prévue » vient de la fiche. « [E] ou manette X : continuer » est une aide de commande, sans contenu narratif.

## Les trois questions

### 1. « Dernier coup » dans la variante sans combat

**Oui, écart de cohérence.** Il ne touche que la variante `bCombatActif` décoché. Le canon garde la poutre sans combat (LDD, « Priorité de prototype ») mais n'écrit pas de phrase pour ce cas. À Dyllan de trancher.

- Option A : sans combat, ne pas afficher le quatrième écran. Le noir à l'impact reste.
- Option B : un second texte pour ce cas, écrit ou validé par Dyllan.

### 2. Pas d'option « maintenir »

**Écart, mais pas sur le mot « maintenir ».**
- Le GDD demande l'inverse : un maintien remplaçable par une bascule. La main de Dolça a cette bascule (`G-003-report.md` ; non retestée ici).
- La saisie est faite d'appuis répétés. Le GDD demande pour les QTE une durée allongée, absente en jeu (M1).

- Option A : option de pause « QTE allongés », qui augmente `DureeQTE`. Elle répond à la phrase du GDD.
- Option B : option de pause « Saisie en maintien » (garder E enfoncé). Elle aide aussi qui ne peut pas répéter l'appui.

### 3. Pause inactive pendant un écran noir

**Pas d'écart net.** Le LDD (« Transitions entre écrans ») décrit la pause depuis le « Monde », pas depuis une cinématique. Le GDD (« UI et UX ») dit que les options sont « accessibles à tout moment depuis la pause », sans dire quand la pause s'ouvre. Reste un risque de confort : l'écran passe seul en 6 s, sans moyen de retenir la lecture.

- Option A : garder, et allonger `DureeEcran` après le test de lecture de Dyllan.
- Option B : P, Échap et Menu ouvrent la pause pendant l'écran et arrêtent son minuteur.

## Régressions et points à donner à la QA

- Le rapport date « E passe un écran » et « pause pendant la saisie » d'avant le redémarrage d'Unreal. À rejouer.
- E sert à parler, à passer l'écran et à se débattre. Marteler E à l'entrée et à la sortie de chaque écran : aucun écran sauté par erreur, aucun appui compté avant l'invite.
- Voie B par le vrai dialogue d'Amat, jusqu'au premier écran (non rejoué par l'auteur).
- Build jouée à la main : saisie au clavier et à la manette, invite manette.

## Autres contrôles

- Asset déplacé sans renvoi : aucun annoncé. `AS_Sleep_01` reste dans le projet. `Relais-Codex-Claude.md` (ligne 319) dit encore qu'elle sert.
- Réglages : listés pour les écrans et la saisie. Manquent les options en jeu (M1) et un texte propre à la variante sans combat (Y1).
- Noms : « écran 5 » dans la fiche désigne l'étape 5 du parcours, c'est-à-dire le deuxième écran noir.

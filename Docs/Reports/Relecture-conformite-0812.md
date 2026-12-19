# Relecture de conformité (8 décembre 2026)

Tu avais raison : tout ne correspond pas à la demande.

## Les 5 à regarder d'abord

1. Le souvenir de l'hospice n'est plus jouable.
2. Le reflet dans le miroir ne se voit plus.
3. La fiche de mercredi ne couvre pas tout (le réveil manque).
4. Plusieurs touches diffèrent du GDD, et le saut libre est resté.
5. Le remappage et d'autres réglages d'accessibilité manquent.

## Comment lire

- Lecture seule. Je n'ai ni joué, ni ouvert Unreal.
- Preuves : textes, rapports, QA, et quelques captures de la QA.
- **Corrigeable** = sans décision de toi. **Décision** = à toi de trancher.
- **LDD v2.2 : NON VÉRIFIÉ** (introuvable).
- Les fichiers `mandat-de-Dyllan.txt`, `gdd49.md`, `spec-v3.txt` et `spec-v4.txt` sont notés « mandat », « GDD », « V3 », « V4 ». « Backlog » = `Docs/Specs/Prototype-Production.md`. « l. » = ligne.

---

# Écarts graves

## G1. Le souvenir n'est plus jouable

- **Demandé :** un souvenir qui se déclenche une fois et explique la perte. C'est la 3e mécanique du noyau (V4 l.7, V3 l.12, backlog l.207).
- **Existe :** le cube à écouter est caché depuis le lot 2 (`bReveilAllonge`).
- **Preuve :** `QA-Lot3.md` l.111, `REPRISE.md` l.49. Absent de `A_TESTER_MERCREDI.md`.
- **Décision.** Le mandat demande un réveil sans capacité, qui s'arrête debout. La fiche F-003 demande d'examiner un repère.

## G2. Le reflet dans le miroir ne se voit plus

- **Demandé :** un reflet dans un miroir de bronze (mandat l.52, GDD l.864).
- **Existe :** après le correctif du texte (lot 5), le miroir est en partie couvert par le panneau sombre. La partie visible est presque noire. Le panneau cache aussi la tête de la guérisseuse en 16:9.
- **Preuve :** captures `Saved/QA-Lot5/09_...png`, `Saved/QA-Lot5b/06_hospice.png` et `07_ecran_de_fin.png`. Avant, le reflet se voyait (`Saved/QA-Lot3b/06_A_ecran_de_fin.png`).
- Cause probable : panneau et exposition baissée (`Lot4-combat-report.md` l.44). Aucune QA ne l'a signalé.
- **Corrigeable.**

## G3. La fiche de mercredi n'est pas celle demandée

- **Demandé :** deux parties seulement (mandat l.38).
- **Existe :** cinq parties : lancer, touches, voir, décisions, « si ça ne marche pas ».
- **Manque :**
  - tout le réveil : lit, guérisseuse, miroir, allongée, assise, debout ;
  - la Madeleine : une seule ligne (Vidal). Rien sur Dolça, la touche G, la poutre, le mur, « j'ai essayé » ;
  - le moine, les trois touches, la variante sans combat ;
  - le dialogue d'Amat ;
  - l'épée plus visible, le masquage des textes ;
  - le souvenir caché (G1) et le remappage (G6) ;
  - la manette.
- **Preuve :** `A_TESTER_MERCREDI.md` l.5 à 98.
- **Corrigeable.**

## G4. Les touches diffèrent du GDD

GDD l.331 à 346. Format : demandé, puis livré.

- Esquiver : Espace / A. Livré : V / B.
- S'accroupir : Ctrl / B. Livré : C / B.
- Interagir : E / X. Livré : E / A (voir la contradiction C1).
- Attaquer : clic gauche / RT. Livré : clic gauche / X.
- Saut : « aucun saut libre » (GDD l.407). Livré : Espace et Y sautent.
- Tenir la main : G est prévu par le GDD pour la distraction, RT pour attaquer.

Preuves : `C-001-report.md` l.13, 14, 18 ; `C-002-report.md` l.13, 14 ; `G-004-report.md` l.7 ; `Lot6-esquive-report.md` l.77.

- La fiche C-001 demandait d'« encadrer le saut libre » (backlog l.109). Ce n'est pas fait.
- **Décision** pour les touches. Le saut est aussi à confirmer avant retrait.

## G5. L'esquive n'a pas une commande libre

- **Demandé :** « une commande libre sur clavier et manette » (backlog l.229).
- **Existe :** B sert déjà à s'accroupir depuis le 30 novembre. Un appui fait les deux.
- **Preuve :** `QA-Lot6.md` l.17. `G-002-report.md` ne le signalait pas.
- **Décision** (quel bouton). Lié à G4.

## G6. Accessibilité et H-001 incomplets

- **Remappage** demandé (GDD l.323 et 1229, backlog l.261, V4 l.100). Pas fait (`H-001-report.md` l.26). Absent de la fiche et des décisions de `REPRISE.md`.
- Manquent aussi, **sans être signalés** :
  - zones mortes et vibrations réglables (GDD l.329) ;
  - bascule pour l'accroupi (GDD l.1229) ;
  - sous-titres avec fond opaque et nom du locuteur, sons sous-titrés (GDD l.1227) ;
  - durée allongée du QTE et de la détection (GDD l.1231).
- Les invites d'esquive et de main sont des textes fixes. Elles ne suivraient pas un changement de touche (backlog l.263).
- La bascule de la main partage le réglage « Observer » (`G-003-report.md` l.9).
- **Décision :** périmètre à garder. Le menu pause est validé et ne doit pas bouger (mandat l.71).

## G7. Aucun point de retour Git

- **Demandé :** premier commit et restauration testée (V3 l.22, backlog l.57).
- **Existe :** seul le commit initial. Presque tout le prototype est hors Git.
- **Preuve :** relais l.276.
- **Toi seul** (déjà dans la fiche).

---

# Écarts moyens

## M1. Pilier, poutre, ribaud

- « Pilier en feu » : aucune flamme (`Lot4-combat-report.md` l.39).
- « Poutre embrasée, qui l'abat » (GDD l.864) : elle ne brûle pas, Aëlya reste debout, la poutre la traverse (`QA-Lot4.md` l.39).
- « Il vainc le ribaud en trois touches » (GDD l.715) : il recule, aucun rapport ne montre une défaite.
- De côté, Aëlya dépasse le ribaud et lui tourne le dos (`QA-Lot4.md` l.30).
- **Corrigeable** avec des formes simples. La forme de la chute et de la défaite : **décision**.

## M2. Variante sans combat sans poutre

- **Demandé :** le joueur voit la cause de la chute (backlog l.197).
- **Existe :** l'auteur écrit « ni ribaud, ni moine, ni poutre » (`Lot4-combat-report.md` l.29).
- La QA ne dit rien de la poutre dans cette variante. **À vérifier**, puis **corrigeable**.

## M3. Texte de fin différent du GDD

- **GDD l.716 :** elle n'a plus de souvenirs « de ces derniers **siècles** ».
- **Existe :** « Tu ne sais plus rien de ces dernières **années**. » (`Lot2-reveil-report.md` l.21 et 22).
- Ce changement n'est pas signalé comme écart.
- **Corrigeable.**

## M4. L'hospice demande d'appuyer sur F

- **GDD l.716 :** « aucune commande ». Mandat : aucune capacité.
- **Existe :** grand panneau « F : tu essaies d'observer ».
- L'effet de F pendant le réveil n'a jamais été vérifié (`Lot2-reveil-report.md` l.47).
- **Décision** (la fiche F-003 demande ce retour, backlog l.205).

## M5. Esquive absente là où le GDD la veut

- Madeleine : « appuie pour esquiver » (GDD l.860). V donne 0 cm (`QA-Lot6.md` l.69). Le lot 0 l'avait noté, puis plus rien. Pas dans la fiche.
- Fuite : « courir et esquiver » (GDD l.714). V est ignoré pendant la poursuite (`QA-Lot6.md` l.68). La course automatique n'enseigne pas non plus à courir.
- Pas d'animation d'esquive (`Lot6-esquive-report.md` l.84). La fiche G-002 veut une esquive « lisible ».
- **Décision.**

## M6. Dialogue d'Amat : réactions manquantes

- **GDD l.736 à 744 :** Amat pousse la barre ou cale la porte, Vidal et Dolça réagissent. Grand-rue plus enfumée et dangereuse, cours pleines de voisins.
- **Existe :** la barre disparaît, des blocs ferment une voie (`G-001-report.md` l.14 et 38).
- Les réactions et les ambiances ne sont ni faites ni signalées.
- Vidal et Dolça au début du jeu (GDD l.707) : aucun rapport ne les mentionne. **NON VÉRIFIÉ.**
- **Décision** (périmètre).

## M7. Réglage de la poursuite incomplet

- **Demandé :** `bPoursuiteActive` désactive toute la scène (mandat l.66).
- **Existe :** les deux nouveaux murs restent quand la case est décochée (`Lot5-poursuite-report.md` l.74).
- Les blocs « coupent la route » seulement à l'image : on les traverse. Le garde tombe avant le choc (`QA-Lot5b.md` l.47 à 53).
- **Décision.**

## M8. Tests manquants

- Commandes classiques : pas retestées après le correctif (`QA-Lot5b.md` l.108). Le mandat demande de tester les deux (l.64).
- `bCombatActif` et `bPoursuiteActive` : jamais décochés **avant** le lancement (`QA-Lot5b.md` l.86).
- Lots 1 et 2 : pas de rapport QA propre. Le lot 2 a été vu en partie par les QA suivantes.
- Lot 1 : aucun PASS ou FAIL. Son rapport renvoie à `REPRISE.md`, qui n'en dit rien (`Lot1-lisibilite-report.md` l.30). Écart avec mandat l.39.
- Build : jamais jouée.
- **Corrigeable.**

## M9. Ambiance et caméra du GDD

- Aucun son, aucune fumée, pas de feu à la Madeleine (`Lot0-conformite-GDD.md` l.17 et 44). Le GDD les cite (l.714, 860).
- Caméra à l'épaule (GDD l.315 et 860) : pas faite (`Lot0-conformite-GDD.md` l.17).
- Ces points ne sont pas dans tes décisions.
- **Décision.**

---

# Petits écarts

- Textes au sol : illisibles de loin sur `Saved/QA-Lot4/04_moine_16-9.png`, à l'envers pendant la fuite (`QA-Lot5.md` l.50). **Corrigeable.**
- « gachette » sans accent à l'écran (`Saved/QA-Lot3/06-mur-et-decombres.png`). **Corrigeable.**
- Relais : l'en-tête dit encore « Ticket actif A-001 » (l.4), et les dernières entrées disent « QA à passer ». **Corrigeable** (l'en-tête revient à Codex, relais l.216).
- `G-002-report.md` est périmé (2 m au lieu de 3). **Corrigeable** par une note datée.
- Le texte de ton mandat n'est pas recopié dans `Docs/` (`REPRISE.md` l.38). **Corrigeable.**
- Un matériau du moteur a été réécrit le 30 novembre, non restauré (`F-002-report.md` l.31 à 33). Absent de `REPRISE.md` et de la fiche. **Toi.**
- `TMP_pose1`, acteur d'essai cassé, reste dans la carte (relais l.274). `DefaultGameplayTags.ini` l.10 cite encore Bitpart. Déjà dans tes décisions.
- Indice de la rue en bleu (« mémoire »). Le GDD met le présent en jaune orangé (l.393). **Décision**, avec le contenu de l'indice.
- Aëlya couchée n'a pas la même apparence qu'Aëlya debout (captures du réveil). **Corrigeable.**

---

# Contradictions entre les textes (à trancher par toi)

- **C1. Interagir à la manette.** Tableau du GDD : X (l.338). Scène du GDD, V4 et fiche C-002 : A (GDD l.724, V4 l.50). Et A est aussi l'esquive du tableau.
- **C2. Réveil.** Mandat : s'arrête debout, sans capacité. F-003 et V4 : souvenir à examiner. GDD : aucune commande.
- **C3. Madeleine.** GDD : une esquive. Mandat lot 3 : ne la demande pas.
- **C4. Textes de tutoriel.** GDD : aucune fenêtre (l.709). Mandat lot 1 : textes au sol.
- **C5. Caméra.** GDD : à l'épaule. Mandat lot 5 : devant Aëlya.
- **C6. Deux voies.** V3 et V4 : deux voies jouables. Dialogue d'Amat : une seule ouverte par partie.
- **C7. Qui construit.** V3 l.5 : l'IA ne construit pas à ta place. V4 l.10 et le mandat : délégation permise. **À confirmer avec le formateur avant le rendu.**

---

# Exigence par exigence

## Règles du mandat

- Interdits (commit, push, achat, plugin) : respectés sur pièces.
- Autres cartes : `L_Test_Assets` modifiée par Codex, avec ton accord noté.
- Tout noté provisoire : respecté dans les rapports.
- Compile, redémarrage, parcours après chaque lot : **NON VÉRIFIABLE** pour tous les lots.
- Nouveau dossier de build : respecté (`Mandat-Lot1` à `Lot6`).
- Rapports, relais, REPRISE : écart partiel (M8, petits écarts).
- Fiche de mercredi : écart (G3).
- Modifié, testé, non vérifié par lot : écart au lot 1.

## Lot 0

- Comparaison et salle blanche / mannequin : fait.
- Comparaison au LDD : **NON VÉRIFIÉ**.

## Lot 1

- Textes par zone, marqués, masquables : faits selon l'auteur, **sans QA**. Lisibilité : écart probable.
- Pas de boussole ni ligne d'objectif : pas respecté au lot 1, corrigé au lot 5 (`QA-Lot5b.md` l.68).
- Épée plus visible : fait selon l'auteur. Après la nouvelle épée de Codex : **NON VÉRIFIÉ**.
- Cube masqué, autres blocs signalés : fait selon l'auteur.
- Indice neutre et deux options : respecté.
- Passages annexes fermés : respecté après le correctif du lot 5.

## Lot 2

- Lit, guérisseuse : présents (captures).
- Reflet : écart (G2).
- Aucune barre de santé : respecté. Aucune capacité : voir M4.
- Allongée, assise, debout, puis fin : respecté. Marche bloquée prouvée (`QA-Lot3b.md` l.36 à 39).
- Mannequin du couloir identifié (Jacobus) et caché : respecté.

## Lot 3

- Dolça s'approche, poutre, mur, G maintenue, ancienne version : PASS (`QA-Lot3.md` l.41 à 59).
- Vidal pousse puis tombe : PASS après correctif (`QA-Lot3b.md`). Le « pousse » reste à juger.
- « J'ai essayé, ça n'a pas marché » : **NON VÉRIFIABLE**, à toi.
- Moine immobile, 2,5 s : PASS (`QA-Lot4.md` l.50). Il peut être raté si tu regardes ailleurs.

## Lot 4

- Épée, ribaud, trois touches, Aëlya se tourne, réaction, recul : PASS (`QA-Lot4.md` l.20 à 26).
- Pilier en feu : écart (M1).
- Poutre visible, noir, réveil : PASS. « Qui l'abat » : écart (M1).
- Deux variantes testées : PASS, case changée en cours de jeu seulement.

## Lot 5

- Tout droit fermé : PASS (`QA-Lot5b.md` l.24).
- Garde poursuivant, ne revient pas : PASS (`QA-Lot5.md` l.36 à 41).
- Caméra devant : PASS, lisibilité faible dans les virages.
- Deux commandes : testées avant le correctif seulement (M8).
- Décombres, pas de poutre : PASS avec réserves (M7).
- Une fois, sans blocage, reprise, Recommencer : PASS (`QA-Lot5.md` l.89 à 94, `QA-Lot5b.md` l.55).
- Réglage de désactivation : écart partiel (M7).

## Lot 6

- Déplacement corrigé, arrêt, mouvement, mur : PASS (`QA-Lot6.md`).
- Course seule, deux voies : PASS.
- Vrai clavier et manette : **NON VÉRIFIÉ**.

## Audit d'allègement

- Cartes, dossiers, usages, Git, un seul lot, vérifications, test manuel : présents (relais l.269 à 346).
- Lecture seule et exactitude des tailles : **NON VÉRIFIABLE**.
- La liste est longue pour une « liste courte ».

## Pause et durée

- Pause non touchée : respecté selon les rapports.
- Durée : rien fait, comme demandé. Les parcours pilotés durent environ 80 s. La cible reste 5 à 6 minutes.

---

# Ton test rapide

1. Va jusqu'au réveil : tu dois voir ton reflet dans le miroir. Aujourd'hui, je pense que non.
2. Au réveil, cherche le cube à écouter : tu ne dois pas le trouver (G1).
3. Appuie sur Espace dans la rue : Aëlya saute, alors que le GDD ne veut pas de saut libre.

---

# Note du 8 décembre : comparaison au LDD v2.2

Le fichier est arrivé dans `Docs/Canon/`. Comparaison sur pièces, sans ouvrir Unreal. Rien au-dessus n'est réécrit.

## Écarts confirmés par le LDD

- **M1**, pilier en feu et poutre : « Carte d'intention micro » (« Le pilier en feu », « fait céder la poutre »).
- **M2**, variante sans combat : « Priorité de prototype » P0 demande la poutre même sans combat.
- **M5**, esquive : « Carte d'intention micro » (« Rues en feu : courir, esquiver »).
- **M6**, ambiance des deux chemins : grand-rue « fumée et assaillants », cours « voisins en fuite ».
- **M9**, ambiance : carrefour « cloches, cris, fumée », nef « sous fumée ».
- **G6**, remappage, maintien ou bascule, aides visuelles : « Critères UX des commandes ».

## Écarts nouveaux

- **Barre de santé** : visible pendant le prologue (LDD « Interface principale » ; GDD « Ce que le prologue laisse derrière lui »). Aucun rapport n'en montre. Décision.
- **Jauge de suspicion** : demandée en furtivité (LDD « Interface principale »). Aucun rapport n'en décrit. NON VÉRIFIÉ en jeu.
- **Retour au titre** après l'écran de fin (LDD « Transitions entre écrans »). Le jeu propose seulement « Recommencer ». Décision.
- **Voisins** dans la rue de la famille (LDD « Carte d'intention micro »). Aucun rapport n'en montre. NON VÉRIFIÉ.

## Contradictions nouvelles

- **C8** : furtivité dans le noyau (Specs V4) ou hors périmètre (GDD « Technologie et prototype »).
- **C9** : bandeau de cap (LDD) ou « pas de boussole » (mandat).
- Le cône au-dessus de l'épée (mandat, « repère ») touche à la règle « sans marqueur flottant » (LDD « Expérience recherchée »).

## Infirmé

- Aucun écart de la relecture n'est infirmé par le LDD.

## Toujours NON VÉRIFIÉ

- Les schémas de commandes du LDD : ce sont des images, absentes du fichier texte.
- Build jouée.

---

# Vérification du lot 7 et du digest (8 décembre 2026)

Sur pièces, sans ouvrir Unreal. Les sections citées existent. « Interagir (E / A) » est sous « Tutoriel ».

## Lot 7, « Référence canon » : à corriger

- **Moyen. « Invite claire à la Madeleine : CONFORME ».** Le LDD demande « Lisibilité sous fumée ; invite à l'écran claire » (« Carte d'intention micro »). Le rapport ne montre aucune fumée (voir M9). Verdict juste : partiel, lisibilité sous fumée NON VÉRIFIÉE.
- **Petit. « Touches : CONFORME ».** Le tableau « Controls » demande Pause = Échap / Menu. Le lot 7 ne l'a pas testée. `H-001-report.md` l.6 dit P, et Échap dans la build. Le bouton Menu : NON VÉRIFIÉ.
- Les autres verdicts sont justes. Moment 6 : conforme pour maintenir, esquiver, puis commandes sans effet (la vue à l'épaule reste l'écart M9).
- Aucun récit ni dialogue inventé dans le rapport. « Esquive ! » est une invite. Le sens de l'esquive est bien laissé à ta décision. Textes en jeu non vus.

## Digest `Canon-Prototype.md` : à corriger

- **Moyen. Section 1.** « Build Windows rejouable » et « Noyau visé » sont rangés sous « Exigé par la certification ». La source écrit « Je vise » (Specs V4, « Périmètre du prototype »). C'est ta décision, pas une obligation prouvée.
- **Moyen. C8 incomplet.** Le GDD met hors périmètre « Héritage, mémoire et furtivité » (« Technologie et prototype »). Le souvenir du noyau Specs V4 est donc aussi en contradiction.
- **Petit. « Hors prototype : parer, distraction, roue ».** « Controls » ne le dit pas. C'est une déduction (« Technologie et prototype », « Priorités de production »).

---

# Vérification du lot 8 (8 décembre 2026)

Sur pièces, sans ouvrir Unreal ni les captures. Les sections citées existent.

## Jusquiame et premier souvenir

- « Mémoire et savoir » : ne dit ni que le prototype s'arrête avant, ni que le somnifère est le premier souvenir. C'est un « Exemple ». La section est notée « P1 Prototype ».
- « Ce que le prologue laisse derrière lui » : jusquiame bleutée à l'hospice, Observation seule jusqu'au premier souvenir. Rien sur l'arrêt du prototype.
- Ailleurs : « Le prototype s'arrête au réveil » (« Tutoriel ») et la mémoire est « hors périmètre sauf si le temps le permet » (« Technologie et prototype »).
- Donc le GDD n'exige pas ce souvenir dans le prototype. Il vient de la fiche F-003 et de ta décision.

## Verdicts à corriger

- **Moyen. Jusquiame « CONFORME ».** Conforme au jeu complet et à F-003, mais pas au périmètre GDD ci-dessus (C2 et C8). « Déclenche le premier souvenir » est dans « Tutoriel » seulement.
- **Moyen. Somnifère « ÉCART ».** Verdict trop fort : contenu du premier souvenir NON DÉFINI AU CANON. La phrase d'Amat répond à F-003 (« écho à l'indice ou à un son de la rue »).
- Les autres verdicts sont justes sur pièces. Rendu visuel non vu.

## Contenu narratif

- Rien de nouveau repéré. La phrase d'Amat vient du GDD (« Tutoriel », scène de la couche 1).
- « Une voix, très loin… Puis plus rien » et la ligne de F ne sont pas au canon : textes provisoires, à valider par toi.

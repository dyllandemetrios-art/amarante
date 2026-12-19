# À tester

Mis à jour le dimanche 6 décembre (build Lot-G003G002).

## 1. Lancer

`D:\GameDev\Builds\Amarante\Lot-G003G002\Windows\Amarante_AshesAwaken.exe`

## 2. Touches

- Bouger : **Z Q S D** (ou W A S D, ou flèches)
- Courir : **Maj** maintenue
- S'accroupir : **C** maintenue
- Observer : **F** maintenue
- Parler, examiner, ramasser : **E**
- Frapper : **clic gauche**
- Tenir la main de Dolça : **G** maintenue (gâchette droite)
- Esquive : **V** (bouton B)
- Pause : **P** ou **Échap**

## 3. Un parcours complet, dans l'ordre

Chronomètre-toi.

- [ ] Rue : F fait apparaître l'indice. Vise le cône, E.
- [ ] Cour : parle à **Amat** et choisis.
- [ ] Carrefour : l'objectif s'affiche. **Une seule voie** est ouverte.
- [ ] Garde : fais-toi prendre, clique sur **Reprendre**.
- [ ] Garde : sème-le derrière un mur.
- [ ] **Poursuite** (détour) : plan de face compris ? Poursuivant assez gros ? Arrête-toi : il te traverse, acceptable ?
- [ ] Madeleine : **tiens G** (puis une 2e partie sans rien faire). La séparation se comprend-elle ?
- [ ] Carrefour : l'invite d'esquive apparaît. **V** : élan d'environ 2 m, bloqué par un mur.
- [ ] Pilier : épée (E), puis **3 touches**. Jacobus visible ? Poutre comprise ?
- [ ] Chute, noir, réveil.
- [ ] Hospice : F ne marche plus. Examine le cube.
- [ ] Fin : **Recommencer** repart de zéro.

## 4. Ensuite

- [ ] L'autre réponse à Amat (donc l'autre voie).
- [ ] Une partie **sans** parler à Amat.
- [ ] La pause : les 6 boutons (Sensibilité, Texte), surtout **Quitter**. Relance : réglages gardés. Manette : invite [A].
- [ ] Les deux réponses et les boutons au clavier, puis à la manette.
- [ ] Manette : observer LB, parler A, frapper X, saut Y, pause Start.
- [ ] La caméra contre les murs, et le saut près des couvertures.
- [ ] Un graphe Blueprint à l'écran : est-il lisible pour toi ?

## 5. Tes décisions

**A. La durée (le plus important).** Un script finit en environ **1 minute**. La cible est de **5 à 6 min**.

**B. Les cours** sont environ 3 s plus longues que la grand-rue.

**C. L'attaque** fait avancer Aëlya d'environ 1,5 m. À garder ?

**D. Combat ou version de secours ?** Réglage `bCombatActif` sur `CERT_Combat`.

**E. Poursuite :** la garder ? Réglage `bPoursuiteActive` sur `CERT_Poursuite`.

**Valeurs provisoires** : vitesses, saut manette sur Y, textes, durées, placements.

**F. Les tickets** : B-001, B-002, C-001, C-002, D-001, D-002, E-001, E-002, E-003, F-001, F-002, F-003, H-001, G-001, G-004, G-003, G-002.

## 6. Choses à faire une fois

- [ ] **Git** : aucun commit depuis le début. Il faut un point de retour **avant** toute grosse modification. Un `git commit` simple prendrait seulement l'ancienne carte préparée.
- [ ] **Moteur** : un fichier d'Unreal a été réécrit par erreur (`BasicShapeMaterial`). Epic Games Launcher → UE 5.8 → **Vérifier** (libellé à confirmer).
- [ ] Retirer le cube de test derrière le mur de la cour (`TEST_Interact_Cache`).
- [ ] Après ton accord, supprimer `Sauvegarde_AvantNettoyage`.

## Pas encore fait

Remappage des touches. Passage avec obstacle visible pour l'esquive (à toi).

## Ce qui a été vérifié, et comment

- **Dans Unreal, par script**, avec des touches simulées et des déplacements du mannequin.
- **Build :** 0 erreur, 0 alerte, deux lancements sans erreur au journal.
- **Personne n'a joué la build.** Aucune vraie touche, aucune manette, aucun autre PC.

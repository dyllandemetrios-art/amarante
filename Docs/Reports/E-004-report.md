# E-004 : poursuite scénarisée (essai provisoire)

**Verdict technique : PASS** (jeu simulé). Ticket ouvert.
Demandé par ton avenant du 1/12. Les décisions du GDD ne sont pas modifiées.

## À tester
1. Prends la voie ouverte jusqu'au détour : le plan de face se comprend-il ? Le poursuivant est-il assez gros ?
2. Garde la touche avant enfoncée : le sens reste-t-il naturel ?
3. **Arrête-toi en pleine course** : le poursuivant te traverse. Est-ce acceptable ?
4. Les décombres lui coupent-ils bien la route à l'écran ?

## Retour de Dyllan (1er décembre, soir)
- La caméra suit-elle le joueur ? **Oui**, sauf 1,8 s de plan de face. Constaté en test (vue = joueur au retour).
- Ce qu'il veut : le ressenti de **A Plague Tale** quand les rats submergent la ville et qu'il faut fuir.
- Cette version suit l'avenant à la lettre : **un poursuivant**, un plan de face bref, rien ne bloque.
- Écart avec le ressenti voulu : pas de marée, pas de pression si on s'arrête, caméra fixe, peu de spectacle.

## Piste V2 « marée » (non faite, à confirmer)
- Une marée de petites formes qui avance derrière Aëlya, un peu plus lentement qu'elle.
- Si elle s'arrête, la marée la rattrape : écran d'échec et Reprendre déjà en place.
- Caméra derrière elle, plus basse et plus large pendant la fuite. Le plan de face reste bref.
- Des éléments qui s'effondrent de chaque côté du passage, mais jamais devant elle.
- **Conflit à trancher :** l'avenant demande que la scène « ne puisse pas bloquer » le joueur.
- Garder le réglage `bPoursuiteActive` pour revenir à l'ancien parcours.

## Désactiver la scène
- Dans la carte, sélectionne `CERT_Poursuite` et décoche **`bPoursuiteActive`**.
- Le détour est bouché et les anciennes entrées du parvis rouvrent : **ancien parcours**.

## Le tracé
- Il n'y avait aucun tronçon commun avant le parvis.
- Ajouts : une jonction entre les cours et la grand-rue, puis un détour en U d'environ 55 m.
- Les murs ont été recalculés. 6 blocs retirables.

## La scène, une seule fois
- Le garde du carrefour oublie le joueur et reprend sa ronde.
- Plan de face 1,8 s. La visée est figée, **les déplacements restent libres**, dans le même sens.
- Retour derrière Aëlya.
- `LS_Poursuite`, 10 s : le poursuivant court, 3 volumes tombent, puis 3 décombres le frappent. Aucune poutre.
- Ni le poursuivant ni les volumes n'ont de collision : rien ne peut te bloquer ni te capturer.

## Blueprint
`Poursuite/BP_AmarantePoursuite` :
- `AppliquerTrace` : ouvre le détour ou l'ancien tracé.
- `RappelerLeGarde` : remet le garde en ronde.
- Un seul enchaînement au passage du joueur.

## Ressources (déjà dans le projet)
- Mannequin Manny et course `MF_Unarmed_Jog_Fwd` (modèle Third Person d'Epic).
- Cubes du moteur.

## Provisoire
- Aucune animation de coup ni de chute : à la fin, le mannequin **bascule d'un bloc**.
- Aucun son, aucune poussière.
- Pas d'autre apparence pour le poursuivant.

## Testé
- Garde mis en poursuite avant la zone : il repasse en ronde.
- Plan de face avec Z tenu : le personnage avance dans le même sens.
- Reprise après capture : pas de seconde scène. Recommencer : tout est remis à zéro.
- Joueur immobile : la scène se termine.
- Parcours complet avec poursuite et combat : jusqu'à l'écran de fin (grand-rue).
- Par les cours : poursuite, Madeleine et combat jusqu'au réveil.
- **Désactivée** : ancien tracé, aucun poursuivant, parcours jusqu'à la fin.
- Le secours de 45 s de la fin s'est déclenché pendant ces essais.
- Aucune ligne d'erreur au journal.

## Une fausse alerte, expliquée
Le souvenir semblait ne plus s'examiner après le combat. Mon pilote de test ne relâchait pas la touche E après avoir ramassé l'épée. Le jeu n'était pas en cause.

## Réglage après la première vue
La caméra a été reculée, son angle resserré et les bandes noires retirées : à vitesse normale, Aëlya la dépassait.

## Pas vérifié
- **Le plan de face à l'écran, en jeu.** Je n'ai vu que son cadrage dans l'éditeur, avec le poursuivant posé à la main.
- Avec la caméra reculée, aucun parcours complet n'a été rejoué (la logique n'a pas changé).
- La chute des décombres à l'image, le ressenti, la manette.

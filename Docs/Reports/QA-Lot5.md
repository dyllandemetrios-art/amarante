# QA du lot 5 : poursuite (7 décembre 2026)

## Verdict

**FAIL. Le lot n'est pas à valider en l'état.**

1. **On peut éviter toute la poursuite** et rejoindre la famille.
2. **« Recommencer » laisse le joueur figé** (plus aucune touche).
3. **La touche droite fait sortir du trajet** : écran sur un mur jusqu'à la fin.
4. **Les décombres ne touchent pas le garde.**
5. **Hospice** : « Objectif » écrit par-dessus la première ligne.

Le reste passe : voies A et B, réglages, garde unique, journaux.

## Conditions

- Jeu lancé dans l'éditeur (PIE, « jouer dans l'éditeur »). Fenêtre de jeu 1430 x 1222.
- Avant le test : jeu arrêté, aucun fichier non enregistré.
- Touches simulées. La marche des parcours complets est pilotée par script, avec des téléportations.
- Réglages changés dans le jeu seulement.
- **Build `Mandat-Lot5` non jouée par la QA.**
- Captures et mesures : `Saved/QA-Lot5/` (non suivies par Git).
- Positions en centimètres (x, y).

## 1. Tout droit fermé, joueur forcé à droite : FAIL

- PASS, les deux barrières arrêtent le joueur, même en sautant.
  - Grand-rue : arrêt à x = 7925. Cours : arrêt à y = 14375. Capture `01`.
- **FAIL, on les contourne par la droite.**
  - Entrer un peu dans la rue de droite, puis tourner vers l'est **avant** la zone de départ.
  - Trajet à pied : (7000, 15050), (7800, 15316), (8212, 15390), (9341, 15202). Capture `02`.
  - La poursuite ne se déclenche pas (`bDejaJouee=False`).
  - Parcours complet par ce chemin : **écran de fin à 70,7 s, sans aucune poursuite**.
- Cause : aucun mur à x = 8000 entre y = 15350 et y = 15950. La barrière de la grand-rue s'arrête à y = 15350. La zone de départ commence à y = 15460.

## 2. Le garde de la ronde poursuit : PASS

- Un seul garde dans la carte, avant, après et après « Recommencer » : `CERT_Garde`.
- Au départ, il est placé derrière Aëlya. Son pilotage est coupé (contrôleur sans personnage, arrêté).
- Après la scène : immobile en (9100, 17150) pendant 20 s. Il ne reprend pas sa ronde.
- L'ancien acteur `CERT_Poursuivant` reste sous le sol (z = -1000).

## 3. Caméra devant Aëlya : PASS, avec une réserve de lisibilité

- PASS : caméra 400 cm devant elle, face à elle, qui la suit. Captures `04` et `05`.
- **On ne voit pas où aller.** La caméra montre ce qui est derrière Aëlya, jamais le virage à venir.
- Premier virage : une image floue, presque toute sur un mur, Aëlya au bord droit.
- Aux deux virages, le garde est caché par un mur pendant un moment.
- En course automatique, Aëlya tourne seule. En commandes classiques, Z suit le trajet.
- À regarder : le texte au sol de la rue de droite se lit à l'envers pendant la scène.

## 4. Commandes : PASS pour les touches, FAIL pour la sortie

### Course automatique

- PASS, gauche et droite sont celles de l'écran (déplacement latéral en environ 0,4 s) :
  - D : +125 cm. Q : -62 cm.
  - Flèche droite : +56 cm. Flèche gauche : -55 cm.
  - A : -103 cm.
- PASS, S ne l'arrête pas.

### Commandes classiques (`bCourseAutomatique` décoché)

- PASS : sans touche, elle reste immobile.
- PASS : Z, W et flèche haut avancent. S et flèche bas reculent.
- PASS : Q, A et flèche gauche à gauche. D et flèche droite à droite.
- PASS : Z tenu suit les trois virages et finit la scène.

### **FAIL : la touche droite fait sortir de la poursuite**

- Course automatique, D tenu 1,3 s dès le départ, puis plus rien.
- Aëlya sort du couloir et se retrouve sur le parvis, en (8124, 15915).
- Elle court contre un mur jusqu'à la fin. **L'écran ne montre qu'un mur, sans Aëlya.** Capture `03`.
- Après la scène, elle marche droit vers la Madeleine. La scène suivante se lance.
- Or le texte à l'écran demande d'utiliser « gauche et droite ».

## 5. Décombres sur le poursuivant : FAIL

- **Les trois blocs ne le touchent pas.**
  - Blocs au plus loin : y = 17190.
  - Garde : tête à y = 17237, bassin à y = 17298.
- Il reste debout, plié en deux, environ un mètre derrière le tas. Capture `06` (vue de dessus : `garde_vue2`).
- Un des blocs paraît flotter au-dessus du sol.
- Vu de la caméra du jeu, un bloc le masque un instant. On peut croire à un choc.
- PASS, pas de poutre sur lui : la poutre reste au pilier.

## 6. Une seule fois, sans blocage

- PASS, une seule fois : retour dans la zone de départ, rien ne rejoue.
- PASS, immobile (commandes classiques) : fin à 20 s, commandes rendues, trajet fini à pied.
- PASS, demi-tour dès le départ : fin à 10 s, retour possible, trajet fini à pied.
- PASS, demi-tour après le premier virage : fin, trajet fini à pied.
- PASS, contre les murs (D, Q, ou S avec sauts, tenus toute la scène) : fin en 9 s environ, commandes rendues. Voir toutefois le FAIL du point 4.
- PASS, « Reprendre » (pause P) à 2 s, à 5 s, pendant la chute des blocs et après la scène : tout est figé puis repart.
- **FAIL, « Recommencer »** :
  - La carte repart bien de zéro : garde en ronde, blocs cachés, poursuite rejouable.
  - **Mais ensuite aucune touche ne répond.** Z ne bouge pas, P n'ouvre rien, un clic n'y change rien.
  - Vu depuis la pause (pendant et après la scène) et depuis **l'écran de fin**.
  - Cause probable : le menu passe en « interface seule » (`Set Input Mode UI Only`). `Open Level` recharge sans revenir à « jeu seul ». Preuve : en remettant « jeu seul » dans le jeu, les touches reviennent.
  - Probablement antérieur au lot 5 : ces menus datent du 30 novembre et du 1er décembre.
  - **NON VÉRIFIÉ avec un vrai clavier et dans la build.** Tu as validé la pause : refais ce seul essai.

## 7. Réglages et parcours complets : PASS

Durées du pilote, avec téléportations. Elles ne mesurent pas la cible de 5 à 6 minutes.

- PASS, voie A : écran de fin à 79,9 s. Capture par le garde puis « Reprendre » au début.
- PASS, voie B : écran de fin à 82,2 s. Porte ouverte appliquée par script, sans le dialogue.
- PASS, `bPoursuiteActive` décoché, voie A : écran de fin à 69,7 s.
- PASS, `bPoursuiteActive` décoché, voie B : écran de fin à 71,8 s.
- PASS, `bCombatActif` décoché, voie A : épée, ribaud et barrière cachés, écran de fin à 76,7 s.
- PASS, `bNouvellePoursuite` décoché : ancien plan, le joueur n'est pas bloqué (parcours complet non rejoué avec ce réglage).
- Message de fin : « Fin du prologue. Aelya ne se souvient plus. »

## 8. Texte de l'hospice : FAIL (partiel)

- PASS, les deux lignes sont entières et à l'écran.
- PASS, sans l'interface, en 1920 x 1080 : bien lisibles. Capture `09`.
- **FAIL, avec l'interface** : « Objectif : fuir vers la Madeleine » recouvre « F : tu essaies d'observer. ». Capture `08`.
- NON VÉRIFIÉ : le recouvrement en 16:9 plein écran (fenêtre de test presque carrée).

## 9. Journaux : PASS

- Journal de l'éditeur : aucun « Accessed None » ni « Blueprint Runtime Error ».
- Erreurs présentes : 2 `LogAutomationTest` au démarrage, des erreurs de connexion de l'outil, 2 « play mode » causées par la QA.
- Journaux de la build `Mandat-Lot5` (lancements de l'auteur) : aucune erreur de Blueprint.
- Journal précédent : les erreurs `PWL_Light_Manager` (pack externe) signalées par l'auteur.

## Pistes de correction (propositions, rien n'a été modifié)

- Fermer l'ouverture à x = 8000, entre y = 15350 et y = 15950, quand la poursuite est active.
- Remettre « jeu seul » avant `Open Level`, ou au démarrage du personnage.
- Faire arrêter le garde sous les blocs, ou déplacer les blocs d'environ un mètre.
- Masquer « Objectif » au réveil.

## NON VÉRIFIÉ

- La build `Mandat-Lot5`.
- Manette (stick gauche), vrai clavier, vraie souris.
- Le ressenti : à juger par Dyllan.

## État laissé

- Jeu arrêté. Aucun fichier non enregistré.
- `Content` et `Config` identiques avant et après (empreintes comparées).
- Réglages de la carte inchangés : les quatre cases restent cochées.

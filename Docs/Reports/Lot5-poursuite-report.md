# Lot 5 : poursuite (7 décembre 2026)

Tout est provisoire. **La QA n'a pas encore passé ce lot.**

## Ce que tu vois

- Tout droit est fermé. Tu es obligé de tourner à droite.
- Le garde de la ronde devient le poursuivant. Il court derrière Aëlya.
- La caméra est devant elle, face à elle, et la suit dans les virages.
- Des volumes tombent. À la fin, des décombres tombent sur le garde.
- La caméra revient derrière Aëlya. La scène dure environ 9 secondes.
- Aucune poutre sur le garde.

## Les deux commandes testées

- **Course automatique** (gardée) : Aëlya court seule, tu appuies à gauche ou à droite.
- **Classiques** (en réglage) : Z avance, S recule, Q et D de côté.
- Gauche et droite sont toujours celles **de l'écran**.
- Pourquoi l'automatique : avec la caméra de face, il n'y a plus de question « quel sens est devant ? ».

## Où régler

Acteur `CERT_Poursuite` :
- `bPoursuiteActive` : décoché, toute la scène disparaît.
- `bCourseAutomatique` : décoché, commandes classiques.
- `bNouvellePoursuite` : décoché, retour à l'ancien plan bref.
- `VitesseFuite` (600), `VitesseGarde` (520), `DistanceMin` (350).
- `DistanceCamera` (400), `HauteurCamera` (170).
- `Points` : le trajet. `DureeMax` (20 s) : la scène finit de toute façon.
- `TexteFuite` : la consigne à l'écran, à réécrire par Dyllan.

## Choix à valider

- Le garde **ne capture pas** pendant la fuite. Il reste à 3,5 m si tu t'arrêtes. Le mandat demande qu'elle ne puisse pas bloquer.
- La porte qui se ferme derrière Aëlya a été déplacée plus loin (`CERT_Fermeture_Detour`), pour ne pas cacher le garde.

## Testé par l'auteur

- PASS : voie A jusqu'à l'écran de fin.
- PASS : voie B jusqu'à l'écran de fin.
- PASS : `bPoursuiteActive` décoché pendant le jeu, parcours jusqu'à la fin.
- PASS : tout droit bloqué, par la grand-rue et par les cours.
- PASS : course automatique, virages, fin, commandes rendues.
- PASS : commandes classiques (immobile, Z, Q, D, fin par `DureeMax`).
- PASS : capture et « Reprendre » avant la fuite, puis fuite normale.
- PASS : un seul garde dans la carte. Après la fuite, il n'est plus piloté.
- PASS : « Recommencer » remet la fuite à zéro.
- PASS : build `Mandat-Lot5`, 0 erreur, 2 lancements sans erreur.

## Non vérifié

- Le ressenti joué à la main, et à la manette.
- Gauche et droite pendant la course automatique (même code que les classiques, testé là).
- La scène vue dans la build.
- Les virages : la caméra montre brièvement surtout un mur.

## À savoir

- Le journal de l'éditeur signale deux erreurs dans `PWL_Light_Manager`, un pack externe. Elles existaient avant.

## Aussi dans cette build

- Correctif du texte de l'hospice (FAIL du lot 4) : panneau sombre, les deux lignes sont entières.
- La caméra du réveil est moins éblouie. Le sous-titre blanc est lisible.

## 7 décembre 2026, soir : correctif après la QA (`QA-Lot5.md`)

Tout est provisoire. **La QA n'a pas encore passé ce correctif.**

Un premier auteur a été coupé en cours de route. Son travail a été relu (graphes, câblage, compilation), puis gardé et complété.

### Les 5 points

1. **Contournement fermé.** Deux murs ajoutés à x = 8000 : `CERT_Mur_Passage_Est` (le passage signalé) et `CERT_Mur_Passage_Est_Sud` (près des cours). Dossier `CERT_Poursuite`. Ils restent en place même si `bPoursuiteActive` est décoché.
2. **Course automatique tenue sur le trajet.** Gauche et droite sont limitées à `LargeurTrajet` (180 cm de chaque côté) sur `CERT_Poursuite`.
3. **Le garde est frappé.** Sous les blocs, son corps tombe au sol (« ragdoll » : le corps suit la physique) et bascule vers l'avant. Les blocs sont plus bas et déplacés. Un bloc tombe sur lui, deux ferment les côtés.
4. **« Recommencer » rend la main.** Le personnage remet le mode d'entrée « jeu » au démarrage. Menu pause non modifié.
5. **Ligne « Objectif » masquée.** Réglage `bAfficherObjectif` sur `CERT_SignalAttaque`, décoché.

### Nouveaux réglages

- `bChuteRagdoll` (sur `CERT_Poursuite`), coché. Décoché : ancienne animation de chute, mais avec les nouvelles places des blocs.
- Rien n'a été supprimé.

### Testé par l'auteur, dans l'éditeur, touches simulées

- PASS : voie A et voie B jusqu'à l'écran de fin, après redémarrage d'Unreal.
- PASS : voies A et B avec `bPoursuiteActive` décoché (dans le jeu seulement).
- PASS, point 1 : trajet exact de la QA, arrêt à (7924, 15386). Autres essais vers l'est avec sauts. Un balayage de la zone ne trouve aucun chemin vers le parvis sans passer par la zone de départ.
- PASS, point 2 : D tenu toute la scène, puis Q tenu toute la scène. Jamais bloquée, fin en 9 s environ.
- PASS, point 3 : corps au sol, visible sur capture depuis la caméra de la fuite.
- PASS, point 4 : « Recommencer » depuis la pause et depuis l'écran de fin. Z, P, « Reprendre » et D répondent.
- PASS, point 5 : aucune ligne « Objectif », texte de l'hospice dégagé.
- PASS : build `Mandat-Lot5b`, 0 erreur, 0 avertissement. 2 lancements sans erreur (la build n'a pas été jouée).

### Non vérifié

- Vrai clavier, vraie souris, manette.
- La chute du garde et « Recommencer » dans la build.
- Le ressenti. La position exacte du corps change un peu à chaque partie (physique).
- Non traité (hors des 5 points) : aux virages, la caméra montre surtout un mur ; le texte au sol se lit à l'envers pendant la fuite.

### À savoir

- Unreal a planté une fois pendant une capture d'écran, fenêtre juste sortie de la barre des tâches (erreur d'affichage, rien de perdu). Garder la fenêtre ouverte avant de capturer.

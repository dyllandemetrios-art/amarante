# Lot 18A : ensevelissement du poursuivant et Madeleine guidée
Constat avant correction (joué et capturé) : après la course, le poursuivant restait debout, sans plan. Dans la nef : mur de silhouettes, course possible, textes coupés.
Ensevelissement (BP_AmarantePoursuite, catégories « Ensevelissement 1 à 3 ») : plan dédié de 3,6 s. Il accourt, craquement, 26 débris lui tombent dessus, poussière, corps immobile sous le tas, puis retour à Aëlya. Option bPlanEnsevelissement.
Madeleine (BP_AmaranteNef, catégories « Madeleine guidée 1 à 3 ») : option bMadeleineGuidee. Allée unique en L, voûte sombre, lumières chaudes sur les PNJ et la famille, 71 silhouettes retirées de l'allée au lancement (réglage FidelesRetires, aucun acteur supprimé).
Ordre, une scène à la fois, 1,5 s de pause (PauseEntreScenes) : vieille femme, garçon accompagné à sa mère, écoute (F/LB, écran assombri), retrouvailles, clameur et effondrement. Marche à 220 de l'entrée à l'effondrement, course et esquive coupées puis rendues.
Sécurité : sans action du joueur, chaque scène part seule après 25 s (DelaiSecurite) ; l'écoute se termine seule après 20 s.
Testé par script : parcours complet jusqu'à l'écran de fin, joueur immobile dans la nef, course et esquive tentées (vitesse max 220), 30 morts et reprises dans la course, Recommencer puis course et nef rejouées, 0 « Accessed None ». Le parcours complet précède le dernier réglage du point de chute, rejoué ensuite sur la poursuite seule.
Ancien parcours (bPrologueBeziers décoché) : lancement seul vérifié, tous les ajouts sont cachés et sans collision. Il n'a pas été rejoué en entier.
Non vérifié : manette, écoute en mode bascule (17C), autres options 17A/17C dans la nef, rendu du son à l'oreille, build, ressenti en jeu.
Provisoire : craquement et éboulement faits avec des sons de pas ralentis ; poussière en sphères ; mannequins. Un message jaune du moteur sur les ombres apparaît parfois en éditeur.
Fichiers existants modifiés (4) : BP_AmarantePoursuite, BP_AmaranteNef, acteurs CERT_Poursuite (6/6W/CQ30ZA6U…) et CERT_Nef (E/CA/BJOM9K3U…). Combat : empreintes identiques.
Fichiers nouveaux (81) : 33 acteurs CERT_Ens18_*, 45 acteurs CERT_Nef18_*, 3 objets de dossier. Liste : Saved/Lot18A/fichiers-nouveaux.txt. À inclure dans le commit avec les 4 précédents.
Incident : un premier lancement du pilote a écrasé le relevé de test Saved/Lot17B/rejeu/tests/fin14b.txt de Codex (hors Git, non récupéré). Aucun contenu du jeu touché.
Captures : Saved/Lot18A/final/01 à 13.

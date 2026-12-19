# Mandat global du 7 décembre 2026

Texte de Dyllan, recopié tel quel le 8 décembre.

MANDAT GLOBAL, VERSION UNIQUE. Il REMPLACE le mandat de nuit et tous les avenants précédents (1 à 4). Si un ancien texte le contredit, celui-ci l'emporte. Termine d'abord proprement le ticket en cours (G-003 et G-002), puis suis l'ordre ci-dessous. Pas d'échéance : arrête-toi quand la liste est faite, ou après deux échecs sur un même lot.

Règles qui restent
- Interdits : commit, push, achat, installation ou activation de plugin, écriture dans le dossier du moteur, modification des autres cartes, de AGENTS.md ou des permissions. Ne supprime rien : masque par un réglage et signale-le.
- Tout reste provisoire et noté comme tel. Ne modifie pas les décisions du GDD V4.9.
- Après chaque lot : compile, sauvegarde, redémarre Unreal, rejoue le parcours complet, puis fais une nouvelle build Windows Development dans un NOUVEAU dossier sous D:\GameDev\Builds\Amarante. N'écrase jamais une build existante.
- Mets à jour les rapports du lot, le relais et Docs/REPRISE.md. Écris à la fin Docs/A_TESTER_MERCREDI.md : phrases simples, deux parties (ce que je dois voir, mes décisions), sans lettres de référence ni tableaux.
- Pour chaque lot, rapporte : modifié, testé PASS ou FAIL, non vérifié.

Lot 0 : conformité au GDD (lecture seule)
Compare la build au GDD V4.9 (sections Dans le prototype, Scénario et progression, moments 6 à 8) et au LDD v2.2. Rapporte ce qui existe vraiment pour : la Madeleine, le ribaud, l'épée, le moine, la poutre, le noir, le réveil. Dis ce que sont la salle blanche et le mannequin sur socle du couloir.

Lot 1 : lisibilité
- Textes courts sur les murs ou au sol dans chaque zone, comme les cartes tutoriel d'Unreal : ce qui se passe, pourquoi, quoi faire. Ils remplacent les consignes en attendant les PNJ. Marque-les « à réécrire par Dyllan ». Réglage pour tous les masquer. Pas de boussole, pas de ligne d'objectif à l'écran.
- Épée au sol : plus visible (lumière douce, repère), sans changer le reste.
- Cube TEST_Interact_Cache : masque-le par un réglage. Signale tout autre bloc sans fonction.
- Indice du début : laisse la mécanique Observation fonctionnelle (F puis E) avec un texte neutre provisoire. Ne lui invente pas de sens. Dans le rapport, propose deux options de contenu pour que Dyllan choisisse.
- Garde le déroulé linéaire et lisible : ferme les passages annexes qui égarent. Ne refais pas la carte.

Lot 2 : réveil à l'hospice
Lit, guérisseuse (PNJ), reflet dans un miroir de bronze, aucune barre de santé, aucune capacité. Aëlya est allongée, puis s'assoit et se lève : le prototype s'arrête là. Retire le mannequin sur socle du couloir s'il ne vient pas du GDD (masque-le), et dis ce que c'était.

Lot 3 : Madeleine et moine
- Madeleine : Dolça s'approche d'Aëlya, ou Aëlya s'approche d'elle. Vidal pousse Amat puis tombe. Une poutre balaie la famille, un pan de mur sépare le groupe. Mouvement scripté simple avec les mannequins. Le joueur doit comprendre « j'ai essayé, ça n'a pas marché ». Garde la touche maintenue pour la main. Réglage pour revenir à la version précédente.
- Moine blanc (Jacobus) : au bout de la rue, immobile, mains vides, visible 2 à 3 secondes pendant le combat au pilier.

Lot 4 : combat (G-004)
Épée ramassée, un ribaud, trois touches. À chaque touche, Aëlya se tourne vers le ribaud, qui réagit (recul, choc). Le ribaud recule vers le pilier en feu. À la troisième touche valide, une poutre tombe sur Aëlya, visible dans le cadre, puis noir et réveil. Garde la variante sans combat via le réglage bCombatActif. Teste les deux.

Lot 5 : poursuite (E-004)
- Ferme le passage tout droit vers la famille : le joueur est forcé de passer à droite.
- Le garde de la ronde devant la porte devient le poursuivant. Il ne retourne pas à sa place pendant la scène.
- Caméra à la troisième personne, placée devant Aëlya, face à elle, qui la suit pendant la poursuite. Propose et teste deux options de commandes : course automatique avec gauche et droite seulement, ou commandes classiques. Garde la plus lisible, l'autre en réglage.
- Quelques volumes qui tombent, des décombres frappent le poursuivant et lui coupent la route. Pas de poutre sur lui : elle est gardée pour Aëlya.
- La scène se joue une fois et ne peut pas bloquer le joueur. Vérifie la reprise, qu'aucun second garde ne reste en poursuite, et Recommencer. Réglage bPoursuiteActive qui désactive toute la scène.

Lot 6 : esquive (G-002)
L'animation joue mais le déplacement ne se fait pas. Diagnostique et corrige. Teste en mouvement, à l'arrêt et près d'un mur. La course seule doit permettre de finir les deux voies.

Ne touche pas à la pause : Dyllan l'a validée.
Ne fais rien pour la durée : un plan viendra après les tests.

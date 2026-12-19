# QA lot 15 (éditeur, touches simulées, mode `bPrologueBeziers`) ; captures dans `Saved/VibeUE/Captures/capture-game-20261212-*.png`
1. PASS, réserve : E et X alternés, 65 appuis, une réplique à la fois ; maintien 5 s = 1 ligne ; choix ouvert sans être pris ; « E : passer » (231418) ; sans E le défilement continue. Après la saisie, « Aëlya se dégage » ignore E environ 1 s, puis E l'efface, mais la course part toujours 11 s après (environ 9 s sans texte).
2. PASS : débris à z=-1000, ribaud debout en 9100,17150, vitesse 0, commandes rendues (230304).
3. PASS : pilote arrêté à distance sans E, la femme et le garçon parlent, passages ouverts, retrouvailles atteintes ; barrière avant dialogue à y=15684 et 16484.
4. PASS, réserve : Vidal tend le bras, Aëlya recule de 162 cm, la poutre tombe entre eux (231343, 231345, 231346, 231348) ; contact main et corps peu net, à juger par Dyllan.
5. PASS : relevé aux décombres (230658), pierre en 4 crans, poupée (231418), fuite à pied (231423). Déplacement de 188 cm masqué par le noir ; un saut visible possible de 165 cm à « Venez, Vidal ».
6. PASS : plus de « Pas encore » à la poupée ni « Encore... » à l'hospice ; « Elle courait. Encore. » absent. Restent : « Pas encore. Je veux d'abord des nouvelles. », « Encore un effort », « l'on peut encore sortir », « quelques mots encore », « La barre tient encore », « les poings cognent encore », « brûlait encore », « arrivent encore ».
7. PASS : écran de fin 2 fois ; Recommencer (événement du bouton) revient au début ; ancien parcours lancé (réglage changé en mémoire puis remis) : joueur libre, sans écran d'avant-prologue.
8. « Accessed None » : 0 nouvelle ; les 8 (`BP_AmaranteSaisie`, saisie sans contrôleur) datent d'avant la QA. Cohérent avec l'explication de l'auteur, son ancien script non rejoué.
9. Fin : jeu arrêté, réglages inchangés, aucun fichier à enregistrer. Réserve : des rappels de mes pilotes ont rempli le journal (73 720 erreurs Python « in watch ») ; neutralisés, retirés au prochain redémarrage d'Unreal.
10. NON VÉRIFIÉ : manette réelle, clic/Espace/Entrée/A à l'hospice (non câblés dans le graphe), choix « barrer », `bCombatActif`, `bPoursuiteActive`, son, build.

# Revue du lot 13 (12/12, lecture seule : rapport, scripts et journaux ; rien rejoué)
**Avis : à corriger avant validation.** Sources : Prologue-Beziers-V1 (« Trame jouable », « Décisions prises ») et consigne de Dyllan.
1. **Majeur, tutoiement** : l'écran de fin garde « Tu ne sais plus rien de ces derniers siècles. (texte provisoire) » (Lot8, « Texte de fin » ; aucun changement trouvé au lot 13). Contre « Vouvoiement partout ».
2. **Majeur, ancien récit** : la fin affiche aussi « Les voisins passent toujours par là… » (`TexteFragment`, réplique de l'ancien parcours). Absent de « VIII. L'hospice », non signalé. Points 1 et 2 à confirmer à l'écran (13C : `FinirHospice` lance `BP_AmaranteFin`).
3. **Moyen, canon** : le temps écoulé barre la porte, alors que la branche canon est « Aëlya ouvre la porte ». Le 13A le dit « provisoire », sans signaler l'écart.
4. **Moyen, cohérence** : réplique B de l'hospice, « Qui est ce moine, à la porte ? Je ne me souviens plus de rien. » Les deux phrases se contredisent (« VIII. L'hospice »).
5. **Mineur** : `TexteNarr2` omet « Ils avaient cela en commun » (« Décisions prises », le moine) ; la longévité partagée reste implicite.
6. **Mineur** : « Il faut gagner la Madeleine : Vidal et Dolça y sont. » ressemble à un objectif (« aucune UI d'objectif »), et oublie Amat.
7. **Conformes (textes lus)** : noms, « Tuez les hérétiques », phrase d'Amaury, « Combien de fois ai-je dû fuir » par Aëlya, Valcaire, moine absent de l'hospice. Aucun autre tutoiement dans les nouveaux textes lus.
8. **Règles** : `bPrologueBeziers` présent et rejoué décoché (13D). Aucune suppression d'asset ni retouche de la pause vue dans les scripts `lot13*` ; pas de contrôle Git.
9. **NON VÉRIFIÉ** : build (dossier `Mandat-Lot13` présent, mais la « ligne suivante » du 13D manque), QA, manette, jeu à la main. Durée pilote 3 min 30 (signalée).
10. **À mettre à jour** : « Décisions prises » donne encore Amat, « mari » et la porte comme points ouverts.

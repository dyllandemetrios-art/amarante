# À tester : lot 19 (combat retiré)

Build : `D:\GameDev\Builds\Amarante\Mandat-Lot19`. Branche Git : `agent/retrait-combat` (pas encore dans `main`).

## 1. Le parcours sans combat
- Joue jusqu'à la porte, ouvre-la (ou barre-la, puis ouvre).
- Je dois voir « Un croisé la menaçait. », un noir court, puis l'effondrement, l'hospice et l'écran de fin.
- Aucune attaque, aucune parade, aucun écran de combat.

## 2. Ce qui doit rester
- P (ou Échap dans la build) ouvre la pause ; elle se ferme.
- L'esquive marche hors combat.
- « QTE allongés » est toujours sur l'écran de départ.
- « Recommencer » relance le jeu depuis le départ.

## 3. Ton point de branchement
- Ouvre `BP_AmarantePrologue`, graphe d'événements (Event Graph). Cherche le commentaire rouge « COMBAT : Dyllan ».
- `COMBAT_Entree` : appelé à l'arrivée du croisé. Ton combat remplacera ce qu'il contient.
- `COMBAT_Sortie` : à appeler à la fin de ton combat, écran au noir. Il lance l'effondrement.
- Les deux durées (réplique et noir) se règlent sur `CERT_Prologue`, catégorie « COMBAT : Dyllan ».

## À me dire
- Le noir court te va-t-il ?
- Fusionner `agent/retrait-combat` dans `main` après ton test ?
- Retour arrière possible : le tag `avant-refonte-combat` garde le combat V2.

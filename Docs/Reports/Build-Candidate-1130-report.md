# Build candidate du 30 novembre

**Verdict technique : PASS** (fabrication et lancement). I-002 **n'est pas terminé**.

## Résultat
- `D:\GameDev\Builds\Amarante\Candidate-1130\Windows\Amarante_AshesAwaken.exe`
- Windows, Development, carte de certification seule (paramètre `-map`).
- Fabrication : 0 erreur, 0 alerte.
- Deux lancements : bonne carte, bon mode de jeu, aucune ligne `Error:` ni `Accessed None`.

## Bug important trouvé grâce à la build
- **Symptôme :** la première fabrication échouait (13 erreurs).
- **Cause :** le rangement des dossiers avait cassé des liens vers les écrans, l'interface et le cerveau du garde. En mémoire, Unreal marchait encore, donc mes tests passaient.
- **Correction :** liens réécrits, puis redémarrage d'Unreal et parcours complet rejoué.
- **Leçon :** après un déplacement d'assets, redémarrer, rejouer et fabriquer une build.

## Pas vérifié
- Le jeu n'a pas été **joué** dans la build. Je n'ai envoyé aucune touche.
- Voie B après les réparations.
- Menu pause après les réparations (il compile et la build le contient).
- Autre PC, dossier extrait ailleurs.

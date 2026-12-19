# Lot 1 : lisibilité

Fait le 7 décembre 2026.

## Ce que tu dois voir
- Dans chaque zone, un texte jaune écrit **au sol** : ce qui se passe, pourquoi, quoi faire.
- Chaque texte finit par « (texte à réécrire par Dyllan) ».
- À la place du pilier, l'épée a une **lueur** et un petit **cône** au-dessus. Les deux disparaissent quand tu la prends.
- Le cube de test de la cour n'est plus là.
- À l'entrée du détour, un **mur se referme derrière toi** : plus de retour par l'autre voie.
- L'indice du début dit « Quelque chose ? ».

## Tes réglages
- `CERT_Reperes`, case **`bAfficherReperes`** : décochée, tous les textes disparaissent.
- `CERT_Reperes`, case **`bAfficherBlocTest`** : cochée, le cube de test revient.
- Les textes sont dans le dossier `CERT_Textes_a_reecrire` de la carte.

## Blocs sans fonction repérés (rien n'est supprimé)
- `TEST_Interact_Cache` : masqué.
- Toute la base du tutoriel (`GB_TUT_*`, `ANCHOR_TUT_*`) : à part, jamais parcourue.
- `Actor` et `Actor2`, à l'origine de la carte : deux acteurs vides, sans nom ni forme.

## L'indice du début : deux options, à toi de choisir
Je n'ai rien inventé. La mécanique marche (F, puis E), le texte est neutre.
1. **La poupée de Dolça** (le GDD la montre dans la cour). On apprend que Dolça vient de passer par là.
2. **La barre de la porte** (Amat la tient dans la scène du GDD). On apprend qu'un chemin peut s'ouvrir ou se fermer.

## Rapport du lot
- **Modifié :** 9 textes au sol, `BP_AmaranteReperes`, `BP_AmaranteFermeture`, mur `CERT_Mur_Fermeture_Detour`, lueur et cône sur `BP_AmaranteEpee`, texte de l'indice.
- **Testé :** voir le résultat du parcours dans `Docs/REPRISE.md`.
- **Non vérifié :** la lisibilité des textes à la hauteur de ta caméra en jeu (je n'ai vu que l'éditeur), le texte après examen de l'indice.

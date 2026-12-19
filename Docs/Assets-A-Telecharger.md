# Assets libres à télécharger (lot 17A, étape 3)

**Rien n'est téléchargé.** Budget d'achat : 0 €. Je n'ai pas vérifié les pages en ligne : les noms de packs sont des pistes, pas des certitudes.

## Règle de dépôt
- Tu déposes tout dans `Content/Imports_A_Valider/<NomDuPack>/`.
- Pour chaque pack, tu notes dans `Docs/Reports/Licences-Content.md` : nom, lien, licence, date, auteur.
- Un pack n'entre dans Git qu'après ta validation. Ce dossier est déjà ignoré par Git.
- Licence acceptée sans condition : CC0. CC-BY : acceptée si je cite l'auteur dans les crédits. À refuser : « non commercial », « usage personnel », « pas de redistribution ».
- La bibliothèque `D:\GameDev\Library\Assets` contient déjà des packs Kenney (CC0), sans rapport avec le Moyen Âge. Rien à réutiliser.

## Ce dont le prototype a besoin
Chaque ligne : objet, source possible, licence à vérifier, emplacement prévu.

### Façades et bâtiments
- Façades médiévales à colombages, 3 à 5 variantes. Pistes : Quaternius « Medieval Village MegaKit » ; Kenney « Fantasy Town Kit ». Licence à vérifier (CC0 attendue). Emplacement : `Content/Imports_A_Valider/Facades/`.
- Portes, volets, toits de tuiles. Mêmes pistes.
- Porte de ville et remparts. Piste : Kenney « Castle Kit ». À vérifier.

### Rue
- Sol de rue en pavés et terre battue. Pistes : Poly Haven (textures), ambientCG. Licence attendue : CC0. Emplacement : `.../Sol_Rue/`.
- Caniveaux, marches, bordures. Même source.

### Mobilier de rue
- Charrettes. Pistes : Quaternius, Kenney, Sketchfab (filtre CC0 ou CC-BY). Emplacement : `.../Charrettes/`.
- Étals de marché, caisses, sacs. Mêmes pistes. Emplacement : `.../Etals/`.
- Tonneaux. Pistes : Poly Haven (modèles), Quaternius. Emplacement : `.../Tonneaux/`.
- Puits, bancs, échelles. Mêmes pistes.

### Bannières et étendards
- Bannières de croisés et de la ville, 3 à 4 modèles. Pistes : Quaternius, Sketchfab. Les blasons sont à refaire : pas de blason historique protégé. Emplacement : `.../Bannieres/`.

### Intérieurs (hospice, Madeleine)
- Lits, bougeoirs, bancs d'église, cierges. Pistes : Quaternius, Kenney « Furniture Kit » (déjà dans ta bibliothèque, CC0, style trop moderne). Emplacement : `.../Interieurs/`.

### Son (hors modèles 3D)
- Cloches, foule, feu, armes. Pistes : Kenney « Impact Sounds » (déjà dans ta bibliothèque, CC0), Freesound (licence variable : filtrer CC0), Sonniss GDC (pack gratuit, conditions à lire). Emplacement : `.../Sons/`.
- Chant ou comptine de remplacement pour `S_Comptine_Provisoire` : à chercher sur Freesound ou OpenGameArt, ou à enregistrer toi-même.

## À éviter
- Packs Fab « gratuit ce mois-ci » : l'usage est souvent limité à Unreal, la redistribution brute est interdite. Ils ne peuvent pas aller dans le dépôt public.
- Packs Megascans : même limite.
- Toute licence que tu ne comprends pas : tu me la montres.

## Ordre conseillé
1. Façades et sol de rue (ce qui change le plus l'image).
2. Charrettes, étals, tonneaux.
3. Bannières.
4. Sons.

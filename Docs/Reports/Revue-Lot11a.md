# Revue du lot 11a : rue et cour (8 décembre 2026)

## L'essentiel

- **Aucun écart bloquant trouvé sur pièces.**
- **Un risque à tester en premier** : revenir dans la cour après l'attaque (point 1).
- **Voisins sans salut et Vidal immobile** : couverts par ton « Oui, construis ».
- **Retours du choix d'Amat** : écart au GDD, jamais soumis à ta décision (point 2).
- **Aucun dialogue ni récit inventé** repéré.

Revue en lecture seule. Unreal n'a pas été ouvert et rien n'a été rejoué. J'ai lu les documents, les scripts de l'auteur et ses 4 captures.

## Les trois écarts annoncés

### Voisins sans salut

- **Ce que le canon demande :** « La famille se connaît, les voisins se saluent. Rue courte et lisible ; un seul indice. » (LDD, « Carte d'intention micro — Béziers, prototype », La rue de la famille.)
- Le canon ne dit ni les mots, ni le geste.
- **Décidé par Dyllan :** aucun texte, voisins seulement tournés vers elle (fiche, « Décisions de Dyllan »). La fiche dit aussi « Aucune animation » (« Ce que ce lot ne fait pas »).
- **Bloquant : non.**
- **Réserve :** la fiche classait ce point CONFORME (« Référence canon »). Tu as validé sans qu'un écart te soit annoncé. Le rapport corrige avec « ÉCART partiel », ce qui est juste.

### Vidal immobile

- **Ce que le canon demande :** « Vidal descend l'escalier. » (GDD, « Tutoriel », scène jouable de la couche 1.)
- **Décidé par Dyllan :** pas d'animation dans ce lot (fiche, « Ce que ce lot ne fait pas »).
- **Bloquant : non.**
- **Réserve :** la même fiche écrivait « il descend » et classait la scène CONFORME. Le rapport corrige.

### Retours du choix d'Amat

- **Ce que le canon demande** (GDD, « Tutoriel », scène de la couche 1, « Feedback immédiat ») :
  - Choix 1 : Amat pousse la barre en soupirant. Vidal approuve d'un signe de tête.
  - Choix 2 : Amat cale la porte avec une pierre et sourit. Dolça répète la phrase à sa poupée. Vidal fronce les sourcils sans rien dire.
- **Décidé par Dyllan : non.** La fiche du lot 11 n'en parle pas.
- **Bloquant : non** pour jouer. Le chemin change bien au carrefour. Voir le point 2.

## Écarts, du plus grave au moins grave

### Moyens

**1. Risque : après l'attaque, revenir dans la cour pourrait annuler la fuite en famille.**

- C'est une **déduction**, non vérifiée.
- Source : `lot10b.py`, fonction `Surveiller` (dossier temporaire). La règle « dans la cour » passe avant l'attaque : dans la cour, la famille n'est plus « partie ».
- Au lot 10, cela ne jouait que sans choix d'Amat. Avec `bPasDeDepartDansLaCour` coché, cela jouerait aussi après le choix.
- Effet possible : la famille cesse de suivre, Vidal et Dolça reviennent sur l'escalier, l'Amat de la cour réapparaît.
- Le rapport teste seulement le retour **avant** l'attaque.
- Le script qui ajoute ce réglage n'est pas dans le dossier d'outils. Je n'ai pas pu lire la règle finale.
- **Test pour la QA :** je choisis, je pars, je déclenche l'attaque, je reviens dans la cour. La famille doit rester avec moi, sans double sur l'escalier.
- Source canon : GDD, « Déroulé et apprentissage », moment 6. Décision de Dyllan du lot 10 : ils fuient ensemble.

**2. Les retours du choix manquent, et la question ne t'est pas posée.**

- Le rapport cite trois manques. Il en reste trois autres : Amat qui pousse la barre en soupirant, Amat qui sourit, Vidal qui fronce les sourcils.
- Le choix « barrer » ne semble avoir **aucun retour visible dans la cour**. `G-001-report.md` le dit identique au cas où l'on ignore Amat. La porte ne pivote que pour « ouverte ». À confirmer en jeu.
- Source aussi : Specs V4, « G-001 » : « les deux réponses changent un détail visible puis le chemin ».
- Ni le rapport (« Décisions pour toi ») ni `REPRISE.md` ne le mettent en décision. `Relecture-conformite-0812.md`, M6, l'avait déjà signalé.
- Choix possibles : l'accepter pour le prototype, ou prévoir un détail simple par réponse.

### Faibles

**3. La porte ne donne pas sur les cours voisines.**

- Canon : « la porte qui donne sur les cours voisines » (GDD, « Tutoriel », scène de la couche 1).
- En jeu : elle donne sur un petit réduit fermé, avec un voisin.
- **Décidé par Dyllan** (fiche, « Un point à connaître » et « Décisions de Dyllan »). Non bloquant.
- La section « Référence canon » du rapport ne le rappelle pas.

**4. La tour n'est pas vraiment au-dessus de la Madeleine.**

- Décision : « tour au-dessus de la Madeleine » (fiche). C'est une proposition, pas une exigence du canon.
- Position confirmée par `lot11a_carte.py` : X 11900, Y 16100, sommet à 39 m, sans collision ni ombre.
- D'après le plan dessiné (estimation), elle est derrière la nef, décalée vers un angle, et non au-dessus. Y 15200 correspond à l'axe de la nef.
- Le déplacement est bien annoncé. Sur les captures 1 et 2, la tour se voit nettement.
- La tour cachée après la chute n'a pas été regardée en jeu (dit par le rapport).
- Aucun réglage ne permet de la couper. `bPNJAjoutes` ne la touche pas.

**5. Noms qui annoncent un geste absent.**

- `CERT_Voisin_01_QuiSalue` ne salue pas. Les deux `Discute` ne parlent pas.
- Sources : `lot11a_carte.py` ; capture 1.

**6. Réglage de la cour incomplet dans « Où régler ».**

- La zone « cour » dépend de `CourY` et d'une limite X de 1900 écrite en dur (`lot10b.py`). Le rapport ne cite ni l'une ni l'autre.
- Déjà signalé dans `Revue-Lot10.md`, point 6.

**7. Les voisins de la rue restent calmes après l'attaque.**

- `lot11a_bp.py` : ils ne sont cachés que par `bPNJAjoutes`.
- LDD, « Le carrefour » : cloches, cris, fumée. Le canon ne dit rien des voisins de la rue à ce moment.
- NON DÉFINI AU CANON : décision de Dyllan. À regarder si l'on revient en arrière.

**8. Éléments de la scène non cités.**

- « Une rumeur monte du camp croisé » (GDD, scène de la couche 1) : absente. La fiche écarte les cloches et les cris, sans nommer la rumeur.
- « Amat tient la barre » : le rapport écrit « Amat à la porte ». Sa pose n'a pas changé. Sur la capture 3, il ne semble pas tenir de barre.

**9. Suivi à mettre à jour.**

- `A_TESTER_MERCREDI.md` lance encore `Mandat-Lot10` et demande encore le plan de carte. `REPRISE.md` le signale en partie.
- La tour et la disparition de Vidal et Dolça sont remises « en attente ». La fiche les avait déjà tranchées. C'est une confirmation après essai, pas un blocage.

**10. Texte au sol du départ.**

- Sur la capture 1, il est illisible depuis le point de départ. Peut venir de la taille de la capture. À juger en jeu.

## Référence canon du rapport, ligne par ligne

- LDD, « Carte d'intention micro », rue et indice : section et contenu exacts. « Rue courte » sans longueur : exact.
- « Les voisins se saluent » : ÉCART partiel, exact.
- GDD, « Tutoriel », placement de la cour : exact. Vidal immobile : exact. Voir les points 3 et 8.
- GDD, retours du choix : ÉCART exact mais **incomplet** (point 2).
- GDD, « Tutoriel du prototype », détail visible plus tard : citation exacte. CONFORME.
- GDD, moment 6 : le texte dit « La famille fait partie de la foule » et se réfugie dans l'église. « Reste ensemble » est une reformulation. Compatible. Le CONFORME est à reconfirmer après le test du point 1.

## Contenu narratif

- **Aucun texte ni dialogue nouveau** dans le script de la carte.
- Mises en scène hors canon, validées dans la fiche : voisin derrière la porte, tour, disparition de Vidal et Dolça.
- Ajout de décor non prévu par la fiche, annoncé par le rapport : la porte plate derrière la voisine. Sans portée narrative.

## Assets déplacés

- Aucun asset déplacé n'est signalé. Seuls des objets de la carte bougent, avec ancienne et nouvelle position.
- Les positions annoncées concordent avec `lot11a_carte.py`.

## Non vérifié par cette revue

- Contenu réel des Blueprints et de la carte. Les scripts ne montrent pas la version finale (masquage de la tour, `bPasDeDepartDansLaCour`).
- La porte fermée couvre-t-elle toute la nouvelle ouverture ?
- La variante `bFamilleSuit` décoché avec Vidal et Dolça dans la cour.
- La build, les touches réelles, la durée et le ressenti.

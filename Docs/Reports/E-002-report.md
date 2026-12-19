# E-002 : détection, perte de vue et retour à la ronde

## 30 novembre 2026

Résultat : **BLOQUÉ**. Ticket ouvert. Arrêt après deux échecs.

### Blocage
- Opération : créer, dans `BP_AmaranteGardeController`, l'appel à un événement personnalisé du même Blueprint (`EntrerPatrouille`).
- Message du script : `AssertionError: EntrerPatrouille`, puis `AssertionError: FUNC Self::EntrerPatrouille`.
- Constat : après le premier échec, la recherche de nœuds affichait les clés `FUNC Self::EntrerPatrouille` et `FUNC SKEL_BP_AmaranteGardeController_C::EntrerPatrouille`. La création avec la clé `FUNC Self::` a pourtant échoué, même après une recherche dans le même script. La cause n'est pas établie.

### Ce qui existe
- `E_AmaranteGardeEtat` : Patrouille, Alerte, Poursuite, Recherche.
- `BP_AmaranteGardeController` (enfant d'`AIController`), **incomplet** :
  - composant `Vue` (**AI Perception**, le système d'Unreal qui permet à une IA de voir) avec une vue réglée à 1200 cm, perte à 1500 cm, demi-angle 60 degrés. Ces réglages ont été écrits sans erreur ; leur effet n'est pas testé ;
  - variables et valeurs prévues : `DelaiAlerte` 1 s, `DelaiRecherche` 3 s, `VitessePoursuite` 450 ;
  - nœuds posés, sans câblage complet : événement de vue, aiguillage sur l'état, quatre événements d'entrée d'état.
  - Il compile, mais **rien ne l'utilise** : le garde posé garde le contrôleur `AIController` d'origine.
- `BP_AmaranteGarde` : variable `bPatrouilleActive` et texte `Retour` (vide) ajoutés. La ronde ne les lit pas encore.

### Tests
- Aucun test en jeu pour ce ticket. La ronde n'a pas été rejouée après l'ajout au garde.
- Compilations à jour, assets enregistrés, aucun changement non enregistré.

### Pistes, non essayées
- Remplacer les quatre événements par des **fonctions** (créées avec `add_function_graph`, qui a fonctionné pour l'interface), puis les appeler.
- Ou créer ces quatre appels à la main dans l'éditeur.
- StateTree reste une autre option, non évaluée avec l'outil.

## 30 novembre 2026 : reprise avec des fonctions

Résultat : **PASS technique partiel**. Ticket ouvert. Reprise demandée par Dyllan.

### Cause du blocage, en partie comprise
- La création d'un appel par clé (`create_node_by_key`) échoue pour une fonction du Blueprint lui-même. `build_graph` avec `function_call` fonctionne.
- Deux erreurs de Claude : les fonctions recréées trop tôt ont reçu un suffixe `_0`, car les anciens noms étaient encore réservés ; la clé d'une variable vrai/faux était mauvaise, car Unreal retire le préfixe `b` du nom du nœud.

### Les Blueprints expliqués
- `E_AmaranteGardeEtat` : une **énumération**, liste des états Patrouille, Alerte, Poursuite, Recherche.
- `BP_AmaranteGardeController` (le cerveau du garde) :
  - **AI Perception** lui dit quand il voit ou perd le joueur (`bVoitJoueur`) ;
  - à chaque image, un **Switch on Enum** (aiguillage) choisit la règle de l'état courant ;
  - Patrouille : s'il voit le joueur, Alerte. Alerte : après `DelaiAlerte`, Poursuite si le joueur est vu, sinon Patrouille. Poursuite : mémorise la position ; vue perdue, Recherche. Recherche : joueur revu, Poursuite ; après `DelaiRecherche`, Patrouille ;
  - quatre fonctions `Entrer...` règlent la ronde, la vitesse, le signe et le déplacement.
- `BP_AmaranteGarde` : la ronde ne tourne que si `bPatrouilleActive` est vrai. Un texte au-dessus de la tête affiche `?` (alerte), `!` (poursuite) ou `...` (recherche). La forme suffit, sans la couleur.

### Réglages
- Contrôleur : `DelaiAlerte` 1 s, `DelaiRecherche` 3 s, `VitessePoursuite` 450.
- Composant `Vue` : portée 1200 cm, perte à 1500 cm, demi-angle 60 degrés.

### Tests (PIE, joueur déplacé par script)
- Premier essai : le signe `?` clignotait environ 30 fois en 0,4 s pendant un demi-tour du garde. Corrigé : l'alerte attend tout son délai avant de décider.
- Second essai : joueur loin, Patrouille. Exposé : Alerte, puis Poursuite 1 s plus tard (vitesse 450). Hors de portée : Recherche, puis Patrouille 3 s plus tard (vitesse 200). La ronde reprend (arrivées de 4 à 10). Aucun clignotement.
- Exposé accroupi à découvert : détecté (Alerte, puis Poursuite).
- Aucune ligne `Error:` depuis ce lancement.

### Non prouvé
- **Semer le garde derrière un mur proche** : au premier essai, la vue a été perdue puis retrouvée quand le garde a avancé. La cachette était aussi au bord de son angle de vue : l'effet du mur seul n'est pas établi.
- Accroupi derrière une couverture, passage des deux voies avec le garde, signes vus à l'image, build.
- Rien ne se passe quand le garde rattrape le joueur : ticket E-003.

### Choix technique
- Machine à états en Blueprint. StateTree n'est pas utilisé.

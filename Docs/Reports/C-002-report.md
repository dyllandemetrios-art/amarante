# C-002 : deux actions compréhensibles

## 30 novembre 2026

Résultat : **PASS technique** au clavier simulé. Manette non testée. Ticket ouvert.

### Assets
- Nouveaux : `IA_AmaranteObserve`, `IA_AmaranteInteract`. Noms uniques vérifiés (voir le piège de C-001).
- Modifiés : `IMC_Default`, `BP_AmaranteCharacter`.

### Touches
- Observer, en maintenant : F ; manette LB.
- Interagir, un appui : E ; manette A (bas).
- Conflit avec le saut résolu : le saut manette passe de A à **Y** (choix provisoire, à valider). Le saut clavier reste sur Espace.

### Blueprint expliqué
- `BP_AmaranteCharacter` : tant qu'Observer est tenue, la variable `bIsObserving` vaut vrai. Un message `TEST ...` s'affiche au début et à la fin. Interagir réagit à l'événement `Started`, une fois par appui. Les messages sont temporaires (retour de test pour D-001).

### Tests (PIE)
- Un maintien de F : 1 début, 1 fin, `bIsObserving` vrai pendant le maintien.
- Trois appuis sur E, dont un tenu 1,2 s : 3 événements.
- Compilation `UpToDate`, aucune ligne `Error:`.
- Non testés : manette, clavier physique.

### Test de Dyllan
- Maintenir F puis relâcher ; appuyer et maintenir E ; essayer la manette, avec le saut sur Y.

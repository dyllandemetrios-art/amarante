# D-001 : cibler et examiner un objet

## 30 novembre 2026

Résultat : **PASS technique** avec une limite sur le libellé. Ticket ouvert.

### Assets
- Nouveaux : `BPI_AmaranteInteract`, `BP_AmaranteInteractable`, `WBP_AmarantePrompt`.
- Modifiés : `BP_AmaranteCharacter`. Carte : cube de test `TEST_Interact_Cache`, derrière le mur de la cour (à retirer après ton test).

### Les Blueprints expliqués
- Une **interface** est un contrat. `BPI_AmaranteInteract` annonce deux fonctions : `Examine` et `GetPromptText`. Un objet qui la respecte peut être examiné.
- `BP_AmaranteInteractable` : un cube qui respecte le contrat. `Examine` compte les examens et affiche un message de test.
- `BP_AmaranteCharacter` :
  - au démarrage, il crée l'invite et la cache ;
  - à chaque image, il lance un rayon depuis la caméra, dans la direction du regard. L'objet touché devient la cible s'il respecte le contrat et se trouve à moins de `InteractRange` (350 cm) ;
  - un mur arrête le rayon ;
  - sur Interagir, il convertit la cible vers l'interface et appelle `Examine`.
- `Examine` renvoie une valeur (`Done`) : c'est ce qui a permis de la câbler avec l'outil.
- `WBP_AmarantePrompt` (UMG, l'interface à l'écran) : le texte fixe « E : Examiner ».

### Tests (PIE)
- À portée et visé : cible et invite présentes ; E examine.
- Trop loin, dos tourné, derrière le mur : ni cible ni invite ; E sans effet.
- Retour à portée : la cible revient ; second examen compté.
- 2 messages d'examen au journal, aucune ligne `Error:`.

### Limites
- Le libellé de l'invite est **fixe** : l'interface à l'écran ne lit pas encore `GetPromptText`. Il affiche « E » même à la manette.
- L'invite s'affichait en haut à gauche. Sa position a ensuite été changée (bas centre) : **pas vérifiée à l'image**.
- Pendant cette mission, un garde-fou de VibeUE a bloqué la modification directe des valeurs par défaut d'un Blueprint (risque de plantage). La suite utilise la fonction prévue par l'outil. Pour C-001 et une partie de D-001, des valeurs avaient été réglées directement sans blocage. Elles se relisent correctement.
- Non testés : manette, clavier physique, build.

### Test de Dyllan
- Viser un objet de près, de loin, de dos et derrière un mur. Vérifier la position de l'invite.

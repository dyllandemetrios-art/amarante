# C-001 : caméra, déplacement, course et accroupissement

## 30 novembre 2026

Résultat : **PASS technique** sur les points testés. Ticket ouvert. B-001 et B-002 aussi (tests de Dyllan reportés).

### Assets
- Nouveaux : `BP_AmaranteCharacter`, `BP_AmaranteGameMode`, `IA_AmaranteSprint`, `IA_Crouch` (dans `/Game/Amarante/`).
- Modifiés : `/Game/Input/IMC_Default` (4 touches ajoutées), carte de certification (mode de jeu local).
- Les Blueprints Third Person d'origine ne sont pas modifiés.

### Touches (provisoires)
- Course, en maintenant : Maj gauche ; manette, clic du stick gauche.
- Accroupi, en maintenant : C ; manette, bouton droit (B sur Xbox).

### Les Blueprints expliqués
- Un Blueprint **enfant** hérite de tout son parent et ajoute seulement ses différences.
- `BP_AmaranteCharacter` (enfant de `BP_ThirdPersonCharacter`) : garde caméra, déplacement et saut du modèle.
  - Au démarrage (`BeginPlay`) : la vitesse maximale prend la valeur `WalkSpeed`.
  - Course : à l'appui, la vitesse maximale prend `RunSpeed` ; au relâchement, elle revient à `WalkSpeed`.
  - Accroupi : à l'appui, `Crouch` ; au relâchement, `UnCrouch`. Unreal attend d'avoir la place pour relever le personnage.
- `BP_AmaranteGameMode` (enfant de `BP_ThirdPersonGameMode`) : fait apparaître `BP_AmaranteCharacter`. La carte de certification l'utilise. Le réglage global du projet n'a pas changé.

### Réglages à ajuster
- `BP_AmaranteCharacter`, catégorie `Amarante|Deplacement` : `WalkSpeed` 600, `RunSpeed` 800.
- Composant `Character Movement` : `Max Walk Speed Crouched` 300, `Jump Z Velocity` 420 (500 avant), accroupissement autorisé.

### Problème rencontré et corrigé
- La course ne répondait pas (vitesse restée à 600).
- Cause vérifiée par les dépendances : le plugin BitpartAI contient aussi une action `IA_Sprint`, et le nœud s'était lié à la sienne.
- Correction : action renommée `IA_AmaranteSprint`, nœud recréé, ancienne action du projet supprimée (créée le jour même, plus référencée).

### Tests exécutés (PIE, touches simulées par VibeUE)
- Après correction : marche 600, Maj 800, relâchée 600, C 300 avec demi-hauteur 40, relâché 600 avec demi-hauteur 90.
- Avec un plafond temporaire (dessous à 130 cm), avant la correction de la course : le personnage accroupi passe ; touche relâchée dessous, il reste accroupi ; sorti, il se relève. Debout, il est bloqué à l'entrée.
- Saut : environ 90 cm. Les couvertures font 120 cm. Aucun essai de saut contre elles.
- Plafond temporaire retiré, jamais enregistré.
- Compilation : `UpToDate` pour les deux Blueprints. Aucune ligne `Error:` depuis le dernier PIE.

### Non testés
- Caméra contre les angles et dans les cours, ressenti, animations (aucune animation d'accroupissement n'a été ajoutée), clavier physique, manette, nouvelle build.
- `IMC_Default` ne contient que W A S D et les flèches pour bouger : **Z et Q d'un clavier AZERTY n'ont pas été ajoutés**.

### Git
- Aucun commit, aucun `git add` depuis la préparation d'A-001.

### Test de Dyllan
- Bouger (flèches), courir avec Maj, s'accroupir avec C, tourner la caméra contre les murs et dans les cours, sauter près des couvertures.

# Comment le prototype est construit

Tout est sous `/Game/Amarante/`. **Un dossier = un rôle.**

## Le parcours en une ligne

Rue (indice, Amat) → Carrefour (attaque, garde) → Voie A ou B → Détour (poursuite) → Madeleine → Rue en feu → Pilier (combat, Jacobus) → Chute → Hospice (souvenir) → Fin

## `Joueur`

**`BP_AmaranteCharacter`** : le personnage.
- Course, accroupi, observer, interagir, pause, main de Dolça (G), esquive (V).
- Réglages de l'esquive : `VitesseEsquive`, `Recuperation`.
- Un bloc commenté par action.
- Enfant du personnage Third Person : caméra et déplacement viennent du modèle.

**`BP_AmaranteGameMode`** : fait apparaître ce personnage.

## `Interaction`

**`BPI_AmaranteInteract`** : l'**interface** (un contrat : « on peut m'examiner »).
**`BP_AmaranteInteractionComponent`** : le bloc ajouté au personnage. Il vise, affiche l'invite, examine.
**`BP_AmaranteInteractable`** : objet examinable de base.
**`BP_AmaranteIndice`** : enfant du précédent. Visible en observant, trouvé une fois.
**`WBP_AmarantePrompt`** : l'invite « [E] Examiner ».

## `Garde`

**`BP_AmaranteGarde`** : le corps. Fait sa ronde.
**`BP_AmaranteGardeController`** : le cerveau.
- **AI Perception** : sa vue.
- Quatre états : Patrouille → Alerte `?` → Poursuite `!` → Recherche `...`
- Une fonction par changement d'état : `EntrerPatrouille`, `EntrerAlerte`, etc.

**`E_AmaranteGardeEtat`** : la liste des quatre états.

## `Fuite`

**`BP_AmaranteSignalAttaque`** : à l'entrée du carrefour, une seule fois.
**`BP_AmaranteReprise`** : si le garde t'attrape → écran, pause, reprise.
**`WBP_AmaranteObjectif`** et **`WBP_AmaranteEchec`** : les deux écrans.

## `Recit`

**`BP_AmaranteScene`** : bloc **réutilisable** (sous-titre, cinématique, blocage au choix). Sert à la Madeleine, à Jacobus et au réveil.
**`BP_AmaranteChute`** : poutre, noir, réveil, perte de l'observation.
**`BP_AmaranteFin`** : souvenir, puis écran de fin.
**`LS_Madeleine`, `LS_Jacobus`, `LS_Chute`** : les cinématiques (Level Sequences).
**`WBP_AmaranteSousTitre`**, **`WBP_AmaranteFin`**, **`M_AmaranteBlanc`**.

**`BP_AmaranteMain`** (G-003) : tenir la main de Dolça pendant la Madeleine. Réglages : `Duree`, `Seuil`, `TexteTenu`, `TexteLache`.
**`BP_AmaranteInviteEsquive`** (G-002) : affiche une fois la touche d'esquive au carrefour.
**`WBP_AmaranteMain`** : la ligne affichée par les deux blocs ci-dessus.

## `Dialogue` (G-001)

**`BP_AmaranteAmat`** : enfant de l'objet examinable. Son choix ouvre une voie et bloque l'autre.
**`WBP_AmaranteDialogue`** : la réplique et les deux réponses.

## `Combat` (G-004)

**`BP_AmaranteCombat`** : le combat de la place du pilier. Case **`bCombatActif`** : avec ou sans combat.
**`BP_AmaranteEpee`** : enfant de l'objet examinable.

## `Poursuite` (E-004, essai)

**`BP_AmarantePoursuite`** : détour avant le parvis. Case **`bPoursuiteActive`** : avec ou sans la scène.
**`LS_Poursuite`** : la course et les décombres.

## `Interface`

**`WBP_AmarantePause`** : le menu pause.

## `Input`

Les actions. Les touches sont dans `/Game/Input/IMC_Default`.

## Les réglages que tu peux changer

- **Vitesses :** personnage, `WalkSpeed`, `RunSpeed`.
- **Portée d'interaction :** composant d'interaction, `InteractRange`.
- **Garde :** `PatrolSpeed` (garde), `DelaiAlerte`, `DelaiRecherche`, `VitessePoursuite`, `DistanceCapture` (contrôleur), portée de la vue (composant `Vue`).
- **Chute :** `DureeAvantNoir`, `DureeNoir`.
- **Textes et durées des scènes :** sur chaque `CERT_Scene_*` dans la carte.
- **Fin :** `AttenteMax`, `TexteSouvenir` sur `CERT_Fin`.

## Dans la carte

Les objets du prototype commencent par `CERT_`, `GB_CERT_`, `ANCHOR_CERT_` ou `NAV_CERT_`.
La base du tutoriel (`TUT`) est intacte.

## Dossiers à ignorer

- `Blueprints` : anciens renvois d'Unreal, masqués. Ne pas les supprimer par script.
- `Sauvegarde_AvantNettoyage` : anciennes copies, à supprimer après ton accord.

## Limites techniques connues

- La visée, l'indice, la ronde, les décisions du garde et la fin tournent à chaque image (`Tick`).
- **StateTree** n'est pas utilisé : les états du garde sont en Blueprint.
- Les dispositions des graphes ont été rangées automatiquement. Juge leur lisibilité à l'écran.

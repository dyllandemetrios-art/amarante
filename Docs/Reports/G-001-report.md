# G-001 : Amat, deux réponses et une conséquence

**Verdict technique : PASS** (jeu simulé). Ticket ouvert. Build : voir en bas.

## À tester
1. Dans la cour, vise Amat, **E**. Choisis.
2. Au carrefour : la bonne voie est-elle ouverte, et le blocage se comprend-il ?
3. Rejoue en **ignorant** Amat : la grand-rue doit être ouverte.
4. Navigue entre les deux réponses au clavier, puis à la manette.

## Ce que ça fait
- Réponse « barre-la » : **grand-rue** (comme si on ignore Amat).
- Réponse « laisse-la ouverte » : **les cours**.
- Une seule voie à la fois. La barre de la porte disparaît si elle reste ouverte.
- Le jeu est en pause pendant le dialogue.
- Le choix reste après **Reprendre**. **Recommencer** l'efface.

## Blueprints
- `Dialogue/BP_AmaranteAmat` : **enfant** de l'objet examinable.
  - `Examine` : ouvre le dialogue, une seule fois.
  - `Choisir` : mémorise la réponse.
  - `AppliquerPorte` : ouvre un passage, bloque l'autre.
- `Dialogue/WBP_AmaranteDialogue` : la réplique et les deux boutons.
- Dans la carte : `CERT_Amat` et les objets `CERT_Porte_*`.

## Testé
- Ignoré : grand-rue passante, cours bloquées.
- Barrée : pareil. Ouverte : cours passantes, grand-rue bloquée.
- Reparler : pas de second dialogue.
- Choix conservé après Reprendre, effacé au rechargement.
- Aucune ligne d'erreur au journal.

## Pas vérifié
- Vrai clic, clavier, manette.
- Aspect de la porte et des blocages.

## Provisoire
- Les blocages sont de simples blocs. La porte est un décor au fond de la cour, sans collision.
- Répliques reprises du backlog.

## Constat
- Avec G-001, une partie n'offre plus les deux voies en même temps.

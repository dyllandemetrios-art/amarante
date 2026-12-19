# Avenant de Dyllan du 1er décembre (reçu vers 18 h 20)

## Ordre
1. Fiabilité (**fait**)
2. G-001 (**fait**)
3. G-004 (**fait**, voir son rapport)
4. **E-004, poursuite** (à faire)
5. Fin de H-001
6. G-003 et G-002, en un seul lot

- Terminer le ticket en cours avant de changer.
- Chaque ajout est un lot. Ne pas refaire un ticket terminé.
- Ces tickets sont autorisés avant I-001.

## À savoir
- L'avenant complète un « mandat de nuit » **jamais reçu** dans la conversation du 30/11.
- Le mandat connu prenait fin le 1/12 à 16 h. **Demander l'échéance à Dyllan**, sans bloquer le travail autorisé.
- Toujours : ni commit, ni push, ni plugin, ni achat.

## E-004, texte de la demande
- Essai provisoire. À la fin des **deux** voies, **avant le parvis** : poursuite scénarisée d'environ 10 s.
- La caméra montre brièvement le poursuivant face à elle, puis revient derrière Aëlya.
- Le passage reste dégagé. Les commandes gardent un sens cohérent pendant les transitions.
- Quelques volumes tombent, puis des décombres frappent le poursuivant et lui coupent la route. **Pas de poutre.**
- La scène se joue une fois et ne peut pas bloquer le joueur.
- Vérifier la reprise, qu'aucun second garde ne reste en poursuite, et la remise à zéro avec Recommencer.
- Un réglage désactive toute la scène et **restaure le parcours précédent**.
- Ressources déjà présentes, sans achat ni plugin. Noter leur origine. Animation manquante : version simple notée provisoire.
- Documenter dans le rapport E-004, sans modifier les décisions du GDD.

## E-004, analyse (rien n'est construit)
- Il n'existe **aucun tronçon commun avant le parvis** : la grand-rue y entre par la face -X, les cours par le côté -Y.
- 10 s à 600 cm/s demandent environ 60 m. Les voies font environ 40 à 55 m.
- Piste 1 : une poursuite par voie, déclenchée sur la fin de chacune (pas de géométrie en plus, deux mises en scène).
- Piste 2 : un détour commun ouvert par des blocs retirables, comme la porte de G-001. La désactivation restaure exactement l'ancien tracé. Les murs sont à recalculer.
- Piste écartée : décaler toute la zone 3, car la désactivation ne restaurerait pas l'ancien parcours.
- Interaction avec G-001 : une seule voie est ouverte par partie. Avec la piste 1, tester les deux réponses.
- Le garde du carrefour (E-002) doit être remis en ronde au déclenchement : `BP_AmaranteGardeController`, fonction `EntrerPatrouille`, et `bVoitJoueur` à faux.

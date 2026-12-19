# À tester mercredi

Écrit le 8 décembre. Tout est provisoire. Les essais ont été faits dans l'éditeur, avec des touches simulées. Personne n'a joué la build à la main.

## Ce que je dois voir

**Je lance** `D:\GameDev\Builds\Amarante\Mandat-Lot11b-c\Windows\Amarante_AshesAwaken.exe`

**Les touches.** Z Q S D pour bouger. Maj pour courir. Ctrl pour m'accroupir. F maintenue pour observer. E pour agir (manette : X). Clic gauche pour frapper (manette : RT). Espace pour esquiver (manette : A). G maintenue pour tenir la main (manette : RT). Échap ou P pour la pause.

**Le début**
- [ ] Je démarre au bout de la rue. Je croise des voisins immobiles, sans texte.
- [ ] Je vois une tour au loin. Elle m'aide à me repérer.
- [ ] Quand j'observe, un indice apparaît. Je le vise et j'appuie sur E.
- [ ] Dans la cour, Dolça est sur une marche avec sa poupée et Vidal est sur l'escalier.
- [ ] Je parle à Amat et je choisis : barrer la porte ou la laisser ouverte.
- [ ] Si je fais barrer, la barre est posée. Si je laisse ouvert, je vois un voisin derrière la porte.
- [ ] Je sors, je reviens dans la cour : la famille me suit toujours, sans double.
- [ ] Le choix du clavier marche dans le dialogue.

**Le départ et le garde**
- [ ] Un écran noir « Cinématique prévue » raconte l'attaque. Il passe seul ou avec E.
- [ ] Vidal portant Dolça et Amat me suivent. Un texte dit que nous fuyons ensemble.
- [ ] Un garde me saisit. J'appuie plusieurs fois sur E, ou je le maintiens.
- [ ] Je le repousse et j'ai le temps de partir.
- [ ] Si je rate, l'écran d'échec apparaît et « Reprendre » marche.
- [ ] En pause pendant la saisie, aucun texte ne couvre « Quitter ».

**La fuite**
- [ ] Je comprends où je vais dans les virages.
- [ ] La famille ne me bloque pas et ne cache rien.
- [ ] Amat disparaît par moments : est-ce que ça me gêne ?
- [ ] Les décombres qui tombent sur le garde se comprennent.
- [ ] Je vois de la fumée et des gens qui fuient. Je distingue toujours mon chemin.
- [ ] Les hommes armés au loin ne se confondent pas avec le garde.
- [ ] Dans la rue en feu, les formes au sol restent sobres.

**La Madeleine**
- [ ] La foule est au parvis et dans l'église. Si un personnage proche disparaît ou clignote, est-ce que ça me gêne ?
- [ ] Sous la fumée, je lis toujours l'invite et je vois la main.
- [ ] Un écran noir dit que la famille se réfugie dans l'église.
- [ ] La famille est là. Dolça est à terre.
- [ ] Je tiens sa main, puis « Esquive ! » apparaît et j'ai le temps de lire.
- [ ] Un écran noir raconte la chute de Vidal et le mur.

**La ville qui brûle**
- [ ] Je ramasse l'épée avec E et je touche le ribaud trois fois.
- [ ] Je vois le moine pendant deux à trois secondes.
- [ ] La poutre tombe et l'écran devient noir tout de suite.

**Le réveil**
- [ ] Je suis allongée sur le dos, puis je reprends la main.
- [ ] Je vois la femme, le miroir et les fleurs bleues.
- [ ] « Sentir la jusquiame » fait entendre le souvenir, et la phrase est entière.
- [ ] À la fin, « Recommencer » marche et je peux bouger.

**Si ça ne marche pas :** je note ce que j'ai fait, ce que je voulais voir et ce que j'ai vu.

## Mes décisions

**Les textes**
- [ ] Le jeu doit-il me tutoyer ou me vouvoyer ?
- [ ] Je réécris les textes marqués « à réécrire par Dyllan ».
- [ ] Les deux textes de la fuite s'affichent souvent ensemble. Je garde, ou je les sépare ?

**Le garde et la fuite**
- [ ] La saisie arrive toujours, ou seulement quand le garde me rattrape ?
- [ ] Huit appuis ou trois secondes de maintien : est-ce trop, ou assez ?
- [ ] Si je reste immobile, le garde me reprend après quelques secondes. Ça me va ?
- [ ] La course reste automatique, ou je reprends les commandes normales ?
- [ ] Pendant la course automatique, l'esquive ne fait rien. Je la veux ?
- [ ] La famille part de cet endroit-là, ou plus tôt dans la cour ?
- [ ] La famille attend maintenant ma réponse à Amat avant de partir. Je garde ?

**La suite du niveau**
- [ ] Je garde la tour ? Elle est plutôt derrière l'église qu'au-dessus.
- [ ] Les voisins ne saluent pas. Je veux un geste de salut plus tard ?
- [ ] La foule disparaît derrière l'écran noir quand l'église s'effondre. Je garde ?
- [ ] Les enfants, les lances et la barricade ont été ajoutés sans que je les demande. Je garde ?
- [ ] Les formes au sol ressemblent-elles à ce que je veux, ou à des gens qui dorment ?
- [ ] Les sons (cloches, cris) manquent encore. Je les veux au prochain lot ?

**Ce qui manque par rapport au GDD**
- [ ] Je veux une option pour allonger les actions à réussir au bon moment, et pour changer les touches.
- [ ] La barre de santé du prologue : je la veux pleine et fixe, ou qui baisse ?
- [ ] Au réveil, le GDD dit « aucune commande », mais le jeu me laisse bouger. Je choisis.
- [ ] Le souvenir est la phrase d'Amat, ou un souvenir de somnifère ?
- [ ] Au tout début, l'indice est la poupée de Dolça, ou la barre de la porte ?
- [ ] Aëlya change de mannequin au réveil. Je corrige ?

**Le projet**
- [ ] Je valide la liste d'allègement, à la fin de `Docs/AI/Relais-Codex-Claude.md`. Rien n'est supprimé.
- [ ] Pour Git : j'installe `gh`, je me connecte, je retire moi-même les refus de commit et de push, puis je dis « Git prêt ». Presque tout le prototype n'est pas encore dans Git.

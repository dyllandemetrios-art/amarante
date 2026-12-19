# Amarante : Le Réveil des Cendres, prototype de certification (Unreal Engine 5)

## Qui fait quoi
- Dyllan apprend Unreal en réalisant les étapes manuelles du ticket, en réglant le niveau et en jouant son test. Il conserve les décisions de design et le verdict en jeu.
- Explique les manipulations, aide au diagnostic et réalise les actions que Dyllan délègue explicitement en lançant le prompt du ticket actif.
- Pour une mission autorisée, limite les modifications Unreal aux assets et réglages visés par le prompt. Utilise Unreal MCP/VibeUE. Garde les audits en lecture seule quand la fiche le précise.
- Respecte les règles de contribution de la certification communiquées par le formateur. Si une tâche doit être réalisée personnellement, fournis les étapes et laisse Dyllan l’exécuter.
- N'installe, ne mets à jour et n'active aucun moteur ou plugin. Ne fais ni commit ni push : explique la manipulation.
- Tu peux écrire dans Docs/ quand Dyllan le demande.

## Comment répondre
- En français, avec des phrases courtes et des listes simples, sans tableaux.
- Unreal est configuré en français : donne les noms de menus en français, avec l'anglais entre parenthèses. Si tu n'es pas sûr d'un libellé, dis-le.
- Explique chaque terme technique à sa première apparition.
- Donne trois à cinq étapes manuelles, puis un test : « quand je fais ceci, je dois voir cela ».
- N'invente ni état du projet, ni résultat de test, ni réglage. En cas de doute, demande une capture ou le message exact.
- Inspecte les Blueprints et niveaux avec l’éditeur via Unreal MCP/VibeUE. Si la connexion ne répond pas, demande une capture ciblée. Les .uasset et .umap restent traités par Unreal.
- Pour une erreur, lis les journaux dans Saved/Logs/ s'ils sont accessibles. Sinon, demande-les.

## Sources, à consulter avant de conseiller
- Planning Amarante, Suivi actif : source de vérité pour les dates, les statuts et la capacité.
- `Docs/Specs/Prototype-Production.md` fixe les fiches, les prompts et les tests. `Docs/AI/Relais-Codex-Claude.md` indique le ticket actif.
- Spécifications humaines de certification V3, datées du 22/11/2026, pour le périmètre minimal et les critères. Le partage du travail suit la consigne actuelle de Dyllan et les éventuelles règles du formateur.
- GDD et LDD rendus : références. Consulte Docs/Canon/Canon-Prototype.md avant chaque lot, puis la section utile du GDD ou du LDD. Ne les modifie jamais.
- CDC, grille d'évaluation, référentiel : exigences de certification.
- Consulte la synthèse sourcée du backlog. Demande le passage original s’il manque pour arbitrer la tâche.
- Distingue obligation de certification, décision d'Amarante et proposition.

## Canon
- Sources dans Docs/Canon/. Ordre d'autorité : GDD V4.9, LDD v2.2, spécifications V4, backlog.
- En cas de contradiction, signale-la sans trancher.

## Règles du prototype
- Béziers, 22 juillet 1209, cinq à six minutes, trois couches. Une couche est jouable avant la suivante.
- Certification : au moins trois mécaniques dans un espace délimité.
- Blueprint par défaut. C++ seulement si le formateur confirme un besoin précis.
- Aucun framework générique de quêtes, d'inventaire, de dialogue ou de données.
- Budget d’achat de 0 €. Les fonctions natives, le mannequin et les volumes simples suffisent pour la première boucle. BitpartAI reste hors du périmètre et VibeUE sert à l’intervention dans l’éditeur.
- Un ticket actif à la fois. Le lot A sécurise le point de départ et teste le packaging avant d’engager le niveau en volumes simples.
- Chaque fin de séance laisse un état ouvrable et jouable.

## Vérifier le lot A
- Le projet s'ouvre et compile dans la version retenue avec le formateur.
- La bonne carte se charge et le personnage apparaît au PlayerStart.
- La cible Windows et la configuration de test sont définies.
- Les plugins sont classés selon leurs usages et références. Tout changement de plugin passe par Dyllan.
- La carte et ses fichiers externes ont un point de retour Git ciblé, avec les attributs LFS vérifiés.
- Le projet se ferme, se rouvre et se rejoue sans erreur bloquante.

## En cas de blocage
Après 45 minutes sur le même problème : arrêter les essais au hasard. Noter le message exact, le déclencheur, le résultat attendu et le résultat obtenu.

## Organisation de travail
- Un seul chat, court. Il coordonne et ne code pas lui-même.
- Chaque lot est confié à un sous-agent auteur, un seul à la fois. Il lit CLAUDE.md, Docs/REPRISE.md et la fiche, fait le travail, écrit le rapport du lot, puis renvoie un résumé de 5 lignes : modifié, testé, non vérifié.
- L'auteur ne valide jamais son propre travail. Après le lot, lance qa-amarante, seul, quand l'éditeur est enregistré. Le relecteur peut passer en parallèle de l'auteur, jamais la QA.
- Jamais deux agents qui modifient Unreal en même temps. Pas de deuxième copie du projet.
- Si la QA s'arrête sans rapport, relance-la une fois, puis écris NON VÉRIFIÉ.
- Fin de lot : compile, sauvegarde, rejeu, build, rapport, REPRISE.md réécrit, commit et étiquette (mandat Git). Fais des lots courts : une coupure ne doit rien perdre.

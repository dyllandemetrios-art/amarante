# Lot 15, retours de Dyllan (modifié, testé par l'auteur, enregistré ; ni build ni QA)

1. E (manette X) passe une réplique, mention « E : passer ». Pendant un texte, E n'ouvre rien d'autre : pour un autre marchand, appuyer deux fois. Sans appui, défilement inchangé, sauf l'hospice qui attendait déjà E ; clic, Espace, Entrée et A n'y avancent plus.
2. Chute de débris masquée (`CERT_Poursuite.bDebrisSurRibaud`, faux). Le ribaud s'arrête debout, le joueur reprend la main.
3. Les PNJ viennent à moins de 4,5 m, ou après 18 s dans leur zone (`CERT_Nef.bPNJViennent`). Testé joueur immobile.
4. Caméra rapprochée, nouvelle animation de poussée, poutre et voûte retardées : poussée lisible sur capture.
5. Avant : relevé après un fondu, déjà loin dans un couloir. Maintenant : relevé aux décombres (`bReleveAuxDecombres`), pierre, poupée, fuite à pied.
6. Retiré : « Non... Pas encore. » et les « Encore... » de l'hospice. Gardés : « Encore un effort » (QTE), « Pas encore. Je veux d'abord des nouvelles. », « l'on peut encore sortir », « quelques mots encore », « La barre tient encore », « brûlait encore », « d'autres arrivent encore ». Libellé de choix : aucun.

- Testé : parcours complet avec E et sans appui (E à l'hospice), Recommencer, Reprendre, ancien parcours au lancement, combat inchangé (9 empreintes), compilation.
- « Accessed None » : 8 lignes (`BP_AmaranteSaisie`) pendant un ancien script qui force la saisie en pleine course ; aucune autre.
- Non vérifié : manette réelle, ressenti à la main. Aucun déclenchement multiple vu au début.
- Référence canon : V2, passages effondrement, décombres, poupée et hospice, ÉCART (demandes de Dyllan : mots « Encore » retirés, E pour passer).
- Attentes vides après E : « Aëlya se dégage » passé avec E lance la course (fondu bref, sans marche) ; noir avant l’hospice ramené d’environ 3 s à 1,2 s. Testé par script avec E, parcours complet. Sans E, inchangé sauf ce noir.

# QA du lot 9 et du correctif 9b (8 décembre 2026)

## L'essentiel

- **PASS dans l'éditeur** : écrans noirs, saisie du garde, main de Dolça, esquive, noir à l'impact, sans combat, réveil, voies A et B.
- **FAIL (petit, visuel)** : pendant la pause, l'invite de la saisie passe sur le menu (bouton « Quitter »), à 100 % et 150 %.
- **NON VÉRIFIÉ** : build jouée, vraie manette, vrai clavier, durée d'un parcours humain (5 à 6 minutes).

Méthode : jeu dans l'éditeur, touches simulées, parcours pilotés par script (avec quelques téléportations : combat, essais de la saisie).
Les réglages de test ont été changés sur les acteurs de la partie en cours seulement, jamais sur la carte.
Captures et journaux de parcours : `Saved/QA-Lot9/`.

## État avant et après

- PASS : aucun fichier à enregistrer avant les tests, jeu arrêté.
- PASS : `Content/` et `Config/` identiques avant et après (dates et tailles).
- PASS : `Reglages.sav` remis à l'identique. Jeu arrêté à la fin.

## Écrans noirs

- PASS, moment : 1 au signal d'attaque, 2 à l'entrée de la Madeleine, 3 à la fin de la scène de la main, 4 à l'impact de la poutre.
- PASS, texte : les quatre phrases sont celles de la fiche, mot pour mot (lues dans le widget, `run1_B_auto.log`).
- PASS, lisibilité à 100, 125 et 150 % : 12 captures `ecran1_100.png` à `ecran4_150.png`. Rien de coupé, rien par-dessus. Fenêtre de jeu presque carrée (pas de 16:9).
- PASS, passage seul : 6,00 à 6,01 s pour chacun.
- PASS, passage avec E : les quatre écrans.
- PASS, passage avec la manette X : écran 1 seulement (même code pour les quatre).
- PASS, E tapé trop tôt (avant 0,6 s) : l'écran reste, les quatre écrans durent 6 s (`run9_poutre_sans_combat.log`).
- PASS, rien d'actif derrière : jeu en pause, joueur, garde, poutre, temps de jeu et scène de la main identiques à l'ouverture et à la fermeture. Z, Espace, clic et P pressés pendant les écrans : aucun effet.
- PASS, pas de blocage : neuf parcours ou essais, aucun écran resté ouvert.
- PASS, `bEcransActifs` décoché : aucun écran, fin atteinte (`run6_A_ecranscoupes.log`).

## Saisie du garde

- PASS, appuis : 8 appuis, réussi.
- PASS, maintien E et manette X : réussi en environ 2,6 s.
- PASS, le E qui passe l'écran 1 ne compte pas : compteur à 0 / 8.
- PASS, échec puis Reprendre : 2 appuis puis rien, « Un garde vous a rattrapee. », Reprendre, saisie recommencée à 0 / 8.
- PASS, pause avant : deux E dans le menu, rien ne démarre.
- PASS, pause pendant : temps figé à 7,03 s et compteur à 0 après 10 appuis et un maintien.
- PASS, pause pendant un maintien : figé à 3 / 8 et 6,97 s ; ensuite le maintien réussit.
- PASS, Recommencer pendant la saisie, après la saisie et après la fin : tout est remis à zéro.
- PASS, `bMaintienActif` décoché : E tenu 2 s donne 1 cran seulement ; l'invite change ; 8 appuis réussissent.
- PASS, `bQTEActif` décoché : écran 1 puis jeu libre, sans saisie.
- PASS, course automatique ensuite : « Cours ! » apparaît, le garde s'arrête, fin de fuite vers X 9015 (voies A et B).
- **FAIL, affichage en pause** : l'invite recouvre « Quitter » (`pause_pendant_saisie_100.png`, `pause_pendant_saisie_150.png`). Les boutons restent dessinés devant. Clic sur « Quitter » non testé.

## Main de Dolça et esquive

- PASS : G maintenue, « Esquive ! » à l'heure, Espace ferme la fenêtre, Aëlya se déplace d'environ 3 m, « Tu serres sa main jusqu'au bout ».
- NON VÉRIFIÉ : main lâchée, esquive ratée, gâchette et bouton A de la manette (non rejoués ici).

## Poutre, sans combat, réveil

- PASS, noir à l'impact avec écrans : l'écran 4 s'ouvre 0,02 à 0,03 s après l'impact.
- PASS, noir à l'impact écrans coupés : `noir_impact_ecrans_coupes.png`.
- PASS, sans combat : noir à l'impact (`noir_impact_sans_combat.png`), aucun écran 4, fin atteinte.
- PASS, `bEcranPoutreSansCombat` coché : l'écran 4 revient sans combat.
- PASS, réveil : sur le dos 6 s, assise 4 s, debout 2 s, puis commandes rendues (`reveil_1` à `reveil_4`).
- Réserve : le corps change à la reprise des commandes. Allongée, assise et debout utilisent le mannequin Manny ; le joueur est Quinn. Visible entre `reveil_3_debout.png` et `reveil_4_commandes_rendues.png`.

## Parcours complets

- PASS, voie A jusqu'à l'écran de fin (150 % avec captures ; sans combat ; écrans coupés).
- PASS, voie B jusqu'à l'écran de fin (écrans seuls ; puis avec le dialogue d'Amat).
- Dialogue d'Amat : ouvert avec E, choix « Laisse-la ouverte » fait par clic de script. NON VÉRIFIÉ au clavier.
- PASS, `bPoursuiteActive` décoché : ancien tracé, quatre écrans, fin atteinte (`run5_A_sanspoursuite_125.log`).
- PASS, `bCombatActif` décoché : voir plus haut.

## Journaux

- PASS : 0 « Accessed None » et 0 « Blueprint Runtime Error » dans `Saved/Logs/Amarante_AshesAwaken.log`.
- Erreurs présentes, hors lot : `BP_Lighting_Manager` (pin « Film Grain Texel Size » disparue), deux « LogAutomationTest: Condition failed » au démarrage.
- Les erreurs « LogPython » et « LogModelContextProtocol » viennent des outils de test.
- Build `Mandat-Lot9b` : ses deux journaux ont 0 erreur et 0 « Accessed None ».

## Durée

- Parcours piloté, voie B, écrans de 6 s compris : **114 s** (environ 2 minutes).
- Ce n'est pas une durée de joueur : le pilote ne lit pas, ne cherche pas et se téléporte au combat.
- **NON VÉRIFIÉ** : la cible de 5 à 6 minutes. À chronométrer par Dyllan.

## À regarder en jouant

- Après la saisie, en avançant tout droit, le garde de ronde te reprend environ 1,5 s après le retour des commandes (voie A, reproduit plusieurs fois). Voulu ?
- À la manette, l'invite dit « maintenez E » jusqu'au premier appui sur X, puis passe à la version manette.
- Hors lot : « [E] Parler à Amat » reste affiché entre les deux boutons du dialogue (`dialogue_amat.png`).

## Non vérifié

- Build jouée, vraie manette, vrai clavier.
- Écran 16:9 et autres formes de fenêtre.
- Ressenti : durée des écrans, 8 appuis, 3 s de maintien, poussée du garde en mouvement.

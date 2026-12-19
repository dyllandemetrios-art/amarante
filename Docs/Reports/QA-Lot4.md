# QA du lot 4 : combat au pilier (7 décembre 2026)

## Verdict

**Un FAIL : le texte de l'hospice.** Le combat et les parcours passent.

- PASS : trois touches, poutre, variante sans combat, moine, voies A et B.
- **FAIL : texte de l'hospice** coupé et très peu lisible.
- La capture du garde marche. Le raté de l'auteur vient très probablement de l'aide de test.

## Conditions

- Jeu lancé dans l'éditeur (PIE, « jouer dans l'éditeur »). La build n'a pas été lancée.
- Avant le test : aucun fichier non enregistré, jeu arrêté.
- Touches simulées : E, clic gauche, Maj gauche. La marche est pilotée par script.
- Captures et mesures : `Saved/QA-Lot4/` (non suivies par Git).

## 1. Épée et trois touches : PASS

- **PASS, ramassage.** Touche E : l'épée disparaît. Message « Épée ramassée. Clic gauche : frapper le ribaud. »
- **PASS, Aëlya se tourne.** Départ avec un écart de 45 ou 60 degrés. À la touche, écart de 0 à 1 degré. Vu sur 4 parcours avec combat.
- **PASS, le ribaud réagit.** Il se plie (tête de 158 à 96 cm au plus bas), puis se redresse. Capture `01`.
- **PASS, il recule vers le pilier.** Distance au pilier : 396, 311, 226, puis 141 cm.
- **PASS, coups refusés** (A1) : à 300 cm, dos tourné, et à 75 degrés. Aucune touche comptée.
- **PASS, angle de 60 degrés** : touche comptée.
- **PASS, pas de doublon** : second clic 0,4 s après, une seule touche.

À regarder :

- **Frappe depuis le côté du pilier.** Le ribaud glisse vers Aëlya. L'élan de l'attaque la fait passer à côté de lui. Elle finit dos à lui (capture `01`, 0,70 s et 1,50 s).
- **Frappe depuis le côté opposé, caméra dans l'axe.** Aëlya cache presque tout le ribaud (capture `02`).
- La réaction finit par un redressement brusque (tête de 96 à 160 cm en une image).

## 2. Troisième touche : PASS

- **PASS, la poutre tombe sur Aëlya.** Écart horizontal : 0 cm. Elle arrive en 0,84 s.
- **PASS, visible dans le cadre.** Son centre entre à l'image à 0,58 s. Capture `03`.
- **PASS, noir puis réveil.** Image noire à 2,2 s. Réveil à l'hospice vers 3,6 s.
- À regarder : Aëlya **reste debout**. La poutre s'arrête à hauteur de tête et la traverse. On ne voit ni choc ni chute du corps.

## 3. `bCombatActif` décoché : PASS

- Réglage changé dans le monde de jeu seulement, puis `AppliquerMode`.
- Au pilier : épée, ribaud, moine du combat et barrière cachés.
- Scène Jacobus à 50,1 s, chute à 52,4 s, réveil à 55,9 s.
- Écran de fin à 75,4 s : « Fin du prologue. Aelya ne se souvient plus. » Capture `07`.

## 4. Moine pendant le combat : PASS

- Il apparaît à la première touche et reste **2,5 s** (temps de jeu).
- Frappe côté pilier : dans le cadre et non masqué pendant les 2,5 s (95 images sur 95, parcours B1).
- Frappe côté opposé : visible au bord gauche en image 16:9 (capture `04`, une image à 1,2 s).
- À savoir : dans la fenêtre étroite de l'éditeur, il est hors cadre de ce côté.
- À savoir : il dépend de la caméra. Si le joueur regarde ailleurs, il le rate.

## 5. Voies A et B : PASS

Durées du pilote, avec téléportations. Elles ne mesurent pas la cible de 5 à 6 minutes.

- **PASS, voie A avec combat** : écran de fin à 85,7 s.
- **PASS, voie B, essai 1** : écran de fin à 79,9 s. Porte ouverte appliquée par script.
- **PASS, voie B, essai 2** : écran de fin à 98,5 s. Vrai dialogue d'Amat, « Laisse-la ouverte ».
- **PASS, `bPoursuiteActive` décoché** (voie A, avec combat) : écran de fin à 68,3 s.

### La capture du garde

- **PASS, il capture à chaque essai normal.**
  - Voie B : capture à 3,0 s aux deux essais, puis « Reprendre » (`pause=False`).
  - Essai 2 : une seconde capture réelle à 20,5 s pendant la fuite, puis réussite.
  - Les 3 parcours en voie A : capture à 3,0 s.
  - 10 essais à des moments différents de sa ronde : **10 captures sur 10**, en 1,3 à 4,5 s.
- **Cause du raté : l'aide de test, pas le jeu.**
  - `aides.py` place le joueur devant le garde seulement si `0.3 < T < 0.36`.
  - Si une image dure trop longtemps, ce créneau est sauté. Le joueur reste au départ.
  - Reproduit avec une image ralentie exprès (0,25 s) : « PAS DE CAPTURE » à 20 s, joueur resté en 200,15000.
- Limite : le journal du premier essai de l'auteur n'a pas été retrouvé. La cause est donc très probable, pas prouvée.
- Correctif proposé pour l'aide : placer le joueur une fois dès que `T > 0.3`.

## 6. Texte de l'hospice : FAIL

Texte : « F : tu essaies d'observer. » puis « (à réécrire par Dyllan) ».

- **La seconde ligne est entièrement hors de l'écran.** Position verticale : 1,04 à 1,07 (1,00 = bas de l'écran).
- **La première ligne touche le bord du bas** (0,95 à 1,00). En 16:9, le bas des lettres est au ras ou coupé.
- **Peu lisible** : jaune très pâle sur sol blanc. La couleur réglée est brun foncé, mais l'image est surexposée.
- Preuve : capture `05` (1920 x 1080) et capture `06`.
- Acteur : `CERT_Texte_Hospice_a_reecrire_par_Dyllan`.

## Journaux : PASS

- `Saved/Logs/Amarante_AshesAwaken.log` : aucun « Accessed None » ni « Blueprint Runtime Error ».
- Erreurs présentes, sans rapport avec Amarante :
  - 2 `LogAutomationTest: Error: Condition failed` au démarrage de l'éditeur ;
  - des `LogModelContextProtocol: Error` (connexion de l'outil) ;
  - 1 `LogPython: Error` causée par une requête de la QA.
- Journaux de la build `Mandat-Lot4` (lancements de l'auteur) : aucune ligne d'erreur.

## NON VÉRIFIÉ

- La build `Mandat-Lot4` : non lancée par la QA.
- La poutre et les réactions vues dans la build.
- Manette, vraie souris, combat joué à la main.
- Marche réelle jusqu'à l'épée et autour du ribaud : le pilote place le personnage.
- Le ressenti : à juger par Dyllan.

## État laissé

- Jeu arrêté. Aucun fichier non enregistré.
- Aucun fichier de `Content` ni de `Config` modifié pendant la QA.
- `bCombatActif` et `bPoursuiteActive` restent cochés.

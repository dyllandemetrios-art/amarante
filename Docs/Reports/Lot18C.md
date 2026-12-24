# Lot 18C : vrais Blueprints de combat (combat V2)
- **Fait** : dossier `Content/Amarante/CombatV2/` (9 assets). Composant `BPC_AmaranteCombattant` (sur Aëlya et le croisé), `BP_AmaranteAdversaire`, `BP_AmaranteArme`, scène `BP_AmaranteCombatV2` (acteur `CERT_CombatV2`, tous les réglages dans « REGLAGES DU COMBAT »), écran `WBP_AmaranteCombat`. Retour arrière : décocher `bCombatV2` sur CERT_CombatV2 (ancien combat rejoué, intact).
- **Déroulé** : le croisé arrive à « Un croisé la menaçait. », l'épée plantée près du chariot est éclairée. Deux parades réussies le font chanceler, trois touches le mettent au sol, désarmé. Aëlya lève l'épée, hésite et la baisse. Le débris tombe sur elle, visible, puis noir et réveil à l'hospice.
- **Commandes affichées** : Attaquer clic gauche / RT, Parer clic droit / LT, Esquiver selon la touche de la pause (ex. « Maj / A »). Invite « Parez ! » au moment où la parade réussit (FenetreParade 0,7 s, MargeInvite 0,3 s ; × FacteurQTE avec « QTE allongés »).
- **Retours** : réaction au coup, pause d'image 0,06 s, secousse légère, sons existants, caméra qui suit le croisé. Échec : noir court, reprise juste avant le combat, santé pleine.
- **Testé par script** (Saved/Lot18C/pilotes/t_*.txt) : victoire (v6, w1), parade dès l'invite (w2), parade trop tôt ratée (w4, w8), QTE allongés : la même parade précoce réussit (w3), esquive : 2 coups évités (w7), rien : 2 échecs puis reprise sans blocage (w5), martèlement : ne gagne pas, 2 échecs (w6), un dégât par coup (25, compteurs), Recommencer → écran de départ, croisé caché (t_recom.txt), touche d'esquive changée affichée (rc2), bCombatV2 décoché → ancien combat jusqu'à l'hospice (suite_anc.txt), parcours complet jusqu'à l'écran de fin (fin15_E.txt, c_2.txt), 0 « Accessed None ».
- **Captures** : `Saved/Lot18C/final/` (planche_parcours.jpg, planche_combat.jpg).
- **Exposition de Codex** : ensevelissement, retrouvailles, moine et hospice lisibles (hospice un peu clair, visages presque blancs). Décombres de la nef trop sombres : `CERT_Nef18_Veilleuse_Ouest` passée de 14 à 60, Aëlya redevient lisible. Rue en feu : un plan passe très orangé et clair près des flammes ; non corrigé, à juger en jeu.
- **Écart à arbitrer, non tranché** : le GDD prototype parle d'« une attaque, un ennemi, trois touches » ; le tableau des commandes du GDD prévoit Parer clic droit / LT. Le combat V2 exige deux parades avant les trois touches.
- **Provisoire** : gestes de lance (FreeAnimationLibrary) pour l'épée, mannequins, croix rouge en cubes, débris en cubes, sons d'interface non écoutés. Barre de santé cachée par défaut (`bAfficherSante`).
- **Non vérifié** : manette réelle, ressenti à la main, build, QA. La barre du chariot (`CERT_18B_Chariot_Timon`, `CERT_Porte_Chariot_Timon`) est masquée par réglage pendant le combat V2.
- **Attention** : le test Recommencer a enregistré la touche d'esquive (Maj) dans `Saved/SaveGames/Reglages.sav` ; remise sur Espace (valeur par défaut), le fichier garde donc une ligne de plus qu'avant.
- **Fichiers changés (17)** : CombatV2 : BPC_AmaranteCombattant, BP_AmaranteAdversaire, BP_AmaranteArme, BP_AmaranteCombatV2, FS_AmaranteCoup, WBP_AmaranteCombat ; BP_AmaranteCharacter (composant Combattant), BP_AmarantePrologue (deux branches « COMBAT V2 ») ; acteur CERT_Nef18_Veilleuse_Ouest (7/R5/222ZZ6…) ; 8 acteurs nouveaux CERT_CombatV2, CERT_18C_Croise, CERT_18C_Epee_Aelya, CERT_18C_Epee_Croise, CERT_18C_Debris_1 à 3, CERT_18C_Camera_Debris (1/FB/7YFU…, 2/DP/3BJ5…, 8/WT/PEQT…, 9/T8/OK58…, A/H1/4T6I…, C/AG/4CA9…, C/W8/K7IL…, E/RM/Z26T…). E_AmaranteEtatCombat, IA_AmaranteParer, IMC_AmaranteCombat : créés dans ce lot, inchangés depuis la reprise.

## Qui appelle quoi
```
CERT_Prologue (fin de la porte) --bCombatV2 ?--> CERT_CombatV2.ArriveeCroise   (sinon ancien combat)
CERT_Prologue (épée ramassée, E) ------------> CERT_CombatV2.EpeeRamassee -> DemarrerCombat
CERT_CombatV2.Tick (Phase 2)
  ├─ SurveillerCoups -> Croise(BP_AmaranteAdversaire).Decider -> Preparer -> Frapper
  │                      └─ Combattant.LancerCoup -> SuivreCoup -> BalayerLame -> ToucherCorps
  │                                                   └─ cible.Combattant.RecevoirCoup
  │                                                        ├─ Invulnerable -> SurEsquive
  │                                                        ├─ Pare dans la fenêtre -> SurParade + attaquant.EtrePare
  │                                                        ├─ garde haute -> SurBlocage
  │                                                        └─ sinon PerdreSante -> SurTouche / SurTombe
  ├─ clic gauche / RT -> DemanderCoup -> Aelya.Combattant.LancerCoup
  ├─ clic droit / LT -> DemanderParade -> Aelya.Combattant.Parer(FenetreParade × FacteurQTE)
  ├─ SurveillerEsquive -> Aelya.Combattant.RendreInvulnerable
  └─ MettreAJourEcran / SuivreCamera
SurParade ×2 -> Croise.Combattant.Chanceler ; SurTombe(croisé) -> FinCombat -> LacherDebris -> Ranger -> CERT_Chute.DeclencherChute
SurTombe(Aëlya) -> Echec -> ReplacerCombattants (reprise juste avant le combat)
```

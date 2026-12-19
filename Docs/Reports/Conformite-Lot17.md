# Conformité au Canon, lot 17A étape 2a (19/12/2026)
- Lecture seule : rien joué, Unreal fermé. Preuves : rapports et QA des lots 7 à 16, GDD V4.9, LDD v2.2. « l. » = ligne. Chemins relatifs à `Docs/Reports/`.
- « Mode V4 » = `bPrologueBeziers` coché (défaut). « Ancien parcours » = case décochée, encore jouable (Lot15 l.10 ; QA-Lot15 l.8).
- Canon, textes V4 et ordre des scènes : non touchés. Combat et pause : interdits, signalés par « BLOQUÉ ».
## 1. Anciens écarts (`Relecture-conformite-0812.md`)
- G1 souvenir : réglé en ancien parcours (Lot8-hospice-feu-report l.14-20 ; QA-Lot8 l.27-35). Mode V4 : encore ouvert, voir I1.
- G2 reflet : réglé (Lot8 l.24-27 ; QA-Lot8b l.32-35). Mode V4 : à revoir (A_TESTER_LOT17B l.19).
- G3 fiche de mercredi : caduc depuis le prologue V4 (remplacée par `A_TESTER_LOT14` à `17B`).
- G4 touches : réglé (Lot7-touches-report l.20-27, saut coupé l.34 ; QA-Lot7 l.24-38). Vraie manette : non vérifiée.
- G5 esquive libre : réglé (Lot7 l.22-23 ; QA-Lot7 l.28-29 : B n'esquive plus).
- G6 accessibilité : encore ouvert. Remappage non fait (H-001-report l.26 ; Lot7 l.84). QTE allongés absents (Lot9-cinematiques-qte l.86, 124). Zones mortes, vibrations : aucune trace. Fond des dialogues 0,65 (Lot14 l.6) : partiel. Voir I3.
- G7 Git : en partie réglé. Commit « État du lot 16 » (`.git/logs/HEAD` l.3), `.gitattributes` présent. Aucune étiquette (REPRISE l.21-23). Attributs LFS : non revérifiés.
- M1 pilier, poutre, ribaud : réglé en ancien parcours (Lot8 l.29-36 ; QA-Lot8 l.49-50), réserve : la poutre posée ne se lit pas (QA-Lot8b l.37-59). Mode V4 : caduc (débris, Lot15 l.4).
- M2 variante sans combat : réglé en ancien parcours (Lot8 l.36-37 ; QA-Lot8 l.59-61). Mode V4 : inactive, voir I5.
- M3 « siècles » : réglé (Lot8 l.28 ; QA-Lot8b l.16). Mode V4 : fin remplacée, voir M-fin.
- M4 panneau F à l'hospice : réglé (Lot8 l.21-23 ; QA-Lot8 l.40-42). Le fond reste C2.
- M5 esquive : Madeleine réglée en ancien parcours (Lot7 l.44-54 ; QA-Lot7 l.51-63). Mode V4 : esquive comptée en rue (QA-Lot13 l.22). Ancien parcours : inactive pendant la poursuite (QA-Lot7 l.11). Animation : non revue.
- M6 réactions d'Amat : en partie réglé en ancien parcours (Lot11a-rue-cour l.14, 21 ; Lot11b-decors l.9-14). Mode V4 : caduc (Aëlya ouvre, QA-Lot14 l.4).
- M7 poursuite décochée : encore ouvert. FAIL (QA-Lot14 l.11), corrigé par l'auteur seul (Lot14 l.9), jamais requalifié (QA-Lot15 l.11 ; QA-Lot16 l.7).
- M8 tests : encore ouvert. Build jamais jouée à la main (REPRISE l.27). Aucune QA des lots 1 et 2. Cases décochées avant lancement : non testées. « Commandes classiques » : caduc.
- M9 ambiance et caméra : fumée réglée (Lot11b l.9-14 ; QA-Lot14 l.4). Sons encore absents (Lot11b l.155, 163 ; comptine fabriquée, Lot14 l.11). Caméra à l'épaule : encore ouvert (C5).
- Petits : textes au sol à l'envers pendant la course (QA-Lot14 l.6) encore ouvert. « gâchette » (Lot7 l.37) et « rattrapée » (QA-Lot16 l.5) réglés.
- Petits : en-tête du relais « A-001 » et « QA à passer » (Relais-Codex-Claude l.4, 349-393) encore ouverts. `G-002-report` périmé (l.6, « 2 m ») encore ouvert.
- Petits : mandat recopié, réglé (`Docs/AI/Mandat-global-0712.md`). Matériau moteur de F-002 : encore ouvert, absent de REPRISE.
- Petits : packs retirés (REPRISE l.32-33), un fichier Bitpart reste. `TMP_pose1` : non vérifié. Indice bleu ou jaune : encore ouvert (REPRISE l.66). Aëlya couchée différente : encore ouvert (Lot8 l.101).
- Pause Échap / Menu : réglé (QA-Lot7 l.33-34), manette non vérifiée. Voisins qui se saluent : partiel (Lot11a l.104-105).
- C1 : tranchée par Dyllan (tableau, Lot7 l.88), reste au canon. C2 : ouverte, aggravée : en V4, seul E avance l'hospice (Lot15 l.3 ; QA-Lot15 l.11).
- C3 : caduque en V4 (aucune esquive relevée à la Madeleine, QA-Lot13 l.20-21). C4 : ouverte (« E : passer », QA-Lot13 l.17 ; textes au sol).
- C5 : ouverte (caméra reculée, Lot14 l.3). C6 : ouverte, aggravée : grand-rue abandonnée (Lot13 l.5). C7 : ouverte, formateur, absente de REPRISE.
- C8 : ouverte. C9 : ouverte, le jeu suit le mandat (aucun objectif, QA-Lot13 l.34).
## 2. Nouveaux écarts, par importance
### Important
- I1 noyau en V4, NON VÉRIFIÉ : indice repéré puis examiné (GDD Technologie et prototype) et souvenir. L'invite « Sentir la jusquiame » était encore vue (QA-Lot13 l.37). Ni combat ni pause. Blueprint seul : OUI (après vérification).
- I2 choix et conséquence absents du mode V4 : « Ouvrir » seul (QA-Lot14 l.4), « barrer » absent de la V4 (Lot16 l.12), une seule voie (Lot13 l.5). Source : GDD Tutoriel couche 1 ; LDD carte micro repère 2. Décision de Dyllan du 12/12 (Prologue-Beziers-V1 l.205-215). Ni combat ni pause. Blueprint seul : OUI, mais décision requise.
- I3 accessibilité (G6) : GDD Accessibilité l.1221-1223 ; LDD critères UX. Les options vivent dans la pause (GDD Options l.1211) : BLOQUÉ dans le menu. Piste hors pause : l'écran avant prologue (Lot14 l.5), à valider.
- I4 combat différent du GDD : parades ratées puis réussies, trois coups, « chevalier » qui ne riposte pas (QA-Lot13 l.24), contre « une attaque, un ribaud, trois touches » (GDD Garde-fous). BLOQUÉ : Dyllan refait le combat.
- I5 version de secours sans combat inactive : `bCombatActif` est remis à vrai (Lot13 l.8 ; QA-Lot14 l.11). GDD Tutoriel (« version de secours »). BLOQUÉ : touche la scène du combat.
- I6 barre de santé du prologue (GDD « Ce que le prologue laisse » ; LDD Interface) : absente, en attente (REPRISE l.71). BLOQUÉ : liée aux dégâts, donc au combat.
### Moyen
- Sons absents (GDD Garde-fous, ton de la Madeleine). Blueprint seul, avec des sons déjà dans le projet (budget 0 €).
- Retour au titre absent (LDD Transitions) : « Recommencer » seul (QA-Lot13 l.27). Blueprint seul.
- À l'hospice, seul E avance (Lot15 l.3 ; Revue-Lot15 l.3) : cohérence des commandes (LDD UX). Décision en attente (REPRISE l.46).
- M-fin : la V4 ne dit plus « siècles » ; l'écran dit « Aëlya ne se souvient plus » (QA-Lot13 l.27). GDD Tutoriel, dernière ligne. Voir C11.
- Poutre noire qui flotte dans la nef (Lot14 l.13) ; poussée de Vidal peu nette (QA-Lot15 l.5).
- Nom ambigu : ribaud (GDD), croisé (V4), chevalier (Lot13 l.4), `bDebrisSurRibaud` (Lot15 l.4).
- Pastilles et halo sur les marchands et la famille (QA-Lot13 l.17, 20) contre « sans marqueur flottant » (LDD Expérience recherchée). Signalé, non tranché.
- REPRISE périmé : « Git n'est pas prêt » (l.23) alors qu'un commit existe ; ni lot 17 ni branche `agrandissement-carte` (`.git/logs/HEAD` l.4). Risque de reprise erronée.
- Risque de régression : lot 17B sans rapport ; `Config/DefaultEngine.ini` modifié sans explication ; `Build/` et `Content/__ExternalObjects__/` hors Git (gitStatus). Build `Mandat-Lot17B` : dossier non lisible ici.
### Petit
- « Sensibilite » sans accent dans la pause (QA-Lot16 l.6) : BLOQUÉ, attend Dyllan (REPRISE l.42).
- « Trencavel » jamais affiché ; pensée d'Aëlya sans marque (QA-Lot16 l.3). Faute dans la V4 « sur son - le signe de la croix » (A_TESTER_LOT16 l.26), V4 non modifiée.
- « Aelya » sans tréma, ancien écran de fin (QA-Lot8b l.98). « Cinématique prévue » et « à réécrire » : réglés en V4 (QA-Lot14 l.9), présents en ancien parcours.
- Saut visible possible de 165 cm à « Venez, Vidal » (QA-Lot15 l.6).
## 3. Contradictions nouvelles, sans trancher
- C10 durée : 5 à 6 min (GDD Tutoriel ; CLAUDE.md) contre 8 à 15 min (A_TESTER_LOT17B l.20 ; V1 l.213). Mesures : 4 min 05 (Lot14 l.7), 9 min 40 (Lot16 l.11).
- C11 V4 contre GDD moments 6 à 8 : Vidal repousse Aëlya seule (V4 l.171), moine à cheval, débris à la tête (V4 l.215), supérieure au lieu du reflet. GDD : Vidal pousse Amat, moine debout mains vides, poutre embrasée. Décision de Dyllan (V1 l.205).
- C12 parade : au tableau du GDD mais hors des six mécaniques ; présente dans le combat V4 (QA-Lot13 l.24).
## 4. Non vérifié
- Jeu à la main, manette, build, son, plein écran (REPRISE l.27). Lot 17B (aucun rapport). Lignes de contrôle des fichiers `.uasset` : jamais lues.
## 5. Corrigé par le lot 17A (voir Lot17A.md et QA-Lot17A.md)
- Corrigé : QTE allongés, texte plus grand, fond opaque (écran de départ), retour à l'écran de départ, texte au sol de la fuite. G6 reste partiel.
- Après la QA : « Accessed None » après Recommencer corrigé et bouton tronqué corrigé, vérifiés par l'auteur seulement, pas rejoués par la QA.
- Reste ouvert, à décider : remappage, zones mortes, vibrations (pause protégée) ; combat, barre de santé, version de secours (combat) ; sons ; contradictions C1 à C12.
- Git : tag lot16 publié, tag lot17-conformite posé avec le lot 17A.

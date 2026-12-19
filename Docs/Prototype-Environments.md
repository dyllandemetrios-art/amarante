# Environnements du prototype

Date : 8 octobre 2026  
Statut : greybox de développement

## Intention

Ces cartes fournissent des espaces propres et mesurables pour développer les premières mécaniques. Les volumes `GB_` représentent seulement l’échelle et la circulation. Ils pourront être remplacés par des assets sans déplacer les repères de gameplay `ANCHOR_`.

## Tutoriel

Carte : `/Game/Amarante/Maps/Prototype/L_Prototype_Tutorial`

Parcours linéaire d’environ 140 mètres, organisé en quatre séquences :

1. `01_Pouvoirs` : prise en main d’Aëlya avec ses capacités complètes.
2. `02_Poursuite` : déplacement sous pression et première lecture du danger.
3. `03_Creature` : rencontre avec une créature folklorique dans une arène ouverte.
4. `04_Desastre` : vision de l’antagoniste, destruction et événement d’amnésie.

Repères disponibles : `ANCHOR_TUT_FullPowers`, `ANCHOR_TUT_Pursuit`, `ANCHOR_TUT_FolkloreCreature`, `ANCHOR_TUT_AntagonistVista` et `ANCHOR_TUT_AmnesiaEvent`.

## Hospice

Carte : `/Game/Amarante/Maps/Prototype/L_Prototype_Hospice`

Enceinte d’environ 100 × 80 mètres comprenant une entrée sud, une cour centrale, un dortoir, une infirmerie, une apothicairerie, une pièce de service et une salle commune. Les ouvertures permettent de tester l’exploration, le dialogue, les activités de PNJ et de courtes séquences de tension.

Repères disponibles : `ANCHOR_HOS_Entrance`, `ANCHOR_HOS_Courtyard`, `ANCHOR_HOS_Dormitory`, `ANCHOR_HOS_Infirmary`, `ANCHOR_HOS_Apothecary`, `ANCHOR_HOS_Service`, `ANCHOR_HOS_CommonRoom` et `ANCHOR_HOS_NPC_Test`.

## Règles de modification

- Conserver les noms des `ANCHOR_` lorsqu’un bloc visuel est remplacé.
- Garder le gameplay testable à l’intérieur du volume `NAV_`.
- Remplacer progressivement les `GB_` ; ne pas détailler une zone avant que sa fonction soit jouable.
- Mettre les éléments décoratifs dans des dossiers distincts des volumes de collision et des repères de gameplay.

## Validation réalisée

- Tutoriel : 12 volumes greybox, 5 repères, 1 PlayerStart et 1 NavMesh Bounds Volume.
- Hospice : 14 volumes greybox, 8 repères, 1 PlayerStart et 1 NavMesh Bounds Volume.
- Aucun obstacle du template Third Person ne subsiste.
- Tous les volumes greybox utilisent le profil de collision `BlockAll`.
- Navigation reconstruite et cartes enregistrées.
- L’hospice démarre en simulation et la session peut être arrêtée normalement.

## Limite QA

La structure technique est prête pour commencer le développement. Le confort des distances, la lisibilité des circulations et le rythme des rencontres devront être jugés en jeu par Dyllan après l’ajout des premières mécaniques.

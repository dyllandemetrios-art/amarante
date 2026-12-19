# Amarante : Le Réveil des Cendres

**Prototype jouable d'un RPG narratif sombre, réalisé sous Unreal Engine 5, dans le cadre de ma certification de game designer.**

## Le jeu

Amarante : Le Réveil des Cendres est un RPG solo historique et sombre. Le joueur incarne Aëlya, une femme qui ne vieillit pas et qui a déjà perdu trop de vies derrière elle. Le jeu s'inspire de la croisade albigeoise et de son folklore occitan.

Le prototype met en scène le prologue : **Béziers, le 22 juillet 1209**, le jour du siège. Aëlya cherche des nouvelles dans la ville, rejoint sa famille, la perd à la Madeleine, puis se réveille à l'hospice de Valcaire sans souvenirs. C'est une tranche verticale : un extrait court mais complet, avec une progression narrative et mécanique.

## Mon rôle

Je suis game designer et auteur de science-fiction et de fantasy. Sur ce projet, je suis responsable de :

- **Game design** : le GDD, les mécaniques, les choix du joueur et leurs conséquences.
- **Narrative design** : le prologue, les dialogues, les personnages.
- **Level design** : la carte de Béziers, le parcours, le rythme.
- **Direction du développement** : je règle le niveau, je joue chaque test et je valide chaque résultat.

J'apprends Unreal Engine en réalisant moi-même une partie des tâches. Le combat, par exemple, est entièrement de mon côté.

## Développement avec l'IA

- **Claude Code** réalise l'implémentation technique dans l'éditeur, via Unreal MCP, à partir de lots écrits à l'avance : prompt, test de fin, rapport.
- **Claude (conversation)** m'aide à préparer les prompts, à analyser les résultats et à garder les documents de design cohérents.
- **Codex** a servi ponctuellement sur des tâches d'intégration. Un seul agent modifie Unreal à la fois.
- **Moi** : je garde les décisions de gameplay, de narration et de production. Je juge le ressenti, le rythme et la lisibilité en jouant chaque build.

Le travail avance lot par lot : intention, spécification, implémentation, vérifications, puis test en jeu. Rien n'est supprimé : ce qui est retiré est masqué par un réglage.

## Gameplay visé

Le prototype vise 8 à 15 minutes de jeu, en Blueprint, sur PC (clavier-souris et manette). Il rassemble au moins trois mécaniques :

- **Observation** : repérer ce qui compte, par la vue et par le son.
- **Dialogue** : parler à des habitants, répondre aux enfants, choisir.
- **Fuite et esquive** : traverser une ville qui brûle, éviter les obstacles.
- **Événements à commande** : se dégager d'une prise, dégager des pierres.
- **Combat de base** : ramasser une épée au sol et se défendre (en cours de refonte).

## Approche technique

- **Moteur** : Unreal Engine 5.8, Blueprint uniquement. Le C++ n'est utilisé que si le formateur le confirme.
- **Niveau** : une carte en volumes simples (greybox), construite en couches, chacune jouable avant la suivante.
- **Budget** : 0 €. Fonctions natives du moteur et assets libres uniquement.
- **Versions** : Git avec Git LFS pour les fichiers de la carte et des assets.

## Documentation du projet

- [Backlog de production](Docs/Specs/Prototype-Production.md)
- [Prologue écrit (version courante)](Docs/Specs/Prologue-Beziers-V4.md)
- [GDD, LDD et spécifications de certification](Docs/Canon/)
- [Architecture des Blueprints](Docs/ARCHITECTURE.md)
- [Reprise de session](Docs/REPRISE.md)
- [Rapports de lots](Docs/Reports/)
- [Playtests](Docs/Playtest/)

## Ressources pour construire le jeu

Ma playlist de 19 tutoriels vidéo, classés par sujet. Le détail ticket par ticket est dans le [backlog de production](Docs/Specs/Prototype-Production.md).

**Prise en main et architecture**

- [Your First Hour in Unreal Engine 5.7](https://www.youtube.com/watch?v=b37Z9l-_g7c) (Unreal Engine)
- UE5 : Le rôle des classes principales (GameMode, Controller, Character…) (Leeranger)

**Greybox et build**

- Creating a UE5 Environment from Scratch, Part 1 : The Blockout (UNF Games)
- Packaging Your Project in Unreal Engine (Unreal Engine)

**Commandes et déplacement**

- [Introduction to Enhanced Input Action Mapping](https://www.youtube.com/watch?v=TiDo_J4VOFA) (Unreal Engine)
- Série RPG Unreal Engine 5, n° 2 : Locomotion, Blendspace, accroupissement et inclinaison (Gorka Games)

**Interaction et interface**

- Unreal Engine 5 : Créer un système d'interaction simple, 100 % Blueprint (Leeranger)
- Unreal Engine 5 RPG Tutorial Series, n° 40 : How To Make An UI Interaction Prompt (MakeCodeSimple)
- Unreal Engine 5 RPG Tutorial Series, n° 41 : How To Make A Dialogue System, 1/2 (MakeCodeSimple)

**IA du garde**

- Smart Enemy AI, Part 2 : Patrolling & States (Ali Elzoheiry)
- Smart Enemy AI, Part 3 : Perception (Ali Elzoheiry)

**Combat et esquive**

- Série RPG Unreal Engine 5, n° 9 : Système de combat (Gorka Games)
- Unreal Engine 5 RPG Tutorial Series, n° 12 : Target Lock and Dodge Roll (Gorka Games)

**Santé, menus et sauvegarde**

- Créer un jeu de A à Z dans Unreal Engine 5.6, Partie 1 : Santé, Game Over et HUD (Leeranger)
- Créer un menu principal statique dans Unreal Engine 5.6 : tuto complet FR (Leeranger)
- Créer un jeu de A à Z dans Unreal Engine 5.6, Partie 13 : Menu principal et sauvegarde (Leeranger)
- Créer un jeu de A à Z dans Unreal Engine 5.6, Partie 14 : Audio et menu options (Leeranger)
- Créer un jeu de A à Z dans Unreal Engine 5.6, Partie 16 : Menu options complet et sauvegarde (Leeranger)

**Captures et vidéo**

- How to Record Game Capture with OBS Studio, Step-by-Step Tutorial for Beginners, 2025 Guide (HowTo Zone)

**Documentation officielle**

- [Project Setup and Level Blockout](https://dev.epicgames.com/documentation/unreal-engine/designer-01-project-setup-and-level-blockout-in-unreal-engine?lang=en-US)
- [AI Perception](https://dev.epicgames.com/documentation/en-us/unreal-engine/ai-perception-in-unreal-engine) et [StateTree](https://dev.epicgames.com/community/learning/tutorials/lwnR/unreal-engine-your-first-60-minutes-with-statetree)
- [Sequencer Basics](https://dev.epicgames.com/documentation/en-us/unreal-engine/how-to-make-movies-in-unreal-engine)
- [Packaging Your Project](https://dev.epicgames.com/documentation/unreal-engine/packaging-your-project?lang=en-US)
- [Git LFS (guide GitHub)](https://docs.github.com/en/repositories/working-with-files/managing-large-files/configuring-git-large-file-storage)

## Statut

🚧 **En développement.** Le prologue est jouable de bout en bout. En cours : le combat (refait à la main), l'agrandissement de la carte, les assets graphiques et les cinématiques.

## Remerciements et assets

Le prototype utilise uniquement des ressources libres ou natives. Les auteurs et licences sont à confirmer avant toute diffusion publique.

| Ressource | Source et licence |
|---|---|
| Épée médiévale (`free_medieval_sword`) | À compléter |
| Free Animation Library | À compléter |
| Essential Footsteps SK | À compléter |
| Ultimate UI Menus SFX | À compléter |

## Auteur et diffusion

Dyllan, game designer et auteur. Ce dépôt documente le prototype de certification. Il n'est pas une démo publique.

# Lot 17C : pause (accents, manette, touches, accroupi)
Écart : « Sensibilite » sans accent ; pas de réglage de zone morte ni de vibrations ; touches fixes ; accroupi seulement maintenu.
Correctif : texte « Sensibilité » ; la pause (WBP_AmarantePause, BP_AmaranteReglages) gagne 4 boutons (zone morte, vibrations, accroupi maintenir/basculer, Réinitialiser les touches) et 3 sélecteurs de touche (Interagir, Esquiver, S'accroupir). Logique dans BP_AmaranteCharacter (variables « Options 17C »).
Réglages créés (Reglages.sav) : SauvZoneMorte (0,20 par défaut, cycle 5 à 50 %), SauvVibrations (activées), SauvAccroupiBascule (maintenir), SauvToucheInteragir (E), SauvToucheEsquive (Espace), SauvToucheAccroupi (Ctrl gauche). Sans toucher aux réglages, le jeu se comporte comme avant.
Méthode des touches : la liste IMC_Default est modifiée à l'exécution (MapKey/UnmapKey) et remise par défaut à la fin du jeu. Clavier seulement, mouvement exclu. Une touche déjà prise est refusée (« Cette touche est déjà utilisée »).
L'invite clavier [E] suit la touche Interagir choisie. Les autres textes (ex. « E : passer », « Espace », « Ctrl ») restent écrits en dur : ils ne suivent pas.
Combat : aucun fichier modifié (sha1 identique, 0 fichier Combat/Epee dans git status).
Pour vérifier : jouer, Échap, cliquer Zone morte (20→25 %), Vibrations, Accroupi ; cliquer une touche puis en presser une autre ; relancer : les choix sont gardés ; « Réinitialiser les touches » remet E / Espace / Ctrl.
Testé en script : ouverture/fermeture de la pause, 4 boutons, remap C (accroupi), refus de E pour l'esquive, ancienne touche inopérante, bascule d'accroupi, persistance après relance, réinitialisation, 0 « Accessed None », parcours complet par défaut jusqu'à l'écran de fin.
Non vérifié : zone morte et vibrations à la manette réelle (pas de manette ; valeurs écrites dans l'IMC et bForceFeedbackEnabled) ; clic réel de la souris sur le sélecteur et Échap qui annule ; noms de touches affichés en anglais (Space Bar, Left Ctrl) ; mise en page de la pause à d'autres résolutions.
Incident : IMC_Default.uasset (hors git, modèle) a été enregistré par un test raté ; contenu identique (31 mappings, même ordre).
Zone morte par défaut : 0,20 (valeur de l'IMC, la valeur 0,25 du projet ne s'applique pas aux manettes).

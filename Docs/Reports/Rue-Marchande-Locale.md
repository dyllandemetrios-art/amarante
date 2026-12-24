# Première rue de Béziers · 20 décembre 2026
La carte L_Prototype_Certification est enregistrée localement sur rue-marchande-locale. Le build et le tag lot17b conservent le blockout.
MedievalVillage/ est le projet Fab source. Content/MedievalVillage/ contient les modules migrés et leurs dépendances. Content/Imports_A_Valider/Rue/ contient Medieval Banquet et des matériaux et décors locaux. Ne pas publier ces packs bruts. La carte nécessite ces répertoires sur le poste.
Périmètre du départ aux marchands, avec la place et ses deux impasses. Dans le plan du niveau, chercher MV_Rue_, MV_Habitant_, RueFab_, BZ17_Quartier_ et RueLueur_.
Onze habitants Manny et Quinn utilisent MM_Idle sans collision. Essai en éditeur du départ au drapier, animation des onze habitants et invite Parler au drapier confirmées.
À vérifier avant extension : coût des nombreux acteurs de façades, collisions latérales des accessoires, raccords de toiture, parcours intégral et build. Les autres scènes gardent le décor précédent.
Les modifications locales de pause et de configuration du lot 17C sont distinctes. Aucun envoi sur GitHub pour cette passe.

## Patine de la rue et de la place
Les sources glTF Quixel sont dans SourceArt/Fab/Quixel. Les textures 8K sont limitées à 2K dans Unreal. Dans Imports_A_Valider/Rue/Surfaces, M_Patine_Paves_XY mélange les pavés avec Rocky Soil et Grass de Medieval Village. La mousse est simulée. Le masque dépend des coordonnées de la rue et du puits, à recalibrer si le quartier se déplace.
Les étages utilisent MI_Chaux en quatre teintes et deux orientations. Les affectations précédentes sont dans Saved/Rue/patine-avant.json en local. Contrôle visuel dans l’éditeur uniquement. Aucun build ni envoi.

## Extension à Béziers après 18B · 20 décembre
Sur rue-marchande-locale, 303 affectations vérifiées sur les sols, la pierre, les enduits, les bois et les toits. Matériaux dans Surfaces/Ville et Surfaces/Paves. Relevés avant modification dans Saved/Rue/ville-{avant,haut,obstacles}.json.
254 éléments Medieval Village sans collision, préfixes MV_Ville_ et MV_Rives_. Le volet de l’hospice a été écarté du miroir. Aucun changement de logique des obstacles, dialogues, combat ou pause.
L’image était presque noire dès la rue de départ. Sur PostProcessVolume global de cette carte, exposition manuelle sans exposition physique. Auparavant les deux overrides étaient décochés (Histogramme, physique activée). Réglages temporaires de console rétablis. Redémarrage PIE et contrôle visuel par caméra libre, sans validation complète des scènes.
Restent à tester la poursuite en mouvement, les variations de lumière en cours de récit, le coût des ajouts et le build. Certains volumes simplifiés subsistent. Le journal de cette session signale aussi une erreur Python récurrente dans watch sur /Game/FreeAnimationLibrary/Animations/, hors habillage.

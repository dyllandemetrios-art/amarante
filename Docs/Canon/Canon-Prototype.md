# Canon du prototype (digest du 8 décembre 2026)

Résumé, pas une source. En cas de doute, ouvre la section citée. Ne modifie jamais les sources.

- **GDD** = `GDD-V4.9.md`. **LDD** = `LDD-v2.2.md`. **Specs** = `Specs-Certification-V4.md`.
- Autorité : GDD, puis LDD, puis Specs V4, puis backlog.

## 1. Exigé par la certification

- Au moins trois mécaniques dans un espace délimité. (GDD, Technologie et prototype)
- Intention de Dyllan, pas une exigence prouvée : build Windows rejouable, trois mécaniques démontrées. (Specs, Périmètre du prototype)
- Noyau visé (« je vise ») : observer un indice ; fuite avec furtivité simple sur deux voies ; souvenir qui rend la perte compréhensible. (Specs, Périmètre du prototype)
- Schéma des commandes manette et clavier, photomontage de l'interface, transitions entre écrans, carte d'intention micro. (LDD, Matrice de conformité certification)
- Les tâches que le formateur demande de faire soi-même restent manuelles. (Specs, Organisation des séances)

## 2. Décidé au GDD et au LDD

### Périmètre

- 5 à 6 minutes, greybox (volumes simples), le 22 juillet 1209. (GDD, Tutoriel)
- Couche 1 : la vie d'avant. Famille, un indice, un dialogue à deux choix, une conséquence visible. (GDD, Tutoriel)
- Couche 2 : l'attaque et la fuite. Courir et esquiver. (GDD, Tutoriel)
- Couche 3 : Madeleine (QTE), ville qui brûle, combat, regard de Jacobus, noir, réveil. (GDD, Tutoriel)
- Chaque couche est jouable avant la suivante. (GDD, Tutoriel)
- Version de secours : couches 1 et 3 sans le combat. (GDD, Tutoriel)
- Six mécaniques visées : observation, dialogue, conséquence, fuite, QTE, combat. (GDD, Technologie et prototype)
- Priorité P0 : couche 1, puis couche 3 sans combat. P1 : combat, Jacobus, couche 2. (LDD, Priorité de prototype)
- Aucune fenêtre de tutoriel. (GDD, Tutoriel)
- Fin : le prototype s'arrête au réveil, sur le fait qu'elle n'a plus de souvenirs de ces derniers **siècles**. Aucune commande. (GDD, Tutoriel)

### Moment 6, la Madeleine (GDD, Déroulé et apprentissage)

- Le feu prend, des poutres tombent.
- Vidal pousse Amat vers Aëlya puis tombe. Un pan de mur sépare le groupe. La famille est ensevelie.
- Vue à l'épaule, déplacement bridé.
- Maintenir une touche pour tenir la main de Dolça, appuyer pour esquiver, puis les commandes ne servent plus à rien.
- Ton : sidération, pas spectacle. Fumée, sons, hors-champ, corps. (GDD, Garde-fous de production)

### Moment 7, la ville qui brûle (GDD, Déroulé et apprentissage)

- Massacre : tout pousse à fuir.
- Un ribaud barre la route. Elle ramasse une épée. Il recule contre un pilier en feu.
- Dans la fumée, un moine en habit blanc, immobile, mains vides, la regarde 2 à 3 secondes.
- Le joueur court, esquive et porte une attaque.
- Une attaque, un ribaud, trois touches. (GDD, Garde-fous de production)

### Moment 8, la chute et le réveil (GDD, Déroulé et apprentissage)

- Le dernier coup fait céder une poutre embrasée, qui l'abat. Écran noir.
- À l'hospice de Valcaire, elle ne reconnaît ni la guérisseuse, ni son reflet.
- Aucune capacité enseignée.

### Carte d'intention micro (LDD, Carte d'intention micro — Béziers)

- 1, rue de la famille : rue courte, un seul indice, voisins qui se saluent.
- 2, carrefour : cloches, cris, fumée. Deux chemins bien distincts.
- Porte barrée : grand-rue, fumée et assaillants. Porte ouverte : cours, voisins en fuite.
- 3, parvis et nef : QTE, déplacement bridé, invite claire sous la fumée.
- 4, rues en feu : courir, esquiver, sans bloquer le chemin.
- 5, pilier en feu : trois touches, la poutre cède.
- 6, bout de la rue : Jacobus, habit blanc, 2 à 3 secondes, hors d'atteinte.
- Distances : hypothèses à mesurer en greybox.

### Commandes, clavier puis manette (GDD, Controls)

- Déplacement : Z Q S D / stick gauche. Caméra : souris / stick droit.
- Courir : Maj / L3. S'accroupir : Ctrl / B.
- Esquiver : Espace / A. Interagir : E / X.
- Attaquer : clic gauche / RT. Observer (maintenir) : F / LB.
- Pause : Échap / Menu.
- Au tableau mais sans usage dans les six mécaniques (déduction) : parer (clic droit / LT), distraction (G / Y), roue d'Héritage (A / RB).
- Tout est remappable ; sensibilité, zones mortes et vibrations réglables. (GDD, Controls)
- Aucun saut libre. (GDD, Détection et furtivité)
- Même action, même commande partout. Toute entrée a un retour. (LDD, Critères UX des commandes)

### HUD (LDD, Interface principale)

- Barre de santé visible pendant le prologue, absente au réveil. (GDD, Ce que le prologue laisse derrière lui)
- Interaction : à portée, verbe concret et commande, une seule priorité.
- Sous-titres : lisibilité réglable.
- Jauge de suspicion en furtivité.
- Aucune minicarte permanente.

## 3. Propositions à valider

- Priorités de production du vertical slice. (GDD, Priorités de production)
- Aucune cinématique de plus de 2 à 3 minutes sans reprise de contrôle. (GDD, Garde-fous de production)
- Placement des commandes du LDD : « de travail, à tester ». Les schémas sont des images, non lues. (LDD, Expérience utilisateur et commandes)

## 4. Provisoire (dans le jeu, pas au canon)

- Textes au sol « à réécrire par Dyllan ». (mandat du 7 décembre)
- Poursuite scénarisée, course automatique, caméra de face. (mandat du 7 décembre)
- Distances et durées de l'esquive. (réglages du lot 6)
- Décisions de Dyllan du 8 décembre : touches du tableau GDD ; souvenir de l'hospice remis ; esquive à la Madeleine.
- Contenu de l'indice du début : non choisi.

## Contradictions à signaler, sans trancher

- **C1, interagir à la manette.** X (GDD, Controls) contre A (GDD, scène couche 1 ; Specs, C-002). Dyllan a choisi le tableau le 8 décembre.
- **C2, réveil.** « Aucune commande » (GDD, Tutoriel), Observation qui s'active seule (GDD, Ce que le prologue laisse), contre souvenir à examiner (Specs, F-003).
- **C3, Madeleine.** Esquive au GDD, absente du mandat du lot 3. Dyllan a choisi de l'ajouter.
- **C4, tutoriel.** Aucune fenêtre (GDD) contre textes au sol (mandat).
- **C5, caméra.** À l'épaule (GDD, Camera) contre devant Aëlya (mandat, poursuite).
- **C6, deux voies.** Deux voies jouables (Specs) contre une seule ouverte par partie (dialogue d'Amat).
- **C7, qui construit.** Les Specs V3 réservaient la construction à Dyllan ; la V4 permet de déléguer. À confirmer avec le formateur.
- **C8, furtivité et mémoire.** Furtivité et souvenir dans le noyau (Specs) contre furtivité et mémoire « hors périmètre sauf si le temps » (GDD, Technologie et prototype).
- **C9, guidage.** Bandeau de cap (LDD, Interface principale) contre « pas de boussole » (mandat).

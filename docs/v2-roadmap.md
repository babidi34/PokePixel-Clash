# Pixel-Mon Battle V2 Roadmap

## Intention

Transformer le prototype de combat 3v3 en RPG monster-battler complet inspire des RPG portables GBA : exploration, progression, narration, combats plus profonds, meilleure lisibilite et direction pixel art coherente.

Note IP : le jeu actuel utilise deja des donnees et sprites issus de l ecosysteme Pokemon/PokeAPI. Pour une V2 diffusable, il faudra remplacer noms, sprites, scenario, personnages et logos officiels par des creatures et une histoire originales. Le mode histoire doit viser l archetype "jeune dresseur et rival" plutot que copier Sacha, Pikachu, la Team Rocket ou des dialogues officiels.

## Analyse Du Jeu Actuel

- Jeu monofichier `index.html` : CSS, UI, donnees, moteur combat et IA dans un seul fichier.
- Boucle actuelle : selection 3v3, combat local ou solo, attaques generees par type, statuts, garde, transformation, IA basique.
- Forces : UI retro deja lisible, grand dex via PokeAPI, types, effectiveness, sprites, responsive battle screen.
- Limites majeures : pas d exploration, pas de progression longue, pas d inventaire, pas de quetes, peu de decisions defensives, pas de PP, pas d attaques de statut avancees, pas de stats speciales, IA peu predictive, aucune sauvegarde.

## Ce Qu Il Faut Ameliorer Drastiquement

## 1. Combat Tactique

- Ajouter PP par attaque.
- Differencier attaques physiques, speciales et statut.
- Ajouter stats offensives/defensives separees : attaque, defense, special, vitesse.
- Ajouter stages de stats : +1/-1 attaque, defense, special, vitesse, precision, esquive.
- Ajouter attaques non offensives : boost, baisse de stats, soin, protection, poison, sommeil, confusion, meteo.
- Ajouter priorite d attaques et initiative par round.
- Ajouter objets de combat : potion, antidote, reveil, boost temporaire.
- Ajouter effets de terrain/meteo : pluie, soleil, tempete, brume.
- Ajouter capture et fuite pour les combats sauvages du mode histoire.
- Ajouter IA tactique : switch defensif, finisher, setup, statut, soin, anticipation type.

## 2. Mode Histoire

- Creer une carte monde top-down avec tuiles : village, route, foret, arene, laboratoire.
- Creer un heros original, un rival, un mentor et une ligue de champions.
- Ajouter chapitres : depart, premier compagnon, route 1, rival, foret, premiere arene, menace d une equipe antagoniste originale.
- Ajouter dialogues et choix courts.
- Ajouter combats sauvages et dresseurs scripted.
- Ajouter progression : badges, argent, inventaire, creatures capturees.
- Ajouter sauvegarde localStorage.

## 3. Graphismes Et Presentation

- Remplacer le layout "dex plein ecran" par un shell plus proche console portable : carte, menu pause, sac, equipe, journal.
- Ajouter portraits/dialog boxes style RPG.
- Ajouter animations d entree, impact, statut, KO, changement de creature.
- Ajouter fonds de combat par biome : prairie, grotte, ville, arene.
- Ajouter sprites originaux ou pipeline pixel art local.
- Harmoniser la palette et eviter le melange officiel/non-officiel.

## 4. Architecture

- Extraire les donnees dans `data/` : creatures, moves, story, encounters.
- Extraire le moteur combat dans `src/battle/`.
- Extraire UI dans `src/ui/`.
- Introduire un vrai framework si le projet grandit : Phaser + Vite + TypeScript.
- Ajouter tests unitaires pour effectiveness, damage, status, IA.

## 5. Progression V2 Conseillee

1. Stabiliser le combat avance dans le monofichier actuel.
2. Ajouter un mode Aventure minimal mais jouable.
3. Ajouter sauvegarde, inventaire et chapitres.
4. Refactorer vers fichiers/modules ou Phaser.
5. Remplacer progressivement les assets Pokemon par des assets originaux.

## Plan Sauvegarde V3

- Backend recommande maintenant : `localStorage`, car le jeu est pur HTML/CSS/JS et la sauvegarde reste petite.
- Cle locale conservee : `pixelMonSaveV2`, mais le contenu est maintenant `version: 3` pour eviter de casser les installations existantes.
- Format : un conteneur multi-slots avec `activeStorySlot` et `storySlots.youssef` / `storySlots.younes`.
- Chaque slot sauve sa progression histoire : chapitre, collection capturee, equipe selectionnee jusqu a 6 Pokémon, boîtes PC, inventaire, argent, badges, dresseurs battus et position de carte.
- Donnees globales sauvees hors slot : mode courant, shiny preview et slot actif.
- Migration : une ancienne sauvegarde V2 est importee dans le slot Youssef ; les anciennes cles `pixelMonStoryChapter` et `pixelMonStoryCollection` restent lues si aucune sauvegarde centralisee n existe.
- Backup joueur : export/import JSON pour transferer la sauvegarde entre navigateurs ou machines.
- Evolution future : passer a IndexedDB seulement si les donnees deviennent grosses ou si on ajoute beaucoup d assets/profils.

## Premier Lot Commence Sur Cette Branche

- Branche : `v2-monster-rpg-story`.
- Ajout d une roadmap V2.
- Premiere fondation prevue : mode Aventure, chapitres, objets simples, PP, categories d attaques, boosts de stats, meteo et IA plus tactique.
- Ajout d une boucle exploration sauvage : hautes herbes, combat sauvage, capture, collection persistante.
- Ajout d une sauvegarde centralisee V2 avec export/import JSON.
- Ajout d une premiere carte top-down jouable : deplacement, collisions, centre, labo, sortie, hautes herbes.
- Ajout de PNJ sur la carte : mentor dialogué et dresseurs scriptés battables une seule fois.
- Ajout d un inventaire aventure sauvegarde : potions, capsules, antidotes, reveils, focus tactique et credits.
- Les objets aventure alimentent maintenant les combats histoire, les capsules sont limitees et les dresseurs donnent des recompenses.
- Le bouton global de combat est neutralise en mode aventure : les combats se declenchent depuis la carte via PNJ ou hautes herbes.
- Ajout d une galerie de PNJ/dresseurs : classes variees, noms francais/espagnols/arabes/gitans, sportifs, metiers, caméos reconnaissables, combats bonus et recompenses locales.
- Ajout d une structure histoire plus lisible : objectif actuel, boîte de dialogue RPG, messages de carte comiques et répliques de victoire par classe de PNJ.
- Ajout du canon narratif `docs/story-canon.md` : deux slots histoire Youssef/Younes, rival jumeau automatique, Haroun comme petit frère rival qui progresse jusqu au rang de Maître de la Ligue.
- Evolution de la sauvegarde en format V3 multi-slots : les anciennes sauvegardes V2 sont migrees dans le slot Youssef.
- Ajout d une equipe jusqu a 6 Pokémon et d un PC par slot avec 8 boîtes de 30 places. Les captures rejoignent l equipe si elle n est pas pleine, sinon elles partent automatiquement dans la premiere boîte PC disponible.
- Ajout de la regle shiny globale : tout Pokémon obtenu ou genere a 1% de chance d etre shiny, y compris starters, légendaires, sauvages, équipes aleatoires et équipes de dresseurs. Un Pokémon shiny garde cet etat dans son entree sauvegardee ; les équipes de dresseurs sont generees une fois par slot puis persistees.

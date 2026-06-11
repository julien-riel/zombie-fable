# Zombie Hunter — Document de Conception v2

> **Pitch en une phrase :** Un shooter top-down où l'agressivité est la seule façon de survivre — chaque kill nourrit ta puissance, chaque seconde de passivité te rapproche de la mort.

---

## Vision du Jeu

Zombie Hunter est un shooter top-down nerveux où le joueur incarne un survivant piégé dans une grande salle assiégée par des hordes de morts-vivants. Mais contrairement aux survival shooters classiques où l'on se terre derrière une colonne, Zombie Hunter inverse le contrat : **se cacher te tue, attaquer te soigne**.

La boucle de gameplay est serrée : tirer, exécuter, se repositionner, construire son build, recommencer. L'expérience vise le "flow state" du joueur d'arcade — ce moment où les mains agissent plus vite que la pensée — avec la profondeur de build-crafting d'un roguelite moderne.

**Fantasy du joueur :** tu n'es pas une victime qui survit. Tu es la chose la plus dangereuse de la pièce, et les zombies l'apprennent à leurs dépens.

---

## ⭐ Le Cœur du Fun : la Boucle d'Agression

*Cette section est la plus importante du document. Tout le reste en découle.*

### Le problème des survival shooters classiques

Dans la plupart des wave shooters, la stratégie optimale est ennuyeuse : trouver le meilleur coin, camper, tirer dans l'entonnoir. Le joueur qui joue "bien" s'ennuie. Zombie Hunter casse ce pattern avec trois mécaniques entrelacées.

### 1. Les kills sont la seule économie

**Les munitions et les soins ne tombent pas du ciel — ils tombent des zombies, et seulement si tu joues agressivement.**

- **Exécution (Glory Kill)** : un zombie sous ~25% de vie entre en état *chancelant* (flash visuel distinct, il titube). Une attaque de mêlée sur un zombie chancelant déclenche une exécution courte et brutale (0.3–0.5s, frames d'invulnérabilité) qui **rend de la santé**. C'est la seule source de soin fiable. Tu veux te soigner ? Approche-toi du danger.
- **Kill à courte portée** : tuer un zombie à moins de 3 mètres garantit un drop de munitions. Tuer en sniper à l'autre bout de la salle ne rapporte rien.
- **Conséquence dynamique** : le joueur en difficulté n'a pas envie d'approcher — mais c'est exactement ce qu'il doit faire. Cette tension est le cœur émotionnel du jeu (inspiration directe : Doom Eternal, Bloodborne rally system).

### 2. Le combo est ta barre de mana

Le multiplicateur de combo ne sert plus uniquement le score. **Le combo est le carburant de tout :**

| Palier de combo | Effet |
|---|---|
| ×2 | Vitesse de rechargement +15%, le personnage commence à s'illuminer |
| ×4 | La compétence active se charge 2× plus vite |
| ×6 | Les drops sont de qualité supérieure (élites) |
| ×8 | **Overdrive** : dégâts +25%, la musique passe au stem intense, traînées visuelles |
| ×10+ | Chaque kill a une chance de déclencher un mini-effet de zone |

Le combo descend après 3 secondes sans kill — mais un **dash à travers un zombie** rafraîchit le timer sans le faire monter. Esquiver agressivement *à travers* la horde devient une compétence de maintien de combo. Le joueur skillé danse dans la masse au lieu de la fuir.

**Perdre son combo doit faire mal émotionnellement** : son de verre brisé, l'aura disparaît, la musique retombe. Le joueur doit *vouloir* protéger son combo comme une seconde barre de vie.

### 3. Le Last Stand (seconde chance)

Quand la santé tombe à zéro, le joueur n'est pas mort : il entre en **Last Stand** — 4 secondes de slow-motion, vision rouge, une seule balle dans le chargeur de secours. **S'il exécute un zombie pendant ce temps, il revient avec 30% de vie.** Sinon, game over.

Une fois par partie (rechargeable via upgrade rare). Cela transforme les fins de partie en moments mémorables — soit une mort méritée, soit un clutch dont le joueur parlera à ses amis.

### La boucle complète

```
Tirer → zombie chancelant → exécuter → soin + combo →
combo élevé → compétence chargée + meilleurs drops →
plus de puissance → vagues plus denses → plus de cibles → répéter
```

Chaque flèche de cette boucle doit être lisible, juteuse et récompensée dans la première minute de jeu.

---

## ⭐ Game Feel & Juice

*Un wave shooter vit ou meurt sur ses 100 premières millisecondes de feedback. Cette section est non négociable.*

### Le feedback de tir

- **Hitstop** : 30–50 ms de freeze à chaque impact sur un zombie. Sur un kill : 80 ms. Sur une exécution : 150 ms avec zoom léger.
- **Screen shake** calibré par arme : pistolet = imperceptible, shotgun = punch net, canon micro-ondes = secousse. Toujours désactivable (accessibilité).
- **Knockback visible** : chaque balle déplace physiquement le zombie. Le shotgun *envoie valser* les Shamblers. Sentir la masse des ennemis répondre au tir est plus important que les chiffres de dégâts.
- **Muzzle flash + douilles + traçantes** : le tir doit éclairer la scène, surtout en Blackout.
- **Démembrement systémique** : tirer dans les jambes d'un Shambler en fait un Crawler. Tirer dans le bras lui fait lâcher moins de dégâts. Les corps réagissent à *où* on tire.

### Le feedback de mort

- **Ragdolls + gibs** proportionnels à l'overkill : un zombie tué avec 400% de dégâts excédentaires explose littéralement.
- **Kill streaks visuels** : à ×8 de combo, les kills laissent des silhouettes fantômes ; le nuke fait un flash blanc avec 1 seconde de silence avant le son de l'explosion.
- **Fin de vague** : slow-mo de 1.5s sur le dernier kill de la vague, caméra qui punch légèrement, jingle de victoire. *Chaque* vague terminée est une micro-célébration.

### Audio réactif

- **Musique en stems** : couche percussive liée au combo, couche mélodique liée au numéro de vague, couche de tension liée au nombre de zombies vivants. La musique *est* l'interface de l'état du jeu.
- **Ducking** : 0.5s avant le cri d'un Screamer, tout l'audio baisse de 40% pour laisser entendre son inspiration. La lisibilité audio sauve des vies.
- **Sons de drop distincts** : munitions = cliquetis métallique, soin = note chaude, power-up = montée synthétique. Le joueur identifie le loot sans le regarder.

### Le "contrat" du dash

Le dash est la promesse centrale faite au joueur :
- i-frames sur 60% de la durée (généreuses, lisibles)
- Traverse les zombies (et rafraîchit le timer de combo, cf. supra)
- Cooldown court (~1.2s) affiché en permanence autour du curseur
- **Si le joueur meurt, il doit toujours pouvoir se dire "j'aurais dû dasher"** — jamais "le jeu m'a volé".

---

## L'Arène de Survie

### Les portes : de spawners à mécanique centrale

Les portes ne sont plus de simples points de spawn — elles sont un **système de pression** que le joueur manipule.

- Chaque porte a une jauge de **pression** visible (lueur rouge croissante, coups sourds, bois qui craque). Plus la pression monte, plus le spawn est imminent et dense.
- **Barricader** une porte ne supprime pas ses zombies : elle **redistribue sa pression** sur les autres portes actives. Le joueur ne réduit jamais le danger total — il choisit *où* il veut se battre. C'est un puzzle spatial permanent.
- **Claquer une porte** : le joueur peut refermer violemment une porte au moment où les zombies la franchissent — kill instantané des zombies dans l'embrasure, mais la porte perd de la durabilité. Satisfaisant, risqué, skillé.
- **Surcharger volontairement** : un piège posé sur une porte sous haute pression rapporte un multiplicateur de points. Le joueur peut délibérément concentrer le danger sur une porte piégée — stratégie à haut risque.

### Anatomie d'une salle

Les **colonnes et piliers** restent des points d'ancrage indestructibles — mais camper derrière casse le combo, donc ils servent de pivots de mouvement, pas de bunkers.

Les **murets** offrent une couverture partielle temporaire ; les zombies les contournent ou les détruisent.

Le **mobilier destructible** peut être poussé (kick contextuel) en plus d'être détruit : renverser une étagère sur un groupe de Shamblers est un kill environnemental qui maintient le combo.

Les **zones de terrain** (eau, gravats, électricité) affectent joueur et zombies — et alimentent le système de réactions élémentaires (voir Arsenal).

Les **éléments interactifs** : barils explosifs, interrupteurs de pièges, générateurs sabotables. **Règle de design : chaque salle doit contenir au moins trois "moments scriptables par le joueur"** — des combos environnementaux qu'il peut déclencher lui-même (baril + flaque d'huile + horde = cinéma).

### Variation des environnements

Chaque environnement garde son identité du design original (hôpital, centre commercial, métro, laboratoire, prison), avec un ajout : **chaque arène a une mécanique signature**.

- **Hôpital** : défibrillateurs muraux rechargeant le Last Stand.
- **Centre commercial** : escalators fonctionnels par intermittence — tapis roulants tactiques qui transportent les hordes (et le joueur).
- **Métro** : une rame passe périodiquement — annoncée par un grondement — et pulvérise tout ce qui se trouve sur la voie. Le joueur peut y attirer les hordes… ou s'y faire pousser.
- **Laboratoire** : cuves de contamination que le joueur peut percer pour créer des zones qui *débuffent* les zombies (au lieu de les buffer — le joueur doit avoir le contrôle).
- **Prison** : portes de cellules verrouillables à distance via le poste de contrôle central — qui devient un objectif à défendre.

---

## L'Arsenal

### Philosophie : deux armes, un système de tags

Le joueur transporte deux armes plus une mêlée. Chaque arme porte des **tags élémentaires et physiques** (Feu, Électrique, Perforant, Explosif, Cryo, Corrosif) qui interagissent avec le système de réactions.

### ⭐ Réactions élémentaires

Les éléments se combinent — sur les zombies et sur le terrain :

| Combinaison | Réaction |
|---|---|
| Feu + zombie corrosif (bile de Spitter) | **Détonation** — explosion de zone |
| Électricité + eau/sang | **Propagation** — l'arc se diffuse dans toute la flaque |
| Cryo + Explosif | **Éclatement** — les zombies gelés volent en éclats, projectiles secondaires |
| Feu + Cryo | **Choc thermique** — gros dégâts directs + étourdissement |
| Électricité + zombie mouillé | Dégâts ×2 + stun |

Ces réactions transforment la composition de la vague en puzzle : un Spitter n'est plus seulement une menace, c'est un **baril de bile ambulant** qu'un joueur de feu peut faire détoner au milieu de la horde.

### Armes à feu conventionnelles

- **Pistolet** : fiable, munitions infinies (mais lentes à régénérer — il ne doit jamais être optimal, seulement un filet de sécurité). Évolue en akimbo perforant.
- **Shotgun** : roi du knockback et du close-range. **Recharge active** : un timing parfait sur le rechargement (mini-jeu type Gears of War) donne +20% de dégâts sur le prochain chargeur. La recharge devient un micro-skill permanent.
- **Mitraillette → minigun** : volume de feu, montée en cadence progressive qui récompense le tir maintenu.
- **Fusil de précision** : outil anti-prioritaires (Screamers, Necromancers). Les tirs traversants sur 3+ zombies alignés rendent une balle — récompense le positionnement.

### Armes spécialisées

- **Lance-flammes** : déni de zone, tag Feu, source principale de Détonations.
- **Canon Tesla** : arcs en chaîne, tag Électrique, synergie avec les flaques.
- **Fusil à clous** : contrôle de foule par empalement — ne tue pas, mais épingle. Un zombie épinglé devient une cible facile pour les exécutions.
- **Arc composite** : discrétion (n'augmente pas la pression des portes inactives), tirs chargés perforants.
- **Canon à micro-ondes** : charge → explosion interne. Tag Explosif. Le délai de charge expose le joueur — risque/récompense pur.
- **Cryo-projecteur** (nouveau) : gèle progressivement, nécessaire pour compléter la table de réactions.

### Armes de mêlée

La mêlée n'est plus un dernier recours : c'est **l'outil d'exécution et de soin**.

- **Batte** : portée, knockback, fiable.
- **Machette** : rapide, exécutions 30% plus rapides.
- **Tronçonneuse** : dévastatrice, consomme du carburant, exécutions de groupe (jusqu'à 3 zombies chancelants adjacents en une animation).

---

## Le Bestiaire

*Le bestiaire original est conservé — il est solide. Ajouts : états chancelants, rôles de réaction, et règles de lisibilité.*

### Règle d'or

Chaque zombie répond à trois questions en moins d'une seconde de visibilité : **qu'est-ce que c'est** (silhouette), **qu'est-ce qu'il va me faire** (animation/son), **comment je le contre** (faiblesse lisible).

### Les zombies communs

- **Shambler** : chair à canon, source principale d'exécutions et de soin. Sa densité est la "nourriture" du combo.
- **Runner** : casse les positions statiques. Entre en chancelant après un seul knockback de shotgun — il est *fait* pour être exécuté en contre.
- **Crawler** : menace des angles morts. Les flaques et le chien de Lily le révèlent.

### Les zombies spécialisés

- **Tank** : éponge à dégâts, casse les couvertures. **Nouveau** : après une charge ratée, il reste étourdi 2s — fenêtre d'attaque dans le dos. Le Tank devient un duel, pas un sac de PV.
- **Spitter** : artillerie + réservoir de bile corrosive (cible de Détonation).
- **Bomber** : kill-le au bon endroit = réaction en chaîne. Sa lueur orange pulse plus vite quand il est proche d'exploser.
- **Screamer** : menace prioritaire absolue, télégraphiée par le ducking audio. Le tuer *pendant* son inspiration donne un bonus de combo massif (+3 paliers) — le "parry" du jeu.
- **Splitter** : se divise à la mort. Le geler avant de le tuer empêche la division (interaction de réaction).
- **Invisible** : distorsion subtile, révélé par l'eau, le feu, l'électricité et le chien.
- **Necromancer** : ressuscite les cadavres — sauf ceux tués par exécution ou démembrés. Encore une raison d'exécuter.

### Les boss

Entrée cinématique : le boss défonce une porte, créant un spawn permanent. L'arène se dégrade au fil de la partie.

- **Abomination** : masse de chair, têtes multiples comme points faibles, libère des parasites (qui sont… des sources de soin par exécution — le boss nourrit le joueur qui ose l'approcher).
- **Patient Zéro** : rapide, intelligent, esquive, coordonne la horde. Duel de skill.
- **Colosse Blindé** : armure à détruire pièce par pièce — seules les armes perforantes/explosives mordent au début. Force la diversité d'arsenal.

**Règle des boss** : un boss ne doit jamais être un simple sac de PV. Chacun a une phase, une faiblesse comportementale, et une interaction avec l'arène.

---

## Les Survivants Jouables

Les six personnages du design original sont conservés, avec un ajustement : **chaque personnage incarne un archétype de build**, ce qui guide le joueur dans le système de synergies.

- **Le Flic (Marcus Webb)** — *archétype précision*. Bonus de critique, compétence Concentration (bullet time). Synergise avec les upgrades de tir traversant et de headshot.
- **La Médecin (Elena Vasquez)** — *archétype durabilité*. Régénération passive, soins +50%, Vaccination. Ses **exécutions soignent 50% de plus** — elle est la reine de la boucle d'agression.
- **Le Mécano (Frank Morrison)** — *archétype territorial*. Tourelles, pièges améliorés, barricades rapides. Le seul style "défensif" viable : ses constructions maintiennent le combo à sa place (les kills de tourelle comptent à 50%).
- **L'Athlète (Jade Chen)** — *archétype mobilité*. +20% vitesse, dash allongé, **son dash à travers les ennemis fait monter le combo au lieu de juste le rafraîchir**. Personnage à haut plafond de skill.
- **Le Pyromane (Victor Ash)** — *archétype réactions*. Résistance au feu, propagation d'incendie, Nova. Le tuteur naturel du système élémentaire.
- **La Gamine (Lily)** — *archétype évasion*. Hitbox réduite, chien Max (DPS passif + détection des Crawlers/Invisibles), Flair. Le chien peut **chanceler** les zombies — Lily exécute ce que Max prépare. Duo de chasse.

---

## Progression et Économie

### ⭐ Le système de synergies (build-crafting)

Entre les vagues, le joueur choisit une amélioration parmi trois. **Nouveauté : les upgrades portent des tags et forment des synergies nommées.**

Exemple de chaîne Feu : *Balles incendiaires* → *Le feu se propage entre ennemis proches* → *Les ennemis en feu explosent à leur mort* → **Synergie complétée : "Crémation"** — les explosions enflamment à leur tour. Le joueur qui complète une synergie reçoit une notification spectaculaire et un effet visuel permanent sur son personnage.

Règles du système :
- 6 à 8 familles de synergies (Feu, Foudre, Perforation, Exécution, Combo, Tourelles, Mobilité, Cryo)
- Le tirage des trois options est **pondéré vers les familles déjà commencées** (pity system) — un build doit pouvoir se compléter en une partie
- **1 reroll gratuit par vague** + possibilité de **bannir** définitivement une famille qu'on ne veut plus voir
- Upgrades **légendaires** rares qui tordent les règles ("les exécutions rechargent l'arme", "le combo ne descend plus sous ×4", "le dash laisse une traînée de feu")

C'est cette couche qui crée le "encore une partie" : chaque run, le joueur poursuit un build différent.

### ⭐ Les Contrats (risque volontaire)

Entre certaines vagues, le jeu propose un **contrat** optionnel : *"Vague suivante : +50% de zombies et 2 Screamers garantis — récompense : un upgrade légendaire au choix."* Le joueur fixe lui-même sa difficulté en échange de puissance. Les meilleurs scores passent par les contrats.

### Pendant une partie

Les points servent au **menu tactique** : barricades, pièges, munitions spéciales. Mais le soin et les munitions de base viennent du gameplay (exécutions, kills rapprochés), jamais de l'achat — la boutique ne doit jamais remplacer l'agression.

### Entre les parties

L'arbre de progression permanente reste **modeste** (+santé, +munitions, +efficacité des power-ups, plafonné à ~15% de puissance totale) : le jeu doit rester un test de skill, pas un grind. La vraie progression méta : déblocage de personnages, d'armes de départ, d'environnements, et surtout de **nouvelles familles de synergies** qui élargissent l'espace de build.

---

## Power-ups et Objets

### Drops temporaires

Conservés du design original : **Rage** (dégâts ×2), **Freeze** (ralenti global), **Ghost** (intangibilité 5s), **Magnet** (aspiration des drops), **Nuke** (écran nettoyé — avec son flash blanc et sa seconde de silence).

Ajout : **Frenzy** — pendant 8 secondes, *tous* les zombies touchés deviennent chancelants. Festival d'exécutions, gros moment de soin et de combo. C'est le power-up signature du jeu.

### Objets actifs

Conservés : tourelle portable, mine de proximité, drone d'attaque, leurre holographique, grenade Disco Ball (aspiration + explosion — déjà excellente, à garder telle quelle, c'est exactement le ton du jeu).

---

## Montée en Difficulté

### Progression des vagues

Le système de **budget de menace** du design original est conservé intégralement (coût par zombie basé sur TTK/TTC/score de menace, caps par rôle, alternance pic/respiration). Ajouts :

- **Vague 1 = power fantasy** : uniquement des Shamblers, densité suffisante pour atteindre ×4 de combo et faire 2–3 exécutions. Les 60 premières secondes enseignent la boucle d'agression par le plaisir, pas par un tutoriel.
- **Introduction théâtralisée** : chaque nouveau type de zombie arrive seul ou presque lors de sa première apparition, avec un bref ralenti et son nom à l'écran. Le joueur apprend la menace avant d'être submergé par elle.
- Les boss détruisent des portes et du terrain : **l'arène se dégrade**, l'espace sûr rétrécit, la fin de partie est inévitable et dramatique.

### Événements spéciaux

Conservés : **Blackout** (le lance-flammes et le Tesla deviennent des sources de lumière), **Horde**, **Porte Surchauffée**, **Boss Rush**. Ajout : **Pluie de Frenzy** — pendant une vague, les power-ups Frenzy pleuvent, mais le nombre de spawns triple. Chaos jouissif assumé.

### Difficulté adaptative

Le système DDA du design original (fenêtre glissante, leviers sur spawnDelay et composition, hysteresis, bornes, toggle joueur) est conservé tel quel — il est bien conçu. Une règle s'ajoute : **la DDA n'intervient jamais pendant un combo ≥ ×6**. Quand le joueur est en flow, on ne touche à rien.

---

## Philosophie d'Équilibrage

*Le framework MDA, les métriques dérivées (DPS soutenu, TTK, TTC, score de menace, EHP), le budget de menace et la télémétrie du design original sont conservés intégralement.*

Trois métriques de fun s'ajoutent à la télémétrie existante :

- **Taux d'exécution** : % des kills réalisés par exécution. Cible : 15–25%. En dessous, la boucle d'agression ne fonctionne pas ; au-dessus, le tir est sous-puissant.
- **Temps passé en combo ≥ ×4** : proxy du flow. Cible : >40% du temps de jeu actif.
- **Distance moyenne joueur–zombie le plus proche** : si elle augmente vague après vague, les joueurs campent — la boucle est cassée quelque part.

### Règles de fairness (conservées et complétées)

- **Lisibilité > réalisme** — jamais de mort incompréhensible.
- **Pas de spikes injustes** — caps par rôle dans le budget de menace.
- **Le dash est sacré** — voir la section Game Feel.
- **Nouveau : la règle des 3 secondes** — toute attaque mortelle doit être télégraphiée au moins 0.5s à l'avance, et toute situation d'encerclement doit laisser une sortie atteignable en moins de 3 secondes (dash compris). Le level generator vérifie cette contrainte.

---

## Modes de Jeu

- **Survie** : le mode classique, classements en ligne. La montée infinie de difficulté garantit une fin dramatique.
- **Campagne** : objectifs variés (vagues définies, boss, escorte, collecte), fragments narratifs en récompense.
- **Challenge Quotidien** : seed fixe mondiale, mêmes spawns et drops pour tous, classement quotidien. **Une seule tentative comptabilisée** — la tension du run unique.
- **Coopération (2–4)** : hordes adaptées, synergies entre personnages. Ajout : les **exécutions peuvent relever un allié à terre** à distance (l'exécuteur génère une impulsion de soin) — la boucle d'agression devient un acte d'équipe.
- **Mode Rush (nouveau)** : runs de 15 minutes chrono, escalade accélérée, parfait pour la session courte et le format "encore une". C'est le mode d'acquisition et de rétention.

---

## Narrative

L'épidémie vient d'un laboratoire pharmaceutique ; les fragments narratifs (journaux, audio, rapports) se découvrent entre les niveaux. Le twist envisagé — le personnage jouable lié au Patient Zéro, immunisé mais contagieux — est conservé, avec une intégration mécanique : dans le dernier acte de la campagne, **les exécutions du joueur "guérissent" brièvement les zombies en humains mourants** — la boucle d'agression devient soudain morally loaded. Fins multiples selon choix et performances.

Le narrative reste un assaisonnement : il ne doit jamais interrompre la boucle plus de 20 secondes.

---

## Identité Visuelle et Sonore

Style semi-réaliste stylisé, **silhouettes d'abord** : chaque type de zombie est identifiable en vision périphérique. Le sang et le gore servent le feedback (overkill, exécutions) sans jamais nuire à la lisibilité — règle pratique : le sol peut se couvrir de sang, mais les ennemis vivants gardent toujours un contraste suffisant avec lui.

L'audio est traité comme une interface (voir Game Feel) : musique en stems pilotée par le combo, ducking pour les menaces prioritaires, signatures sonores par type de zombie et par type de drop.

---

## Résumé des Piliers

1. **L'agression est la survie** — soin par exécution, munitions par kill rapproché, Last Stand.
2. **Le combo est la mana** — il alimente compétences, drops et puissance ; le protéger est un jeu dans le jeu.
3. **Chaque milliseconde est juteuse** — hitstop, knockback, démembrement, slow-mo, musique réactive.
4. **Les portes sont un puzzle, pas des robinets** — pression redistribuable, claquage, surcharge volontaire.
5. **Chaque run est un build** — synergies nommées, contrats, légendaires, pity system.
6. **Difficile mais jamais injuste** — télégraphie, règle des 3 secondes, dash sacré, DDA respectueuse du flow.

Le joueur ne tire pas simplement sur des zombies. Il danse au milieu d'eux, parce que c'est là — et seulement là — que se trouvent sa santé, sa puissance et sa gloire.
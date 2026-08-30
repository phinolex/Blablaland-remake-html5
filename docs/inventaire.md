# Inventaire du projet

Ce que le projet contient réellement, relevé sur les fichiers le 28 août 2026. Les listes sont exhaustives pour les pages, les ateliers et les mini-jeux ; les systèmes de jeu sont résumés.

## Le jeu

**Client.** PixiJS 8, TypeScript, rendu WebGL, interface de tchat en DOM. Un seul bundle sert le bureau et le téléphone (commandes tactiles, plein écran). PixiJS a été retenu contre Phaser parce que la boucle de jeu et la physique devaient rester celles du jeu, et qu'il ne restait alors de Phaser que ce qu'on aurait éteint.

**Monde.** 437 salles réparties en plusieurs mondes (Blablaland, les mondes V1, V1.5 et V1.9 de l'époque, et deux planètes), reliées par 1 054 passages de bord et des téléporteurs. 1 780 décors animés dans 247 salles. Physique fidèle à l'original : gravité, saut, nage, escalade, plateformes mobiles, zones qui poussent ou qui tuent.

**Avatar.** 677 personnages, dix zones de couleur, poses animées (marche, saut, chute, nage, escalade, danse, assis, sommeil). Montures et transformations. 289 pouvoirs (objets, projectiles, rayons, téléportation, vol, bouclier, potions, maisons posées dans la salle, et les pouvoirs propres à certains personnages).

**Social.** Tchat de salle avec bulles, messages privés, groupes, pseudos complétés au Tab, commandes `/`, GIF dans le tchat, 15 packs de smileys, menu contextuel sur un avatar (ajouter en ami, offrir, proposer un jeu, signaler).

**Ambiance.** Cycle jour et nuit calculé par le serveur, pluie, neige, orage, brouillard, température par salle, musique par région, table de sons par salle. Évènements météo servis par le serveur : tornade, ouragan, tsunami.

**Personnages non joueurs.** 45 personnages dans 43 salles, avec surbrillance au survol, bulle et dialogue à pages.

**Mini-jeux et modes** (un module serveur chacun) :

| Mini-jeu | Où |
|---|---|
| Bataille navale (Blablataille navale), avec tournois | Salle dédiée, tournoi géré sur le site |
| Tic Tac Boom | Dans n'importe quelle salle, avec les présents |
| Blind Dessin | Dans n'importe quelle salle, fenêtre posée sur la salle |
| La pêche | Partout où il y a de l'eau, 73 espèces, cannes et appâts |
| Le Donjon | Parcours de salles, monstres, coffres |
| Battle Royale | Univers à part |
| Fury Tournament | Univers à part, armes au sol |
| Mysthoriä | Piochage, minerais, artisanat |
| La Pyramide | Pièges et sauts chronométrés |
| Le chariot du Manoir | Manège |
| La machine à pince | Cadeaux |
| Le chaudron | Bain de peinture, jeton légendaire |
| La chasse au trésor | Île Tortue, pelles et perles |
| L'arène | Duels comptés, classement |
| L'Escouade | Équipes bleue et rouge, manches |
| La nuit des monstres | Évènement d'Halloween |

**Modération.** Console en jeu (raccourci clavier), miroir des conversations des mini-jeux, historique des parties, signalements, liste noire par joueur, anti-flood.

## Le site

Nuxt 4, Vue 3, TypeScript, rendu serveur, SQLite. Connexion unique vers le jeu.

| Page | Contenu |
|---|---|
| Accueil | Vitrine publique ; une fois connecté, un hall avec l'état du compte et les nouveautés |
| Jouer | Le jeu, plein écran, avec le compte connecté |
| Inscription, Connexion | Comptes |
| Profil, Éditer mon profil | Progression, route des trophées, flamme quotidienne, badges, titres, temps de jeu, pronoms |
| Ma page de profil | Page personnelle à décorer à partir de modèles, avec sa propre bibliothèque d'éléments |
| Page publique d'un joueur | `/u/<pseudo>`, avec les blocs que le joueur choisit de montrer |
| Classement | Huit tableaux, podium, saisons |
| Saisons | Les saisons passées et à venir, leurs podiums |
| Forum | Catégories, discussions, réponses, votes, réactions, mentions, spoilers, smileys du jeu, éditeur riche |
| Amis | Demandes, liste, blocage |
| Boutique | Personnages, packs de smileys, pouvoirs |
| Missions | Quêtes quotidiennes, hebdomadaires et uniques |
| Cadeaux et union | Registre des cadeaux, unions |
| Échanges | Comptoir d'échanges entre joueurs, machine, tombola |
| Calendrier de l'avent | Une case par jour |
| Tournoi Blablataille Navale | Inscriptions au tournoi, classement naval |
| Relevé de compte | Historique des blabillions et des jetons |
| Ma liste noire | Joueurs bloqués |
| Où va l'argent | Coûts mensuels du projet, publiés |
| Administration | Signalements, audience, barème de valeur, mini-jeux |

## Les ateliers

Dix-huit ateliers no-code dans le site, réservés au staff. Chacun écrit un fichier de configuration que le jeu relit sans redémarrer.

| Atelier | Ce qu'il règle |
|---|---|
| Map Studio | Décors en calques, collision au pinceau, sorties, téléporteurs, personnages, comportements, relations de mouvement, ambiance |
| Connexions de maps | Graphe des 437 salles et de leurs passages, portes cassées signalées |
| Carte du monde | Le plateau ouvert en jeu, une tuile par salle, un monde par onglet |
| Skin Studio | Personnages, zones de couleur, poses et bandes d'images |
| Smileys | Packs, noms, prix, animation par calque |
| Pouvoirs | Effet durable, effet sur le coup, objet lâché dans la salle |
| PNJ | Personnages non joueurs, apparence, dialogues à pages |
| Son | Bibliothèque, mélange par salle, heure du jour |
| Mini-jeux | Pyramide, chariot, pince, bataille navale |
| Saisons | Dates, jeux classés, titres et récompenses |
| Cadeaux | Ce qui tombe du ciel, à quelle fréquence |
| Chaudron | Ce qu'on peut remonter d'un bain de peinture |
| Spectacle | Musique programmée d'une salle |
| Aéro | La navette entre les aérogares |
| Calendrier de l'avent | Une case par jour de décembre |
| Battle Royale | Univers, décollage, écran, textes |
| Fury Tournament | Univers, portails, arènes, barème |
| Nuit des monstres | Dates, horaires, mondes concernés |

Un second éditeur de salles, plus léger, est embarqué dans le jeu lui-même.

## Vérification

189 fichiers de tests automatisés couvrent le protocole (compatibilité avec le protocole historique), le moteur physique, les mini-jeux, les fichiers de configuration des ateliers, la progression, le forum, les échanges. Des harnais Playwright rejouent en vrai navigateur les scénarios à deux joueurs, les pages du site à plusieurs largeurs d'écran, le tactile, et mesurent la fluidité du jeu.

## Taille

Environ 450 000 lignes de TypeScript et de Vue, hors dépendances et hors assets, réparties entre le client de jeu, le serveur de jeu, le paquet partagé (protocole, physique, configurations) et le site.

## Galerie complémentaire

Captures qui n'ont pas trouvé leur place dans le README, gardées ici pour la complétude.

| | |
|---|---|
| ![Le Map Studio sur la salle Accueil](../media/screenshots/studio-map-accueil.webp) | ![Le Map Studio sur l'Île Tortue](../media/screenshots/studio-map-ile-tortue.webp) |
| Map Studio, salle Accueil : 62 calques visuels, 5 zones, sorties vers les salles voisines. | Map Studio, Île Tortue : l'eau peinte en collision, la sortie vers la salle Tortue. |
| ![L'éditeur de son](../media/screenshots/studio-son.webp) | ![L'éditeur de saisons](../media/screenshots/studio-saisons.webp) |
| L'éditeur de son : bibliothèque, mélange par salle, réglage d'une piste. | L'éditeur de saisons : dates, jeux classés, titres et récompenses. |
| ![L'éditeur de mini-jeux](../media/screenshots/studio-mini-jeux.webp) | ![Le composeur du forum](../media/screenshots/site-forum-composer.webp) |
| L'éditeur de mini-jeux : pyramide, chariot, pince, bataille navale. | Le composeur du forum : titre, catégorie, éditeur riche. |

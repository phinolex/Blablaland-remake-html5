# Métadonnées GitHub proposées

À reporter à la main dans les réglages du dépôt au moment de la publication. Rien ici n'est appliqué automatiquement.

## Nom du dépôt

`blablaland-remake-html5`

## Description courte (champ « About », 350 caractères max)

> Remake HTML5 non officiel de Blablaland, jouable directement dans le navigateur, sans Flash. Client PixiJS / TypeScript, serveur TypeScript, site Nuxt, éditeurs de contenu no-code. Vitrine technique : le code source reste privé. Développé par Phinolex.

Variante anglaise, si le champ doit servir hors francophonie :

> Unofficial HTML5 remake of Blablaland, playable in the browser without Flash. PixiJS / TypeScript client, TypeScript server, Nuxt site, no-code content editors. Technical showcase, source code is private. Built by Phinolex.

## Site web (champ « Website »)

`https://blablalandremake.phinolex.com/` — l'aperçu en ligne, déjà lié depuis le README. Le champ « Website » du dépôt l'affiche à côté de la description et compte parmi les métadonnées lues par les moteurs de recherche.

## Topics

Dans l'ordre d'importance (GitHub en accepte vingt) :

```
blablaland
blablaland-remake
blablaland-html5
browser-game
html5-game
web-game
virtual-world
social-game
flash-remake
pixijs
typescript
nuxt
websocket
map-editor
```

Écartés volontairement : `game-engine` (le dépôt ne publie aucun moteur), `open-source` (le code est privé), `javascript` (redondant avec `typescript` et trop large pour aider la recherche).

## Social preview

`media/social/social-preview.png`, 1280 × 640, à téléverser dans *Settings → General → Social preview*.

## Commandes, une fois `gh auth login` fait

```sh
gh repo edit phinolex/Blablaland-remake-html5   --homepage "https://blablalandremake.phinolex.com/"   --add-topic blablaland,blablaland-remake,blablaland-html5,browser-game,html5-game,web-game,virtual-world,social-game,flash-remake,pixijs,typescript,nuxt,websocket,map-editor
```

## Réglages conseillés

- Issues : désactivées, ou ouvertes uniquement si tu veux recueillir des retours d'anciens joueurs.
- Wiki, Projects, Discussions : désactivés (le README suffit).
- Releases : aucune (rien à distribuer).
- Branche par défaut : `main`.

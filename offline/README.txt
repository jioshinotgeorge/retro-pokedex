RETRO POKEDEX — OFFLINE EDITION 2.0

This package uses a bundled local database. It does not call PokéAPI at runtime.

Included:
- index.html: iPhone 4s-friendly Pokédex interface
- pokedex-data.js: local dataset for 1,025 Pokémon
- sandslash.png: user-provided Sandslash sprite used on startup screen
- icon.png: 120x120 Home Screen icon using the supplied sprite
- pokedex.appcache: legacy Safari AppCache manifest for offline caching

Dataset fields:
- National Pokédex number
- Generation
- English, Japanese, Simplified Chinese names
- Types
- Height and weight
- Abilities and hidden ability
- Evolution family links (all unique species-to-species edges from the supplied evolution CSV)

The dataset was built from the three CSV files supplied by the user:
pokemon_utf8.csv, pokemon_names.csv, evolutions.csv.
Counts: 1,025 Pokémon; 484 unique evolution edges.

Deploy:
1. Replace the contents of the existing GitHub Pages /offline/ folder with all five package files.
2. Keep the filenames unchanged.
3. Open https://jioshinotgeorge.github.io/retro-pokedex/offline/ in Safari while online.
4. Use Share > Add to Home Screen.
5. Launch once online, then test Airplane Mode.

Compatibility note:
The app itself reads its database from the bundled JavaScript file and does not require network requests for Pokémon data. For offline launch from a Home Screen web app on iOS 9.3.6, Safari's legacy Application Cache must cache the listed files. GitHub Pages MIME handling and iOS 9 AppCache behavior should be verified on-device. If AppCache is not honored, the page may require an initial online visit / browser cache.

Data provenance:
All Pokémon rows, language names, and evolution edges are derived from the user-provided CSV files. No additional API calls are made by the app.

RETRO POKEDEX — OFFLINE BETA 1.1

PACKAGE FILES
- index.html: Emerald-style Pokédex application
- icon.png: 120 x 120 iPhone Home Screen icon
- pokeball_pixel.png: pixel-art startup Poké Ball
- pokedex.manifest: legacy Safari application-cache manifest

WHAT THIS BETA DOES
- Shows the tap-to-start Poké Ball startup screen.
- Provides the custom Home Screen icon metadata.
- Saves the 1,025-species index in IndexedDB after a successful online load.
- Saves each Pokémon's profile, localized names and full evolution family after that entry is opened online.
- Displays saved entries offline.
- Remembers SOUND ON/OFF.

IMPORTANT: NOT YET A COMPLETE OFFLINE DATABASE
This is Offline Beta 1.1. It does not yet bundle all 1,025 profile records in advance.
The index is saved after the first online load. Each profile is saved only after opening it while online. Pokémon never opened online will not yet have their full detail page available offline.
The next phase is to bundle a compact local database for all 1,025 entries so the entire Pokédex works offline without first opening each profile.

INSTALL
1. Upload all four files to the ROOT of the GitHub Pages repository.
2. Keep the file names unchanged.
3. Open the GitHub Pages URL in Safari while connected to Wi-Fi.
4. Wait for the species list to load.
5. Open profiles you want cached; the page reports "ENTRY SAVED FOR OFFLINE USE".
6. Use Safari Share > Add to Home Screen.
7. Launch from the Home Screen icon once while online.
8. Turn on Airplane Mode and test the saved list and saved profiles.

SERVER NOTE
Apple's legacy Safari documentation says an AppCache manifest must be served as text/cache-manifest. The manifest file is named .manifest here, but GitHub Pages' actual MIME response should be verified. IndexedDB profile caching is separate from AppCache and remains the primary data cache.

DATA SOURCE
PokéAPI: https://pokeapi.co/api/v2/
This beta fetches the online data from PokéAPI and stores the opened records locally.

PROJECT STATUS
Beta 1.1 — startup screen, app icon, local index cache, and per-profile offline cache.

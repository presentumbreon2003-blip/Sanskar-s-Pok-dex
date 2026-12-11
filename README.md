# Sanskar's Pokédex

A fast, installable Pokédex web app. Search any Pokémon by name or number to see its stats, type matchups, abilities, moves and in-game cry, or browse all of them page by page.

Data comes live from [PokeAPI](https://pokeapi.co/).

## Features

- Search by name or Pokédex number (handles tricky names like Mr. Mime and Nidoran♀)
- Type weaknesses, resistances and immunities, worked out for dual types
- Base stats with animated bars
- Play each Pokémon's cry
- Installs as an app on phone and desktop, with its own icon

## Install it as an app

Open the live site, then:

- **Android (Chrome):** menu ⋮ → **Add to Home screen** / **Install app**
- **iPhone (Safari):** Share button → **Add to Home Screen**
- **Desktop (Chrome / Edge):** click the install icon in the address bar

## Files

| File | What it does |
| --- | --- |
| `index.html` | The whole app (HTML, CSS and JavaScript) |
| `manifest.webmanifest` | App name, colours and icons used when installed |
| `sw.js` | Service worker that makes the app installable and quick to open |
| `icon-*.png`, `maskable-*.png`, `apple-touch-icon.png`, `favicon-32.png` | App icons in every size phones and computers need |

---

Made by Sanskar

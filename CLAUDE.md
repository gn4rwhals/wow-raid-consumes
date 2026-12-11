# CLAUDE.md

Static reference page for WoW: Forever raid consumables, per class.

Live: https://gn4rwhals.github.io/wow-raid-consumes/
Repo: https://github.com/gn4rwhals/wow-raid-consumes (public)
README: [README.md](README.md)

## Layout
- `index.html`: the whole site. Inline CSS and JS, no build step. Only external dependency is Google Fonts (Cinzel + EB Garamond).
- `assets/`: CC0 textures (`wood.jpg` page background, `parchment.jpg` cards, tinted via `background-blend-mode: multiply`). Credits in README.
- Theme: original fantasy tavern bounty board. Title is a hanging plank sign, class buttons are paper tags, `.board` frames `#chart`, cards are torn "Wanted" posters (parchment on `.card::after` with `clip-path` so the card's `drop-shadow` survives). Colors are `:root` tokens. Do not use Blizzard art, logos or fonts.
- `.nojekyll`: serve files as-is (no Jekyll).
- `.github/workflows/html-check.yml`: runs `npx htmlhint index.html` on push/PR to `main`.
- `scripts/scrape_method.py`: stdlib-only scraper. Reads Method.gg's sitemap, fetches each WoW Forever spec's enchants-and-consumables page (2s apart), keeps the Consumables section, and writes Wowhead item links to `data/method/<spec>.md`. Stores item names/IDs only, never Method's prose (public repo). No timestamps, so files only change when Method does. Keeps the old file if a page fails or yields no items.
- `data/method/`: reference snapshots to check card `DATA` against. Not used by the site.
- `.github/workflows/method-snapshot.yml`: runs the scraper weekly (Mon 08:00 UTC) and on manual dispatch; commits to `main` only when snapshots change.

## How the page works
- All content lives in the `DATA` object in the `<script>` block. One key per class (`warrior`, `paladin`, ...), each with `name`, `slots` (Flask, Elixirs, Food, Weapon, Potions), and `note`.
- To change consumables, edit `DATA`. Keep the same slot names; `render()` builds one card per slot.
- `mode` select: `push` shows everything, `econ` swaps the Flask card for a farm note.
- In `push` mode the Flask card gets class `mandatory` (flasks persist through death): "Mandatory" label, "Persists through death" line, wax seal. Only flasks are confirmed to persist; don't mark other slots without a source.
- URL params `?class=<key>&mode=<push|econ>` are read on load and kept in sync, so links are shareable.

## Workflow
- Preview: open `index.html` in a browser.
- Deploy: commit and push to `main`. GitHub Pages redeploys in about a minute.
- Check: `gh run list --workflow html-check.yml` for the lint result.

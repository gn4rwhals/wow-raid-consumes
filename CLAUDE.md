# CLAUDE.md

Static reference page for WoW: Forever raid consumables, per class.

Live: https://gn4rwhals.github.io/wow-raid-consumes/
Repo: https://github.com/gn4rwhals/wow-raid-consumes (public)
README: [README.md](README.md)

## Layout
- `index.html`: the whole site. Inline CSS and JS, no build step, no dependencies.
- `.nojekyll`: serve files as-is (no Jekyll).
- `.github/workflows/html-check.yml`: runs `npx htmlhint index.html` on push/PR to `main`.

## How the page works
- All content lives in the `DATA` object in the `<script>` block. One key per class (`warrior`, `paladin`, ...), each with `name`, `slots` (Flask, Elixirs, Food, Weapon, Potions), and `note`.
- To change consumables, edit `DATA`. Keep the same slot names; `render()` builds one card per slot.
- `mode` select: `push` shows everything, `econ` swaps the Flask card for a farm note.
- URL params `?class=<key>&mode=<push|econ>` are read on load and kept in sync, so links are shareable.

## Workflow
- Preview: open `index.html` in a browser.
- Deploy: commit and push to `main`. GitHub Pages redeploys in about a minute.
- Check: `gh run list --workflow html-check.yml` for the lint result.

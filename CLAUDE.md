# Age of Empires Replica

A browser-based replica of Age of Empires, deployed via GitHub Pages.

## Goal

Build a playable RTS in the spirit of Age of Empires that runs entirely in the browser (HTML/CSS/JS). The public Pages link is the source of truth for what is "shipped."

## Repository

- GitHub: https://github.com/MeganToday/Age-of-empires
- Public play link (GitHub Pages): https://megantoday.github.io/Age-of-empires/

## Working agreement: commit and push regularly

As work is done in this project, commit and push to GitHub frequently so that progress is never lost and the public link reflects the latest playable state.

- After any meaningful change (a working feature, a fix, a refactor that compiles/runs), make a commit.
- Push to `origin main` after each commit so the deployed Pages site updates.
- Use clean, descriptive commit messages in the imperative mood:
  - Good: `add villager unit with idle animation`, `fix wood gathering rate`, `wire up build menu`
  - Bad: `stuff`, `wip`, `update files`, `asdf`
- One logical change per commit. Don't bundle unrelated edits.
- Never `--force` push to `main`. Never use `--no-verify`.
- If a commit message needs more than one line, use a short subject (≤70 chars), a blank line, then a bulleted body.

## Project structure

- `index.html` — entry point loaded by GitHub Pages.
- (More to come as the game is built out: `src/`, `assets/`, etc.)

## Local preview

Open `index.html` directly in a browser, or run a static server from the project root:

```
python3 -m http.server 8000
# then visit http://localhost:8000
```

# Mitten Isle: public files

Public files for the Mitten Isle game, served by GitHub Pages at https://mutshima.github.io/mitten-isle/.

| file | what |
|---|---|
| `config/levels.json` | per-level tuning the game reads at start (live tuning proposal: `PROPOSAL-mi-live-tuning.md` in the game repo). Off until the game reads it |
| `config/economy.json` | the economy's numbers the game reads at start: start coins, Keep going (free through, price, plain +5), Snip, Undo, bonus-level coins, the shop's pack contents (`REPORT-mi-monetisation.md` and `ECONOMY.md` in the game repo). Only keys the game already has apply; `{}` or a missing file means the shipped numbers. Store prices are never here: they come from the App Store and Google Play |

Everything here is public: level settings and public pages only, never keys or player data.
A change to `config/levels.json` or `config/economy.json` is a pull request; merging it publishes it within a few minutes.

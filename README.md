# Naruto 5e (dnd-forge pack)

Fan-made Naruto content for D&D 5e (2014 rules), made by Solopass, packaged for [dnd-forge](https://github.com/Solopass/dnd-forge).

## What is inside

| Folder | Files |
|---|---|
| `spells/` | 45 |
| `items/` | 56 |
| `monsters/` | 33 |
| `features/` (feats, clan and background features, techniques) | 55 |
| `characters/` (ready-to-play characters) | 8 |

197 files in total, one entry per file, in the app's own JSON format. Ids are kept as authored (`custom-spl-...`, `custom-mob-...`, and so on).

## Install

In dnd-forge open Packs, choose Add pack from GitHub, and enter `Solopass/dnd-forge-pack-naruto` (add `@ref` for a specific tag or commit). A DM can also link it under Campaign packs so players receive the same version.

## Validate locally

```
cd dnd-forge
bun run content:validate --pack ../dnd-forge-pack-naruto
```

GitHub Actions runs the same check on every push.

## Licence and ownership

The content is the author's personal homebrew (`personal-homebrew` in `pack.json`); no open licence is granted. Naruto, its characters, names and setting belong to their owners (Masashi Kishimoto, Shueisha, TV Tokyo, and others). This is unofficial fan content, is not affiliated with or endorsed by them, and is not for sale.

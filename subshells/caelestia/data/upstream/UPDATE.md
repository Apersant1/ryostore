## Upstream update: caelestia

- [caelestia-dots/shell](https://github.com/caelestia-dots/shell): [e2548b68985b → 39fab9b5c7d8](https://github.com/caelestia-dots/shell/compare/e2548b68985bd4f5103e58b34c1eb519b9192842...39fab9b5c7d8d8e3544af9396e4936eaea29ce45)
- [caelestia-dots/cli](https://github.com/caelestia-dots/cli): [567814da9271 → 86d44cad45a5](https://github.com/caelestia-dots/cli/compare/567814da9271772869e4d19cc3c06f37e70566b5...86d44cad45a50c8bb210659d4aef75f36f7cf136)

Upstream is merged per file after the item's import transforms. A conflicting file keeps its previous local content and is listed below; the pin advances regardless. `build.py --check` fails until every conflict is resolved. No automatic merge or installation is enabled.

### Warnings

- Derive on upstream head failed: caelestia-dots/cli:src/caelestia/data/schemes/*/*/*.txt: sources from a second upstream are read offline only

### Review and acceptance

- [ ] Verify independent/full/mixed entry loading and complete unload.
- [ ] Verify Settings palette and Ryoku/authored design modes.
- [ ] Review keybinding ports and announce remaps/exclusions.
- [ ] Capture changed UI and run version-matched resource measurements.
- [ ] Owner review; downloads stay paused until accepted.

### Ryoku platform shortcuts

Items never bind these chords; Ryoku routes them to the selected component.

| Shortcut | Ryoku command |
| --- | --- |
| SUPER+W | `ryogami wallpaper ui` |
| SUPER+V | `ryoku-shell clipboard` |
| SUPER+ESCAPE | `ryoku-shell quicksettings` |
| SUPER+COMMA | `ryoku-shell hub open` |
| SUPER+PERIOD | `ryoku-shell subshell-settings` |
| SUPER+SPACE | `ryoku-shell launcher` |
| SUPER+K | `ryoku-shell cheatsheet` |
| SUPER+TAB | `ryoku-shell overview` |
| SUPER+L | `ryoku-shell lock` |

The item’s `data/KEYBINDINGS.md` records each port, remap, exclusion and outstanding definition. Compositor keymaps are excluded automatically; only global shortcut and IPC definitions need a decision.

### Affected files and components

| Source | Port | Components | Result |
| --- | --- | --- | --- |
| plugin/src/Caelestia/Config/utilitiesconfig.hpp | data/source/plugin/Config/utilitiesconfig.hpp | shared | merged; local changes preserved |
| caelestia-dots/cli:flake.lock | outside port | shared | outside port |

### Contributor credit

Upstream commits (original authors and links):

- [39fab9b5c7d8](https://github.com/caelestia-dots/shell/commit/39fab9b5c7d8d8e3544af9396e4936eaea29ce45) — Danny Atropos: fix(config): import vmap in utilitiesconfig (#2430)
- [4f895548b3e1](https://github.com/caelestia-dots/cli/commit/4f895548b3e1b4b86aed18ac91a74c68fafa5f6f) — github-actions[bot]: chore(nix): update flake inputs [CI]
- [86d44cad45a5](https://github.com/caelestia-dots/cli/commit/86d44cad45a50c8bb210659d4aef75f36f7cf136) — github-actions[bot]: chore(nix): update flake inputs [CI]

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.

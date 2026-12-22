## Upstream update: caelestia

- [caelestia-dots/shell](https://github.com/caelestia-dots/shell): [392906cbcc7a → 5eed782b5e25](https://github.com/caelestia-dots/shell/compare/392906cbcc7a6c8397f81af1140fb23020f964d7...5eed782b5e25a07529d0c4922af6449aac8ab61f)
- [caelestia-dots/cli](https://github.com/caelestia-dots/cli): [979a5e79299c → 979a5e79299c](https://github.com/caelestia-dots/cli/compare/979a5e79299cbd4144f59435c1754093f85f9a8b...979a5e79299cbd4144f59435c1754093f85f9a8b)

Upstream is merged per file after the item's import transforms. A conflicting file keeps its previous local content and is listed below; the pin advances regardless. `build.py --check` fails until every conflict is resolved. No automatic merge or installation is enabled.

### Conflicts to resolve

Resolve each file by hand, then run `tools/upstream.py resolve caelestia <file>`.

- [ ] qml/components/containers/StyledWindow.qml (components/containers/StyledWindow.qml): overlapping upstream and local edits
- [ ] qml/components/filedialog/CurrentItem.qml (components/filedialog/CurrentItem.qml): removed or moved upstream but still listed in the Ryoku adapter qml/components/filedialog/qmldir; update both by hand
- [ ] qml/components/filedialog/Sizes.qml (components/filedialog/Sizes.qml): removed or moved upstream but still listed in the Ryoku adapter qml/components/filedialog/qmldir; update both by hand
- [ ] qml/components/misc/Ref.qml (components/misc/Ref.qml): removed or moved upstream but still listed in the Ryoku adapter qml/components/misc/qmldir; update both by hand
- [ ] qml/components/widgets/ExtraIndicator.qml (components/widgets/ExtraIndicator.qml): removed or moved upstream but still listed in the Ryoku adapter qml/components/widgets/qmldir; update both by hand
- [ ] qml/components/images/FadeImage.qml (components/widgets/FadeImage.qml): removed or moved upstream but still listed in the Ryoku adapter qml/components/images/qmldir; update both by hand
- [ ] qml/modules/dashboard/performance/HeroCard.qml (modules/dashboard/performance/HeroCard.qml): overlapping upstream and local edits
- [ ] qml/modules/drawers/ContentWindow.qml (modules/drawers/ContentWindow.qml): overlapping upstream and local edits
- [ ] qml/modules/launcher/items/VariantItem.qml (modules/launcher/items/VariantItem.qml): removed or moved upstream but still listed in the Ryoku adapter qml/modules/launcher/items/qmldir; update both by hand
- [ ] qml/modules/launcher/services/M3Variants.qml (modules/launcher/services/M3Variants.qml): add/delete conflicts with local contribution
- [ ] qml/modules/launcher/services/Schemes.qml (modules/launcher/services/Schemes.qml): overlapping upstream and local edits
- [ ] qml/modules/lock/NotifDock.qml (modules/lock/NotifDock.qml): overlapping upstream and local edits
- [ ] qml/modules/lock/NotifGroup.qml (modules/lock/NotifGroup.qml): add/delete conflicts with local contribution
- [ ] qml/modules/nexus/pages/LanguageAndRegion.qml (modules/nexus/pages/LanguageAndRegion.qml): overlapping upstream and local edits
- [ ] qml/modules/nexus/pages/wallandstyle/WallpaperSelect.qml (modules/nexus/pages/wallandstyle/WallpaperSelect.qml): overlapping upstream and local edits
- [ ] qml/modules/notifications/Notification.qml (modules/notifications/Notification.qml): removed or moved upstream but still listed in the Ryoku adapter qml/modules/notifications/qmldir; update both by hand
- [ ] qml/modules/sidebar/Notif.qml (modules/sidebar/Notif.qml): removed or moved upstream but still listed in the Ryoku adapter qml/modules/sidebar/qmldir; update both by hand
- [ ] qml/modules/sidebar/NotifActionList.qml (modules/sidebar/NotifActionList.qml): removed or moved upstream but still listed in the Ryoku adapter qml/modules/sidebar/qmldir; update both by hand
- [ ] qml/modules/sidebar/NotifDockList.qml (modules/sidebar/NotifDockList.qml): overlapping upstream and local edits
- [ ] qml/modules/sidebar/NotifGroup.qml (modules/sidebar/NotifGroup.qml): removed or moved upstream but still listed in the Ryoku adapter qml/modules/sidebar/qmldir; update both by hand
- [ ] qml/modules/sidebar/NotifGroupList.qml (modules/sidebar/NotifGroupList.qml): add/delete conflicts with local contribution
- [ ] qml/modules/windowinfo/Buttons.qml (modules/windowinfo/Buttons.qml): overlapping upstream and local edits
- [ ] qml/services/Colours.qml (services/Colours.qml): add/delete conflicts with local contribution
- [ ] qml/services/InternalIpc.qml (services/InternalIpc.qml): 1 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/services/NotifData.qml (services/NotifData.qml): removed or moved upstream but still listed in the Ryoku adapter qml/services/qmldir; update both by hand
- [ ] qml/services/Wallpapers.qml (services/Wallpapers.qml): add/delete conflicts with local contribution

### Warnings

- Derive on upstream head failed: caelestia-dots/cli:src/caelestia/data/schemes/*/*/*.txt: sources from a second upstream are read offline only

### Adopted upstream files

- qml/components/widgets/FadeImage.qml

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
| components/widgets/notifs/NotifItem.qml | qml/components/widgets/notifs/NotifItem.qml | shared | merged; local changes preserved |
| modules/overlays/RegionSelectOverlay.qml | qml/modules/overlays/RegionSelectOverlay.qml | shared | merged; local changes preserved |
| modules/overlays/RegionSelectSurface.qml | qml/modules/overlays/RegionSelectSurface.qml | shared | merged; local changes preserved |
| plugin/src/Caelestia/Models/notifgroup.cpp | outside port | shared | outside port |
| components/widgets/FadeImage.qml | qml/components/widgets/FadeImage.qml | shared | adopted |
| services/InternalIpc.qml | qml/services/InternalIpc.qml | services | conflict |

### Changed shortcut definitions

- services/InternalIpc.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [6243d2dd327d](https://github.com/caelestia-dots/shell/commit/6243d2dd327d920b602083a2b5940178bc64e355) — 2 * r + 2 * t: fix(models): emit notify when notif image changes (#2453)
- [ebe500dd4262](https://github.com/caelestia-dots/shell/commit/ebe500dd4262158962ddde541511141b3214d284) — 2 * r + 2 * t: feat(components): animate notif replacements (#2454)
- [5eed782b5e25](https://github.com/caelestia-dots/shell/commit/5eed782b5e25a07529d0c4922af6449aac8ab61f) — 2 * r + 2 * t: fix(overlays): set region select open on complete (#2456)

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.

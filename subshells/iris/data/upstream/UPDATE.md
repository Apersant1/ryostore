## Upstream update: iris

- [snowarch/iNiR](https://github.com/snowarch/iNiR): [b0f97e4d744c → f8484cada07a](https://github.com/snowarch/iNiR/compare/b0f97e4d744cab89ca1be4244d8e125082c2fca9...f8484cada07aa27f04a52da40af4cf1e45dd923a)
- [snowarch/inir-hub](https://github.com/snowarch/inir-hub): [1c38f0d80301 → 84b8bd9db5f5](https://github.com/snowarch/inir-hub/compare/1c38f0d803016833e197d0c8b1555ef2e7de7252...84b8bd9db5f587b19bc32896a53b29de2d7b28d4)

Upstream is merged per file after the item's import transforms. A conflicting file keeps its previous local content and is listed below; the pin advances regardless. `build.py --check` fails until every conflict is resolved. No automatic merge or installation is enabled.

### Conflicts to resolve

Resolve each file by hand, then run `tools/upstream.py resolve iris <file>`.

- [ ] qml/inir/assets/wallpapers/120523661_p0.jpg (assets/wallpapers/120523661_p0.jpg): Mapped file missing from verified archive: assets/wallpapers/120523661_p0.jpg
- [ ] qml/inir/modules/common/Directories.qml (modules/common/Directories.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/common/ThemePresets.qml (modules/common/ThemePresets.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/common/functions/Session.qml (modules/common/functions/Session.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/common/functions/ShellExec.qml (modules/common/functions/ShellExec.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/common/widgets/GlyphWord.qml (modules/common/glyph/GlyphWord.qml): removed or moved upstream but still listed in the Ryoku adapter qml/inir/modules/common/widgets/qmldir; update both by hand
- [ ] qml/inir/modules/common/models/quickToggles/CloudflareWarpToggle.qml (modules/common/models/quickToggles/CloudflareWarpToggle.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/common/models/quickToggles/ScreenSnipToggle.qml (modules/common/models/quickToggles/ScreenSnipToggle.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/common/widgets/CavaSpectrum.qml (modules/common/widgets/CavaSpectrum.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/common/widgets/CircularProgress.qml (modules/common/widgets/CircularProgress.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/common/widgets/ContextMenu.qml (modules/common/widgets/ContextMenu.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/common/widgets/GlyphArt.qml (modules/common/widgets/GlyphArt.qml): removed or moved upstream but still listed in the Ryoku adapter qml/inir/modules/common/widgets/qmldir; update both by hand
- [ ] qml/inir/modules/common/widgets/GlyphAtlas.qml (modules/common/widgets/GlyphAtlas.qml): removed or moved upstream but still listed in the Ryoku adapter qml/inir/modules/common/widgets/qmldir; update both by hand
- [ ] qml/inir/modules/common/widgets/GlyphLookGrid.qml (modules/common/widgets/GlyphLookGrid.qml): removed or moved upstream but still listed in the Ryoku adapter qml/inir/modules/common/widgets/qmldir; update both by hand
- [ ] qml/inir/modules/common/widgets/LiveWindowCapture.qml (modules/common/widgets/LiveWindowCapture.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/common/widgets/LiveWindowCaptureView.qml (modules/common/widgets/LiveWindowCaptureView.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/common/widgets/LiveWindowCropView.qml (modules/common/widgets/LiveWindowCropView.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/common/widgets/ThumbnailImage.qml (modules/common/widgets/ThumbnailImage.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/common/widgets/WallpaperGlyphs.qml (modules/common/widgets/WallpaperGlyphs.qml): removed or moved upstream but still listed in the Ryoku adapter qml/inir/modules/common/widgets/qmldir; update both by hand
- [ ] qml/inir/modules/common/widgets/WallpaperVideoTransition.qml (modules/common/widgets/WallpaperVideoTransition.qml): not allowed by the store&#x27;s checks: &#x27;Qt.resolvedUrl(&quot;wallpaperTransitions/&quot; + shaderName + &quot;.frag.qsb&quot;)&#x27; may load each of qml/inir/modules/common/widgets/wallpaperTransitions/Doom.frag.qsb, qml/inir/modules/common/widgets/wallpaperTransitions/Peel.frag.qsb, qml/inir/modules/common/widgets/wallpaperTransitions/circlePit.frag.qsb and 22 more, which part &#x27;bar&#x27;, &#x27;bar&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;colorscheme/iris-angel&#x27;, &#x27;colorscheme/iris-angel-light&#x27;, &#x27;colorscheme/iris-ayu&#x27;, ...
- [ ] qml/inir/modules/mediaControls/MediaControls.qml (modules/shared/mediaControls/MediaControls.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/regionSelector/RegionSelectorRouter.qml (modules/shared/regionSelector/RegionSelectorRouter.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/ShellIrisPanelsImpl.qml (snowarch/inir-hub:families/iris/ShellIrisPanelsImpl.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/background/IrisDesktopActions.qml (snowarch/inir-hub:families/iris/background/IrisDesktopActions.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/bar/IrisBar.qml (snowarch/inir-hub:families/iris/bar/IrisBar.qml): 1 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/inir/modules/iris/bar/IrisIsland.qml (snowarch/inir-hub:families/iris/bar/IrisIsland.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/bar/island/IslandActivityPage.qml (snowarch/inir-hub:families/iris/bar/island/IslandActivityPage.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/bar/island/IslandBarZones.qml (snowarch/inir-hub:families/iris/bar/island/IslandBarZones.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/bar/island/IslandDesktopPage.qml (snowarch/inir-hub:families/iris/bar/island/IslandDesktopPage.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/bar/island/IslandLiveGrid.qml (snowarch/inir-hub:families/iris/bar/island/IslandLiveGrid.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/bar/island/IslandShelfPage.qml (snowarch/inir-hub:families/iris/bar/island/IslandShelfPage.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/bar/island/designs/ledger/Desktop.qml (snowarch/inir-hub:families/iris/bar/island/designs/ledger/Desktop.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/bar/island/designs/tiles/Desktop.qml (snowarch/inir-hub:families/iris/bar/island/designs/tiles/Desktop.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/components/IrisArtwork.qml (snowarch/inir-hub:families/iris/components/IrisArtwork.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/components/IrisColumnStrip.qml (snowarch/inir-hub:families/iris/components/IrisColumnStrip.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/components/IrisGlassEdge.qml (snowarch/inir-hub:families/iris/components/IrisGlassEdge.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/control/IrisControlGrid.qml (snowarch/inir-hub:families/iris/control/IrisControlGrid.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/control/IrisControlOptions.qml (snowarch/inir-hub:families/iris/control/IrisControlOptions.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/control/IrisQuickPanel.qml (snowarch/inir-hub:families/iris/control/IrisQuickPanel.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/dock/IrisDock.qml (snowarch/inir-hub:families/iris/dock/IrisDock.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/edit/IrisEditBar.qml (snowarch/inir-hub:families/iris/edit/IrisEditBar.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/edit/IrisEditRows.qml (snowarch/inir-hub:families/iris/edit/IrisEditRows.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/edit/IrisShelfOptions.qml (snowarch/inir-hub:families/iris/edit/IrisShelfOptions.qml): removed or moved upstream but still listed in the Ryoku adapter qml/inir/modules/iris/edit/qmldir; update both by hand
- [ ] qml/inir/modules/iris/edit/IrisWidgetSheet.qml (snowarch/inir-hub:families/iris/edit/IrisWidgetSheet.qml): removed or moved upstream but still listed in the Ryoku adapter qml/inir/modules/iris/edit/qmldir; update both by hand
- [ ] qml/inir/modules/iris/edit/IrisWidgetShelf.qml (snowarch/inir-hub:families/iris/edit/IrisWidgetShelf.qml): removed or moved upstream but still listed in the Ryoku adapter qml/inir/modules/iris/edit/qmldir; update both by hand
- [ ] qml/inir/modules/iris/notificationPopup/IrisBanners.qml (snowarch/inir-hub:families/iris/notificationPopup/IrisBanners.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/notificationPopup/IrisNotificationPopup.qml (snowarch/inir-hub:families/iris/notificationPopup/IrisNotificationPopup.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/onScreenDisplay/IrisOSD.qml (snowarch/inir-hub:families/iris/onScreenDisplay/IrisOSD.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/orbit/IrisOrbitThumb.qml (snowarch/inir-hub:families/iris/orbit/IrisOrbitThumb.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/palette/IrisPalette.qml (snowarch/inir-hub:families/iris/palette/IrisPalette.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/pieces/IrisPieces.qml (snowarch/inir-hub:families/iris/pieces/IrisPieces.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/preview/IrisGroupPreview.qml (snowarch/inir-hub:families/iris/preview/IrisGroupPreview.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/preview/scenes/BarZonesScene.qml (snowarch/inir-hub:families/iris/preview/scenes/BarZonesScene.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/prism/controls/PrismDesigns.qml (snowarch/inir-hub:families/iris/prism/controls/PrismDesigns.qml): removed or moved upstream but still listed in the Ryoku adapter qml/inir/modules/iris/prism/controls/qmldir; update both by hand
- [ ] qml/inir/modules/iris/prism/controls/PrismModes.qml (snowarch/inir-hub:families/iris/prism/controls/PrismModes.qml): not allowed by the store&#x27;s checks: relative import &#x27;root:modules/common/glyph/GlyphArt.js&#x27; must be relative to the item
- [ ] qml/inir/modules/iris/prism/fx/PrismRefraction.qml (snowarch/inir-hub:families/iris/prism/fx/PrismRefraction.qml): removed or moved upstream but still listed in the Ryoku adapter qml/inir/modules/iris/prism/fx/qmldir; update both by hand
- [ ] qml/inir/modules/iris/prism/model/PrismModel.qml (snowarch/inir-hub:families/iris/prism/model/PrismModel.qml): overlapping upstream and local edits
- [ ] qml/inir/modules/iris/prism/parts/PrismHeading.qml (snowarch/inir-hub:families/iris/prism/parts/PrismHeading.qml): removed or moved upstream but still listed in the Ryoku adapter qml/inir/modules/iris/prism/parts/qmldir; update both by hand
- [ ] qml/inir/modules/iris/prism/parts/PrismHero.qml (snowarch/inir-hub:families/iris/prism/parts/PrismHero.qml): removed or moved upstream but still listed in the Ryoku adapter qml/inir/modules/iris/prism/parts/qmldir; update both by hand
- [ ] qml/inir/modules/iris/prism/parts/PrismHomeDeck.qml (snowarch/inir-hub:families/iris/prism/parts/PrismHomeDeck.qml): removed or moved upstream but still listed in the Ryoku adapter qml/inir/modules/iris/prism/parts/qmldir; update both by hand
- All 100 conflicts are retained in `data/upstream/report.json`.

### To fix before this can merge

`build.py --check` fails until these are gone.

- [ ] subshells/iris/qml/inir/modules/common/widgets/GlyphArt.qml:158: &#x27;GlyphForms.frag.qsb&#x27; may load one of qml/inir/modules/common/glyph/GlyphForms.frag.qsb, which part &#x27;bar&#x27;, &#x27;bar&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;colorscheme/iris-angel&#x27;, &#x27;colorscheme/iris-angel-light&#x27;, &#x27;colorscheme/iris-ayu&#x27;, &#x27;colorscheme/iris-catppuccin-frappe&#x27;, &#x27;colorscheme/iris-catppuccin-latte&#x27;, &#x27;colorscheme/iris-catppuccin-macchiato&#x27;, &#x27;colorscheme/iris-catppuccin-mocha&#x27;, &#x27;colorscheme/iris-cobalt2&#x27;, &#x27;colors...
- [ ] subshells/iris/qml/inir/modules/common/widgets/GlyphArt.qml:191: &#x27;GlyphStats.frag.qsb&#x27; may load one of qml/inir/modules/common/glyph/GlyphStats.frag.qsb, which part &#x27;bar&#x27;, &#x27;bar&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;colorscheme/iris-angel&#x27;, &#x27;colorscheme/iris-angel-light&#x27;, &#x27;colorscheme/iris-ayu&#x27;, &#x27;colorscheme/iris-catppuccin-frappe&#x27;, &#x27;colorscheme/iris-catppuccin-latte&#x27;, &#x27;colorscheme/iris-catppuccin-macchiato&#x27;, &#x27;colorscheme/iris-catppuccin-mocha&#x27;, &#x27;colorscheme/iris-cobalt2&#x27;, &#x27;colors...
- [ ] subshells/iris/qml/inir/modules/common/widgets/GlyphArt.qml:227: &#x27;GlyphCompose.frag.qsb&#x27; may load one of qml/inir/modules/common/glyph/GlyphCompose.frag.qsb, which part &#x27;bar&#x27;, &#x27;bar&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;colorscheme/iris-angel&#x27;, &#x27;colorscheme/iris-angel-light&#x27;, &#x27;colorscheme/iris-ayu&#x27;, &#x27;colorscheme/iris-catppuccin-frappe&#x27;, &#x27;colorscheme/iris-catppuccin-latte&#x27;, &#x27;colorscheme/iris-catppuccin-macchiato&#x27;, &#x27;colorscheme/iris-catppuccin-mocha&#x27;, &#x27;colorscheme/iris-cobalt2&#x27;, &#x27;co...
- [ ] subshells/iris/qml/inir/modules/common/widgets/GlyphArt.qml:250: &#x27;GlyphArt.frag.qsb&#x27; may load one of qml/inir/modules/common/glyph/GlyphArt.frag.qsb, which part &#x27;bar&#x27;, &#x27;bar&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;colorscheme/iris-angel&#x27;, &#x27;colorscheme/iris-angel-light&#x27;, &#x27;colorscheme/iris-ayu&#x27;, &#x27;colorscheme/iris-catppuccin-frappe&#x27;, &#x27;colorscheme/iris-catppuccin-latte&#x27;, &#x27;colorscheme/iris-catppuccin-macchiato&#x27;, &#x27;colorscheme/iris-catppuccin-mocha&#x27;, &#x27;colorscheme/iris-cobalt2&#x27;, &#x27;colorschem...
- [ ] subshells/iris/qml/inir/modules/iris/prism/model/PrismModel.qml:110: &#x27;Qt.resolvedUrl(&quot;../../settings/&quot; + dress.view)&#x27; may load each of qml/inir/modules/iris/settings/IrisBarArrangement.qml, qml/inir/modules/iris/settings/IrisDisplayFacts.qml, qml/inir/modules/iris/settings/IrisMouseMap.qml and 3 more, which part &#x27;bar&#x27;, &#x27;bar&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;colorscheme/iris-angel&#x27;, &#x27;colorscheme/iris-angel-light&#x27;, &#x27;colorscheme/iris-ayu&#x27;, &#x27;colorscheme/iris-catppuccin-frappe&#x27;, &#x27;...

### Warnings

- Upstream changed the source of Ryoku adapter qml/inir/GlobalStates.qml: GlobalStates.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/scripts/lib/ipc.json: scripts/lib/ipc.json (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/AppSearch.qml: services/AppSearch.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/Audio.qml: services/Audio.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/BluetoothStatus.qml: services/BluetoothStatus.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/DateTime.qml: services/DateTime.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/MaterialThemeLoader.qml: services/MaterialThemeLoader.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/MprisController.qml: services/MprisController.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/Translation.qml: services/Translation.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/UmbrielModel.js: services/UmbrielModel.js (Ryoku adapter (protected in schema 1).)
- Derive on upstream head failed: snowarch/inir-hub:families/iris/settings/IrisThemes.qml: sources from a second upstream are read offline only

### Adopted upstream files

- qml/inir/assets/sounds/licenses/chromium-BSD-3-Clause.txt
- qml/inir/assets/sounds/licenses/material-ATTRIBUTION.md
- qml/inir/assets/sounds/licenses/material-CC-BY-4.0.txt
- qml/inir/assets/sounds/material/batteryCritical.oga
- qml/inir/assets/sounds/material/batteryFull.oga
- qml/inir/assets/sounds/material/batteryLow.oga
- qml/inir/assets/sounds/material/boot.oga
- qml/inir/assets/sounds/material/close.oga
- qml/inir/assets/sounds/material/deviceAdded.oga
- qml/inir/assets/sounds/material/deviceRemoved.oga
- qml/inir/assets/sounds/material/error.oga
- qml/inir/assets/sounds/material/lock.oga
- qml/inir/assets/sounds/material/login.oga
- qml/inir/assets/sounds/material/navigate.oga
- qml/inir/assets/sounds/material/notification.oga
- qml/inir/assets/sounds/material/notificationCritical.oga
- qml/inir/assets/sounds/material/open.oga
- qml/inir/assets/sounds/material/pomodoroDone.oga
- qml/inir/assets/sounds/material/powerPlug.oga
- qml/inir/assets/sounds/material/powerUnplug.oga
- qml/inir/assets/sounds/material/screenshot.oga
- qml/inir/assets/sounds/material/select.oga
- qml/inir/assets/sounds/material/timerDone.oga
- qml/inir/assets/sounds/material/toggleOff.oga
- qml/inir/assets/sounds/material/toggleOn.oga
- qml/inir/assets/sounds/material/volume.oga
- qml/inir/modules/common/glyph/GlyphWord.qml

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
| GlobalStates.qml | qml/inir/GlobalStates.qml | shared | Ryoku adapter |
| assets/sounds/README.md | qml/inir/assets/sounds/README.md | shared | merged; local changes preserved |
| assets/sounds/generate.py | qml/inir/assets/sounds/generate.py | shared | merged; local changes preserved |
| assets/sounds/licenses/chromium-BSD-3-Clause.txt | qml/inir/assets/sounds/licenses/chromium-BSD-3-Clause.txt | shared | adopted |
| assets/sounds/licenses/material-ATTRIBUTION.md | qml/inir/assets/sounds/licenses/material-ATTRIBUTION.md | shared | adopted |
| assets/sounds/licenses/material-CC-BY-4.0.txt | qml/inir/assets/sounds/licenses/material-CC-BY-4.0.txt | shared | adopted |
| assets/sounds/material/batteryCritical.oga | qml/inir/assets/sounds/material/batteryCritical.oga | shared | adopted |
| assets/sounds/material/batteryFull.oga | qml/inir/assets/sounds/material/batteryFull.oga | shared | adopted |
| assets/sounds/material/batteryLow.oga | qml/inir/assets/sounds/material/batteryLow.oga | shared | adopted |
| assets/sounds/material/boot.oga | qml/inir/assets/sounds/material/boot.oga | shared | adopted |
| assets/sounds/material/close.oga | qml/inir/assets/sounds/material/close.oga | shared | adopted |
| assets/sounds/material/deviceAdded.oga | qml/inir/assets/sounds/material/deviceAdded.oga | shared | adopted |
| assets/sounds/material/deviceRemoved.oga | qml/inir/assets/sounds/material/deviceRemoved.oga | shared | adopted |
| assets/sounds/material/error.oga | qml/inir/assets/sounds/material/error.oga | shared | adopted |
| assets/sounds/material/lock.oga | qml/inir/assets/sounds/material/lock.oga | shared | adopted |
| assets/sounds/material/login.oga | qml/inir/assets/sounds/material/login.oga | shared | adopted |
| assets/sounds/material/navigate.oga | qml/inir/assets/sounds/material/navigate.oga | shared | adopted |
| assets/sounds/material/notification.oga | qml/inir/assets/sounds/material/notification.oga | shared | adopted |
| assets/sounds/material/notificationCritical.oga | qml/inir/assets/sounds/material/notificationCritical.oga | shared | adopted |
| assets/sounds/material/open.oga | qml/inir/assets/sounds/material/open.oga | shared | adopted |
| assets/sounds/material/pomodoroDone.oga | qml/inir/assets/sounds/material/pomodoroDone.oga | shared | adopted |
| assets/sounds/material/powerPlug.oga | qml/inir/assets/sounds/material/powerPlug.oga | shared | adopted |
| assets/sounds/material/powerUnplug.oga | qml/inir/assets/sounds/material/powerUnplug.oga | shared | adopted |
| assets/sounds/material/screenshot.oga | qml/inir/assets/sounds/material/screenshot.oga | shared | adopted |
| assets/sounds/material/select.oga | qml/inir/assets/sounds/material/select.oga | shared | adopted |
| assets/sounds/material/timerDone.oga | qml/inir/assets/sounds/material/timerDone.oga | shared | adopted |
| assets/sounds/material/toggleOff.oga | qml/inir/assets/sounds/material/toggleOff.oga | shared | adopted |
| assets/sounds/material/toggleOn.oga | qml/inir/assets/sounds/material/toggleOn.oga | shared | adopted |
| assets/sounds/material/volume.oga | qml/inir/assets/sounds/material/volume.oga | shared | adopted |
| assets/sounds/sources.json | qml/inir/assets/sounds/sources.json | shared | merged; local changes preserved |
| defaults/umbriel/config.d/70-binds.toml | outside port | shared | outside port |
| docs/LIMITATIONS.md | outside port | shared | outside port |
| modules/common/widgets/Favicon.qml | outside port | shared | excluded: Not vendored in this baseline; see the reported diff before deciding to port it. |
| modules/common/widgets/FilePickerSheet.qml | qml/inir/modules/common/widgets/FilePickerSheet.qml | shared | merged; local changes preserved |
| modules/common/widgets/SettingsSearchRegistry.qml | qml/inir/modules/common/widgets/SettingsSearchRegistry.qml | settings | merged; local changes preserved |
| modules/shared/background/widgets/WidgetPlacementControls.qml | outside port | shared | excluded: Held with Shima&#x27;s iris family at its iNiR 2.33 content until the Shima 3.x re-port: in 2.33 these modules draw the iris faces and style directly (import inir.modules.iris), while 3.x takes every family&#x27;s look from the family plugin (FamilyStyle/FamilyPart from inir-hub), so a 3.x copy would drop Shima&#x27;s look. |
| modules/shared/background/widgets/mascot/MascotWidget.qml | outside port | shared | excluded: Held with Shima&#x27;s iris family at its iNiR 2.33 content until the Shima 3.x re-port: in 2.33 these modules draw the iris faces and style directly (import inir.modules.iris), while 3.x takes every family&#x27;s look from the family plugin (FamilyStyle/FamilyPart from inir-hub), so a 3.x copy would drop Shima&#x27;s look. |
| modules/shared/background/widgets/uptime/UptimeWidget.qml | outside port | shared | excluded: Held with Shima&#x27;s iris family at its iNiR 2.33 content until the Shima 3.x re-port: in 2.33 these modules draw the iris faces and style directly (import inir.modules.iris), while 3.x takes every family&#x27;s look from the family plugin (FamilyStyle/FamilyPart from inir-hub), so a 3.x copy would drop Shima&#x27;s look. |
| modules/shared/background/widgets/userCard/UserCardWidget.qml | outside port | shared | excluded: Held with Shima&#x27;s iris family at its iNiR 2.33 content until the Shima 3.x re-port: in 2.33 these modules draw the iris faces and style directly (import inir.modules.iris), while 3.x takes every family&#x27;s look from the family plugin (FamilyStyle/FamilyPart from inir-hub), so a 3.x copy would drop Shima&#x27;s look. |
| modules/shared/lock/Lock.qml | outside port | shared | outside port |
| modules/shared/lock/LockContext.qml | outside port | shared | outside port |
| modules/shared/lock/pam/fprintd.conf | outside port | shared | outside port |
| modules/shared/mascot/MascotCompanion.qml | outside port | shared | excluded: The Kira mascot is not licensed for redistribution (iNiR NOTICE section 7). |
| modules/shared/overlay/network/Network.qml | outside port | shared | excluded: Held with Shima&#x27;s iris family at its iNiR 2.33 content until the Shima 3.x re-port: in 2.33 these modules draw the iris faces and style directly (import inir.modules.iris), while 3.x takes every family&#x27;s look from the family plugin (FamilyStyle/FamilyPart from inir-hub), so a 3.x copy would drop Shima&#x27;s look. |
| modules/shared/overlay/recorder/Recorder.qml | outside port | shared | excluded: Held with Shima&#x27;s iris family at its iNiR 2.33 content until the Shima 3.x re-port: in 2.33 these modules draw the iris faces and style directly (import inir.modules.iris), while 3.x takes every family&#x27;s look from the family plugin (FamilyStyle/FamilyPart from inir-hub), so a 3.x copy would drop Shima&#x27;s look. |

All 203 file changes are retained in `data/upstream/report.json`.

### Changed shortcut definitions

- GlobalStates.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- modules/common/widgets/SettingsSearchRegistry.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/AppSearch.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/Audio.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/BluetoothStatus.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/DateTime.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/MaterialThemeLoader.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/MprisController.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- snowarch/inir-hub:families/iris/session/IrisSessionScreen.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- snowarch/inir-hub:families/iris/settings/IrisSettings.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [4b07eb236902](https://github.com/snowarch/iNiR/commit/4b07eb2369024d0967c783049c48dcc1fb5f476b) — snowarch: fix(lock): repair fingerprint PAM and localized settings
- [0c258dca867e](https://github.com/snowarch/iNiR/commit/0c258dca867e93a6459802b6625464ca841b75df) — snowarch: fix(l10n): complete every shell locale
- [66f52b365956](https://github.com/snowarch/iNiR/commit/66f52b36595621b9f4e658e24fd4316b49cdca34) — yeggis: fix(i18n): load base translations before first paint
- [3cd6e6751417](https://github.com/snowarch/iNiR/commit/3cd6e67514176103b7bf74af54a6ebbbcbd92633) — snowarch: build(prebuilt): pin CLI 0.2.27 and Files 0.2.6
- [b2406636707b](https://github.com/snowarch/iNiR/commit/b2406636707b3cf16952eee411d4c4c5ad30ed76) — Atrocity@​Exhibition: fix(audio): switch wireplumber&#x27;s live default sink
- [ef86978c1a3b](https://github.com/snowarch/iNiR/commit/ef86978c1a3b3106b1c6ddc0a54fbe0f0f41f0b9) — Atrocity@​Exhibition: fix(bluetooth): restore overview quick toggle width
- [eb6a80f18826](https://github.com/snowarch/iNiR/commit/eb6a80f188265c43ba3e86f76f08bf1a96e65e19) — Atrocity@​Exhibition: fix(bluetooth): add missing overview toggle action
- [465075de490d](https://github.com/snowarch/iNiR/commit/465075de490de633ec13c858591557468baf91c0) — cnvls: feat(sounds): add material sound pack
- [e76c9177ec86](https://github.com/snowarch/iNiR/commit/e76c9177ec86e02a4dafbd439299b81b0b05afa7) — aneek0: fix(mixer): apply per-app volume to every stream of the app
- [60c21b7b3308](https://github.com/snowarch/iNiR/commit/60c21b7b33087d50404a08cc087cdd456c983277) — aneek0: fix(mixer): keep app list stable across metadata refreshes
- [0c4813c2c8f5](https://github.com/snowarch/iNiR/commit/0c4813c2c8f510a662dd66336fe5d7463ca4fe96) — aneek0: fix(search): skip extension tokens in fallback entry scoring
- [c3e031ea3b81](https://github.com/snowarch/iNiR/commit/c3e031ea3b814b8e962fdbc7f2341f6eade6d8d3) — Xar0P: fix(region): take keyboard focus after the capture
- [cabc3c4390e4](https://github.com/snowarch/iNiR/commit/cabc3c4390e43e785a56466eeff94b7fa58e00df) — Xar0P: fix(region): wait for every screen before taking focus
- [4ceb65fa875d](https://github.com/snowarch/iNiR/commit/4ceb65fa875d8521b85c73066f8db4768970e58d) — snowarch: fix(icons): load only validated hosts without a shell
- [2a12e960e3c6](https://github.com/snowarch/iNiR/commit/2a12e960e3c6cf016790de870a4b7dd04970f373) — snowarch: fix(i18n): load translations before opening windows
- [f7470097f7c3](https://github.com/snowarch/iNiR/commit/f7470097f7c3923e1d5d2d91d9448de24fc3f0be) — snowarch: fix(bluetooth): restore the overview toggle
- [14f2b97a016b](https://github.com/snowarch/iNiR/commit/14f2b97a016bbc500743388242759dc161e762af) — snowarch: fix(audio): update the live default device
- [bfaf9498e544](https://github.com/snowarch/iNiR/commit/bfaf9498e544112d7938cd84d1106276b436d504) — snowarch: fix(mixer): group playback streams by application
- [135833378626](https://github.com/snowarch/iNiR/commit/135833378626ad047454fb7037dbbf7a2bbca7eb) — snowarch: fix(region): wait for capture before taking focus
- [a3ee45fff948](https://github.com/snowarch/iNiR/commit/a3ee45fff94862d5ac7773ece689718ae4e9f391) — snowarch: fix(region): release pending captures on screen removal
- [157322034278](https://github.com/snowarch/iNiR/commit/15732203427888a2421f415052f3d3f3bf6effd9) — snowarch: fix(audio): keep capture and playback controls separate
- [e5ac21bb5e7c](https://github.com/snowarch/iNiR/commit/e5ac21bb5e7c12be0fd9785e91b37305001f1056) — snowarch: fix(bluetooth): ignore toggles without an adapter
- [4052df4d6e33](https://github.com/snowarch/iNiR/commit/4052df4d6e33794099ba4db0078fe3686c390818) — snowarch: fix(umbriel): select numbered workspaces by index
- [e0ce6b50441e](https://github.com/snowarch/iNiR/commit/e0ce6b50441eb8b2f22bea04ea2b568e673105f5) — snowarch: build(prebuilt): pin cli 0.2.28 for easyeffects
- [d752d1873ac1](https://github.com/snowarch/iNiR/commit/d752d1873ac1193235aaefe9f1aa6156c9ec1d2c) — snowarch: feat(sounds): add the optional material pack
- [3c885c039202](https://github.com/snowarch/iNiR/commit/3c885c03920288c5c4c35c175b7e4c1d9e344753) — snowarch: fix(theme): apply late terminal palette changes
- [f8484cada07a](https://github.com/snowarch/iNiR/commit/f8484cada07aa27f04a52da40af4cf1e45dd923a) — snowarch: build(prebuilt): pin files 0.2.7 for portal saves
- [a759242c8afb](https://github.com/snowarch/inir-hub/commit/a759242c8afb04eeeedb62a91c4fec908bf4fc2a) — snowarch: fix(i18n): localize family uptime and search
- [a0a60a758ae6](https://github.com/snowarch/inir-hub/commit/a0a60a758ae6474abf61165c73d9592e62284076) — snowarch: fix(l10n): complete and version family catalogues
- [d8e7740ae56f](https://github.com/snowarch/inir-hub/commit/d8e7740ae56f1931f057a2b9dbc3f7ef5154d18b) — snowarch: fix(search): keep Nihil compatible with QML JS
- [88383794bcb5](https://github.com/snowarch/inir-hub/commit/88383794bcb51ac2328661e2b4665bfb655b7320) — yimis-source: fix(ii): drop compositor blur regions while the bar or dock is hidden
- [6628b2bc24ef](https://github.com/snowarch/inir-hub/commit/6628b2bc24efacda6f384a15da3f0f90e100bfb9) — yimis-source: fix(ii): keep the pill&#x27;s blur region inside its surface while hidden
- [ad3267632fee](https://github.com/snowarch/inir-hub/commit/ad3267632fee063803333126fd09e6eb79c19d75) — yimis-source: fix(ii): drop the vertical bar&#x27;s blur regions while it is hidden
- [9dd980166ff0](https://github.com/snowarch/inir-hub/commit/9dd980166ff09c85360b3e5adf1e7c523436b629) — yimis-source: chore(ii): raise version to 2.36.37
- [84b8bd9db5f5](https://github.com/snowarch/inir-hub/commit/84b8bd9db5f587b19bc32896a53b29de2d7b28d4) — snowarch: fix(ii): release blur regions on auto-hide

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.

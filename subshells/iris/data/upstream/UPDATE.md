## Upstream update: iris

- [snowarch/iNiR](https://github.com/snowarch/iNiR): [f8484cada07a → f8484cada07a](https://github.com/snowarch/iNiR/compare/f8484cada07aa27f04a52da40af4cf1e45dd923a...f8484cada07aa27f04a52da40af4cf1e45dd923a)
- [snowarch/inir-hub](https://github.com/snowarch/inir-hub): [84b8bd9db5f5 → d1b2cca48029](https://github.com/snowarch/inir-hub/compare/84b8bd9db5f587b19bc32896a53b29de2d7b28d4...d1b2cca48029dc01e3102fa19a3be82efd84f90d)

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

- Derive on upstream head failed: snowarch/inir-hub:families/iris/settings/IrisThemes.qml: sources from a second upstream are read offline only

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
| snowarch/inir-hub:components/rest-mode-plus/Backing.js | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/CardSurface.qml | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/Choice.qml | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/IdleRules.qml | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/IdleWindow.qml | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/LevelCard.qml | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/LyricWord.qml | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/Panel.qml | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/README.md | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/Scene.qml | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/SettingsWindow.qml | outside port | settings | outside port |
| snowarch/inir-hub:components/rest-mode-plus/SongCard.qml | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/SongKey.qml | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/WordLine.qml | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/Words.qml | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/hub.json | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/icon.svg | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/plugin.json | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/preview.webp | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/qmldir | outside port | shared | outside port |
| snowarch/inir-hub:components/rest-mode-plus/translations/en_US.json | outside port | shared | outside port |
| snowarch/inir-hub:components/video-editor/README.md | outside port | shared | outside port |
| snowarch/inir-hub:components/video-editor/hub.json | outside port | shared | outside port |
| snowarch/inir-hub:components/video-editor/plugin.json | outside port | shared | outside port |
| snowarch/inir-hub:components/video-editor/scripts/open_with.py | outside port | shared | outside port |
| snowarch/inir-hub:docs/rest-mode-plus/REST-MODE-PLUS.md | outside port | shared | outside port |
| snowarch/inir-hub:docs/rest-mode-plus/demo.webp | outside port | shared | outside port |
| snowarch/inir-hub:docs/rest-mode-plus/docs.json | outside port | shared | outside port |
| snowarch/inir-hub:docs/rest-mode-plus/shots/bars.webp | outside port | bar | outside port |
| snowarch/inir-hub:docs/rest-mode-plus/shots/clock.webp | outside port | shared | outside port |
| snowarch/inir-hub:docs/rest-mode-plus/shots/lyrics.webp | outside port | shared | outside port |
| snowarch/inir-hub:docs/rest-mode-plus/shots/settings.webp | outside port | settings | outside port |
| snowarch/inir-hub:families/iris/prism/controls/PrismModes.qml | qml/inir/modules/iris/prism/controls/PrismModes.qml | shared | conflict |
| snowarch/inir-hub:families/iris/screens/IrisRest.qml | qml/inir/modules/iris/screens/IrisRest.qml | shared | conflict |
| snowarch/inir-hub:families/iris/settings/IrisWindowRules.qml | qml/inir/modules/iris/settings/IrisWindowRules.qml | settings | conflict |

### Contributor credit

Upstream commits (original authors and links):

- [1a14ebb4aa0b](https://github.com/snowarch/inir-hub/commit/1a14ebb4aa0bb8dd15653218ee2c08ff734e2b36) — moon-cross: feat(rest-mode-plus): add Rest Mode+ 1.0.0
- [56fc4e8fc452](https://github.com/snowarch/inir-hub/commit/56fc4e8fc452cca57bf8d2ce5e82ced7b67143b2) — moon-cross: feat(rest-mode-plus): scroll the volume card up to 150 %
- [7ef28ec8177a](https://github.com/snowarch/inir-hub/commit/7ef28ec8177abf91324b6b2547c975f332367252) — moon-cross: feat(rest-mode-plus): lyrics swell word by word, centred, with dots in pauses
- [08c4e79fe048](https://github.com/snowarch/inir-hub/commit/08c4e79fe048d338e7ffed2e3302a42b5d029e18) — moon-cross: docs(rest-mode-plus): list known issues
- [390476498db5](https://github.com/snowarch/inir-hub/commit/390476498db58d28da75cdf066cdb211b98eb844) — moon-cross: docs(rest-mode-plus): note that lyrics can be a word or two off
- [a17ba6fa0fd7](https://github.com/snowarch/inir-hub/commit/a17ba6fa0fd7edb48d40e3b28405fad2a7f8978b) — moon-cross: fix(rest-mode-plus): stop words dragging into a pause
- [5dd18f2d4d24](https://github.com/snowarch/inir-hub/commit/5dd18f2d4d247ddc1f2d8488e4716ad9f333fa7a) — moon-cross: feat(rest-mode-plus): backing vocals sing along under the line
- [4290ab0da38b](https://github.com/snowarch/inir-hub/commit/4290ab0da38b087c3481140f6fe8622c9db7a382) — moon-cross: fix(rest-mode-plus): backing vocals fill when they are sung
- [bfbe42d95e7f](https://github.com/snowarch/inir-hub/commit/bfbe42d95e7f45a0d100894af47b538e8f1ab452) — moon-cross: feat(rest-mode-plus): click a lyric line to play from it
- [38423723aa68](https://github.com/snowarch/inir-hub/commit/38423723aa68ced692b96252ab5dd7caac2a133a) — moon-cross: feat(rest-mode-plus): count YouTube, Spotify and Apple Music in a browser as music
- [fc44c11c45cf](https://github.com/snowarch/inir-hub/commit/fc44c11c45cfe4399f2c280602e3a282deec89ea) — moon-cross: fix(rest-mode-plus): look for lyrics again when the shown song changes
- [c4535170559d](https://github.com/snowarch/inir-hub/commit/c4535170559dac848da2e79db98007f75dfe5979) — SnowF: Merge pull request #81 from moon-cross/rest-mode-plus
- [d1b2cca48029](https://github.com/snowarch/inir-hub/commit/d1b2cca48029dc01e3102fa19a3be82efd84f90d) — ruiya: video-editor: migrate desktop entry to fileOpen schema (#84)

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.

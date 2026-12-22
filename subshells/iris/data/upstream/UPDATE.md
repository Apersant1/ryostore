## Upstream update: iris

- [snowarch/iNiR](https://github.com/snowarch/iNiR): [f8484cada07a → 519af9909198](https://github.com/snowarch/iNiR/compare/f8484cada07aa27f04a52da40af4cf1e45dd923a...519af99091988c91a1ccce14738ebcc2a4ed5eec)
- [snowarch/inir-hub](https://github.com/snowarch/inir-hub): [d1b2cca48029 → 4083e6c67d6f](https://github.com/snowarch/inir-hub/compare/d1b2cca48029dc01e3102fa19a3be82efd84f90d...4083e6c67d6f78cd83f0f7bb64b356445487e7ea)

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
- All 103 conflicts are retained in `data/upstream/report.json`.

### To fix before this can merge

`build.py --check` fails until these are gone.

- [ ] subshells/iris/qml/inir/modules/common/widgets/GlyphArt.qml:158: &#x27;GlyphForms.frag.qsb&#x27; may load one of qml/inir/modules/common/glyph/GlyphForms.frag.qsb, which part &#x27;bar&#x27;, &#x27;bar&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;colorscheme/iris-angel&#x27;, &#x27;colorscheme/iris-angel-light&#x27;, &#x27;colorscheme/iris-ayu&#x27;, &#x27;colorscheme/iris-catppuccin-frappe&#x27;, &#x27;colorscheme/iris-catppuccin-latte&#x27;, &#x27;colorscheme/iris-catppuccin-macchiato&#x27;, &#x27;colorscheme/iris-catppuccin-mocha&#x27;, &#x27;colorscheme/iris-cobalt2&#x27;, &#x27;colors...
- [ ] subshells/iris/qml/inir/modules/common/widgets/GlyphArt.qml:191: &#x27;GlyphStats.frag.qsb&#x27; may load one of qml/inir/modules/common/glyph/GlyphStats.frag.qsb, which part &#x27;bar&#x27;, &#x27;bar&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;colorscheme/iris-angel&#x27;, &#x27;colorscheme/iris-angel-light&#x27;, &#x27;colorscheme/iris-ayu&#x27;, &#x27;colorscheme/iris-catppuccin-frappe&#x27;, &#x27;colorscheme/iris-catppuccin-latte&#x27;, &#x27;colorscheme/iris-catppuccin-macchiato&#x27;, &#x27;colorscheme/iris-catppuccin-mocha&#x27;, &#x27;colorscheme/iris-cobalt2&#x27;, &#x27;colors...
- [ ] subshells/iris/qml/inir/modules/common/widgets/GlyphArt.qml:227: &#x27;GlyphCompose.frag.qsb&#x27; may load one of qml/inir/modules/common/glyph/GlyphCompose.frag.qsb, which part &#x27;bar&#x27;, &#x27;bar&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;colorscheme/iris-angel&#x27;, &#x27;colorscheme/iris-angel-light&#x27;, &#x27;colorscheme/iris-ayu&#x27;, &#x27;colorscheme/iris-catppuccin-frappe&#x27;, &#x27;colorscheme/iris-catppuccin-latte&#x27;, &#x27;colorscheme/iris-catppuccin-macchiato&#x27;, &#x27;colorscheme/iris-catppuccin-mocha&#x27;, &#x27;colorscheme/iris-cobalt2&#x27;, &#x27;co...
- [ ] subshells/iris/qml/inir/modules/common/widgets/GlyphArt.qml:250: &#x27;GlyphArt.frag.qsb&#x27; may load one of qml/inir/modules/common/glyph/GlyphArt.frag.qsb, which part &#x27;bar&#x27;, &#x27;bar&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;colorscheme/iris-angel&#x27;, &#x27;colorscheme/iris-angel-light&#x27;, &#x27;colorscheme/iris-ayu&#x27;, &#x27;colorscheme/iris-catppuccin-frappe&#x27;, &#x27;colorscheme/iris-catppuccin-latte&#x27;, &#x27;colorscheme/iris-catppuccin-macchiato&#x27;, &#x27;colorscheme/iris-catppuccin-mocha&#x27;, &#x27;colorscheme/iris-cobalt2&#x27;, &#x27;colorschem...
- [ ] subshells/iris/qml/inir/modules/iris/prism/model/PrismModel.qml:110: &#x27;Qt.resolvedUrl(&quot;../../settings/&quot; + dress.view)&#x27; may load each of qml/inir/modules/iris/settings/IrisBarArrangement.qml, qml/inir/modules/iris/settings/IrisDisplayFacts.qml, qml/inir/modules/iris/settings/IrisMouseMap.qml and 3 more, which part &#x27;bar&#x27;, &#x27;bar&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;cheatsheet/iris-cheatsheet&#x27;, &#x27;colorscheme/iris-angel&#x27;, &#x27;colorscheme/iris-angel-light&#x27;, &#x27;colorscheme/iris-ayu&#x27;, &#x27;colorscheme/iris-catppuccin-frappe&#x27;, &#x27;...

### Warnings

- Upstream changed the source of Ryoku adapter qml/inir/scripts/lib/keyboard-backlight.sh: scripts/lib/keyboard-backlight.sh (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/Booru.qml: services/Booru.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/Brightness.qml: services/Brightness.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/CompositorService.qml: services/CompositorService.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/Idle.qml: services/Idle.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/LyricsService.qml: services/LyricsService.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/MprisController.qml: services/MprisController.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/Network.qml: services/Network.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/Plugins.qml: services/Plugins.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/RecorderStatus.qml: services/RecorderStatus.qml (Ryoku adapter (protected in schema 1).)
- Upstream changed the source of Ryoku adapter qml/inir/services/Weather.qml: services/Weather.qml (Ryoku adapter (protected in schema 1).)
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
| defaults/config.json | outside port | shared | outside port |
| docs/AUDIO_MEDIA.md | outside port | shared | outside port |
| docs/FLOATING_TOOLS.md | outside port | shared | outside port |
| docs/LIMITATIONS.md | outside port | shared | outside port |
| docs/NOTIFICATIONS.md | outside port | shared | outside port |
| docs/SERVICES.md | outside port | services | outside port |
| dots/sddm/pixel/ClassicLogin.qml | outside port | shared | outside port |
| dots/sddm/pixel/LoginCover.qml | outside port | shared | outside port |
| dots/sddm/pixel/LoginEntry.qml | outside port | shared | outside port |
| dots/sddm/pixel/LoginFrame.qml | outside port | shared | outside port |
| dots/sddm/pixel/LoginLens.qml | outside port | shared | outside port |
| dots/sddm/pixel/WaffleLogin.qml | outside port | shared | outside port |
| modules/common/ConfigOptions.qml | qml/inir/modules/common/ConfigOptions.qml | shared | merged; local changes preserved |
| modules/common/functions/ConfigMigrations.js | qml/inir/modules/common/functions/ConfigMigrations.js | shared | merged; local changes preserved |
| modules/common/models/quickToggles/NightLightToggle.qml | qml/inir/modules/common/models/quickToggles/NightLightToggle.qml | shared | merged; local changes preserved |
| modules/common/widgets/EffectiveWallpaperView.qml | qml/inir/modules/common/widgets/EffectiveWallpaperView.qml | shared | merged; local changes preserved |
| modules/common/widgets/WallpaperMaterialPool.qml | qml/inir/modules/common/widgets/WallpaperMaterialPool.qml | shared | merged; local changes preserved |
| modules/shared/background/Background.qml | outside port | shared | excluded: Held with Shima&#x27;s iris family at its iNiR 2.33 content until the Shima 3.x re-port: in 2.33 these modules draw the iris faces and style directly (import inir.modules.iris), while 3.x takes every family&#x27;s look from the family plugin (FamilyStyle/FamilyPart from inir-hub), so a 3.x copy would drop Shima&#x27;s look. |
| modules/shared/background/widgets/dateBadge/DateBadgeWidget.qml | outside port | shared | excluded: Held with Shima&#x27;s iris family at its iNiR 2.33 content until the Shima 3.x re-port: in 2.33 these modules draw the iris faces and style directly (import inir.modules.iris), while 3.x takes every family&#x27;s look from the family plugin (FamilyStyle/FamilyPart from inir-hub), so a 3.x copy would drop Shima&#x27;s look. |
| modules/shared/background/widgets/userCard/UserCardWidget.qml | outside port | shared | excluded: Held with Shima&#x27;s iris family at its iNiR 2.33 content until the Shima 3.x re-port: in 2.33 these modules draw the iris faces and style directly (import inir.modules.iris), while 3.x takes every family&#x27;s look from the family plugin (FamilyStyle/FamilyPart from inir-hub), so a 3.x copy would drop Shima&#x27;s look. |
| modules/shared/background/widgets/weather/WeatherForecast.qml | outside port | shared | excluded: Held with Shima&#x27;s iris family at its iNiR 2.33 content until the Shima 3.x re-port: in 2.33 these modules draw the iris faces and style directly (import inir.modules.iris), while 3.x takes every family&#x27;s look from the family plugin (FamilyStyle/FamilyPart from inir-hub), so a 3.x copy would drop Shima&#x27;s look. |
| modules/shared/background/widgets/weather/WeatherWidget.qml | outside port | shared | excluded: Held with Shima&#x27;s iris family at its iNiR 2.33 content until the Shima 3.x re-port: in 2.33 these modules draw the iris faces and style directly (import inir.modules.iris), while 3.x takes every family&#x27;s look from the family plugin (FamilyStyle/FamilyPart from inir-hub), so a 3.x copy would drop Shima&#x27;s look. |
| modules/shared/bootGreeting/BootGreeting.qml | outside port | shared | outside port |
| modules/shared/lock/LockSurface.qml | outside port | shared | outside port |
| modules/shared/lock/LoginStage.qml | outside port | shared | outside port |
| modules/shared/overlay/recorder/Recorder.qml | outside port | shared | excluded: Held with Shima&#x27;s iris family at its iNiR 2.33 content until the Shima 3.x re-port: in 2.33 these modules draw the iris faces and style directly (import inir.modules.iris), while 3.x takes every family&#x27;s look from the family plugin (FamilyStyle/FamilyPart from inir-hub), so a 3.x copy would drop Shima&#x27;s look. |
| modules/shared/overview/OverviewDashboard.qml | outside port | shared | outside port |
| modules/shared/rest/RestWindow.qml | outside port | shared | outside port |
| scripts/lib/keyboard-backlight.sh | qml/inir/scripts/lib/keyboard-backlight.sh | shared | Ryoku adapter |
| sdata/lib/cli-binary.sh | outside port | shared | outside port |
| sdata/prebuilt.json | outside port | shared | outside port |
| services/Ai.qml | outside port | services | excluded: Not vendored in this baseline; see the reported diff before deciding to port it. |
| services/Booru.qml | qml/inir/services/Booru.qml | services | Ryoku adapter |
| services/Brightness.qml | qml/inir/services/Brightness.qml | services | Ryoku adapter |
| services/CompositorService.qml | qml/inir/services/CompositorService.qml | services | Ryoku adapter |
| services/Idle.qml | qml/inir/services/Idle.qml | services | Ryoku adapter |
| services/LyricsService.qml | qml/inir/services/LyricsService.qml | services | Ryoku adapter |
| services/MprisController.qml | qml/inir/services/MprisController.qml | services | Ryoku adapter |
| services/Network.qml | qml/inir/services/Network.qml | services | Ryoku adapter |
| services/NiriService.qml | outside port | services | excluded: Not vendored in this baseline; see the reported diff before deciding to port it. |
| services/Plugins.qml | qml/inir/services/Plugins.qml | services | Ryoku adapter |
| services/RecorderStatus.qml | qml/inir/services/RecorderStatus.qml | services | Ryoku adapter |
| services/Weather.qml | qml/inir/services/Weather.qml | services | Ryoku adapter |
| translations/ar_SA.json | outside port | shared | outside port |
| translations/de_DE.json | outside port | shared | outside port |

All 257 file changes are retained in `data/upstream/report.json`.

### Changed shortcut definitions

- services/Booru.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/Brightness.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/CompositorService.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/Idle.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/LyricsService.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/MprisController.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/Network.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/Weather.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- snowarch/inir-hub:families/iris/sidebar/IrisSidebar.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [62d837cc5b13](https://github.com/snowarch/iNiR/commit/62d837cc5b13ceac0cc9e36d685b3d9fc66bd739) — yeggis: refactor(notifications): drop the unused timeout key
- [2300014b9fac](https://github.com/snowarch/iNiR/commit/2300014b9fac8fb01032e928071c1e75d61b2cb7) — yeggis: fix(wallpaper): keep glass on the old image while decoding
- [d47a157cc22c](https://github.com/snowarch/iNiR/commit/d47a157cc22cfc000ca98419a121860748d39342) — alvarossantos: fix(niri-service): avoid re-maximizing when opening tiled windows
- [f92094b8b330](https://github.com/snowarch/iNiR/commit/f92094b8b330178d348275e92be6497d3871935a) — dxvid: fix(network): read live Wi-Fi RSSI for the signal icon
- [6c06d5acee93](https://github.com/snowarch/iNiR/commit/6c06d5acee9368f8389c68f02d839f89b0cff662) — snowarch: merge(config): retire the unused notification timeout
- [5ea7f6e9683a](https://github.com/snowarch/iNiR/commit/5ea7f6e9683a5a3c900d8749162b0e2db5f83de9) — snowarch: merge(glass): keep wallpaper texture until replacement
- [0f118d324c97](https://github.com/snowarch/iNiR/commit/0f118d324c97b07fecdc70205be3c028cd66f3d1) — snowarch: merge(tiling): honor compositor restore
- [f02d70850a25](https://github.com/snowarch/iNiR/commit/f02d70850a254fd16aab1f84cf5d4729928a3790) — snowarch: fix(media): follow resolved tracks through page changes
- [8d607ab91075](https://github.com/snowarch/iNiR/commit/8d607ab91075267c999583940d48972b679468c5) — snowarch: feat(rest): make playback visibility a shared choice
- [8f1c9682a5c1](https://github.com/snowarch/iNiR/commit/8f1c9682a5c135e963c96f276a9282c20a006dc4) — snowarch: fix(i18n): share the rest timeout label across families
- [d655d96bfedd](https://github.com/snowarch/iNiR/commit/d655d96bfedd33c50b394bebb1d97ebc21602fad) — snowarch: fix(audio): stop mixer updates invalidating themselves
- [9f277189bbed](https://github.com/snowarch/iNiR/commit/9f277189bbed5b09a4343616f47c4c2a98b9bef1) — snowarch: fix(plugins): seed hyphenated components at login
- [9a7406aafc94](https://github.com/snowarch/iNiR/commit/9a7406aafc941f0b019522bb36498a8cc3f86491) — snowarch: fix(setup): verify the first CLI against the base pin
- [1e561e5959b8](https://github.com/snowarch/iNiR/commit/1e561e5959b8623180cb1922854ba21288ff943a) — snowarch: perf(jay): publish window changes without fixed delays
- [6a8c695aa278](https://github.com/snowarch/iNiR/commit/6a8c695aa2782626e6b0f0e91823b88d9fd87a4f) — snowarch: build(runtime): pin all four verified releases
- [675a71689f95](https://github.com/snowarch/iNiR/commit/675a71689f95bc3e4ab310466a4637ea55398037) — yeggis: fix(background): no blur flash on wallpaper change
- [f023d5052c96](https://github.com/snowarch/iNiR/commit/f023d5052c96dd2d72c087d1a55bbea6719a5bfd) — yeggis: feat(wallpaper): crossfade glass to the new wallpaper
- [32bdae3f33df](https://github.com/snowarch/iNiR/commit/32bdae3f33dfe0178339b740a40191ee87f0fac7) — Qiiks: fix(persistent): serialize writes against save echoes
- [9b478fa4c1fa](https://github.com/snowarch/iNiR/commit/9b478fa4c1fa95a5f4938d179ac7d81a27775942) — Qiiks: feat(recorder): add native replay and advanced provider
- [bcdaf983cc0d](https://github.com/snowarch/iNiR/commit/bcdaf983cc0d8937092e3c98008f5b2eef98d365) — snowarch: fix(sddm): refine clocks, keyboard focus and blur
- [7978d1caa129](https://github.com/snowarch/iNiR/commit/7978d1caa1291e8586036469b1e9fd18290670b6) — snowarch: fix(idle): restore keyboard lighting after sleep
- [3e3e9a18a8b6](https://github.com/snowarch/iNiR/commit/3e3e9a18a8b6190aebe307667f766d613d66804e) — AbddallahRR: feat(gamemode): inhibit idle while game mode is active
- [0763bbdfa6b9](https://github.com/snowarch/iNiR/commit/0763bbdfa6b929de15e98507feb389635ebef84d) — Qiiks: docs(recorder): trim narrating comments
- [fe7da47b56b2](https://github.com/snowarch/iNiR/commit/fe7da47b56b2f39e203e100cd7a44260d98cf723) — snowarch: fix(weather): prefer Open-Meteo at local forecast time
- [5c34e3181bd0](https://github.com/snowarch/iNiR/commit/5c34e3181bd098e98790f56b6fc5127c25280db0) — snowarch: feat(weather): show precipitation chances in widgets
- [daa073d9dff2](https://github.com/snowarch/iNiR/commit/daa073d9dff2d979201139b098e4dfc023d8d1d7) — snowarch: fix(i18n): translate shared messages in all locales
- [db981a166062](https://github.com/snowarch/iNiR/commit/db981a166062ec634bb01eb411a062fd90ee046b) — snowarch: fix(i18n): refine login, monitor and time labels
- [af78561edb13](https://github.com/snowarch/iNiR/commit/af78561edb13c05d8aa83eb561fe8959e99f4298) — snowarch: merge(network): use live Wi-Fi readings (#394)
- [54116f419b17](https://github.com/snowarch/iNiR/commit/54116f419b176eaeffb49c2f5a8d3eb1ba48dc3a) — snowarch: merge(background): hold focus blur during changes
- [8d3fc487773f](https://github.com/snowarch/iNiR/commit/8d3fc487773ff8eaffddf944c2ac360bdf8ce7f3) — snowarch: merge(glass): blend wallpaper textures
- [bcded91ecc85](https://github.com/snowarch/iNiR/commit/bcded91ecc85c003b8fb33274dcc9b9188db7653) — snowarch: merge(idle): keep game inhibition session-only
- [61c8f1a49358](https://github.com/snowarch/iNiR/commit/61c8f1a49358ceaf8885a6f3ec5ff8a0a976a24d) — snowarch: fix(network): fall back when live RSSI is missing
- [881dba067b1c](https://github.com/snowarch/iNiR/commit/881dba067b1cb971b8d70fba52aa176db02fffe1) — snowarch: build(prebuilt): pin verified CLI 0.2.30 packages
- [fea3ee222995](https://github.com/snowarch/iNiR/commit/fea3ee2229953a724b621d14691178dde3d3e096) — snowarch: merge(recorder): add native instant replay
- [519af9909198](https://github.com/snowarch/iNiR/commit/519af99091988c91a1ccce14738ebcc2a4ed5eec) — snowarch: build(prebuilt): pin CLI 0.2.31 for instant replay
- [83be3df5f299](https://github.com/snowarch/inir-hub/commit/83be3df5f2990130e32c67dca756d9e257154c7e) — snowarch: feat(nihil): add the rest dial and idle controls
- [e31eff1411d7](https://github.com/snowarch/inir-hub/commit/e31eff1411d77188745cbbd0f8d1235906cd2e71) — snowarch: perf(ii): let the rest dial sleep between ticks
- [c7761d31c235](https://github.com/snowarch/inir-hub/commit/c7761d31c235819efd1e1adcac0597a9825281ee) — snowarch: feat(waffle): adapt rest media and clock rendering
- [39572925ac9e](https://github.com/snowarch/inir-hub/commit/39572925ac9e3e49053c5eacdc313c8d9be3e1f6) — snowarch: feat(iris): refine rest contrast and media controls
- [3d634b0795f1](https://github.com/snowarch/inir-hub/commit/3d634b0795f1c356b8758c678c20b99fac1a0d1c) — snowarch: merge(hub): integrate the accepted Rest Mode+ component
- [73bbc33a0f95](https://github.com/snowarch/inir-hub/commit/73bbc33a0f95482c250c458c34bf6ea7906d6835) — snowarch: chore(families): publish the rest screen updates
- [eb7f0a3dbd3c](https://github.com/snowarch/inir-hub/commit/eb7f0a3dbd3c7b7565de6ed9a689068d99eb71a2) — slop vibecoder: feat(rest-mode-plus): scroll through the lyrics (#82)
- [f89328ebe8ad](https://github.com/snowarch/inir-hub/commit/f89328ebe8ad3ced94185d5fd0fd755495e11444) — slop vibecoder: fix(rest-mode-plus): scroll the lyrics faster (#83)
- [3db0e7f73d9d](https://github.com/snowarch/inir-hub/commit/3db0e7f73d9d62d88b4553b9cc6d48958d18ec79) — Imperiumjervi: feat(components): add iNiR Cast 1.0.1 (address review: clean choices, native discovery, docs)
- [c89108de2679](https://github.com/snowarch/inir-hub/commit/c89108de267951bcc0658e46e8ba6481872d55d1) — slop vibecoder: fix(rest-mode-plus): don&#x27;t open over YouTube videos without lyrics (#87)
- [12587c44f764](https://github.com/snowarch/inir-hub/commit/12587c44f76441efe489a8289018e52000959ff6) — slop vibecoder: fix(rest-mode-plus): open over songs playing in a browser (#88)
- [639bb2337c9a](https://github.com/snowarch/inir-hub/commit/639bb2337c9aeb1e718f42aa3b88b83ffa564751) — snowarch: fix(ii): round fractional output sizes like niri
- [ea6d144fa9dd](https://github.com/snowarch/inir-hub/commit/ea6d144fa9dd86b1d36582fb3fb5025253063509) — moon-cross: feat(rest-mode-plus): lyrics for slowed and sped up songs
- [e9034027938d](https://github.com/snowarch/inir-hub/commit/e9034027938d70bcb12094f33323f954c8ecc7db) — snowarch: fix(ii): correct weather provider order in Settings
- [77872dcda17a](https://github.com/snowarch/inir-hub/commit/77872dcda17ab4a29b235a5293ff2d3db630accb) — snowarch: feat(weather): integrate rain chances across family faces
- [8aa1936e51ea](https://github.com/snowarch/inir-hub/commit/8aa1936e51eac05bec72c103844541aa6aabd5e7) — snowarch: fix(iris): include rain in the Settings greeting
- [c37d06681120](https://github.com/snowarch/inir-hub/commit/c37d0668112095d231d8b8eb0d572e253b4c6c48) — snowarch: fix(iris): hold sidebar peek and loader grace
- [a1d2ffaf5216](https://github.com/snowarch/inir-hub/commit/a1d2ffaf521674d3e724ef13a48ea190b65d6fd4) — snowarch: fix(ii): localize complete messages and durations
- [9f62eaf27b83](https://github.com/snowarch/inir-hub/commit/9f62eaf27b8366a9f0ecaf2d9fe9cba34306a317) — snowarch: fix(waffle): localize seconds and share monitor labels
- [ad12caccf08e](https://github.com/snowarch/inir-hub/commit/ad12caccf08e39dea9e2bb82e9e5cff47c484235) — snowarch: fix(ii): clarify mouse actions and translated labels
- [760bf085a668](https://github.com/snowarch/inir-hub/commit/760bf085a668d681c4fc34d710f6fc27b1c977d4) — snowarch: merge(hub): follow published Rest Mode+ updates
- [b50fe3e3b06b](https://github.com/snowarch/inir-hub/commit/b50fe3e3b06b103be21dff735a56bb9c6403d1a2) — snowarch: merge(hub): retain video editor file opening
- [ce5d4da09c4d](https://github.com/snowarch/inir-hub/commit/ce5d4da09c4d4ab6a013a9955624f8333b43d02c) — snowarch: merge(hub): sync lyrics for speed edits (#90)
- [fb5ce616a9c6](https://github.com/snowarch/inir-hub/commit/fb5ce616a9c695438db9179581d9e7c541088529) — snowarch: build(hub): advance weather and family packages
- [6b2b1c0eea41](https://github.com/snowarch/inir-hub/commit/6b2b1c0eea41b65a0c003fae80d17494382e3cfb) — snowarch: fix(lyrics): retain titles in caseless scripts
- [d5e189dc99aa](https://github.com/snowarch/inir-hub/commit/d5e189dc99aa0e929b285af3269bcc69179c489e) — snowarch: merge(cast): scope screen sharing to trusted sessions
- [98dac5492994](https://github.com/snowarch/inir-hub/commit/98dac5492994d2f89b30fca635bda78767573d50) — snowarch: fix(cast): use MJPEG when H.264 is unavailable
- [4083e6c67d6f](https://github.com/snowarch/inir-hub/commit/4083e6c67d6f78cd83f0f7bb64b356445487e7ea) — snowarch: fix(iris): keep Hyprland window blur even below 1x

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.

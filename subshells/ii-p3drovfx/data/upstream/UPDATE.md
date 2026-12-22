## Upstream update: ii-p3drovfx

- [P3DROVFX/ii-p3drovfx](https://github.com/P3DROVFX/ii-p3drovfx): [5272b25eab91 → 82c06d77ab2e](https://github.com/P3DROVFX/ii-p3drovfx/compare/5272b25eab915afa00b784141c96f902244b195f...82c06d77ab2eff703375b4a2f4e5a044f2729386)
- [end-4/rounded-polygon-qmljs](https://github.com/end-4/rounded-polygon-qmljs): [e31ec4cb4ebf → e31ec4cb4ebf](https://github.com/end-4/rounded-polygon-qmljs/compare/e31ec4cb4ebf6a46b267f5c42eabf6874916fa16...e31ec4cb4ebf6a46b267f5c42eabf6874916fa16)

Upstream is merged per file after the item's import transforms. A conflicting file keeps its previous local content and is listed below; the pin advances regardless. `build.py --check` fails until every conflict is resolved. No automatic merge or installation is enabled.

### Conflicts to resolve

Resolve each file by hand, then run `tools/upstream.py resolve ii-p3drovfx <file>`.

- [ ] qml/GlobalStates.qml (GlobalStates.qml): 58 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/SettingsWindow.qml (SettingsWindow.qml): overlapping upstream and local edits
- [ ] qml/apps/calculator.qml (apps/calculator.qml): 1 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/apps/calendar.qml (apps/calendar.qml): 1 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/apps/calendar/TimetableBlockGrab.qml (apps/calendar/TimetableBlockGrab.qml): removed or moved upstream but still listed in the Ryoku adapter qml/apps/calendar/qmldir; update both by hand
- [ ] qml/apps/calendar/TimetableCurrentTime.qml (apps/calendar/TimetableCurrentTime.qml): removed or moved upstream but still listed in the Ryoku adapter qml/apps/calendar/qmldir; update both by hand
- [ ] qml/apps/calendar/TimetableDayColumn.qml (apps/calendar/TimetableDayColumn.qml): removed or moved upstream but still listed in the Ryoku adapter qml/apps/calendar/qmldir; update both by hand
- [ ] qml/apps/calendar/TimetableEdgeGrab.qml (apps/calendar/TimetableEdgeGrab.qml): removed or moved upstream but still listed in the Ryoku adapter qml/apps/calendar/qmldir; update both by hand
- [ ] qml/apps/calendar/TimetableGesture.qml (apps/calendar/TimetableGesture.qml): removed or moved upstream but still listed in the Ryoku adapter qml/apps/calendar/qmldir; update both by hand
- [ ] qml/apps/calendar/TimetableGestureLayer.qml (apps/calendar/TimetableGestureLayer.qml): removed or moved upstream but still listed in the Ryoku adapter qml/apps/calendar/qmldir; update both by hand
- [ ] qml/apps/calendar/TimetableGrid.qml (apps/calendar/TimetableGrid.qml): not allowed by the store&#x27;s checks: repeating 16 ms Timer whose running (root.selection !== null) is not bound to visibility or activity; gate it on visibility or activity, or list {&quot;item&quot;: &quot;subshells/ii-p3drovfx&quot;, &quot;check&quot;: &quot;timer&quot;, &quot;file&quot;: &quot;qml/apps/calendar/TimetableGrid.qml&quot;, &quot;key&quot;: &quot;Timer@​1&quot;} with a reason in tools/behaviour-allowlist.json (Timer Timer@​1)
- [ ] qml/apps/calendar/TimetableTimeColumn.qml (apps/calendar/TimetableTimeColumn.qml): removed or moved upstream but still listed in the Ryoku adapter qml/apps/calendar/qmldir; update both by hand
- [ ] qml/apps/clock.qml (apps/clock.qml): 1 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/apps/email.qml (apps/email.qml): 1 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/apps/filemanager.qml (apps/filemanager.qml): 1 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/apps/gallery.qml (apps/gallery.qml): 1 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/apps/modules/common/draw/DrawCanvas.qml (apps/modules/common/draw/DrawCanvas.qml): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/modules/common/draw/DrawCanvas.qml
- [ ] qml/apps/modules/common/draw/DrawSurface.qml (apps/modules/common/draw/DrawSurface.qml): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/modules/common/draw/DrawSurface.qml
- [ ] qml/apps/modules/common/draw/StrokeGeometry.js (apps/modules/common/draw/StrokeGeometry.js): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/modules/common/draw/StrokeGeometry.js
- [ ] qml/apps/notes.qml (apps/notes.qml): 1 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/apps/notes/UsageActivityHeatmap.qml (apps/notes/UsageActivityHeatmap.qml): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/notes/UsageActivityHeatmap.qml
- [ ] qml/apps/services/Ai.qml (apps/services/Ai.qml): overlapping upstream and local edits
- [ ] qml/apps/services/CalculatorService.qml (apps/services/CalculatorService.qml): not allowed by the store&#x27;s checks: calls hyprland directly (hyprctl); declare requires.windowManager = &quot;hyprland&quot;, gate the part that reaches it on hyprland and list the file in its paths, use the Wm facade, or gate the call on the running compositor and list {&quot;item&quot;: &quot;subshells/ii-p3drovfx&quot;, &quot;check&quot;: &quot;compositor&quot;, &quot;file&quot;: &quot;qml/apps/services/CalculatorService.qml&quot;, &quot;key&quot;: &quot;hyprland&quot;} with a reason in tools/behaviour-allowlist.json
- [ ] qml/apps/services/EmailService.qml (apps/services/EmailService.qml): 1 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/apps/services/FileManagerService.qml (apps/services/FileManagerService.qml): overlapping upstream and local edits
- [ ] qml/apps/services/LatexRenderer.qml (apps/services/LatexRenderer.qml): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/services/LatexRenderer.qml
- [ ] qml/apps/services/NotesService.qml (apps/services/NotesService.qml): overlapping upstream and local edits
- [ ] qml/apps/services/SpacesService.qml (apps/services/SpacesService.qml): not allowed by the store&#x27;s checks: &#x27;../modules/common/functions/SpaceLogic.js&#x27; may load one of qml/modules/common/functions/SpaceLogic.js, which part &#x27;bar&#x27; does not hold; declare it with the row&#x27;s include, [shell] barInclude or [shell] shared
- [ ] qml/apps/services/VitalsTypes.qml (apps/services/VitalsTypes.qml): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/services/VitalsTypes.qml
- [ ] qml/apps/services/ai/AiTypingIndicator.qml (apps/services/ai/AiTypingIndicator.qml): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/services/ai/AiTypingIndicator.qml
- [ ] qml/apps/services/notes/NotesDocument.js (apps/services/notes/NotesDocument.js): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/services/notes/NotesDocument.js
- [ ] qml/apps/services/notes/NotesDocumentFile.qml (apps/services/notes/NotesDocumentFile.qml): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/services/notes/NotesDocumentFile.qml
- [ ] qml/apps/services/notes/NotesLinkPreview.qml (apps/services/notes/NotesLinkPreview.qml): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/services/notes/NotesLinkPreview.qml
- [ ] qml/apps/services/notes/NotesMarkdown.js (apps/services/notes/NotesMarkdown.js): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/services/notes/NotesMarkdown.js
- [ ] qml/apps/services/notes/NotesMigration.js (apps/services/notes/NotesMigration.js): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/services/notes/NotesMigration.js
- [ ] qml/apps/services/notes/NotesRevisions.qml (apps/services/notes/NotesRevisions.qml): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/services/notes/NotesRevisions.qml
- [ ] qml/apps/services/notes/NotesSearchIndex.js (apps/services/notes/NotesSearchIndex.js): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/services/notes/NotesSearchIndex.js
- [ ] qml/apps/services/notes/NotesShortcuts.js (apps/services/notes/NotesShortcuts.js): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/services/notes/NotesShortcuts.js
- [ ] qml/apps/services/notes/NotesStore.qml (apps/services/notes/NotesStore.qml): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/services/notes/NotesStore.qml
- [ ] qml/apps/services/notes/NotesTemplates.js (apps/services/notes/NotesTemplates.js): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/services/notes/NotesTemplates.js
- [ ] qml/apps/services/vitals (apps/services/vitals): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/services/vitals
- [ ] qml/apps/settingsApp/.active-branch (apps/settingsApp/.active-branch): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/settingsApp/.active-branch
- [ ] qml/apps/settingsApp/.active-commit (apps/settingsApp/.active-commit): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/settingsApp/.active-commit
- [ ] qml/apps/settingsApp/.active-fork (apps/settingsApp/.active-fork): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/settingsApp/.active-fork
- [ ] qml/apps/settingsApp/CONTRIBUTORS.json (apps/settingsApp/CONTRIBUTORS.json): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/settingsApp/CONTRIBUTORS.json
- [ ] qml/apps/settingsApp/SettingsSession.qml (apps/settingsApp/SettingsSession.qml): 1 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/apps/settingsApp/SettingsWindow.qml (apps/settingsApp/SettingsWindow.qml): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/settingsApp/SettingsWindow.qml
- [ ] qml/apps/settingsApp/assets (apps/settingsApp/assets): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/settingsApp/assets
- [ ] qml/apps/settingsApp/defaults (apps/settingsApp/defaults): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/settingsApp/defaults
- [ ] qml/apps/settingsApp/modules (apps/settingsApp/modules): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/settingsApp/modules
- [ ] qml/apps/settingsApp/scripts (apps/settingsApp/scripts): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/settingsApp/scripts
- [ ] qml/apps/settingsApp/services (apps/settingsApp/services): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/settingsApp/services
- [ ] qml/apps/settingsApp/translations (apps/settingsApp/translations): Mapped upstream symlink/submodule refused: dots/.config/quickshell/ii/apps/settingsApp/translations
- [ ] qml/apps/texteditor.qml (apps/texteditor.qml): 1 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/apps/texteditor/editor/TeHighlighterBridge.qml (apps/texteditor/editor/TeHighlighterBridge.qml): not allowed by the store&#x27;s checks: QML module &#x27;TextEditorHighlighter&#x27; is not a platform module, a folder under one of [shell] modules, or listed in requires.qmlModules
- [ ] qml/apps/vitals.qml (apps/vitals.qml): 1 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/apps/weather.qml (apps/weather.qml): 1 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/modules/common/Appearance.qml (modules/common/Appearance.qml): overlapping upstream and local edits
- [ ] qml/modules/common/DevToolsRegistry.qml (modules/common/DevToolsRegistry.qml): overlapping upstream and local edits
- [ ] qml/modules/common/PanelSchedule.qml (modules/common/PanelSchedule.qml): not allowed by the store&#x27;s checks: repeating 8 ms Timer whose running (!root.hold &amp;&amp; root.canGrant) is not bound to visibility or activity; gate it on visibility or activity, or list {&quot;item&quot;: &quot;subshells/ii-p3drovfx&quot;, &quot;check&quot;: &quot;timer&quot;, &quot;file&quot;: &quot;qml/modules/common/PanelSchedule.qml&quot;, &quot;key&quot;: &quot;Timer@​3&quot;} with a reason in tools/behaviour-allowlist.json (Timer Timer@​3)
- All 189 conflicts are retained in `data/upstream/report.json`.

### To fix before this can merge

`build.py --check` fails until these are gone.

- [ ] subshells/ii-p3drovfx/data/scripts/ai/settings_source_index.json: source files changed; regenerate with python3 data/scripts/ai/ai_settings_index.py compile

### Warnings

- Upstream changed the source of Ryoku adapter qml/modules/common/functions/Session.qml: modules/common/functions/Session.qml (Session actions go through Ryoku&#x27;s SessionActions instead of systemctl, loginctl, hyprlock and pkill.)

### Adopted upstream files

- qml/apps/modules/common/PanelSchedule.qml
- qml/apps/music/INVENTORY.md
- qml/apps/music/MusicBackend.qml
- qml/apps/music/MusicCatalogIndex.qml
- qml/apps/music/MusicHandoff.qml
- qml/apps/music/MusicHomeFeed.qml
- qml/apps/music/MusicIntegrations.qml
- qml/apps/music/MusicLyricsTranslation.qml
- qml/apps/music/MusicMpris.qml
- qml/apps/music/MusicNav.qml
- qml/apps/music/MusicPlayer.qml
- qml/apps/music/MusicQuery.qml
- qml/apps/music/MusicQueueLogic.js
- qml/apps/music/MusicSelection.qml
- qml/apps/music/MusicSessionHelpers.js
- qml/apps/music/MusicSources.qml
- qml/apps/music/MusicSpectrum.qml
- qml/apps/music/MusicStats.qml
- qml/apps/music/MusicStatsLogic.js
- qml/apps/music/MusicStore.qml
- qml/apps/music/MusicStyle.qml
- qml/apps/music/MusicSwap.qml
- qml/apps/music/blocks/HomeArtistCard.qml
- qml/apps/music/blocks/HomeArtistShapes.qml
- qml/apps/music/blocks/HomeBecause.qml
- qml/apps/music/blocks/HomeBento.qml
- qml/apps/music/blocks/HomeCarousel.qml
- qml/apps/music/blocks/HomeChart.qml
- qml/apps/music/blocks/HomeCoverCard.qml
- qml/apps/music/blocks/HomeFeedBlock.qml
- qml/apps/music/blocks/HomeGenreBand.qml
- qml/apps/music/blocks/HomeHead.qml
- qml/apps/music/blocks/HomePosters.qml
- qml/apps/music/blocks/HomeScenePhoto.qml
- qml/apps/music/blocks/HomeStrip.qml
- qml/apps/music/blocks/HomeWideShelf.qml
- qml/apps/music/blocks/ImmersiveContinueRow.qml
- qml/apps/music/blocks/ImmersiveHero.qml
- qml/apps/music/blocks/ImmersiveMixRow.qml
- qml/apps/music/blocks/ImmersiveRecapStatsRow.qml
- All 311 adopted files are retained in `data/upstream/report.json`.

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
| GlobalStates.qml | qml/GlobalStates.qml | shared | shortcut review |
| apps/calendar/EventSidebar.qml | qml/apps/calendar/EventSidebar.qml | bar | merged; local changes preserved |
| apps/modules/common/Config.qml | qml/apps/modules/common/Config.qml | shared | merged; local changes preserved |
| apps/modules/common/Directories.qml | qml/apps/modules/common/Directories.qml | shared | merged; local changes preserved |
| apps/modules/common/PanelSchedule.qml | qml/apps/modules/common/PanelSchedule.qml | shared | adopted |
| apps/modules/common/utils | qml/apps/modules/common/utils | shared | manual review |
| apps/music.qml | qml/apps/music.qml | shared | shortcut review |
| apps/music/INVENTORY.md | qml/apps/music/INVENTORY.md | shared | adopted |
| apps/music/MusicBackend.qml | qml/apps/music/MusicBackend.qml | shared | adopted |
| apps/music/MusicCatalogIndex.qml | qml/apps/music/MusicCatalogIndex.qml | shared | adopted |
| apps/music/MusicHandoff.qml | qml/apps/music/MusicHandoff.qml | shared | adopted |
| apps/music/MusicHomeFeed.qml | qml/apps/music/MusicHomeFeed.qml | shared | adopted |
| apps/music/MusicIntegrations.qml | qml/apps/music/MusicIntegrations.qml | shared | adopted |
| apps/music/MusicLyricsTranslation.qml | qml/apps/music/MusicLyricsTranslation.qml | shared | adopted |
| apps/music/MusicMpris.qml | qml/apps/music/MusicMpris.qml | shared | adopted |
| apps/music/MusicNav.qml | qml/apps/music/MusicNav.qml | shared | adopted |
| apps/music/MusicPlayer.qml | qml/apps/music/MusicPlayer.qml | shared | adopted |
| apps/music/MusicQuery.qml | qml/apps/music/MusicQuery.qml | shared | adopted |
| apps/music/MusicQueueLogic.js | qml/apps/music/MusicQueueLogic.js | shared | adopted |
| apps/music/MusicSelection.qml | qml/apps/music/MusicSelection.qml | shared | adopted |
| apps/music/MusicSessionHelpers.js | qml/apps/music/MusicSessionHelpers.js | shared | adopted |
| apps/music/MusicSources.qml | qml/apps/music/MusicSources.qml | shared | adopted |
| apps/music/MusicSpectrum.qml | qml/apps/music/MusicSpectrum.qml | shared | adopted |
| apps/music/MusicStats.qml | qml/apps/music/MusicStats.qml | shared | adopted |
| apps/music/MusicStatsLogic.js | qml/apps/music/MusicStatsLogic.js | shared | adopted |
| apps/music/MusicStore.qml | qml/apps/music/MusicStore.qml | shared | adopted |
| apps/music/MusicStyle.qml | qml/apps/music/MusicStyle.qml | shared | adopted |
| apps/music/MusicSwap.qml | qml/apps/music/MusicSwap.qml | shared | adopted |
| apps/music/blocks/HomeArtistCard.qml | qml/apps/music/blocks/HomeArtistCard.qml | shared | adopted |
| apps/music/blocks/HomeArtistShapes.qml | qml/apps/music/blocks/HomeArtistShapes.qml | shared | adopted |
| apps/music/blocks/HomeBecause.qml | qml/apps/music/blocks/HomeBecause.qml | shared | adopted |
| apps/music/blocks/HomeBento.qml | qml/apps/music/blocks/HomeBento.qml | shared | adopted |
| apps/music/blocks/HomeCarousel.qml | qml/apps/music/blocks/HomeCarousel.qml | shared | adopted |
| apps/music/blocks/HomeChart.qml | qml/apps/music/blocks/HomeChart.qml | shared | adopted |
| apps/music/blocks/HomeCoverCard.qml | qml/apps/music/blocks/HomeCoverCard.qml | shared | adopted |
| apps/music/blocks/HomeFeedBlock.qml | qml/apps/music/blocks/HomeFeedBlock.qml | shared | adopted |
| apps/music/blocks/HomeGenreBand.qml | qml/apps/music/blocks/HomeGenreBand.qml | shared | adopted |
| apps/music/blocks/HomeHead.qml | qml/apps/music/blocks/HomeHead.qml | shared | adopted |
| apps/music/blocks/HomePosters.qml | qml/apps/music/blocks/HomePosters.qml | shared | adopted |
| apps/music/blocks/HomeScenePhoto.qml | qml/apps/music/blocks/HomeScenePhoto.qml | shared | adopted |
| apps/music/blocks/HomeStrip.qml | qml/apps/music/blocks/HomeStrip.qml | shared | adopted |
| apps/music/blocks/HomeWideShelf.qml | qml/apps/music/blocks/HomeWideShelf.qml | shared | adopted |
| apps/music/blocks/ImmersiveContinueRow.qml | qml/apps/music/blocks/ImmersiveContinueRow.qml | shared | adopted |
| apps/music/blocks/ImmersiveHero.qml | qml/apps/music/blocks/ImmersiveHero.qml | shared | adopted |
| apps/music/blocks/ImmersiveMixRow.qml | qml/apps/music/blocks/ImmersiveMixRow.qml | shared | adopted |

All 438 file changes are retained in `data/upstream/report.json`.

### Changed shortcut definitions

- GlobalStates.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- apps/music.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- apps/music/chrome/MusicShell.qml: 21 added/changed, 0 removed/changed definitions, listed in the report.
- modules/ii/cheatsheet/CheatsheetWorkspaces.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/AppSearch.qml: 9 added/changed, 0 removed/changed definitions, listed in the report.
- services/EasyEffects.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- apps/calculator.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- apps/camera.qml: 18 added/changed, 0 removed/changed definitions, listed in the report.
- apps/notes.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- apps/settingsApp/SettingsSession.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- apps/texteditor.qml: 38 added/changed, 0 removed/changed definitions, listed in the report.
- apps/vitals.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- apps/weather.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- modules/ii/cheatsheet/CheatsheetController.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- services/SpaceSessions.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- services/WorkspaceHomes.qml: 2 added/changed, 0 removed/changed definitions, listed in the report.
- services/maintenance/QuickshellRebuild.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [d50b54073b9c](https://github.com/P3DROVFX/ii-p3drovfx/commit/d50b54073b9c83e1242915a2bbfaf6b0bf2d05e7) — P3DROVFX: feat(apps): add music app to the shell, first part
- [fbb092883d6f](https://github.com/P3DROVFX/ii-p3drovfx/commit/fbb092883d6fdea4214f1c5b7fbb9604d7ab782b) — P3DROVFX: feat(music): integrate Discord Rich Presence, Last.fm and MPRIS
- [886b22a663f7](https://github.com/P3DROVFX/ii-p3drovfx/commit/886b22a663f76ae437588eac9272139b4e77f541) — P3DROVFX: Merge origin/dev into codex/ii-music
- [2ff34ad3c060](https://github.com/P3DROVFX/ii-p3drovfx/commit/2ff34ad3c06060e8848bdf54124beb32825d2cbc) — P3DROVFX: feat(ii-music): phase 3 of ii music
- [985ac79d36f0](https://github.com/P3DROVFX/ii-p3drovfx/commit/985ac79d36f0b51009139e41b523a9a79ff05737) — Gishankrishka: Add tests for list_user_widgets, portal_pick and image_picker
- [92a89a132388](https://github.com/P3DROVFX/ii-p3drovfx/commit/92a89a132388494e0658a90d3bbffc0dcd200c18) — P3DROVFX: feat(ii-music): phase 4 of ii music
- [f7a98c14d1ed](https://github.com/P3DROVFX/ii-p3drovfx/commit/f7a98c14d1ed98d0e5648f66f2f8c5797242f2ca) — Scrimas: fix(battery): tell a held charge limit by charge power, not the state label
- [896a6d10b1cf](https://github.com/P3DROVFX/ii-p3drovfx/commit/896a6d10b1cfcf4dcf5bbd79781de88e682e9657) — Scrimas: i18n(battery): add charging-on-hold strings
- [d230721a204e](https://github.com/P3DROVFX/ii-p3drovfx/commit/d230721a204ec9e7031ad1f5ceae41644285a130) — Pedro Lucas: Merge pull request #224 from Gishankrishka/test/helper-script-coverage
- [b8e9d8b562af](https://github.com/P3DROVFX/ii-p3drovfx/commit/b8e9d8b562af641c256df0661b75abed93781eab) — Berupor: fix: import the modules of singletons used without one
- [7afb4e2bb5cf](https://github.com/P3DROVFX/ii-p3drovfx/commit/7afb4e2bb5cf78894789376ef79f02ecaa89e21a) — Pedro Lucas: Merge pull request #227 from Berupor/fix/missing-qs-imports
- [614aa512b558](https://github.com/P3DROVFX/ii-p3drovfx/commit/614aa512b558883116d0ac7fb74c44f96c703735) — P3DROVFX: feat(ii-music): phase 5 of ii music
- [cbf9cc9b571d](https://github.com/P3DROVFX/ii-p3drovfx/commit/cbf9cc9b571d0cc81e41df51969f0fab0228557d) — P3DROVFX: Merge branch &#x27;codex/ii-music&#x27; into dev
- [7e91a11ce35e](https://github.com/P3DROVFX/ii-p3drovfx/commit/7e91a11ce35e4c62af9e9c0cd82f166e86db5ddb) — P3DROVFX: fix(ii-music): fix some bugs and polish to release
- [82c06d77ab2e](https://github.com/P3DROVFX/ii-p3drovfx/commit/82c06d77ab2eff703375b4a2f4e5a044f2729386) — Scrimas: fix(search): launcher stayed blank until a shell restart

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.

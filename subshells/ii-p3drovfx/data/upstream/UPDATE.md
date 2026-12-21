## Upstream update: ii-p3drovfx

- [P3DROVFX/ii-p3drovfx](https://github.com/P3DROVFX/ii-p3drovfx): [117c2cca1db1 → 5272b25eab91](https://github.com/P3DROVFX/ii-p3drovfx/compare/117c2cca1db143bfbccdaf6ec2e98c3ffb316761...5272b25eab915afa00b784141c96f902244b195f)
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
- All 156 conflicts are retained in `data/upstream/report.json`.

### To fix before this can merge

`build.py --check` fails until these are gone.

- [ ] subshells/ii-p3drovfx/data/scripts/ai/settings_source_index.json: source files changed; regenerate with python3 data/scripts/ai/ai_settings_index.py compile

### Adopted upstream files

- qml/modules/settings/configs/network/NetworkInfoGrid.qml
- qml/modules/settings/configs/network/NetworkListPane.qml
- qml/modules/settings/configs/network/NetworkMainPane.qml
- qml/modules/settings/configs/sections/NetworkTogglesSection.qml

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
| SettingsWindow.qml | qml/SettingsWindow.qml | settings | conflict |
| modules/common/SettingsPageRegistry.qml | qml/modules/common/SettingsPageRegistry.qml | settings | conflict |
| modules/settings/configs/NetworkConfig.qml | qml/modules/settings/configs/NetworkConfig.qml | settings | merged; local changes preserved |
| modules/settings/configs/network/BluetoothDeviceActions.qml | qml/modules/settings/configs/network/BluetoothDeviceActions.qml | settings | merged; local changes preserved |
| modules/settings/configs/network/BluetoothTab.qml | qml/modules/settings/configs/network/BluetoothTab.qml | settings | merged; local changes preserved |
| modules/settings/configs/network/HotspotTab.qml | qml/modules/settings/configs/network/HotspotTab.qml | settings | merged; local changes preserved |
| modules/settings/configs/network/NetworkInfoGrid.qml | qml/modules/settings/configs/network/NetworkInfoGrid.qml | settings | adopted |
| modules/settings/configs/network/NetworkListPane.qml | qml/modules/settings/configs/network/NetworkListPane.qml | settings | adopted |
| modules/settings/configs/network/NetworkMainPane.qml | qml/modules/settings/configs/network/NetworkMainPane.qml | settings | adopted |
| modules/settings/configs/network/SavedNetworkRow.qml | qml/modules/settings/configs/network/SavedNetworkRow.qml | settings | merged; local changes preserved |
| modules/settings/configs/network/WifiNetworkRow.qml | qml/modules/settings/configs/network/WifiNetworkRow.qml | settings | merged; local changes preserved |
| modules/settings/configs/network/WifiProfileEditor.qml | qml/modules/settings/configs/network/WifiProfileEditor.qml | settings | merged; local changes preserved |
| modules/settings/configs/network/WifiTab.qml | qml/modules/settings/configs/network/WifiTab.qml | settings | merged; local changes preserved |
| modules/settings/configs/network/WiredProfileEditor.qml | qml/modules/settings/configs/network/WiredProfileEditor.qml | settings | merged; local changes preserved |
| modules/settings/configs/network/WiredTab.qml | qml/modules/settings/configs/network/WiredTab.qml | settings | merged; local changes preserved |
| modules/settings/configs/network/qmldir | outside port | settings | excluded: Upstream&#x27;s qmldir files name qs.* modules; the item writes its own (adapters qml/**/qmldir). |
| modules/settings/configs/sections/NetworkTogglesSection.qml | qml/modules/settings/configs/sections/NetworkTogglesSection.qml | settings | adopted |
| modules/settings/configs/sounds/SoundPaneAction.qml | qml/modules/settings/configs/sounds/SoundPaneAction.qml | settings | merged; local changes preserved |
| services/NetworkProfiles.qml | qml/services/NetworkProfiles.qml | services | merged; local changes preserved |
| translations/en_US.json | qml/translations/en_US.json | shared | merged; local changes preserved |
| translations/pt_BR.json | qml/translations/pt_BR.json | shared | merged; local changes preserved |
| apps/calculator.qml | qml/apps/calculator.qml | shared | conflict |
| apps/calendar/TimetableGrid.qml | qml/apps/calendar/TimetableGrid.qml | shared | conflict |
| apps/camera.qml | qml/apps/camera.qml | shared | conflict |
| apps/camera/CameraStore.qml | qml/apps/camera/CameraStore.qml | shared | conflict |
| apps/notes.qml | qml/apps/notes.qml | shared | conflict |
| apps/services/CalculatorService.qml | qml/apps/services/CalculatorService.qml | services | conflict |
| apps/services/SpacesService.qml | qml/apps/services/SpacesService.qml | services | conflict |
| apps/settingsApp/SettingsSession.qml | qml/apps/settingsApp/SettingsSession.qml | settings | conflict |
| apps/texteditor.qml | qml/apps/texteditor.qml | shared | conflict |
| apps/texteditor/editor/TeHighlighterBridge.qml | qml/apps/texteditor/editor/TeHighlighterBridge.qml | shared | conflict |
| apps/vitals.qml | qml/apps/vitals.qml | shared | conflict |
| apps/weather.qml | qml/apps/weather.qml | shared | conflict |
| modules/ii/cheatsheet/CheatsheetController.qml | qml/modules/ii/cheatsheet/CheatsheetController.qml | shared | conflict |
| modules/ii/dynamicIsland/styles/notch/resting/RestingPhoneCallSlot.qml | qml/modules/ii/dynamicIsland/styles/notch/resting/RestingPhoneCallSlot.qml | shared | conflict |
| services/SpaceSessions.qml | qml/services/SpaceSessions.qml | services | conflict |
| services/WorkspaceHomes.qml | qml/services/WorkspaceHomes.qml | services | conflict |
| services/maintenance/QuickshellRebuild.qml | qml/services/maintenance/QuickshellRebuild.qml | services | conflict |

### Changed shortcut definitions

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

- [a11ca4a9273e](https://github.com/P3DROVFX/ii-p3drovfx/commit/a11ca4a9273e62d13908ba24d241bd1d5d7a1696) — Scrimas: feat(settings): redesign Network in Material 3 Expressive
- [d75df6e24a6d](https://github.com/P3DROVFX/ii-p3drovfx/commit/d75df6e24a6d3ce70bf6acd89e12b6c02ada7467) — Scrimas: feat(settings): M3E profile editors and searchable network toggles
- [b4edd33e8c9e](https://github.com/P3DROVFX/ii-p3drovfx/commit/b4edd33e8c9ef74cb88fc14b5681f5aa02b48857) — Scrimas: feat(network): Save only when a profile changed; Forget in the editors
- [9342f022441e](https://github.com/P3DROVFX/ii-p3drovfx/commit/9342f022441e29e51cf57d55cfe3a61af2f24e93) — Scrimas: fix(settings): keep deep-linked items in view while the page fills in
- [f964b5d222da](https://github.com/P3DROVFX/ii-p3drovfx/commit/f964b5d222da72a6f4013c1a02c046357feaa82e) — Scrimas: fix(bluetooth): stop the Settings scan after 30 seconds
- [a514dde5850e](https://github.com/P3DROVFX/ii-p3drovfx/commit/a514dde5850e07855dbaba982d7dd297b1bd0b80) — Scrimas: i18n(network): add missing Hotspot and Wi-Fi row strings
- [879d4125a622](https://github.com/P3DROVFX/ii-p3drovfx/commit/879d4125a6224c434472c92e6dc8c841ed3ef4c1) — Scrimas: fix(network): hero lost its details for good after a brief gap
- [5272b25eab91](https://github.com/P3DROVFX/ii-p3drovfx/commit/5272b25eab915afa00b784141c96f902244b195f) — Scrimas: fix(network): singular for one network or device in range

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.

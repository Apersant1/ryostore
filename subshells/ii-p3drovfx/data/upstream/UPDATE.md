## Upstream update: ii-p3drovfx

- [P3DROVFX/ii-p3drovfx](https://github.com/P3DROVFX/ii-p3drovfx): [b91c7a30ab49 → 03ade66922f6](https://github.com/P3DROVFX/ii-p3drovfx/compare/b91c7a30ab4931bbc1da22401331000387c996a7...03ade66922f6a0144de472cf92e91a7e0951706d)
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
- All 151 conflicts are retained in `data/upstream/report.json`.

### To fix before this can merge

`build.py --check` fails until these are gone.

- [ ] subshells/ii-p3drovfx/data/scripts/ai/settings_source_index.json: source files changed; regenerate with python3 data/scripts/ai/ai_settings_index.py compile

### Adopted upstream files

- qml/apps/camera/CameraAppBar.qml
- qml/apps/camera/CameraDock.qml
- qml/apps/camera/CameraEmptyState.qml
- qml/apps/camera/CameraFilterStrip.qml
- qml/apps/camera/CameraInfoPills.qml
- qml/apps/camera/CameraPhoneBridge.qml
- qml/apps/camera/CameraQuickBar.qml
- qml/apps/camera/CameraSettingsSheet.qml
- qml/apps/camera/CameraStyle.qml
- qml/apps/camera/CameraViewfinder.qml
- qml/apps/camera/CameraZoomPill.qml
- qml/apps/camera/INVENTORY.md
- qml/apps/camera/components/CamButton.qml
- qml/apps/camera/components/CamChip.qml
- qml/apps/camera/components/CamDeviceRow.qml
- qml/apps/camera/components/CamFilterTile.qml
- qml/apps/camera/components/CamIconButton.qml
- qml/apps/camera/components/CamModeGroup.qml
- qml/apps/camera/components/CamQuickToggle.qml
- qml/apps/camera/components/CamShutter.qml
- qml/apps/camera/components/CamStatusPill.qml
- qml/apps/camera/components/CamToggleRow.qml
- qml/apps/camera/components/CamZoomSlider.qml
- qml/assets/icons/ii-camera-symbolic.svg
- qml/assets/icons/ii-camera.svg
- qml/modules/ii/dynamicIsland/bubble/glances/ProgressGlance.qml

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
| apps/camera.qml | qml/apps/camera.qml | shared | shortcut review |
| apps/camera/CameraAppBar.qml | qml/apps/camera/CameraAppBar.qml | bar | adopted |
| apps/camera/CameraDock.qml | qml/apps/camera/CameraDock.qml | dock | adopted |
| apps/camera/CameraEmptyState.qml | qml/apps/camera/CameraEmptyState.qml | shared | adopted |
| apps/camera/CameraFilterStrip.qml | qml/apps/camera/CameraFilterStrip.qml | shared | adopted |
| apps/camera/CameraInfoPills.qml | qml/apps/camera/CameraInfoPills.qml | shared | adopted |
| apps/camera/CameraPhoneBridge.qml | qml/apps/camera/CameraPhoneBridge.qml | shared | adopted |
| apps/camera/CameraQuickBar.qml | qml/apps/camera/CameraQuickBar.qml | bar | adopted |
| apps/camera/CameraSettingsSheet.qml | qml/apps/camera/CameraSettingsSheet.qml | settings | adopted |
| apps/camera/CameraStore.qml | qml/apps/camera/CameraStore.qml | shared | conflict |
| apps/camera/CameraStyle.qml | qml/apps/camera/CameraStyle.qml | shared | adopted |
| apps/camera/CameraViewfinder.qml | qml/apps/camera/CameraViewfinder.qml | shared | adopted |
| apps/camera/CameraZoomPill.qml | qml/apps/camera/CameraZoomPill.qml | shared | adopted |
| apps/camera/INVENTORY.md | qml/apps/camera/INVENTORY.md | shared | adopted |
| apps/camera/components/CamButton.qml | qml/apps/camera/components/CamButton.qml | shared | adopted |
| apps/camera/components/CamChip.qml | qml/apps/camera/components/CamChip.qml | shared | adopted |
| apps/camera/components/CamDeviceRow.qml | qml/apps/camera/components/CamDeviceRow.qml | shared | adopted |
| apps/camera/components/CamFilterTile.qml | qml/apps/camera/components/CamFilterTile.qml | shared | adopted |
| apps/camera/components/CamIconButton.qml | qml/apps/camera/components/CamIconButton.qml | shared | adopted |
| apps/camera/components/CamModeGroup.qml | qml/apps/camera/components/CamModeGroup.qml | shared | adopted |
| apps/camera/components/CamQuickToggle.qml | qml/apps/camera/components/CamQuickToggle.qml | shared | adopted |
| apps/camera/components/CamShutter.qml | qml/apps/camera/components/CamShutter.qml | shared | adopted |
| apps/camera/components/CamStatusPill.qml | qml/apps/camera/components/CamStatusPill.qml | shared | adopted |
| apps/camera/components/CamToggleRow.qml | qml/apps/camera/components/CamToggleRow.qml | shared | adopted |
| apps/camera/components/CamZoomSlider.qml | qml/apps/camera/components/CamZoomSlider.qml | shared | adopted |
| apps/camera/components/qmldir | outside port | shared | excluded: Upstream&#x27;s qmldir files name qs.* modules; the item writes its own (adapters qml/**/qmldir). |
| apps/camera/qmldir | outside port | shared | excluded: Upstream&#x27;s qmldir files name qs.* modules; the item writes its own (adapters qml/**/qmldir). |
| apps/filemanager/chrome/ConnectServerSheet.qml | qml/apps/filemanager/chrome/ConnectServerSheet.qml | shared | merged; local changes preserved |
| apps/settingsApp/GlobalStates.qml | qml/apps/settingsApp/GlobalStates.qml | settings | merged; local changes preserved |
| assets/icons/ii-camera-symbolic.svg | qml/assets/icons/ii-camera-symbolic.svg | shared | adopted |
| assets/icons/ii-camera.svg | qml/assets/icons/ii-camera.svg | shared | adopted |
| modules/common/Config.qml | qml/modules/common/Config.qml | shared | merged; local changes preserved |
| modules/common/ShellActionRegistry.qml | qml/modules/common/ShellActionRegistry.qml | shared | merged; local changes preserved |
| modules/common/widgets/LiveNotificationCard.qml | qml/modules/common/widgets/LiveNotificationCard.qml | shared | merged; local changes preserved |
| modules/ii/background/widgets/utility/ShelfWidget.qml | qml/modules/ii/background/widgets/utility/ShelfWidget.qml | shared | merged; local changes preserved |
| modules/ii/dock/utilities/ShelfPanel.qml | qml/modules/ii/dock/utilities/ShelfPanel.qml | dock | merged; local changes preserved |
| modules/ii/dock/utilities/ShelfTile.qml | qml/modules/ii/dock/utilities/ShelfTile.qml | dock | merged; local changes preserved |
| modules/ii/dynamicIsland/bubble/AuxiliaryBubbleContent.qml | qml/modules/ii/dynamicIsland/bubble/AuxiliaryBubbleContent.qml | shared | conflict |
| modules/ii/dynamicIsland/bubble/glances/ProgressGlance.qml | qml/modules/ii/dynamicIsland/bubble/glances/ProgressGlance.qml | shared | adopted |
| modules/ii/dynamicIsland/core/IslandPolicy.qml | qml/modules/ii/dynamicIsland/core/IslandPolicy.qml | shared | merged; local changes preserved |
| modules/ii/videoEditor/VideoEditor.qml | qml/modules/ii/videoEditor/VideoEditor.qml | shared | merged; local changes preserved |
| modules/settings/configs/OverlaysConfig.qml | qml/modules/settings/configs/OverlaysConfig.qml | settings | conflict |
| modules/settings/configs/devices/IiToolsConfig.qml | qml/modules/settings/configs/devices/IiToolsConfig.qml | settings | merged; local changes preserved |
| modules/settings/configs/hyprland/ShortcutsTab.qml | qml/modules/settings/configs/hyprland/ShortcutsTab.qml | settings | merged; local changes preserved |

All 72 file changes are retained in `data/upstream/report.json`.

### Changed shortcut definitions

- GlobalStates.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- apps/camera.qml: 18 added/changed, 0 removed/changed definitions, listed in the report.
- services/PhoneCameraService.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/ProgressService.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- apps/calculator.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- apps/notes.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- apps/settingsApp/SettingsSession.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- apps/texteditor.qml: 38 added/changed, 0 removed/changed definitions, listed in the report.
- apps/vitals.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- apps/weather.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- modules/ii/cheatsheet/CheatsheetController.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- services/IiLinkUsbService.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- services/SpaceSessions.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- services/maintenance/QuickshellRebuild.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [41b7fcc2fc75](https://github.com/P3DROVFX/ii-p3drovfx/commit/41b7fcc2fc756c7da38a42aaa9b44cad602a4986) — P3DROVFX: fix(glass): resolve hyprglass build script path through symlinks
- [445dbd484722](https://github.com/P3DROVFX/ii-p3drovfx/commit/445dbd484722c57516b829a7cb20289f8091ea40) — P3DROVFX: feat(video-editor): show renders as a live notification and island progress bubble
- [281c2ce58dfe](https://github.com/P3DROVFX/ii-p3drovfx/commit/281c2ce58dfe6dc6fcc1074f21a43cedcd815f27) — P3DROVFX: feat(apps): add a camera app
- [3509c4f61363](https://github.com/P3DROVFX/ii-p3drovfx/commit/3509c4f61363523b0dd9e704ff89803fc5cba7f9) — P3DROVFX: feat(shelf): add phone media toggle to ii tools settings, dock, and desktop widget
- [4dd62a542f4d](https://github.com/P3DROVFX/ii-p3drovfx/commit/4dd62a542f4dba7fdaf8c2ea14ac6610c892f576) — P3DROVFX: fix(file-manager): improve SMB mount diagnostics, share discovery, and mount matching
- [03ade66922f6](https://github.com/P3DROVFX/ii-p3drovfx/commit/03ade66922f6a0144de472cf92e91a7e0951706d) — P3DROVFX: fix(ii-link): make the phone webcam usable in browsers, faster and steady on rotation

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.

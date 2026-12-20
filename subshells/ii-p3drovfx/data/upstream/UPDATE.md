## Upstream update: ii-p3drovfx

- [P3DROVFX/ii-p3drovfx](https://github.com/P3DROVFX/ii-p3drovfx): [0ec24cd08c8c → 117c2cca1db1](https://github.com/P3DROVFX/ii-p3drovfx/compare/0ec24cd08c8c399a5e411c76e58cdaf8dbc10f18...117c2cca1db143bfbccdaf6ec2e98c3ffb316761)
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
| modules/common/media/AndroidMediaArtwork.qml | qml/modules/common/media/AndroidMediaArtwork.qml | shared | merged; local changes preserved |
| modules/common/quickToggles/androidStyle/QuickToggleMediaContent.qml | qml/modules/common/quickToggles/androidStyle/QuickToggleMediaContent.qml | shared | merged; local changes preserved |
| modules/common/widgets/NotificationAppIcon.qml | qml/modules/common/widgets/NotificationAppIcon.qml | shared | merged; local changes preserved |
| modules/common/widgets/PopupToolTip.qml | qml/modules/common/widgets/PopupToolTip.qml | shared | merged; local changes preserved |
| modules/common/widgets/RippleButton.qml | qml/modules/common/widgets/RippleButton.qml | shared | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/DashboardPanelButton.qml | qml/modules/ii/bar/widgets/dashboard/DashboardPanelButton.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/VerticalDashboardPanelButton.qml | qml/modules/ii/bar/widgets/dashboard/VerticalDashboardPanelButton.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/resources/Resource.qml | qml/modules/ii/bar/widgets/resources/Resource.qml | bar | merged; local changes preserved |
| modules/ii/dynamicIsland/styles/notch/NotchRestingFace.qml | qml/modules/ii/dynamicIsland/styles/notch/NotchRestingFace.qml | shared | conflict |
| services/IiLinkUsbService.qml | qml/services/IiLinkUsbService.qml | services | shortcut review |
| services/KdeConnectService.qml | qml/services/KdeConnectService.qml | services | shortcut review |
| services/LauncherSearch.qml | qml/services/LauncherSearch.qml | launcher, services | shortcut review |
| services/Weather.qml | qml/services/Weather.qml | services | merged; local changes preserved |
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

- modules/ii/dynamicIsland/styles/notch/NotchRestingFace.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/IiLinkUsbService.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/KdeConnectService.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/LauncherSearch.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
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

- [2b973ee67891](https://github.com/P3DROVFX/ii-p3drovfx/commit/2b973ee678914448880b6d50314127a58bf1c647) — Berupor: fix(ripple-button): fade before the click, which may destroy the button
- [15537157acd0](https://github.com/P3DROVFX/ii-p3drovfx/commit/15537157acd08287630c419e6139cf3953d75ac4) — Berupor: fix(phone): follow the active device for the adb target and name
- [d9c99732d4ee](https://github.com/P3DROVFX/ii-p3drovfx/commit/d9c99732d4eed5a1c0cde6fad525710c7d42e6ae) — Berupor: fix(phone): drop the adb probe run that was killed
- [dfd9d747cbab](https://github.com/P3DROVFX/ii-p3drovfx/commit/dfd9d747cbab4553d64a994a71e119ba3be80686) — Berupor: fix(search): accept every currency answer
- [cd560a21db33](https://github.com/P3DROVFX/ii-p3drovfx/commit/cd560a21db3312ff66f93ef97a117d49fa697b82) — Berupor: fix(bar): room for 100% in the resources percentage
- [ff1789df244d](https://github.com/P3DROVFX/ii-p3drovfx/commit/ff1789df244d37b6b40ef14b3187c086c54bc2ed) — Berupor: fix(phone): drop superseded adb probe runs by generation, USB first
- [6b64bda9db27](https://github.com/P3DROVFX/ii-p3drovfx/commit/6b64bda9db27b25cc028f1199d58260f0c6b3217) — Berupor: fix(search): keep negative currency answers
- [6223f6f4a452](https://github.com/P3DROVFX/ii-p3drovfx/commit/6223f6f4a4522982765ce9761da700874166e82e) — Berupor: fix(notifications): load phone app icons once the file arrives
- [4296a62ebc0b](https://github.com/P3DROVFX/ii-p3drovfx/commit/4296a62ebc0bdfb4d7f1a88e4f633485971ebbef) — Berupor: fix(ripple-button): fade before the long-press action too
- [92899069ca11](https://github.com/P3DROVFX/ii-p3drovfx/commit/92899069ca11f5f30061980a9c1125ba3963dc32) — Berupor: fix(ii-link): restore the usb reverse after the adb server restarts
- [d374e88f7039](https://github.com/P3DROVFX/ii-p3drovfx/commit/d374e88f7039cf3b096bf7dfc423a70dce0d604d) — Berupor: fix(quick-toggles): readable media tile text on light covers
- [5904a43f0870](https://github.com/P3DROVFX/ii-p3drovfx/commit/5904a43f087093c67e7a69fcbb29a11405bdbb6d) — P3DROVFX: fix(dynamic-island): use literal paths for resting slot files on stock Quickshell
- [3a7a5d8eb117](https://github.com/P3DROVFX/ii-p3drovfx/commit/3a7a5d8eb11796f1fcc7c3d4dfbd50af3420d8bd) — P3DROVFX: fix(weather): lazily instantiate PositionSource only when GPS is enabled
- [b8b70ae2c980](https://github.com/P3DROVFX/ii-p3drovfx/commit/b8b70ae2c98048e1b2d58e730d5a1d61d5d89ff8) — P3DROVFX: fix(kdeconnect): ignore ADB settings provider errors when reading device name
- [f57451da7062](https://github.com/P3DROVFX/ii-p3drovfx/commit/f57451da706238e64dff3d26b7854f88f9f64602) — P3DROVFX: fix(tooltip): own PopupToolTip content inside PopupWindow to prevent cross-window crash
- [428cc90f2163](https://github.com/P3DROVFX/ii-p3drovfx/commit/428cc90f21630500a02758b06efcb36f77b52d80) — P3DROVFX: fix(bar): respect dashboardButton icon visibility toggles in default horizontal/vertical buttons
- [4c4ac103e52e](https://github.com/P3DROVFX/ii-p3drovfx/commit/4c4ac103e52ec7f97e8df6f8207b525907768047) — Pedro Lucas: Merge pull request #213 from Berupor/fix/phone-adb-active-device
- [9f9a1421c955](https://github.com/P3DROVFX/ii-p3drovfx/commit/9f9a1421c955fca280b2a51b3916e6a8ba4faadc) — Pedro Lucas: Merge pull request #215 from Berupor/fix/ripple-destroyed-button
- [5d1f0ba03bc4](https://github.com/P3DROVFX/ii-p3drovfx/commit/5d1f0ba03bc42e9e87e2fb5d549301d76c0b9afd) — Pedro Lucas: Merge pull request #217 from Berupor/fix/search-currency-answers
- [2d0cdb32a139](https://github.com/P3DROVFX/ii-p3drovfx/commit/2d0cdb32a139ea3f6d94110793e5e877315dfce3) — Pedro Lucas: Merge pull request #218 from Berupor/fix/bar-resources-100
- [e1ba4dd0e43b](https://github.com/P3DROVFX/ii-p3drovfx/commit/e1ba4dd0e43bc38357643aed90a8430de6ef6a14) — Pedro Lucas: Merge pull request #220 from Berupor/fix/phone-notif-app-icon
- [9225cbe876a0](https://github.com/P3DROVFX/ii-p3drovfx/commit/9225cbe876a0b8e2432ca9d1e2ae654c3a36631a) — Pedro Lucas: Merge pull request #221 from Berupor/fix/ii-link-usb-adb-restart
- [117c2cca1db1](https://github.com/P3DROVFX/ii-p3drovfx/commit/117c2cca1db143bfbccdaf6ec2e98c3ffb316761) — Pedro Lucas: Merge pull request #222 from Berupor/fix/media-tile-text

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.

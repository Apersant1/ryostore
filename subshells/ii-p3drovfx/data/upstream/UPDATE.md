## Upstream update: ii-p3drovfx

- [P3DROVFX/ii-p3drovfx](https://github.com/P3DROVFX/ii-p3drovfx): [03ade66922f6 → fc176245bf67](https://github.com/P3DROVFX/ii-p3drovfx/compare/03ade66922f6a0144de472cf92e91a7e0951706d...fc176245bf67ef5cccdd0db9c01247c1c8f875a3)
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
- All 154 conflicts are retained in `data/upstream/report.json`.

### To fix before this can merge

`build.py --check` fails until these are gone.

- [ ] subshells/ii-p3drovfx/data/scripts/ai/settings_source_index.json: source files changed; regenerate with python3 data/scripts/ai/ai_settings_index.py compile

### Adopted upstream files

- qml/modules/common/quickToggles/androidStyle/QuickTogglePageLoader.qml
- qml/modules/settings/configs/sounds/SoundEventToggle.qml
- qml/modules/settings/configs/sounds/SoundEventsPane.qml
- qml/modules/settings/configs/sounds/SoundPaneAction.qml
- qml/modules/settings/configs/sounds/SoundPaneHeader.qml
- qml/modules/settings/configs/sounds/SoundThemePane.qml
- qml/modules/settings/configs/sounds/SoundTile.qml
- qml/modules/settings/configs/sounds/SoundsMainPane.qml
- qml/modules/settings/configs/widgets/AppSoundRulesConfig.qml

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
| apps/filemanager/FileManagerStore.qml | qml/apps/filemanager/FileManagerStore.qml | shared | merged; local changes preserved |
| apps/filemanager/chrome/ConnectServerSheet.qml | qml/apps/filemanager/chrome/ConnectServerSheet.qml | shared | merged; local changes preserved |
| apps/filemanager/chrome/FileManagerSidebar.qml | qml/apps/filemanager/chrome/FileManagerSidebar.qml | bar | merged; local changes preserved |
| apps/filemanager/views/FolderView.qml | qml/apps/filemanager/views/FolderView.qml | shared | merged; local changes preserved |
| modules/common/Config.qml | qml/modules/common/Config.qml | shared | merged; local changes preserved |
| modules/common/SettingsPageRegistry.qml | qml/modules/common/SettingsPageRegistry.qml | settings | conflict |
| modules/common/functions/WidgetPlacement.qml | qml/modules/common/functions/WidgetPlacement.qml | shared | merged; local changes preserved |
| modules/common/quickToggles/AndroidQuickPanel.qml | qml/modules/common/quickToggles/AndroidQuickPanel.qml | shared | merged; local changes preserved |
| modules/common/quickToggles/androidStyle/QuickTogglePageLoader.qml | qml/modules/common/quickToggles/androidStyle/QuickTogglePageLoader.qml | shared | adopted |
| modules/common/widgets/widgetCanvas/WidgetCanvas.qml | qml/modules/common/widgets/widgetCanvas/WidgetCanvas.qml | shared | merged; local changes preserved |
| modules/ii/background/BackgroundWidgetsWindow.qml | qml/modules/ii/background/BackgroundWidgetsWindow.qml | shared | merged; local changes preserved |
| modules/ii/background/desktopMenu/DesktopMenuCard.qml | qml/modules/ii/background/desktopMenu/DesktopMenuCard.qml | desktop | merged; local changes preserved |
| modules/ii/background/desktopMenu/DesktopMenuIconsPage.qml | qml/modules/ii/background/desktopMenu/DesktopMenuIconsPage.qml | desktop | merged; local changes preserved |
| modules/ii/background/shortcuts/DesktopFolderArt.qml | qml/modules/ii/background/shortcuts/DesktopFolderArt.qml | desktop | merged; local changes preserved |
| modules/ii/background/shortcuts/qmldir | outside port | shared | excluded: Upstream&#x27;s qmldir files name qs.* modules; the item writes its own (adapters qml/**/qmldir). |
| modules/ii/background/widgets/WidgetStateManager.qml | qml/modules/ii/background/widgets/WidgetStateManager.qml | shared | merged; local changes preserved |
| modules/ii/background/widgets/WidgetsRegistry.qml | qml/modules/ii/background/widgets/WidgetsRegistry.qml | shared | merged; local changes preserved |
| modules/ii/bar/BarComponent.qml | qml/modules/ii/bar/BarComponent.qml | bar | merged; local changes preserved |
| modules/ii/bar/registry/BarWidgetRegistry.qml | qml/modules/ii/bar/registry/BarWidgetRegistry.qml | bar | merged; local changes preserved |
| modules/ii/bar/styles/FloatStyle.qml | qml/modules/ii/bar/styles/FloatStyle.qml | bar | merged; local changes preserved |
| modules/ii/bar/styles/HugStyle.qml | qml/modules/ii/bar/styles/HugStyle.qml | bar | merged; local changes preserved |
| modules/ii/bar/styles/RectStyle.qml | qml/modules/ii/bar/styles/RectStyle.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/activeWindow/ActiveWindow.qml | qml/modules/ii/bar/widgets/activeWindow/ActiveWindow.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/aiPlanUsage/AiPlanUsageWidget.qml | qml/modules/ii/bar/widgets/aiPlanUsage/AiPlanUsageWidget.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/battery/BatteryIndicator.qml | qml/modules/ii/bar/widgets/battery/BatteryIndicator.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/bluetooth/BluetoothDevicesWidget.qml | qml/modules/ii/bar/widgets/bluetooth/BluetoothDevicesWidget.qml | bar | conflict |
| modules/ii/bar/widgets/clock/ClockWidget.qml | qml/modules/ii/bar/widgets/clock/ClockWidget.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/DashboardIconRevealer.qml | qml/modules/ii/bar/widgets/dashboard/DashboardIconRevealer.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/DashboardPanelButton.qml | qml/modules/ii/bar/widgets/dashboard/DashboardPanelButton.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/NotificationUnreadCount.qml | qml/modules/ii/bar/widgets/dashboard/NotificationUnreadCount.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/VerticalDashboardPanelButton.qml | qml/modules/ii/bar/widgets/dashboard/VerticalDashboardPanelButton.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/icons/AlarmIcon.qml | qml/modules/ii/bar/widgets/dashboard/icons/AlarmIcon.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/icons/AnimatedIcon.qml | qml/modules/ii/bar/widgets/dashboard/icons/AnimatedIcon.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/icons/BellIcon.qml | qml/modules/ii/bar/widgets/dashboard/icons/BellIcon.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/icons/BellWithBadge.qml | qml/modules/ii/bar/widgets/dashboard/icons/BellWithBadge.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/icons/BluetoothIcon.qml | qml/modules/ii/bar/widgets/dashboard/icons/BluetoothIcon.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/icons/CoffeeIcon.qml | qml/modules/ii/bar/widgets/dashboard/icons/CoffeeIcon.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/icons/EthernetIcon.qml | qml/modules/ii/bar/widgets/dashboard/icons/EthernetIcon.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/icons/HotspotIcon.qml | qml/modules/ii/bar/widgets/dashboard/icons/HotspotIcon.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/icons/HourglassIcon.qml | qml/modules/ii/bar/widgets/dashboard/icons/HourglassIcon.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/icons/MicIcon.qml | qml/modules/ii/bar/widgets/dashboard/icons/MicIcon.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/icons/TailscaleIcon.qml | qml/modules/ii/bar/widgets/dashboard/icons/TailscaleIcon.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/icons/VolumeIcon.qml | qml/modules/ii/bar/widgets/dashboard/icons/VolumeIcon.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/icons/VpnKeyIcon.qml | qml/modules/ii/bar/widgets/dashboard/icons/VpnKeyIcon.qml | bar | merged; local changes preserved |
| modules/ii/bar/widgets/dashboard/icons/WifiIcon.qml | qml/modules/ii/bar/widgets/dashboard/icons/WifiIcon.qml | bar | merged; local changes preserved |

All 138 file changes are retained in `data/upstream/report.json`.

### Changed shortcut definitions

- modules/common/quickToggles/AndroidQuickPanel.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- modules/ii/dynamicIsland/styles/notch/NotchIsland.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- modules/ii/overview/Overview.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- services/LauncherSearch.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- apps/calculator.qml: 1 added/changed, 0 removed/changed definitions, listed in the report.
- apps/camera.qml: 18 added/changed, 0 removed/changed definitions, listed in the report.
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

- [dc947023587f](https://github.com/P3DROVFX/ii-p3drovfx/commit/dc947023587fba08392690441dc70519d29d3b3d) — Tanishk: fix(quickshell-build): fix ~WlDmaBufferQSGTexture segfault under basic loop
- [23955e891d15](https://github.com/P3DROVFX/ii-p3drovfx/commit/23955e891d158e8a339b403a4321e0bd78d28a98) — Scrimas: fix(file-manager): clear the type-ahead query on folder change
- [6045fdef257b](https://github.com/P3DROVFX/ii-p3drovfx/commit/6045fdef257b463d57632b5b2ae6df064ac32dd1) — P3DROVFX: feat(file-manager): let users rename saved network servers
- [ab618a316e42](https://github.com/P3DROVFX/ii-p3drovfx/commit/ab618a316e4262bd581f2c5b9586335228012fea) — P3DROVFX: fix(island): skip hold to reveal on popups with buttons
- [704ba03bb05f](https://github.com/P3DROVFX/ii-p3drovfx/commit/704ba03bb05f7a7f9e93c014cc7ae3b98d162fe8) — P3DROVFX: fix(bar,desktop): align the default notification bell; keep desktop marquee when widgets are locked
- [ce7ef19c7451](https://github.com/P3DROVFX/ii-p3drovfx/commit/ce7ef19c7451529f6d7feff6804437dcf86b6519) — P3DROVFX: feat(desktop): put the widget and icon locks side by side
- [bda5a6c51389](https://github.com/P3DROVFX/ii-p3drovfx/commit/bda5a6c5138925d7ebdbd6e126b0da6b30dc7208) — P3DROVFX: refactor(desktop): move both locks into the Icons &amp; widgets page
- [03bcebde0fad](https://github.com/P3DROVFX/ii-p3drovfx/commit/03bcebde0fada1f46b1032ef0a5e672b48946927) — P3DROVFX: feat(bar): even, adjustable spacing for default-style widgets
- [c896b59578d8](https://github.com/P3DROVFX/ii-p3drovfx/commit/c896b59578d8b4e37552c40730d4e6c73f34e472) — P3DROVFX: feat(bar): ring design for the default Bluetooth devices widget
- [bccb16ab7230](https://github.com/P3DROVFX/ii-p3drovfx/commit/bccb16ab72300850e721cce9563609522d73bab5) — P3DROVFX: perf(settings): defer heavy sections and async-load previews on slow subpages
- [48996590cdab](https://github.com/P3DROVFX/ii-p3drovfx/commit/48996590cdabd3b4b72ea3dc8eb7ff34f4f01414) — P3DROVFX: fix(settings): use valid HyprToggle properties in Hyprland Shortcuts tab
- [ece37c800804](https://github.com/P3DROVFX/ii-p3drovfx/commit/ece37c800804a369828a0f98143b24df56a597ef) — P3DROVFX: fix(quick-toggles): fix quick toggles page loading lag
- [a7d312ac39db](https://github.com/P3DROVFX/ii-p3drovfx/commit/a7d312ac39db93a089c2334ba880b956c40239b7) — P3DROVFX: perf(search): prewarm the overview and flush pending results on Enter
- [cdc51ac006cf](https://github.com/P3DROVFX/ii-p3drovfx/commit/cdc51ac006cffa3a0dc7c7ef4b648458994bc796) — P3DROVFX: feat(settings): redesign Sound &amp; Alerts in Material 3 Expressive
- [08fd0136a113](https://github.com/P3DROVFX/ii-p3drovfx/commit/08fd0136a11373a5a00bc8d56d458f8eea632214) — P3DROVFX: fix(widgets): keep desktop and lock widgets visible across local QML profiles and restored layouts
- [74837a7b7eed](https://github.com/P3DROVFX/ii-p3drovfx/commit/74837a7b7eedcf7faba71b28d0de05dc041a8c59) — P3DROVFX: Merge remote-tracking branch &#x27;origin/dev&#x27; into dev
- [cc05a56a4107](https://github.com/P3DROVFX/ii-p3drovfx/commit/cc05a56a41070f898370a14ab1c7549a6d88ed92) — P3DROVFX: chore(ii-tools): set dnd sync with ii-tools false by default
- [fc176245bf67](https://github.com/P3DROVFX/ii-p3drovfx/commit/fc176245bf67ef5cccdd0db9c01247c1c8f875a3) — Pedro Lucas: Merge pull request #211 from TanishkMalik01/fix/quickshell-dmabuf-null-gl-context

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.

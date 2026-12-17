## Upstream update: tansu

- [Blapples/SekaiPop](https://github.com/Blapples/SekaiPop): [da9f4f598d9b → eb0b04b73c57](https://github.com/Blapples/SekaiPop/compare/da9f4f598d9b28cd3156513c1828feb65e48f1a3...eb0b04b73c57ebe7717b941855e791ef2413421c)

Upstream is merged per file after the item's import transforms. A conflicting file keeps its previous local content and is listed below; the pin advances regardless. `build.py --check` fails until every conflict is resolved. No automatic merge or installation is enabled.

### Conflicts to resolve

Resolve each file by hand, then run `tools/upstream.py resolve tansu <file>`.

- [ ] qml/modules/tansu/bar/TrayPopups.qml (sekaipop/modules/sekai/bar/TrayPopups.qml): overlapping upstream and local edits
- [ ] qml/modules/tansu/quickPanel/QuickPanel.qml (sekaipop/modules/sekai/quickPanel/QuickPanel.qml): 6 global shortcut/IPC definition(s) need a ported or excluded decision in data/keybindings.json
- [ ] qml/services/HyprmonService.qml (sekaipop/services/HyprmonService.qml): not allowed by the store&#x27;s checks: calls hyprland directly (hyprctl); declare requires.windowManager = &quot;hyprland&quot;, gate the part that reaches it on hyprland and list the file in its paths, use the Wm facade, or gate the call on the running compositor and list {&quot;item&quot;: &quot;subshells/tansu&quot;, &quot;check&quot;: &quot;compositor&quot;, &quot;file&quot;: &quot;qml/services/HyprmonService.qml&quot;, &quot;key&quot;: &quot;hyprland&quot;} with a reason in tools/behaviour-allowlist.json
- [ ] qml/services/ThemeService.qml (sekaipop/services/ThemeService.qml): the Ryoku adapter lacks what merged files now use: customIdFor (used by qml/services/PaletteService.qml); customList (used by qml/services/PaletteService.qml); customName (used by qml/services/PaletteService.qml); deleteCustom (used by qml/services/PaletteService.qml); isCustom (used by qml/services/PaletteService.qml); nextCustomName (used by qml/services/PaletteService.qml); renameCustom (used by qml/services/PaletteService.qml)

### Warnings

- Upstream changed the source of Ryoku adapter qml/modules/tansu/settings/SettingsPageDesktop.qml: sekaipop/modules/sekai/settings/SettingsPageDesktop.qml (System, app, icon, cursor and font theming hand off to Ryoku Settings; wallpaper library to Ryogami.)
- Upstream changed the source of Ryoku adapter qml/modules/tansu/settings/SettingsPageGeneral.qml: sekaipop/modules/sekai/settings/SettingsPageGeneral.qml (Screen region, idle and shell reload are Ryoku&#x27;s.)
- Upstream changed the source of Ryoku adapter qml/scripts/state/google-agenda-state.sh: sekaipop/scripts/state/google-agenda-state.sh (State helpers write under ~/.local/state and ~/.config ryoku/subshells/tansu instead of sekaipop/.)
- Upstream changed the source of Ryoku adapter qml/services/DesktopPresetService.qml: sekaipop/services/DesktopPresetService.qml (Presets never save, check or apply the wallpaper (Ryogami&#x27;s) and never touch palette, light/dark or theme keys.)
- Upstream changed the source of Ryoku adapter qml/services/QuickSource.qml: sekaipop/services/QuickSource.qml (Quick controls from Ryoku&#x27;s Network, Bluetooth, Audio, Devices, Nightlight, PowerProfiles and SessionActions.)
- Upstream changed the source of Ryoku adapter qml/services/SettingsService.qml: sekaipop/services/SettingsService.qml (Keeps upstream&#x27;s defaults and API; persists ~/.config/ryoku/subshells/tansu/settings.json (nested keys Hub writes) after bin/migrate-settings.)
- Upstream changed the source of Ryoku adapter qml/services/WeatherSource.qml: sekaipop/services/WeatherSource.qml (Reads Ryoku&#x27;s Weather service instead of calling Open-Meteo.)

### Adopted upstream files

- qml/modules/common/functions/AqiMath.js
- qml/modules/tansu/bar/AqiPanel.qml
- qml/modules/tansu/bar/BtDevices.js
- qml/services/GoogleCalendarService.qml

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
| docs/AIR-QUALITY.md | outside port | shared | excluded: Upstream developer notes; behaviour is documented in the item README and NOTICE. |
| docs/BATTERY-BT-DEVICES.md | outside port | shared | excluded: Upstream developer notes; behaviour is documented in the item README and NOTICE. |
| docs/CALENDAR-CARD-DISC.md | outside port | shared | excluded: Upstream developer notes; behaviour is documented in the item README and NOTICE. |
| docs/DEVLOG.md | outside port | shared | excluded: Upstream developer notes; behaviour is documented in the item README and NOTICE. |
| docs/GOOGLE-CALENDAR.md | outside port | shared | excluded: Upstream developer notes; behaviour is documented in the item README and NOTICE. |
| sekaipop/CHANGELOG.md | outside port | shared | excluded: Upstream changelog; credits.json keeps the upstream history. |
| sekaipop/modules/common/functions/AqiMath.js | qml/modules/common/functions/AqiMath.js | shared | adopted |
| sekaipop/modules/sekai/bar/AqiPanel.qml | qml/modules/tansu/bar/AqiPanel.qml | bar | adopted |
| sekaipop/modules/sekai/bar/Bar.qml | qml/modules/tansu/bar/Bar.qml | bar | merged; local changes preserved |
| sekaipop/modules/sekai/bar/BatteryPopup.qml | qml/modules/tansu/bar/BatteryPopup.qml | bar | merged; local changes preserved |
| sekaipop/modules/sekai/bar/BtDevices.js | qml/modules/tansu/bar/BtDevices.js | bar | adopted |
| sekaipop/modules/sekai/bar/CalendarMath.js | qml/modules/tansu/bar/CalendarMath.js | bar | merged; local changes preserved |
| sekaipop/modules/sekai/bar/CalendarPopup.qml | qml/modules/tansu/bar/CalendarPopup.qml | bar | merged; local changes preserved |
| sekaipop/modules/sekai/bar/WeatherPopup.qml | qml/modules/tansu/bar/WeatherPopup.qml | bar | merged; local changes preserved |
| sekaipop/modules/sekai/desktopWidgets/CalendarCardWidget.qml | qml/modules/tansu/desktopWidgets/CalendarCardWidget.qml | desktop | merged; local changes preserved |
| sekaipop/modules/sekai/desktopWidgets/CalendarEventCard.qml | qml/modules/tansu/desktopWidgets/CalendarEventCard.qml | desktop | merged; local changes preserved |
| sekaipop/modules/sekai/desktopWidgets/WeatherCardWidget.qml | qml/modules/tansu/desktopWidgets/WeatherCardWidget.qml | desktop | merged; local changes preserved |
| sekaipop/modules/sekai/quickPanel/QuickPanelFace.qml | qml/modules/tansu/quickPanel/QuickPanelFace.qml | shared | merged; local changes preserved |
| sekaipop/modules/sekai/settings/SettingsPageDesktop.qml | qml/modules/tansu/settings/SettingsPageDesktop.qml | desktop, settings | Ryoku adapter |
| sekaipop/modules/sekai/settings/SettingsPageGeneral.qml | qml/modules/tansu/settings/SettingsPageGeneral.qml | settings | Ryoku adapter |
| sekaipop/scripts/state/google-agenda-state.sh | qml/scripts/state/google-agenda-state.sh | shared | Ryoku adapter |
| sekaipop/services/CalendarCardService.qml | qml/services/CalendarCardService.qml | services | merged; local changes preserved |
| sekaipop/services/DesktopPresetService.qml | qml/services/DesktopPresetService.qml | desktop, services | Ryoku adapter |
| sekaipop/services/GoogleCalendarService.qml | qml/services/GoogleCalendarService.qml | services | adopted |
| sekaipop/services/PresetWidgets.qml | qml/services/PresetWidgets.qml | services | merged; local changes preserved |
| sekaipop/services/QuickSource.qml | qml/services/QuickSource.qml | services | Ryoku adapter |
| sekaipop/services/SettingsService.qml | qml/services/SettingsService.qml | settings, services | Ryoku adapter |
| sekaipop/services/WeatherSource.qml | qml/services/WeatherSource.qml | services | Ryoku adapter |
| sekaipop/shell.qml | outside port | shared | excluded: Upstream root; qml/Scene.qml and the component entries replace it. |
| sekaipop/tests/aqi-test/aqi_math_test.js | outside port | shared | excluded: Upstream test harness for a standalone shell; the item has its own tests. |
| sekaipop/tests/aqi-test/aqi_wiring_test.js | outside port | shared | excluded: Upstream test harness for a standalone shell; the item has its own tests. |
| sekaipop/tests/battery-bt-test/bt_devices_test.js | outside port | shared | excluded: Upstream test harness for a standalone shell; the item has its own tests. |
| sekaipop/tests/calendar-test/disc_size_test.js | outside port | shared | excluded: Upstream test harness for a standalone shell; the item has its own tests. |
| sekaipop/tests/calendar-test/google_calendar_test.js | outside port | shared | excluded: Upstream test harness for a standalone shell; the item has its own tests. |
| sekaipop/tests/calendar-test/google_wiring_test.js | outside port | shared | excluded: Upstream test harness for a standalone shell; the item has its own tests. |
| sekaipop/tests/preset-frames-test/frames_unit.js | outside port | shared | excluded: Upstream test harness for a standalone shell; the item has its own tests. |
| sekaipop/tests/preset-widgets-test/registry_unit.js | outside port | shared | excluded: Upstream test harness for a standalone shell; the item has its own tests. |
| sekaipop/services/HyprmonService.qml | qml/services/HyprmonService.qml | services | conflict |

### Changed shortcut definitions

- sekaipop/services/DesktopPresetService.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.
- sekaipop/services/SettingsService.qml: 0 added/changed, 0 removed/changed definitions, listed in the report.

### Contributor credit

Upstream commits (original authors and links):

- [73a4e7a8def0](https://github.com/Blapples/SekaiPop/commit/73a4e7a8def0304c344baef38b684ba03b227645) — Masshiro: Calendar card: a disc size, reached from Edit Desktop, Settings and ipc (#189)
- [b96f58b69470](https://github.com/Blapples/SekaiPop/commit/b96f58b694704789362869b8ae5a613d8f4e9e26) — Masshiro: Weather: air quality, with an off switch (#190)
- [043d0c4a38fb](https://github.com/Blapples/SekaiPop/commit/043d0c4a38fbf84f0966caba66e68fbf509f4a09) — Masshiro: Calendar: Google Calendar events, read-only, through gcalcli (#191)
- [eb0b04b73c57](https://github.com/Blapples/SekaiPop/commit/eb0b04b73c57ebe7717b941855e791ef2413421c) — Masshiro: Battery popup: connected Bluetooth devices and their levels (#192)

Local port contributors: carlos.
Original licences and notices are retained. Credit is recorded without attribution trailers.
